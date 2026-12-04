# Stencil 2D — difusão de calor com Pthreads, OpenMP, MPI e CUDA

Simulação de difusão de calor em malha 2D (stencil de 5 pontos, condições de
contorno de Dirichlet) implementada em cinco versões, usada para estudar o
impacto de interface de paralelização (Pthreads, OpenMP, MPI, CUDA),
escalonamento do OpenMP, tamanho de bloco CUDA, tamanho da malha e precisão numérica (`double`/`float`) sobre
tempo, vazão (MFLOPS) e, na GPU, energia.

> **Disciplina:** Programação Concorrente e Distribuída (PCD) — UNIFESP, Instituto de Ciência e Tecnologia (São José dos Campos).
> **Autoras/autores:** Amanda Dantas, Bruna Surur Bergara, Luís Felipe Salgado Mitidieri, Rafaela de Paula Vilela, Thaís Melo.
> **Repositório:** <https://github.com/ts-melo/Stencil2d-com-MPI>

## Resumo dos resultados

Medidos em Intel Core i5-12450H + NVIDIA RTX 2050, WSL2 (detalhes no artigo):

- **CPU:** o desempenho é limitado pela largura de banda de memória (≈37–39 GB/s); o speedup satura perto de 2 nas malhas média e grande. Nenhuma política de escalonamento do OpenMP é a melhor em todos os casos.
- **GPU × CPU (mesmas iterações):** a GPU é 2,7 a 3,5× mais rápida (kernel) nas malhas média e grande e mais lenta na pequena (N=512). `float` ≈ 2× a vazão de `double`.
- **OpenMP × MPI (stencil, um único computador):** empate na malha grande (razão de tempo 0,96–1,02); OpenMP mais rápido nas menores com 8 ou mais workers.
- **π (OpenMP × MPI):** as respostas batem em todas as configurações (diferença máxima 1,3·10⁻¹⁵).
- **Energia:** medida apenas na GPU; não se compara energia de CPU e GPU.

## Versões

| Arquivo | Versão |
|---|---|
| `src/stencil_seq.c` | Sequencial (baseline) |
| `src/stencil_pthreads.c` | Pthreads (decomposição por linhas + barreira com mutex/condvar) |
| `src/stencil_openmp.c` | OpenMP (`schedule(runtime)`, definido por `OMP_SCHEDULE`) |
| `src/stencil_mpi.c` | MPI (blocos de linhas + troca de halo com `MPI_Sendrecv`) |
| `src/pi_seq.c`, `src/pi_openmp.c`, `src/pi_mpi.c` | Problema de cálculo: π por integração numérica (sequencial, OpenMP `reduction`, MPI `MPI_Reduce`) |
| `src/stencil_cuda.cu` | CUDA (grid/bloco 2D, um thread por célula) |
| `src/common.h` | Tipo `real_t`, alocação, inicialização, checksum, relógio |

A matriz é lógica 2D (N×N), armazenada num vetor contíguo por linhas
(`IDX(i,j,n)`). Cada célula interna recebe a média dos 4 vizinhos
(3 somas + 1 multiplicação = **4 FLOPs/célula**).

## Requisitos

- Linux ou WSL2 (testado em Ubuntu no WSL2), `gcc`, `make`, OpenMP (`-fopenmp`)
- Para o MPI: uma biblioteca MPI (`sudo apt install openmpi-bin libopenmpi-dev`;
  MPICH também serve)
- Para a GPU: GPU NVIDIA + driver, CUDA Toolkit (`nvcc`) e um `g++` aceito
  pelo `nvcc` (para o CUDA 12.8, gcc ≤ 14)
- Python 3 com `pandas` e `matplotlib` para a análise
  (`sudo apt install python3-pandas python3-matplotlib`)

## Compilar

A precisão é escolhida em tempo de compilação; cada uma usa seu diretório.

```bash
make                         # CPU, double  -> bin/double/
make PRECISAO=float          # CPU, float   -> bin/float/
make mpi PRECISAO=float      # MPI, float   -> bin/float/stencil_mpi (exige mpicc)
make cuda PRECISAO=float     # GPU, float   -> bin/float/stencil_cuda
```

O `make` padrão não compila o MPI, para não exigir MPI de quem só quer a CPU.

Para outra GPU, ajuste a arquitetura (padrão `sm_86`, RTX 2050):
`make cuda CUDA_ARCH=sm_75`. Se o `nvcc` recusar a versão do gcc:
`make cuda NVCC_CCBIN=/usr/bin/g++-12`.

