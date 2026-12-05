# Modelo semântico

Modelo em modo **Import**, cultura `pt-BR`, nível de compatibilidade **1606**, com **4 tabelas**, **3 relacionamentos** e **20 medidas**. O modelo é versionado em TMDL em `CrediFacil.SemanticModel/definition/`.

---

## 1. Diagrama

```text
                    Calendario
                        │
                        │ Data
                        │
        Clientes ─── Contratos ─── Produtos
        1:N             Fato          1:N
```

- `Contratos` é a tabela fato.
- `Clientes`, `Produtos` e `Calendario` são dimensões.
- Todos os relacionamentos são muitos-para-um, com filtro simples a partir da fato.

---

## 2. Tabelas

| Tabela | Tipo | Grão | Linhas | Papel |
|---|---|---|---:|---|
| `Contratos` | Fato | 1 linha por contrato | 2.600 | Carteira, valor pago, status, canal, parcelas e datas. |
| `Clientes` | Dimensão | 1 linha por cliente | 1.200 | Segmento, UF, renda, score e faixas derivadas. |
| `Produtos` | Dimensão | 1 linha por produto | 6 | Produto, tipo e taxa em basis points. |
| `Calendario` | Dimensão de tempo | 1 linha por dia | 730 | Datas de 01/01/2025 a 31/12/2026, marcada como tabela de datas. |

### 2.1 `Contratos`

Fato no grão de um contrato. Os valores monetários são armazenados em **centavos** (`int64`) e convertidos para reais nas medidas.

| Coluna | Tipo | Visível | Observação |
|---|---|:---:|---|
| `ID` | texto | Não | Chave única do contrato (`CT00001`). |
| `DataContratacao` | data | Sim | Data de origem do contrato. |
| `ClienteID` | texto | Não | FK para `Clientes`. |
| `Produto` | texto | Sim | FK para `Produtos`. |
| `Canal` | texto | Sim | `Agência`, `App` ou `Parceiro`. |
| `ValorContratado` | int64 | Não | Valor em centavos. |
| `ValorPago` | int64 | Não | Valor pago em centavos. |
| `Status` | texto | Sim | `Ativo`, `Quitado` ou `Inadimplente`. |
| `Parcelas` | int64 | Sim | Quantidade de parcelas do contrato. |
| `StatusOrdem` | int64 | Não | Coluna de ordenação criada no Power Query. |

### 2.2 `Clientes`

Dimensão de clientes. A renda também é armazenada em centavos.

| Coluna | Tipo | Visível | Observação |
|---|---|:---:|---|
| `ClienteID` | texto | Não | Chave única do cliente (`C00001`). |
| `Segmento` | texto | Sim | `PF`, `PME` ou `Corporate`; ordenado por `SegmentoOrdem`. |
| `UF` | texto | Sim | Unidade federativa do cliente. |
| `Renda` | int64 | Não | Renda mensal em centavos. |
| `Score` | int64 | Sim | Score de crédito entre 300 e 950. |
| `SegmentoOrdem` | int64 | Não | Ordenação de segmento: PF = 1, PME = 2, Corporate = 3. |
| `Faixa Renda` | texto | Sim | Faixa derivada da renda; ordenada por `Faixa Renda Ordem`. |
| `Faixa Renda Ordem` | int64 | Não | Ordenação da faixa de renda. |
| `Faixa Score` | texto | Sim | Faixa derivada do score; ordenada por `Faixa Score Ordem`. |
| `Faixa Score Ordem` | int64 | Não | Ordenação da faixa de score. |

### 2.3 `Produtos`

Dimensão comercial com seis produtos. A taxa é armazenada em **basis points** (`TaxaBp`), então `250` equivale a `2,50%`.

| Produto | Tipo | TaxaBp | Taxa |
|---|---|---:|---:|
| Empréstimo Pessoal | Crédito | 250 | 2,50% |
| Consignado | Crédito | 180 | 1,80% |
| Cartão de Crédito | Cartão | 420 | 4,20% |
| Crédito PJ | Crédito | 210 | 2,10% |
| Investimento | Investimento | 90 | 0,90% |
| Seguro | Seguro | 120 | 1,20% |

### 2.4 `Calendario`

Tabela de datas marcada (`dataCategory: Time`), com `Data` como chave. Cobre **01/01/2025 a 31/12/2026** e oferece:

- `Ano`, `MesNumero`, `MesAno`, `AnoMes`;
- `Trimestre`, `DiaSemana`, `Mes`.

As colunas auxiliares (`MesNumero`, `AnoMes`) e a coluna `Mes` estão ocultas. `MesAno` é ordenada por `AnoMes`.

---

## 3. Relacionamentos

| De | Para | Cardinalidade | Direção | Filtro |
|---|---|---|---|---|
| `Contratos[DataContratacao]` | `Calendario[Data]` | N:1 | Simples | Um para muitos |
| `Contratos[ClienteID]` | `Clientes[ClienteID]` | N:1 | Simples | Um para muitos |
| `Contratos[Produto]` | `Produtos[Produto]` | N:1 | Simples | Um para muitos |

