<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/credifacil-logo-panel-dark.png">
    <img src="brand/credifacil-logo-panel-light.png" alt="CrediFácil" width="360">
  </picture>
</p>

<h1 align="center">CrediFácil — Painel de Crédito</h1>

<p align="center">
  <strong>Projeto pessoal de Business Intelligence desenvolvido por Jonata Jesus</strong><br>
  Analista de Dados · Power BI · DAX · Modelagem Dimensional
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-PBIP-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-20%20medidas-8A6A3A" alt="DAX">
  <img src="https://img.shields.io/badge/Modelagem-Estrela-121417" alt="Modelagem estrela">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-C9A86A" alt="Status">
</p>

> **Projeto pessoal de portfólio com dados sintéticos.** A CrediFácil é uma financeira fictícia. Clientes, contratos, produtos, valores e status foram criados para este estudo de caso e não representam uma operação real.

---

## Sobre este projeto

Meu nome é **Jonata Jesus** e sou **analista de dados**. Este é um **projeto pessoal** de Business Intelligence, desenvolvido de ponta a ponta por mim como parte do meu portfólio: partindo de uma base sintética de contratos de crédito, construí um painel executivo em **Power BI** para acompanhar carteira, performance, risco e perfil da base de clientes.

O projeto cobre o período **de janeiro de 2025 a novembro de 2026** e simula uma carteira com **2.600 contratos**, **1.200 clientes**, **6 produtos**, **3 canais** (Agência, App e Parceiro) e **3 segmentos** (PF, PME e Corporate).

Fui responsável por todo o ciclo do projeto: definição das perguntas de negócio, preparação da base, modelagem dimensional, escrita das medidas DAX, design do dashboard, documentação e publicação.

Mais do que um dashboard, este projeto reúne:

- **Modelagem dimensional** em estrela, com 4 tabelas e 3 relacionamentos.
- **20 medidas DAX**, cobrindo carteira, inadimplência, ticket, risco e perfil de clientes.
- **Design system próprio**, com tema onyx + dourado e rail de navegação.
- **Documentação técnica** e versionamento do relatório em PBIP/TMDL/PBIR.
- **Leitura em quatro camadas**: executiva, performance, risco e clientes.

---

## O desafio

Para simular um cenário real de negócio, imaginei a rotina da diretoria de crédito de uma financeira. Todos os meses, a área precisava responder a quatro perguntas:

| Pergunta de negócio | O que o painel entrega |
|---|---|
| **Como está a carteira e a inadimplência?** | Carteira total, valor pago, inadimplência, contratos ativos, ticket médio e evolução mensal. |
| **Quais produtos, canais e segmentos puxam o resultado e o risco?** | Carteira e inadimplência por produto, canal e segmento, com participação e ticket. |
| **Onde está a exposição e quais faixas exigem atenção?** | Inadimplência por UF e faixa de score, valor em risco e desempenho por produto. |
| **Quem é o cliente da base?** | Perfil por UF, segmento, faixa de renda e faixa de score, com renda e score médios. |

O painel funciona como a camada de leitura executiva da carteira, com navegação entre quatro páginas.

---

## O painel

### Visão Executiva

![Visão Executiva](docs/screenshots/01-visao-executiva.png)

*4 KPIs, evolução da carteira, composição por status, inadimplência por segmento, carteira por canal e leitura do período.*

### Carteira & Performance

![Carteira & Performance](docs/screenshots/02-carteira-performance.png)

*Carteira e valor pago por mês, mix por canal e produto, matriz produto × status e filtros de ano, segmento e canal.*

### Risco & Inadimplência

![Risco & Inadimplência](docs/screenshots/03-risco-inadimplencia.png)

*Inadimplência por produto, UF e faixa de score; valor em risco, contratos inadimplentes e desempenho por produto.*

### Base de Clientes

![Base de Clientes](docs/screenshots/04-base-clientes.png)

*Perfil da base, renda e score; distribuição por UF, segmento, faixa de renda e faixa de score, com carteira por cliente.*

---

## Resultados da base sintética

