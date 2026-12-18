# log-stats-cli

Ferramenta de linha de comando em Python para analisar arquivos de log de texto simples e gerar um resumo rápido de ocorrências por nível (`INFO`, `WARNING`, `ERROR`).

## Objetivo

Facilitar a inspeção inicial de logs locais sem precisar abrir arquivos grandes em editores ou encadear comandos complexos no terminal.

## Como deve funcionar

- Receber o caminho de um arquivo `.log` como argumento na linha de comando.
- Ler o arquivo linha por linha (sem carregar tudo na memória de uma vez).
- Contar quantas linhas pertencem aos níveis `INFO`, `WARNING` e `ERROR`.
- Contabilizar linhas fora do padrão esperado em uma categoria `UNKNOWN` (sem quebrar a execução).
- Exibir um resumo legível no terminal com o total de linhas lidas, a contagem por nível e o percentual de erros.
- Permitir uma flag opcional `--only ERROR` (ou `WARNING`/`INFO`) para filtrar a saída e mostrar apenas as linhas correspondentes.
- Permitir uma flag opcional `--json` para imprimir o resumo em formato JSON.
- Caso o arquivo não exista ou não possa ser lido, exibir uma mensagem de erro clara no `stderr` e encerrar com código de saída diferente de zero.

## Restrições

- Usar apenas a biblioteca padrão do Python (sem dependências externas para executar o CLI).
- Testes automatizados escritos com `pytest`.
- Não alterar nem apagar o arquivo de log de entrada.

## Como este projeto é desenvolvido

Este repositório utiliza um fluxo assistido por agentes em turnos exclusivos, com controle manual de Git:

1. **Ideador:** lê este `README.md` e consolida as especificações em `docs/spec.md`.
2. **Dev:** implementa o código em `src/` e mantém a organização do repositório para versionamento.
3. **Tester (caixa-branca):** audita o código, cria/executa testes em `tests/` com `pytest` e mantém a planilha datada em `docs/test-plan.csv` (ou `.md`).
4. **Validação humana:** teste final baseado neste `README.md` e controle manual de `commit`/`push`.
