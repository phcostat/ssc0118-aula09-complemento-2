# Aula 09 — Complemento de 2

Projeto prático da disciplina **SSC0118 — Sistemas Digitais** (ICMC-USP), desenvolvido no Intel Quartus Prime para a placa DE0-CV (Cyclone V 5CEBA4F23C7).

## O que o circuito faz

Soma e subtração de palavras de 4 bits com sinal usando complemento de 2: operandos em magnitude + bit de sinal, seleção da operação por botão e resultado convertido de volta para magnitude e sinal em displays de 7 segmentos.

## Arquivos

- `aula04.qpf`
- `aula04.qsf`
- `relatorio.txt`
- `README.md` — este arquivo
- `.gitignore` — ignora arquivos gerados pelo Quartus

> Observação: na pasta original do Drive constavam apenas os arquivos de projeto do Quartus (`aula04.qpf`/`aula04.qsf`, que referenciam `aula04.bdf`) e o relatório; o esquemático `.bdf` do topo não estava na pasta.

O relatório completo da aula, com objetivo, lógica utilizada e mapeamento de pinos, está em [`relatorio.txt`](relatorio.txt).

## Como abrir

Abra o arquivo `.qpf` no Quartus Prime, compile o projeto e grave na placa DE0-CV. Os arquivos gerados de compilação (`db/`, `output_files/` etc.) não são versionados.

## Autor

Pedro Henrique Costa Teixeira — graduando em Ciências de Computação no ICMC-USP.
