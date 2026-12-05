# Dicionário de dados

Base sintética da CrediFácil, usada pelo modelo `CrediFacil.SemanticModel`. Os arquivos ficam em `Data/`, com separador `;` e codificação UTF-8.

---

## 1. Visão geral

| Arquivo | Linhas | Grão | Período |
|---|---:|---|---|
| `contratos.csv` | 2.600 | 1 linha por contrato | 01/01/2025 a 30/11/2026 |
| `clientes.csv` | 1.200 | 1 linha por cliente | cadastro |
| `produtos.csv` | 6 | 1 linha por produto | cadastro |
| `calendario.csv` | 730 | 1 linha por dia | 01/01/2025 a 31/12/2026 |

**Totais da base:**

- Carteira: **R$ 66.239.171,39**
- Valor pago: **R$ 34.342.468,44** (51,8% da carteira)
- Valor em risco: **R$ 9.903.010,33**
- Inadimplência: **14,95%**
- Contratos: **2.600**
- Clientes: **1.200** (1.051 com contrato)
- Produtos: **6**
- Calendário: **730 dias**

---

## 2. `contratos.csv`

Fato no grão de um contrato. Não há identificador de pedido: cada linha representa uma operação de crédito.

| Coluna | Tipo | Descrição | Exemplo |
|---|---|---|---|
| `ID` | texto | Identificador único do contrato. | `CT00001` |
| `DataContratacao` | data | Data de origem do contrato. | `2025-11-04` |
| `ClienteID` | texto | Chave do cliente; relaciona com `Clientes[ClienteID]`. | `C00840` |
| `Produto` | texto | Chave do produto; relaciona com `Produtos[Produto]`. | `Cartão de Crédito` |
| `Canal` | texto | Canal de origem: `Agência`, `App` ou `Parceiro`. | `Agência` |
| `ValorContratado` | inteiro | Valor contratado em **centavos**. | `2579063` |
| `ValorPago` | inteiro | Valor pago em **centavos**. | `424656` |
| `Status` | texto | `Ativo`, `Quitado` ou `Inadimplente`. | `Ativo` |
| `Parcelas` | inteiro | Quantidade de parcelas do contrato. | `15` |

### Regras de negócio

- **Valores em centavos:** `ValorContratado` e `ValorPago` são inteiros em centavos. As medidas dividem por `100`.
- **Status:** representa a situação atual do contrato, não um histórico de atraso.
- **Inadimplência:** calculada por valor, usando `ValorContratado` dos contratos com status `Inadimplente`.
- **Valor pago:** é o valor efetivamente liquidado, não uma projeção.
- **Parcelas:** é o prazo contratado em número de parcelas, não o prazo em dias.

---

## 3. `clientes.csv`

Dimensão de clientes. A renda também é armazenada em centavos.

| Coluna | Tipo | Descrição | Exemplo |
|---|---|---|---|
| `ClienteID` | texto | Identificador único do cliente. | `C00001` |
| `Segmento` | texto | `PF`, `PME` ou `Corporate`. | `PF` |
| `UF` | texto | Unidade federativa do cliente. | `RS` |
| `Renda` | inteiro | Renda mensal em **centavos**. | `1448884` |
| `Score` | inteiro | Score de crédito entre 300 e 950. | `887` |

### Colunas derivadas no Power Query

| Coluna | Regra |
|---|---|
| `Faixa Score` | `800+`, `700-799`, `600-699`, `500-599`, `Ate 499`. |
| `Faixa Score Ordem` | Ordena as faixas da maior para a menor. |
| `SegmentoOrdem` | PF = 1, PME = 2, Corporate = 3. |
| `Faixa Renda` | `Acima de R$ 20 mil`, `R$ 15 a 20 mil`, `R$ 10 a 15 mil`, `R$ 5 a 10 mil`, `Ate R$ 5 mil`. |
| `Faixa Renda Ordem` | Ordena as faixas de renda. |

**Distribuição da base:**

| Segmento | Clientes |
|---|---:|
| PF | 738 |
| PME | 366 |
| Corporate | 96 |

- Score: 300 a 950; média de 614.
- Renda: R$ 2.019,79 a R$ 24.995,19; média de R$ 13.730,41.

---

## 4. `produtos.csv`

Dimensão comercial com seis produtos. A taxa é armazenada em **basis points**.

| Produto | Tipo | TaxaBp | Taxa |
|---|---|---:|---:|
| Empréstimo Pessoal | Crédito | 250 | 2,50% |
| Consignado | Crédito | 180 | 1,80% |
| Cartão de Crédito | Cartão | 420 | 4,20% |
| Crédito PJ | Crédito | 210 | 2,10% |
| Investimento | Investimento | 90 | 0,90% |
| Seguro | Seguro | 120 | 1,20% |

