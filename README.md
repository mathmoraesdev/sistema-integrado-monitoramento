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
| Atendimentos da Ronda Lilás no dashboard (abr/2024 a dez/2026) | 17.926 |
| B.O. no dashboard de ocorrências (dados de 2022 a nov/2026) | 1.609 |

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

**Gabarito.** Ao final, o teste gera um relatório com o acerto por campo. Exemplo de uma execução real com 2 B.O. escaneados (OCR), todos acertados:

![Gabarito do teste](docs/img/11-gabarito.png)

> Esse exemplo tem só 2 B.O., então serve para mostrar o formato do relatório, não como taxa de acerto geral do sistema. O detalhe B.O. a B.O. do relatório foi omitido por conter endereços reais.

De onde vem cada campo que o sistema preenche sozinho:

| Campo | Origem |
|---|---|
| Data, hora, fato, número | Leitura do PDF (texto ou OCR) |
| Tipo | Sugestões do histórico, com escolha do operador ou digitação manual |
| Rua | PDF + georreferenciador (grafia oficial) |
| Bairro | PDF ou histórico da rua |
| Latitude/longitude | Georreferenciador (equivalente se a menos de 150 m) |
| Protocolo, hora e tipo final | CCONET |
| Prisão e presos | Digitados pelo operador (não entram no acerto automático) |

O gabarito também diferencia "igual", "equivalente" (mesmo valor com outra grafia), "difere" e "novo" (campo que o teste preencheu e estava vazio na planilha real), além de mostrar a variação em relação à execução anterior.

#### Dashboard de ocorrências
Filtros por ano, período, mês, tipo e prisão; indicadores, mapa de calor com marcações e ranking de ocorrências por bairro. Os dados vêm das planilhas já conferidas.

![Dashboard de ocorrências](docs/img/13-dashboard-ocorrencias.png)

### Ronda Lilás (proteção à mulher)
Atualização por período, indicação dos dias pendentes, dashboard e relatório de atendimentos.

![Ronda Lilás](docs/img/04-ronda-lilas.png)

O dashboard consolida os atendimentos por mês e forma de contato (visita presencial, WhatsApp e outros), fiscalizações e descumprimentos, e o cruzamento entre dia da semana e hora. Também gera o relatório para impressão.

![Dashboard Ronda Lilás](docs/img/12-dashboard-ronda-lilas.png)

### Georreferenciador
Cruza endereços com uma base de coordenadas por correspondência exata, numérica e aproximada (fuzzy).

É usado também pela conferência de B.O.: devolve a grafia oficial da rua e as coordenadas de cada ocorrência.

![Georreferenciador](docs/img/05-georreferenciador.png)

### Tratamento de planilhas
Limpa e normaliza endereços a partir de arquivo Excel ou dados colados.

![Tratamento](docs/img/06-tratamento-planilha.png)

### Dados abertos da SSP-RS
Baixa ou recebe o CSV, filtra por município e padroniza bairros, listando o que não foi reconhecido.

![Dados SSP](docs/img/07-dados-ssp.png)

## Fluxo

```mermaid
flowchart TD
  A[PDFs na pasta de B.O.] --> B[Monitor e popup]
  A --> G[Erros de digitação nos nomes]
  B -. operador inicia .-> C{BO já está na planilha?}
  C -->|sim| X[Ignora]
  C -->|não| D[Leitura por texto ou OCR]
  K[(Relatórios do CCONET)] --> E[Cruzamento com o CCONET]
  D --> E
  E -->|BO/GCM não encontrado e corrigido| G
  E --> R[Revisão pelo operador]
  R --> P[(Planilha principal)]
  P --> L[(Planilha LEL)]
  GEO[(Georreferenciamento)] -->|lat/long| L
  P --> F[Dashboards e relatórios]
  L --> F
  B --> H[(Log e auditoria)]
  P --> H
  I[Ambiente de testes] -. mesmo fluxo, em cópias .-> C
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
