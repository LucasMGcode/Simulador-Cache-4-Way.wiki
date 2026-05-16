Este guia detalha os passos para configurar e executar o simulador de cache 4-way.

## Requisitos

Para executar a simulação, você precisará do **Icarus Verilog** instalado em seu sistema.

## Executando a Simulação

1.  **Navegue até o diretório `src`:**
    ```bash
    cd src
    ```
2.  **Execute a simulação usando `make sim`:**
    ```bash
    make sim
    ```

O testbench executará uma sequência de acessos à memória, imprimindo o endereço, `tag`, linha, bloco, status de `hit`, via selecionada e dados de saída para cada acesso. Ele também gera o arquivo `trace.csv`, que é utilizado pelo notebook Google Colab para visualizar o datapath com os valores de sinal em tempo real.

## Usando o Google Colab

Para uma experiência interativa com visualização do datapath, utilize o notebook Google Colab:

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LucasMGcode/Simulador-Cache-4-Way/blob/main/notebooks/cache4way_colab.ipynb)

O notebook irá:

1.  Instalar o Icarus Verilog.
2.  Clonar o repositório do projeto.
3.  Executar a simulação para gerar o `trace.csv`.
4.  Renderizar o datapath SVG, atualizando-o interativamente com os dados da simulação a cada passo.

Consulte a página [Notebook Colab](Google-Colab/Colab-Notebook) para mais detalhes sobre o uso do notebook e a página [Melhorias no Colab](Google-Colab/Colab-Improvements) para entender as otimizações de layout e visualização.