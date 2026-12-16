# Sistema Integrado de Monitoramento Operacional

Aplicação interna que reúne rotinas de coleta, conferência, tratamento e visualização de dados de segurança pública municipal.

> Projeto de uso interno. Este repositório contém apenas documentação e telas recortadas; código-fonte e dados não são publicados. Nomes, matrículas e caminhos de rede nas imagens foram removidos ou ofuscados.

![Menu principal](docs/img/01-menu.png)

## Problema e solução

Os boletins de ocorrência (B.O.) chegam como PDFs salvos à mão numa pasta compartilhada, e os dados precisam ir para planilhas e dashboards. Isso gerava três dores:

- **Entrada manual sujeita a erro:** nomes de arquivo fora do padrão, número de B.O. com dígito a mais, o mesmo número em dois PDFs.
- **Ninguém sabia quando um B.O. novo entrava** nem se o processamento tinha rodado.
- **Mexer no código era arriscado**, porque qualquer teste podia tocar nas planilhas oficiais.

O sistema vigia a pasta, lê cada PDF (texto ou OCR), confere com a planilha e com o CCONET, avisa por popup e aponta o que está errado. Tudo fica registrado em log e auditoria.

**Em números (exemplo real de uso, 16/12/2026):**

| Indicador | Valor |
|---|---|
| Novos B.O. detectados pelo monitor | 126 |
| Erros de digitação encontrados nos PDFs | 24 |
| Já corrigidos | 22 |
| Linhas de log acompanhadas ao vivo | 1.303 |

## Módulos

### Boletins de ocorrência
Captura de dados, geração de dashboard, conferência entre PDFs e planilha, log ao vivo, histórico de erros de digitação, aviso de novos registros e ambiente de testes que não altera a base oficial.

![Boletins](docs/img/02-boletins.png)
![Conferência](docs/img/03-conferencia.png)

#### Conferir Log
Painel ao vivo com três fontes de log: o **monitor de B.O.** (vigia a pasta e dá o popup quando entra B.O. novo), o **launcher** (saída dos scripts abertos pelo painel) e a **auditoria** (cada ação que grava algo, com conta do Windows e máquina). Filtros por destaques, novos B.O., erros e avisos, rotina, e busca por texto ou data.

![Conferir Log](docs/img/08-conferir-log.png)

#### Erros de digitação
Relatório que cruza os nomes dos PDFs com o padrão `BO PC <número> - BO GCM <número>.pdf` e classifica o que encontra. Exemplo com dados anonimizados:

![Erros de digitação](docs/img/10-erros-digitacao.png)

| Tipo de erro | Como é detectado |
|---|---|
| Nome fora do padrão | O nome do arquivo não segue o formato esperado |
| BO PC fora da sequência | Número muito acima da mediana dos demais (provável dígito a mais) |
| BO PC repetido em 2 PDFs | O mesmo número aparece em dois arquivos, e um deles está errado |
| GCM igual ao BO PC | Os dois números do arquivo são idênticos |

Cada erro mostra quem salvou, quando, o nome atual, o nome correto sugerido e a situação (pendente ou corrigido, com data e origem da correção). Há filtro de "só pendentes" e totais por pessoa, tipo e mês.

#### Ambiente de testes
Roda o fluxo completo em **cópias** dentro de uma pasta de sandbox. As planilhas oficiais, os PDFs e o CCONET não são tocados, e o sistema bloqueia qualquer gravação fora da sandbox.

1. **Criar cenário:** escolhe quais B.O. viram "novos" na cópia (ex.: os últimos adicionados na pasta).
2. **Testar:** execução automática ou console manual.
3. **Resultado:** o **gabarito** compara campo a campo o que o teste gravou com a linha original da planilha real, mostra o percentual de acerto (separado por PDF com texto e PDF com OCR) e a diferença para a execução anterior.

Assim dá para mexer no código e saber, com número, se algo piorou.

![Ambiente de testes](docs/img/09-ambiente-testes.png)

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

## Fluxo

```mermaid
flowchart LR
  A[PDFs na pasta de B.O.] --> B[Monitor e popup]
  B --> C[Leitura por texto ou OCR]
  C --> D[Planilha]
  D --> E[Conferência com o CCONET]
  E --> F[Dashboards e relatórios]
  C --> G[Erros de digitação]
  B --> H[(Log e auditoria)]
  I[Ambiente de testes] -. cópias, sem tocar na base oficial .-> D
```

## Decisões de projeto

- **Testar sem risco:** sandbox com bloqueio de escrita fora dela e gabarito comparável entre execuções.
- **Detectar erro por estatística, não só por regra:** a mediana dos números de B.O. aponta valores fora da sequência, algo que um padrão de nome não pega.
- **Rastreabilidade:** auditoria registra quem fez o quê, com conta e máquina.
- **Texto e OCR:** os PDFs são lidos por texto quando possível e por OCR quando necessário, e a precisão é medida separadamente nos dois casos.
- **Dados fora do repositório:** planilhas, PDFs, logs e variáveis de ambiente ficam no `.gitignore`.

## Tecnologias
Python · HTML · JavaScript · Excel/CSV · OCR · Mermaid (diagramas)

## Meu papel
Desenvolvimento de dashboards e automações em Python, como estagiário em análise de dados.
