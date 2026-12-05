# Medidas DAX

O modelo `CrediFacil.SemanticModel` possui **20 medidas** organizadas em três pastas de exibição. Todas usam a cultura `pt-BR` e formatos brasileiros.

---

## 1. Convenções

- **Valores em centavos:** os CSVs armazenam valores monetários em centavos. As medidas convertem para reais dividindo por `100`.
- **Divisões seguras:** todas as divisões usam `DIVIDE`, evitando erro quando o denominador é zero ou vazio.
- **Filtros de status:** `CALCULATE` é usado para isolar `Ativo`, `Quitado` ou `Inadimplente`.
- **Participação:** `% da Carteira` usa `ALLSELECTED` para respeitar os filtros do usuário.
- **Comparativo mensal:** `Carteira Mes Anterior` usa `DATEADD` sobre a tabela `Calendario`.
- **Sem YTD:** o modelo não possui medidas acumuladas no ano; o recorte é feito pelos filtros de ano e período.

---

## 2. Resumo

| # | Medida | Pasta | Formato | Uso |
|---:|---|---|---|---|
| 1 | `Carteira` | 1. Carteira | `R$ #,##0` | Valor total contratado no período. |
| 2 | `Valor Pago` | 1. Carteira | `R$ #,##0` | Valor efetivamente pago. |
| 3 | `Ticket Medio` | 1. Carteira | `R$ #,##0` | Carteira média por contrato. |
| 4 | `Qtd Contratos` | 1. Carteira | `#,##0` | Volume de contratos. |
| 5 | `Prazo Medio` | 1. Carteira | `0.0` | Média de parcelas por contrato. |
| 6 | `Carteira Mes Anterior` | 1. Carteira | `R$ #,##0` | Carteira no mês anterior. |
| 7 | `Var. Carteira MoM %` | 1. Carteira | `+0.0%;-0.0%;0.0%` | Variação mês a mês. |
| 8 | `Contratos Ativos` | 1. Carteira | `#,##0` | Contratos com status Ativo. |
| 9 | `% da Carteira` | 1. Carteira | `0.0%` | Participação no total selecionado. |
| 10 | `Inadimplencia %` | 2. Risco | `0.0%` | Inadimplência por valor. |
| 11 | `Valor em Risco` | 2. Risco | `R$ #,##0` | Valor contratado inadimplente. |
| 12 | `Contratos Inadimplentes` | 2. Risco | `#,##0` | Quantidade de contratos inadimplentes. |
| 13 | `Taxa de Quitacao %` | 2. Risco | `0.0%` | Participação de contratos quitados. |
| 14 | `Meta de Inadimplencia` | 2. Risco | `0.0%` | Meta corporativa de 12%. |
| 15 | `Gap vs Meta` | 2. Risco | `+0.0" p.p.";-0.0" p.p.";0.0" p.p."` | Distância em pontos percentuais. |
| 16 | `Score Medio` | 2. Risco | `0` | Score médio da base. |
| 17 | `Taxa Media` | 2. Risco | `0.00%` | Taxa média dos produtos. |
| 18 | `Qtd Clientes` | 3. Base | `#,##0` | Clientes distintos na base. |
| 19 | `Renda Media` | 3. Base | `R$ #,##0` | Renda média dos clientes. |
| 20 | `Carteira por Cliente` | 3. Base | `R$ #,##0` | Carteira média por cliente com contrato. |

---

## 3. Pasta `1. Carteira`

### `Carteira`

```dax
SUM ( Contratos[ValorContratado] ) / 100
```

Soma o valor contratado de todas as operações e converte de centavos para reais. É a medida-base da página executiva e da página de performance.

### `Valor Pago`

```dax
SUM ( Contratos[ValorPago] ) / 100
```

Soma o valor efetivamente pago. A relação com `Carteira` mostra o percentual já liquidado da carteira.

### `Ticket Medio`

```dax
DIVIDE ( [Carteira], [Qtd Contratos] )
```

Carteira média por contrato. Ajuda a comparar o porte médio das operações entre períodos, canais e produtos.

### `Qtd Contratos`

```dax
COUNTROWS ( Contratos )
```

Conta as linhas da fato no contexto de filtro atual.

### `Prazo Medio`

```dax
AVERAGE ( Contratos[Parcelas] )
```

Média simples do número de parcelas. É um indicador de prazo, não de duração em dias.

### `Carteira Mes Anterior`

```dax
CALCULATE (
    [Carteira],
    DATEADD ( Calendario[Data], -1, MONTH )
)
```

Recua um mês na tabela de datas e recalcula a carteira. Depende de um contexto de data ativo; no primeiro mês da base, o resultado tende a ficar vazio.

