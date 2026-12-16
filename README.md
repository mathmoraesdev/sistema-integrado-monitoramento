# Sistema Integrado de Monitoramento Operacional

Aplicação interna que reúne rotinas de coleta, conferência, tratamento e visualização de dados de segurança pública municipal.

> Projeto de uso interno. Este repositório contém apenas documentação e telas recortadas; código-fonte e dados não são publicados.

![Menu principal](docs/img/01-menu.png)

## Módulos

### Boletins de ocorrência
Captura de dados, geração de dashboard, conferência entre PDFs e planilha, log ao vivo, histórico de erros de digitação, aviso de novos registros e ambiente de testes que não altera a base oficial.

![Boletins](docs/img/02-boletins.png)
![Conferência](docs/img/03-conferencia.png)

### Ronda Lilás (proteção à mulher)
Atualização por período, indicação dos dias pendentes, dashboard e relatório de atendimentos.

![Ronda Lilás](docs/img/04-ronda-lilas.png)

### Georreferenciador
Cruza endereços com uma base de coordenadas por correspondência exata, numérica e aproximada (fuzzy).

![Georreferenciador](docs/img/05-georreferenciador.png)

### Tratamento de planilhas
Limpa e normaliza endereços a partir de arquivo Excel ou dados colados.

![Tratamento](docs/img/06-tratamento-planilha.png)

### Dados abertos da SSP-RS
Baixa ou recebe o CSV, filtra por município e padroniza bairros, listando o que não foi reconhecido.

![Dados SSP](docs/img/07-dados-ssp.png)

## Tecnologias
Python · HTML · JavaScript · Excel/CSV

## Fluxo
```mermaid
flowchart LR
  A[Fontes de dados] --> B[Coleta] --> C[Tratamento e conferência] --> D[Dashboards e relatórios]
```

## Meu papel
Desenvolvimento de dashboards e automações em Python, como estagiário em análise de dados.