**Distribuição e risco por produto:**

| Produto | Contratos | Carteira | Inadimplência |
|---|---:|---:|---:|
| Cartão de Crédito | 442 | R$ 11.485.830,99 | 11,96% |
| Empréstimo Pessoal | 448 | R$ 11.268.745,37 | 17,63% |
| Investimento | 444 | R$ 11.115.637,08 | 14,39% |
| Crédito PJ | 422 | R$ 11.001.205,91 | 14,64% |
| Seguro | 424 | R$ 10.753.945,50 | 14,49% |
| Consignado | 420 | R$ 10.613.806,54 | 16,71% |

---

## 5. `calendario.csv`

Dimensão de tempo com 730 dias, de 01/01/2025 a 31/12/2026.

| Coluna | Tipo | Descrição |
|---|---|---|
| `Data` | data | Data completa; chave da tabela. |
| `Ano` | inteiro | Ano. |
| `MesNumero` | inteiro | Mês (1–12); oculto. |
| `MesAno` | texto | Rótulo curto do mês (`jan/25`); ordenado por `AnoMes`. |
| `AnoMes` | inteiro | Chave AAAAMM para ordenação; oculta. |
| `Trimestre` | texto | Trimestre (`T1` a `T4`). |
| `DiaSemana` | texto | Dia da semana abreviado. |
| `Mes` | data | Primeiro dia do mês; oculto e usado como eixo. |

A tabela é marcada como **tabela de datas** (`dataCategory: Time`) e `Data` é a chave.

---

## 6. Regras de negócio consolidadas

1. **Valores monetários:** sempre em centavos nos CSVs; reais nas medidas.
2. **Inadimplência:** valor contratado inadimplente ÷ valor contratado total.
3. **Meta:** 12,0% de inadimplência para a carteira.
4. **Ticket médio:** carteira ÷ quantidade de contratos.
5. **Taxa de quitação:** valor contratado quitado ÷ valor contratado total.
6. **Canais:** Agência, App e Parceiro.
7. **Segmentos:** PF, PME e Corporate.
8. **Faixas de score e renda:** criadas no Power Query para análise, não persistem no CSV.
9. **Status:** Ativo, Quitado ou Inadimplente; não há aging por dias de atraso.

---

## 7. Controles de qualidade

| Verificação | Resultado |
|---|---|
| `ID` único em `contratos.csv` | 2.600 IDs, sem duplicidade. |
| Chaves de cliente | 100% presentes em `clientes.csv`. |
| Chaves de produto | 100% presentes em `produtos.csv`. |
| Datas de contratação | 100% cobertas pelo calendário. |
| Status válidos | Ativo, Quitado ou Inadimplente em 100% das linhas. |
| Canais válidos | Agência, App ou Parceiro em 100% das linhas. |
| Valores positivos | `ValorContratado` > 0 e `ValorPago` ≥ 0 em 100% das linhas. |
| Valor pago | `ValorPago` ≤ `ValorContratado` em 100% das linhas. |
| Parcelas | 6 a 48 parcelas; nenhuma linha com valor zero. |
| Score | 300 a 950; nenhum valor fora da faixa. |
| Renda | Positiva em 100% dos clientes. |
| Clientes únicos | 1.200 IDs, sem duplicidade. |
| Produtos únicos | 6 produtos, sem duplicidade. |
| Calendário | 730 dias, sem lacunas no período. |

---

## 8. Distribuição da carteira

| Dimensão | Categoria | Contratos | Carteira |
|---|---|---:|---:|
| Status | Ativo | 1.532 | R$ 38.962.745,14 |
| Status | Quitado | 675 | R$ 17.373.415,92 |
| Status | Inadimplente | 393 | R$ 9.903.010,33 |
| Canal | Parceiro | 925 | R$ 23.091.213,75 |
| Canal | Agência | 825 | R$ 22.090.123,79 |
| Canal | App | 850 | R$ 21.057.833,85 |
| Segmento | PF | 1.578 | R$ 40.004.890,78 |
| Segmento | PME | 803 | R$ 20.589.916,91 |
| Segmento | Corporate | 219 | R$ 5.644.363,70 |

> A contagem de contratos por segmento usa a dimensão `Clientes`; um mesmo cliente pode ter mais de um contrato.

---

## 9. Checklist de atualização

1. Substituir os CSVs mantendo os mesmos nomes, cabeçalhos, separador `;` e codificação UTF-8.
2. Garantir que os valores monetários continuem em centavos.
3. Conferir se todos os `ClienteID` e `Produto` existem nas dimensões.
4. Conferir se as datas de contratação estão dentro do calendário.
5. Ajustar `PastaDados` se o projeto mudar de pasta.
6. Atualizar o modelo no Power BI Desktop.
7. Validar os totais de controle no README e no relatório.
