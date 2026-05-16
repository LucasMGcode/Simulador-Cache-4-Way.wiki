# Como Começar

Este guia detalha os passos para configurar e executar o simulador de cache 4-way.

## Requisitos

Para executar a simulação localmente, você precisará do **Icarus Verilog** instalado em seu sistema.

## Executando a simulação

1. Navegue até o diretório `src` do repositório principal:

   ```bash
   cd src
   ```

2. Execute a simulação:

   ```bash
   make sim
   ```

O testbench executa duas sequências de leituras e imprime, para cada acesso, endereço, `tag`, linha, bloco, status de `hit`, via selecionada e dado de saída.

## Arquivos gerados

O comando `make sim` gera dois roteiros complementares:

| Roteiro | Arquivos | Finalidade |
|---|---|---|
| Validação técnica | `trace.csv`, `trace_grid.csv` | Confirmar `hit`, `miss`, substituição, linhas e offsets. |
| Demonstração global | `trace_demo.csv`, `trace_grid_demo.csv` | Mostrar a evolução completa dos `4 conjuntos x 4 vias`. |

## Usando o Google Colab

Para uma experiência interativa com visualização do datapath, utilize o notebook Google Colab:

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LucasMGcode/Simulador-Cache-4-Way/blob/main/notebooks/cache4way_colab.ipynb)

O notebook:

1. instala o Icarus Verilog;
2. clona o repositório do projeto;
3. executa a simulação para gerar os quatro traces;
4. permite alternar entre `Validação técnica` e `Demonstração global`;
5. renderiza o datapath, o log do acesso e a matriz global da cache em passos sincronizados.

Consulte [Notebook Colab](Google-Colab/Colab-Notebook) para mais detalhes sobre o uso do notebook e [Melhorias no Colab](Google-Colab/Colab-Improvements) para entender as otimizações de layout e visualização.
