# CrediFácil — Painel de Crédito (Power BI)

![Logo CrediFácil](brand/credifacil-banner-onyx.png)

Dashboard executivo de carteira de crédito, construído em Power BI com modelagem estrela, medidas DAX, tema corporativo e navegação em quatro visões. Os dados são **sintéticos**, gerados para demonstração de portfólio.

![Prévia do painel](docs/preview.png)

## Como abrir

1. Abra `CrediFacil.pbip` no Power BI Desktop.
2. Na primeira abertura, clique em **Atualizar** para carregar os CSVs.
3. Se os dados não carregarem, ajuste o parâmetro `PastaDados` para a pasta `Data` do projeto. O repositório usa o caminho genérico `C:\Caminho\Para\CrediFacil\Data`.
4. Feche os painéis laterais de Filtros e Visualizações para ver o painel em tela cheia (1512 × 810, com rail de navegação de 72 px).

## Páginas

| Página | Conteúdo |
|---|---|
| Visão Executiva | KPIs de carteira, inadimplência e ticket; evolução mensal; composição por status; inadimplência por segmento; leitura do período |
| Carteira & Performance | Evolução mensal de carteira e valor pago, mix por canal e produto, matriz produto × status; filtros de ano, segmento e canal |
| Risco & Inadimplência | Inadimplência por produto, UF e faixa de score; exposição em atraso; desempenho por produto |
| Base de Clientes | Perfil da base, renda e score; distribuição por UF, segmento, faixa de renda e faixa de score |

## Modelo

- **Fato**: `Contratos` (2.600 operações, 2025–2026).
- **Dimensões**: `Clientes` (1.200 clientes), `Produtos` (6 produtos) e `Calendario` (dimensão de datas).
- **Relacionamentos**: muitos-para-um, filtro simples, a partir do fato.
- **Colunas técnicas** ocultas: chaves, valores em centavos e colunas de ordenação.
- **Colunas de análise** criadas no Power Query: faixa de score e ordenação de status/segmento.

### Medidas principais

`Carteira`, `Valor Pago`, `Ticket Médio`, `Qtd Contratos`, `Prazo Médio`, `Contratos Ativos`, `Inadimplência %`, `Valor em Risco`, `Contratos Inadimplentes`, `Taxa de Quitação %`, `Carteira por Cliente`, `Meta de Inadimplência`, `Gap vs Meta`, `% da Carteira`, `Score Médio`, `Renda Média` e `Taxa Média`.

## Design

- Marca: logo onyx CrediFácil (monograma C com check) em `brand/`, aplicado no cabeçalho da rail de todas as páginas.
- Paleta: fundo onyx `#121417`, superfícies `#1B1E23`, dourado `#C9A86A`, dourado claro `#E8C98A` e texto creme `#F2EEE6`.
- Rail de navegação de 72 px com ícones (visão, carteira, risco e clientes), disco dourado no item ativo e marca no topo.
- Cabeçalho fixo com logo, contexto da base e identificação da diretoria; cartões arredondados com bordas quentes.
- Barras e linhas em dourado; risco em vermelho; totais destacados em dourado sobre fundo escuro.
- Tema registrado em `StaticResources/RegisteredResources/CrediCorporativo.json`.
- Layout em grade de 12 colunas, margens de 24 px, rail de 72 px e rodapé com paginação.

## Estrutura do projeto

```
04 - CrediFacil/
  CrediFacil.pbip
  CrediFacil.SemanticModel/   modelo TMDL (tabelas, medidas, relacionamentos)
  CrediFacil.Report/          relatório PBIR (páginas, visuais, tema)
  Data/                       CSVs sintéticos
  brand/                      identidade visual (logo, ícones, fundo e paleta)
  docs/                       prévia do painel
  README.md
```

## Uso no currículo

Apresente como **projeto de portfólio**, não como trabalho realizado em empresa:

> "Dashboard de crédito em Power BI com dados sintéticos: modelagem estrela, DAX para carteira e inadimplência, tema onyx + dourado, navegação lateral e quatro visões analíticas (executiva, performance, risco e clientes)."