> Os números abaixo são resultados da base fictícia do projeto. Eles demonstram a análise construída, não representam uma operação real.

**Base completa (jan/2025–nov/2026):**

| Indicador | Resultado |
|---|---:|
| Carteira total | R$ 66,24 mi |
| Valor pago | R$ 34,34 mi (51,8%) |
| Inadimplência | 15,0% (meta 12%) |
| Gap vs. meta | +3,0 p.p. |
| Valor em risco | R$ 9,90 mi |
| Contratos ativos | 1.532 |
| Contratos inadimplentes | 393 |
| Ticket médio | R$ 25.477 |
| Clientes na base | 1.200 (1.051 com contrato) |
| Score médio | 614 |
| Renda média | R$ 13.730 |

**2026 vs. 2025 (jan–nov):**

| Indicador | 2026 | Variação vs. 2025 |
|---|---:|---:|
| Contratos | 1.271 | +4,6% |
| Carteira | R$ 32,64 mi | +6,7% |
| Valor pago | R$ 16,83 mi | +5,7% |
| Inadimplência (valor) | R$ 5,04 mi | +17,1% |
| Inadimplência % | 15,4% | +1,4 p.p. |
| Ticket médio | R$ 25.677 | +2,0% |

**O que os dados mostram:**

- **A inadimplência está 3,0 p.p. acima da meta:** 15,0% contra 12,0%, o equivalente a **R$ 9,90 mi em risco** e **393 contratos inadimplentes**.
- **O risco cresce mais rápido que a carteira:** em 2026, a carteira subiu 6,7%, mas o valor inadimplente cresceu 17,1%. O ponto de atenção não é só o volume, é a qualidade da originação.
- **PF concentra 60,4% da carteira e a maior inadimplência (15,6%)**, contra 13,9% em PME e Corporate. O segmento explica mais o risco do que o canal.
- **Empréstimo Pessoal (17,6%) e Consignado (16,7%) lideram a inadimplência**; Cartão de Crédito tem a menor taxa (12,0%). O mix de produtos é uma alavanca direta de risco.
- **Os três canais têm inadimplência parecida** — Parceiro 15,0%, App 15,2% e Agência 14,6% —, mas o Parceiro concentra a maior carteira (34,9%).
- **PR (17,1%), BA (16,8%) e RS (16,7%) exigem atenção**, enquanto RJ (13,0%), DF (13,1%) e SP (13,5%) apresentam o menor risco relativo.

---

## Como o projeto foi construído

### 1. Entendimento do negócio e definição dos indicadores

Antes de abrir o Power BI, traduzi o problema de crédito em perguntas, KPIs e níveis de análise. A partir disso, defini as quatro páginas, os filtros de ano/segmento/canal e a granularidade necessária para cada resposta.

### 2. Preparação e qualidade dos dados

A base foi estruturada em CSVs com **2.600 contratos**, **1.200 clientes**, **6 produtos** e calendário de jan/2025 a nov/2026. Também validei:

- unicidade dos 2.600 IDs de contrato;
- integridade das chaves de cliente e produto;
- cobertura completa das datas no calendário;
- status válidos (`Ativo`, `Quitado`, `Inadimplente`);
- valores positivos e `ValorPago` menor ou igual ao `ValorContratado`;
- parcelas maiores que zero.

### 3. Modelagem dimensional

Modelei um **star schema** com 4 tabelas e 3 relacionamentos, mantendo o grão de contrato compatível com os filtros do negócio.

```text
                 Calendario
                     │
     Clientes ─── Contratos ─── Produtos
```

Decisões principais:

- **Fato no grão contrato:** cada linha representa uma operação, com cliente, produto, canal, valor contratado, valor pago, status e parcelas.
- **Valores em centavos:** os CSVs armazenam valores em centavos e as medidas convertem para reais (`/ 100`), evitando arredondamentos no ETL.
- **Calendário único:** `Calendario` marcado como tabela de datas, com relacionamento 1:N para `Contratos`.
- **Dimensões simples:** `Clientes` e `Produtos` filtram a fato por relacionamentos 1:N, sem bidirecionalidade.
- **Colunas de análise:** faixas de score e ordenações de status/segmento foram criadas no Power Query para melhorar a leitura.