Não há relacionamentos bidirecionais. A filtragem das dimensões para a fato é suficiente e evita ambiguidade entre filtros de cliente, produto e data.

---

## 4. Power Query (M)

### 4.1 Parâmetro `PastaDados`

O caminho dos CSVs é centralizado no parâmetro `PastaDados`, do tipo texto, em `definition/expressions.tmdl`:

```m
"C:\Users\Jonata\Documents\GitHub\credi-facil\Data"
```

Ao abrir o projeto em outra máquina, ajuste o parâmetro em **Transformar dados → Gerenciar parâmetros**.

### 4.2 Ingestão

As quatro consultas usam `Csv.Document` com:

- delimitador `;`;
- codificação UTF-8 (`Encoding=65001`);
- `QuoteStyle.Csv`;
- promoção de cabeçalho e tipagem explícita das colunas.

### 4.3 Colunas derivadas

**Contratos**

- `StatusOrdem`: Ativo = 1, Quitado = 2, Inadimplente = 3, outros = 9.

**Clientes**

- `FaixaScore`: `800+`, `700-799`, `600-699`, `500-599`, `Ate 499`.
- `FaixaScoreOrdem`: ordena as faixas da maior para a menor.
- `SegmentoOrdem`: PF = 1, PME = 2, Corporate = 3.
- `FaixaRenda`: `Acima de R$ 20 mil`, `R$ 15 a 20 mil`, `R$ 10 a 15 mil`, `R$ 5 a 10 mil`, `Ate R$ 5 mil`.
- `FaixaRendaOrdem`: ordena as faixas de renda.

As faixas de renda são calculadas sobre o valor em centavos, por isso os limites no M são `2000000`, `1500000`, `1000000` e `500000`.

---

## 5. Camada de medidas

As **20 medidas** ficam em `Contratos`, `Clientes` e `Produtos`, organizadas nas pastas:

| Pasta | Medidas |
|---|---|
| `1. Carteira` | Carteira, Valor Pago, Ticket Medio, Qtd Contratos, Prazo Medio, Carteira Mes Anterior, Var. Carteira MoM %, Contratos Ativos, % da Carteira |
| `2. Risco` | Inadimplencia %, Valor em Risco, Contratos Inadimplentes, Taxa de Quitacao %, Meta de Inadimplencia, Gap vs Meta, Score Medio, Taxa Media |
| `3. Base` | Qtd Clientes, Renda Media, Carteira por Cliente |

O catálogo completo, com fórmulas, formatos e finalidade de cada medida, está em [`medidas-dax.md`](medidas-dax.md).

### 5.1 Decisões de negócio

- **Inadimplência por valor:** `Inadimplencia %` usa o valor contratado, não a contagem de contratos. Isso evita que contratos pequenos distorçam a leitura.
- **Meta fixa:** a meta de inadimplência é uma constante de 12% no modelo; o gap é calculado em pontos percentuais.
- **Status como régua:** o risco é baseado no status do contrato (`Inadimplente`), não em dias de atraso. O modelo não possui aging.
- **Valores em centavos:** a conversão para reais acontece na medida, preservando a precisão do CSV.
- **Participação com `ALLSELECTED`:** `% da Carteira` respeita os filtros do usuário e compara cada categoria com o total visível.
- **Comparativo MoM:** `Carteira Mes Anterior` usa `DATEADD` na tabela de datas; o primeiro mês da base pode ficar vazio.

---

## 6. Performance e manutenção

- Modelo pequeno: **2.600 linhas** na fato, **1.200 clientes**, **6 produtos** e **730 dias** de calendário.
- Modo Import, sem necessidade de agregações ou partições.
- Chaves técnicas e valores em centavos estão ocultos; o usuário vê apenas colunas de análise.
- Colunas de ordenação (`StatusOrdem`, `SegmentoOrdem`, `Faixa Score Ordem`, `Faixa Renda Ordem`, `AnoMes`) estão ocultas.
- Relacionamentos simples, sem bidirecionalidade.
- O parâmetro `PastaDados` centraliza o caminho dos CSVs.

### Checklist de atualização

1. Atualizar os CSVs em `Data/`, mantendo cabeçalhos, separador `;` e UTF-8.
2. Ajustar `PastaDados` se o projeto mudar de pasta.
3. Atualizar o modelo no Power BI Desktop.
4. Conferir os totais de controle:
   - carteira;
   - valor pago;
   - valor em risco;
   - inadimplência %;
   - quantidade de contratos;
   - quantidade de clientes.
5. Validar o relatório com `powerbi-report-author validate "CrediFacil.pbip"`.

---

## 7. Limitações do modelo

- Não há histórico de pagamentos nem aging (30/60/90+).
- A inadimplência é baseada no status atual do contrato; não há roll rate, safra ou provisão.
- O modelo não tem metas por produto, canal ou segmento; a meta é única para a carteira.
- Não há RLS configurada.
- O calendário cobre 2025–2026; para um ciclo plurianual, amplie a tabela e os filtros.