`make clean` remove só `bin/`. `make clean-results` remove também os
resultados e gráficos.

## Executar um binário

```bash
./bin/double/stencil_seq 2000 1000                       # N ITERACOES
./bin/double/stencil_pthreads 2000 1000 8                # N ITERACOES THREADS
OMP_NUM_THREADS=8 OMP_SCHEDULE=guided ./bin/double/stencil_openmp 2000 1000
mpirun -np 8 ./bin/double/stencil_mpi 2000 1000          # N ITERACOES (P = processos)
./bin/double/stencil_cuda 2000 1000 32 8                 # N ITERACOES BLOCO_X BLOCO_Y
```

Cada execução imprime uma linha CSV no `stdout` (e um resumo legível no `stderr`).

## Experimentos

Os scripts compilam sozinhos (não precisa rodar `make` antes) e gravam em
`results/`. Por padrão rodam `double` e `float`.

```bash
# GPU: 3 tamanhos x 5 blocos x 2 precisões x 10 repetições
export NVCC_CCBIN=/usr/bin/g++-12          # se necessário
bash scripts/run_gpu_experiments.sh

# CPU: varredura completa (threads 1 2 4 8 12; static/dynamic,64/guided)
bash scripts/run_experiments.sh

# CPU com as MESMAS iterações da GPU (comparação CPU x GPU)
TAMANHOS="pequena,512,50000 media,2000,5000 grande,8000,400" \
THREADS_LISTA="4 8 12" SCHEDULES="static guided" \
bash scripts/run_experiments.sh
```

### Comparação OpenMP × MPI

Roda OpenMP (original) e MPI **intercalados**, nas mesmas condições, com
1/2/4/8/12 threads (OpenMP) ou processos (MPI), mais o sequencial como baseline.
Valida antes que os checksums de sequencial, OpenMP e MPI sejam idênticos.

```bash
bash scripts/run_mpi_experiments.sh
python3 scripts/analyze_mpi_results.py results/resultados_mpi_<data>.csv
```

Variáveis: `WORKERS="1 2 4 8 12"`, `SCHEDULES_OMP="static guided"`, além das
abaixo. Nenhuma das versões é fixada a núcleos (OpenMP sem `OMP_PROC_BIND`; MPI com
`--bind-to none`). A análise gera, em `results/graficos_mpi/`, tempo, speedup,
razão t_MPI/t_OpenMP e MFLOPS, e classifica cada comparação com teste t de Welch
(95%) como "MPI mais rápido", "OpenMP mais rápido" ou "sem diferença significativa".

### Problema de cálculo (π): conferir se as respostas batem

Além do stencil, o cálculo de π por integração numérica (regra do ponto médio de
4/(1+x²) em [0,1]) tem **resposta exata conhecida**, o que permite conferir se OpenMP e MPI
chegam ao mesmo resultado (se divergissem, seria sinal de erro de paralelização, como condição
de corrida). O OpenMP usa `reduction(+:soma)`; o MPI usa blocos contíguos + `MPI_Reduce`.

```bash
bash scripts/run_pi_experiments.sh        # N = 1e7, 1e8, 1e9; 1/2/4/8/12 workers; 10 repetições
python3 scripts/analyze_pi_results.py results/resultados_pi_<data>.csv
```

A análise imprime, para cada configuração, o π de cada versão, o erro contra o valor exato,
a diferença |π_OpenMP − π_MPI| e se as respostas batem (tolerância 1e-9; diferenças de ~1e-15
vêm só da ordem de soma em ponto flutuante), além de tempo, speedup e teste t de Welch.

Variáveis úteis: `PRECISOES="float"`, `REPETICOES=3` (teste rápido),
`TAMANHOS="rotulo,N,ITER ..."`, `THREADS_LISTA`, `SCHEDULES`.

### Análise

```bash
python3 scripts/analyze_results.py results/resultados_cpu_<data>.csv
python3 scripts/analyze_gpu_results.py results/resultados_gpu_<data>.csv \
                                       results/resultados_cpu_<data>.csv
```

Gera tabelas (`results/graficos/resumo.csv`,
`results/graficos_gpu/resumo_gpu.csv`, `results/graficos_gpu/comparacao_cpu_gpu.csv`)
e gráficos em `results/graficos/` e `results/graficos_gpu/`. A comparação
CPU × GPU só é feita onde N **e** número de iterações coincidem.

## Métricas