### 4. Camada semântica em DAX

Escrevi **20 medidas** organizadas por tema:

| Grupo | Medidas principais |
|---|---|
| `Carteira` | Carteira, Valor Pago, Ticket Médio, Qtd Contratos, Prazo Médio |
| `Risco` | Inadimplência %, Valor em Risco, Contratos Inadimplentes, Meta de Inadimplência, Gap vs Meta |
| `Clientes` | Qtd Clientes, Carteira por Cliente, Score Médio, Renda Média |
| `Performance` | Contratos Ativos, Taxa de Quitação %, % da Carteira, Variação da Carteira MoM, Taxa Média |

Exemplo das medidas de carteira e inadimplência:

```dax
Carteira = SUM ( Contratos[ValorContratado] ) / 100

Inadimplência % =
DIVIDE (
    CALCULATE (
        SUM ( Contratos[ValorContratado] ),
        Contratos[Status] = "Inadimplente"
    ),
    SUM ( Contratos[ValorContratado] )
)
```

### 5. Design e experiência

Criei um design system corporativo em **onyx + dourado**, com canvas **1512 × 810**, rail de navegação de **72 px**, grid de 12 colunas e margens de 24 px. O cabeçalho fixo combina logo, contexto da base e identificação da diretoria; os cartões usam bordas quentes e os indicadores de risco aparecem em vermelho.

| Elemento | Especificação |
|---|---|
| Fundo | `#121417` |
| Superfícies | `#1B1E23` |
| Dourado | `#C9A86A` |
| Dourado claro | `#E8C98A` |
| Texto | `#F2EEE6` |
| Risco | `#FF6B6B` |
| Tipografia | Segoe UI / Segoe UI Semibold |

O tema fica em `CrediFacil.Report/StaticResources/RegisteredResources/CrediCorporativo.json`. A logo, o banner e os ícones estão em `brand/`, e o painel usa uma rail fixa com quatro visões.

### 6. Documentação e versionamento

O relatório é versionado em **PBIP**, com o modelo em **TMDL** e o layout em **PBIR**. O repositório também mantém as regras de trabalho (`AGENTS.md`), os ativos de marca em `brand/` e este README. Isso permite revisar mudanças em Git e validar o relatório por linha de comando.

---

## Stack e competências

| Competência | Como aparece neste projeto |
|---|---|
| **Power BI** | Relatório PBIP com 4 páginas, tema onyx + dourado e rail de navegação. |
| **DAX** | 20 medidas para carteira, inadimplência, ticket, risco e perfil de clientes. |
| **Power Query (M)** | Ingestão dos CSVs, faixas de score e ordenações de status/segmento. |
| **Modelagem dimensional** | Star schema com 4 tabelas, 3 relacionamentos e calendário marcado. |
| **Design de dashboard** | Grid de 12 colunas, rail de 72 px, componentes e identidade onyx + dourado. |
| **Storytelling** | Leitura executiva, performance, risco e base de clientes. |
| **Engenharia de BI** | PBIP/TMDL/PBIR, validação, Git/GitHub e documentação técnica. |
| **Análise de negócio** | Carteira, inadimplência, exposição, segmentos e canais. |

---

## Estrutura do repositório

```text
credi-facil/
├── CrediFacil.pbip
├── CrediFacil.SemanticModel/   modelo TMDL (4 tabelas, 3 relacionamentos, 20 medidas)
├── CrediFacil.Report/          relatório PBIR (4 páginas, tema onyx, rail)
├── Data/                       CSVs sintéticos
├── brand/                      logo, banner, ícones e fundo
├── docs/
│   ├── modelo-semantico.md     tabelas, relações, Power Query e decisões
│   ├── dicionario-dados.md     colunas, grãos, regras e qualidade
│   ├── medidas-dax.md          catálogo completo das 20 medidas
│   ├── design-system.md        paleta, grid, componentes e acessibilidade
│   └── screenshots/
│       ├── 01-visao-executiva.png
│       ├── 02-carteira-performance.png
│       ├── 03-risco-inadimplencia.png
│       └── 04-base-clientes.png
├── AGENTS.md                   regras de trabalho
└── README.md
```