### `Var. Carteira MoM %`

```dax
DIVIDE (
    [Carteira] - [Carteira Mes Anterior],
    [Carteira Mes Anterior]
)
```

Variação percentual mês a mês. O formato exibe sinal explícito para facilitar a leitura de aceleração ou queda.

### `Contratos Ativos`

```dax
CALCULATE (
    COUNTROWS ( Contratos ),
    Contratos[Status] = "Ativo"
)
```

Conta somente contratos com status `Ativo`. Não inclui quitados nem inadimplentes.

### `% da Carteira`

```dax
DIVIDE (
    [Carteira],
    CALCULATE ( [Carteira], ALLSELECTED () )
)
```

Participação da categoria no total visível. `ALLSELECTED` preserva os filtros externos e ignora o filtro da linha/categoria atual.

---

## 4. Pasta `2. Risco`

### `Inadimplencia %`

```dax
DIVIDE (
    CALCULATE (
        SUM ( Contratos[ValorContratado] ),
        Contratos[Status] = "Inadimplente"
    ),
    SUM ( Contratos[ValorContratado] )
)
```

Inadimplência **por valor**, não por quantidade de contratos. É a métrica principal de risco e a base do gap contra a meta.

### `Valor em Risco`

```dax
CALCULATE (
    [Carteira],
    Contratos[Status] = "Inadimplente"
)
```

Valor contratado dos contratos inadimplentes. Responde “quanto dinheiro está exposto”, complementando a taxa percentual.

### `Contratos Inadimplentes`

```dax
CALCULATE (
    COUNTROWS ( Contratos ),
    Contratos[Status] = "Inadimplente"
)
```

Volume de contratos inadimplentes. Ajuda a separar risco de concentração (poucos contratos grandes versus muitos contratos pequenos).

### `Taxa de Quitacao %`

```dax
DIVIDE (
    CALCULATE (
        SUM ( Contratos[ValorContratado] ),
        Contratos[Status] = "Quitado"
    ),
    SUM ( Contratos[ValorContratado] )
)
```

Percentual da carteira já quitado, também calculado por valor.

### `Meta de Inadimplencia`

```dax
0.12
```

Constante de negócio: meta corporativa de 12%. Fica no modelo para que o gap e os visuais de referência usem a mesma fonte.

### `Gap vs Meta`

```dax
[Inadimplencia %] - [Meta de Inadimplencia]
```

Diferença em pontos percentuais. Positivo significa inadimplência acima da meta; negativo, abaixo.

### `Score Medio`

```dax
AVERAGE ( Clientes[Score] )
```

Score médio dos clientes no contexto de filtro. Ajuda a explicar diferenças de risco entre segmentos e UFs.

### `Taxa Media`

```dax
AVERAGE ( Produtos[TaxaBp] ) / 10000
```

Média das taxas dos produtos, armazenadas em basis points. Exemplo: `250` bp = `2,50%`.

---

## 5. Pasta `3. Base`

### `Qtd Clientes`

```dax
DISTINCTCOUNT ( Clientes[ClienteID] )
```

Clientes distintos na base. Pode ser lido como carteira de clientes, não como quantidade de contratos.

### `Renda Media`

```dax
AVERAGE ( Clientes[Renda] ) / 100
```

Renda média em reais. O CSV armazena a renda em centavos.

### `Carteira por Cliente`

```dax
DIVIDE (
    [Carteira],
    DISTINCTCOUNT ( Contratos[ClienteID] )
)
```

Carteira média por cliente **com contrato**. O denominador usa a fato para não diluir o indicador com clientes sem operação.

---

## 6. Como validar

Uma consulta rápida no DAX Query View:

```dax
EVALUATE
ROW (
    "Carteira", [Carteira],
    "Inadimplencia", [Inadimplencia %],
    "Ticket Medio", [Ticket Medio],
    "Contratos", [Qtd Contratos],
    "Clientes", [Qtd Clientes]
)
```

Valores de referência da base completa:

| Indicador | Valor |
|---|---:|
| Carteira | R$ 66.239.171,39 |
| Inadimplência | 14,95% |
| Ticket médio | R$ 25.476,60 |
| Contratos | 2.600 |
| Clientes na base | 1.200 |

---

## 7. Manutenção

- Ao criar uma medida, siga o padrão de pasta e formato das medidas existentes.
- Use `DIVIDE` em vez de `/` para evitar erros de divisão.
- Documente a regra de negócio no TMDL com comentários `///` quando a medida não for autoexplicativa.
- Se um valor monetário mudar de unidade no CSV, ajuste todas as medidas que dividem por `100`.
- Valide o total de `Carteira` após qualquer atualização da base.