- **Speedup** = T_seq / T_paralelo; **Eficiência** = speedup / threads
- **MFLOPS** = 4·(N−2)²·ITER / (10⁶ · t)
- **Energia (somente GPU)**: potência da placa via `nvidia-smi` (`power.draw`),
  média só das amostras com a GPU ativa; `E = P̄ × t_end-to-end`;
  **MFLOPS/W** = MFLOPS / P̄. A energia da CPU **não** é medida (o WSL2 não
  expõe RAPL).

### Escopo dos tempos

| Medida | Escopo |
|---|---|
| Tempo CPU | laço principal (`clock_gettime`) |
| Tempo GPU (kernel) | laço de kernels (`cudaEvent`) |
| Tempo GPU (end-to-end) | inclui alocação e transferências PCIe |

### Validação

O checksum (soma da matriz, acumulada em `double`) de Pthreads, OpenMP e MPI deve ser
idêntico ao do sequencial (no MPI a soma percorre os processos em ordem, reproduzindo
a ordem de adição do sequencial). O script de GPU valida o checksum CUDA contra o
sequencial (N=300, 300 iterações) com tolerância relativa de 1e-9 (`double`) ou
1e-5 (`float`) antes de medir.

## Resultados incluídos

| Arquivo | Conteúdo |
|---|---|
| `results/resultados_gpu_*.csv` | Dados brutos da GPU (N=512/2000/8000; 50000/5000/400 iterações) |
| `results/resultados_cpu_*.csv` | Dados brutos da CPU com as mesmas iterações da GPU |
| `results/graficos*/resumo*.csv`, `comparacao_cpu_gpu.csv` | Tabelas agregadas |
| `results/graficos*/*.png` | Gráficos |

| `results/resultados_mpi_*.csv`, `results/graficos_mpi/` | OpenMP × MPI no stencil (dados brutos, tabelas e gráficos) |
| `results/resultados_pi_*.csv`, `results/graficos_pi/` | π em OpenMP × MPI (dados brutos, tabelas e gráficos) |

Observação: `resultados_mpi_*.csv` pode ter mais de um arquivo (execuções de teste com
`REPETICOES=3` e a execução completa); o do artigo é o completo (10 repetições, 660 linhas).

Ambiente dos experimentos: ver artigo (CPU Intel Core i5-12450H, GPU
NVIDIA GeForce RTX 2050, WSL2 Ubuntu, CUDA 12.8).

## Solução de problemas (MPI e CUDA no WSL2)

- `nvcc: command not found`: o `CUDA Version` do `nvidia-smi` é só o suportado
  pelo driver. Instale o **CUDA Toolkit** (repositório WSL-Ubuntu da NVIDIA) e
  adicione `/usr/local/cuda/bin` ao `PATH`. Não instale driver dentro do WSL.
- `unsupported GNU version! gcc versions later than 14`: instale `g++-12` (ou 13/14)
  e use `NVCC_CCBIN=/usr/bin/g++-12`.
- `exception specification is incompatible ... cospi/sinpi/rsqrt`: incompatibilidade
  entre o CUDA 12.8 e o glibc recente. Contornos: adicionar `noexcept (true)` a essas
  declarações em `crt/math_functions.h` do toolkit, ou usar CUDA ≥ 12.9 (não verificado).
  Não use `-D__MATH_FUNCTIONS_H__`: isso quebra `min`/`max`.
- MPI com Open MPI 5 (Ubuntu recente): `mpirun --version` mostra "PRRTE" em vez de "Open MPI"; os scripts
  já tratam isso. Se um `mpirun` falhar em silêncio, rode-o à mão sem `2>/dev/null`, por exemplo
  `mpirun --oversubscribe --bind-to none -np 4 bin/double/stencil_mpi 300 300`.
- MPI: `mpicc: command not found` → instale `openmpi-bin libopenmpi-dev`. Com OpenMPI, rodar mais
  processos que núcleos exige `--oversubscribe` (o script já usa). Se rodar como root: `--allow-run-as-root`.
- `nvidia-smi -c` **não** é contagem de amostras (é `--compute-mode`); os scripts não o usam.

## Como citar / reproduzir

Para reproduzir o artigo: `make`, depois os scripts de `scripts/` na ordem GPU → CPU →
CPU com as iterações da GPU → `run_mpi_experiments.sh` → `run_pi_experiments.sh`, e os
`analyze_*.py` correspondentes. Mantenha o notebook na tomada e sem outros programas em
execução; os tempos dependem da temperatura e de processos de fundo.

## Licença

Distribuído sob a **Apache License 2.0**. Veja o arquivo [LICENSE](LICENSE).