---

## Como abrir o projeto

1. Clone o repositório:

   ```bash
   git clone https://github.com/jonata1200/credi-facil.git
   ```

2. Abra `CrediFacil.pbip` no **Power BI Desktop**.
3. Se o caminho dos dados não existir na sua máquina, ajuste o parâmetro `PastaDados` para a pasta `Data` deste projeto em **Transformar dados → Gerenciar parâmetros**.
4. Clique em **Atualizar agora**.
5. Feche os painéis **Filtros** e **Visualizações** para ver o painel em tela cheia (1512 × 810, com rail de 72 px).

> O parâmetro `PastaDados` fica em `CrediFacil.SemanticModel/definition/expressions.tmdl` e centraliza o caminho dos CSVs.

---

## Documentação e validação

**Documentação técnica:**

- [Modelo semântico](docs/modelo-semantico.md) — tabelas, relacionamentos, Power Query, medidas e decisões de modelagem.
- [Dicionário de dados](docs/dicionario-dados.md) — colunas, grãos, regras de negócio, qualidade e totais da base.
- [Medidas DAX](docs/medidas-dax.md) — catálogo completo das 20 medidas, fórmulas, formatos e finalidade.
- [Design system](docs/design-system.md) — paleta, tipografia, grid, componentes, acessibilidade e manutenção do tema.

**Outros recursos:**

- [AGENTS.md](AGENTS.md) — regras de trabalho e padrão do projeto.
- `CrediFacil.SemanticModel/definition` — definição TMDL do modelo.
- `CrediFacil.Report/definition` — definição PBIR do relatório.
- `docs/` — documentação técnica e prints das quatro páginas.

Validação do relatório:

```bash
powerbi-report-author validate "CrediFacil.pbip"
```

Resultado no ambiente de desenvolvimento: **0 erros** e **2 avisos** de indisponibilidade temporária do schema remoto. O modelo TMDL importa com **4 tabelas**, **3 relacionamentos** e **20 medidas**.

---

## Aprendizados

- **Inadimplência é valor, não só taxa.** Os 15,0% representam R$ 9,90 mi em risco e 393 contratos; a leitura por valor muda a prioridade da cobrança e da originação.
- **Crescimento sem qualidade cobra a conta depois.** Em 2026, a carteira cresceu 6,7%, mas o valor inadimplente subiu 17,1%. Acompanhar safras e coortes é o próximo passo natural.
- **Segmento e produto explicam mais que o canal.** PF e os produtos Empréstimo Pessoal/Consignado concentram o risco, enquanto os três canais têm inadimplência parecida.

---

## Limitações e próximos passos

**Limitações atuais:**

- Layout otimizado para desktop (1512 × 810), sem versão mobile dedicada.
- Os dados são sintéticos e não há histórico de pagamentos, aging (30/60/90+), régua de cobrança ou provisão; a inadimplência é baseada no status do contrato.
- RLS e deploy no Power BI Service não fazem parte do escopo atual.

**Próximos passos:**

- Adicionar aging, análises de safra/coorte, roll rate e modelo de provisão.
- Publicar no Power BI Service com atualização agendada e RLS por segmento/UF.
- Criar layout mobile para leitura rápida.
- Automatizar a validação do PBIR em um pipeline de CI.

---

## Sobre mim

Sou **Jonata Jesus**, analista de dados. Este projeto pessoal faz parte do meu portfólio e foi construído para demonstrar, na prática, como conecto **negócio, modelagem, DAX e design** para transformar dados de crédito em uma leitura executiva clara.

- GitHub: [github.com/jonata1200](https://github.com/jonata1200)
- Repositório: [jonata1200/credi-facil](https://github.com/jonata1200/credi-facil)

Se este projeto fizer sentido para uma conversa, fique à vontade para me chamar pelo GitHub.

---

<p align="center">
  <sub>Projeto pessoal · Portfólio · Dados sintéticos · Desenvolvido por Jonata Jesus</sub>
</p>
