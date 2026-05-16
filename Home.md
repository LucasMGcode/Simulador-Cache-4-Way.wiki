# Simulador Cache 4-Way

Esta wiki documenta o **Simulador Cache 4-Way**, uma implementação educacional de uma cache associativa por conjunto `4-way`, somente leitura, desenvolvida em Verilog para estudar organização de memória, políticas de substituição e fluxo de dados em hardware.

O projeto mostra como os campos `tag`, `line` e `block offset` participam de:

- consulta paralela das quatro vias de um conjunto;
- detecção de `hit` e `miss`;
- escolha da via usada em cada acesso;
- preenchimento de blocos vindos da RAM;
- atualização da política LRU por conjunto.

## Principais recursos

- RTL em Verilog com cache `4-way set-associative` somente leitura.
- Testbench auto-verificável com mensagens `PASS/FAIL`.
- Roteiro de validação técnica e roteiro de demonstração global.
- Visualização do datapath no Google Colab com sinais reais da simulação.
- Matriz global da cache para acompanhar conjuntos, vias, tags, bits válidos e LRU.

## Por onde começar

1. Leia [Como Começar](Getting-Started) para executar a simulação.
2. Consulte [Datapath](Architecture/Datapath) para entender o caminho de leitura.
3. Veja [Máquina de Estados Finitos (FSM)](Architecture/FSM) e [Contador de Bloco](Architecture/Block-Counter) para entender o controle de um acesso.
4. Use [Notebook Colab](Google-Colab/Colab-Notebook) para explorar a execução de forma visual.

## Navegação

### Primeiros Passos
- [Como Começar](Getting-Started)

### Arquitetura
- [Datapath](Architecture/Datapath)
- [Máquina de Estados Finitos (FSM)](Architecture/FSM)
- [Contador de Bloco](Architecture/Block-Counter)

### Políticas de Cache
- [Política LRU](Cache-Policies/LRU-Policy)

### Google Colab
- [Notebook Colab](Google-Colab/Colab-Notebook)
- [Melhorias no Colab](Google-Colab/Colab-Improvements)

### Notas de Desenvolvimento
- [Backlog](Development-Notes/Backlog)
- [Checklist](Development-Notes/Checklist)
- [Desenho Inkscape](Development-Notes/Inkscape-Drawing)

### Relatórios e Tutoriais
- [Avaliação da Cache](Evaluation-Reports/Cache-Evaluation)
- [Tutorial Cache 4-Way](Tutorials/Cache-4-Way-Tutorial)
- [Sugestões Visuais](Visual-Enhancements/Visual-Suggestions)
