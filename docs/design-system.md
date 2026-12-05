# Design system

Sistema visual do painel CrediFácil. O objetivo é uma leitura executiva de crédito com hierarquia clara, contraste alto e uma identidade onyx + dourado consistente entre as quatro páginas.

---

## 1. Princípios

1. **Decisão antes de decoração.** Cada visual responde a uma pergunta de negócio.
2. **Hierarquia em três níveis.** Título da página, leitura do período e detalhe analítico.
3. **Números legíveis.** KPIs grandes, valores com unidade e rótulos compactos.
4. **Uma paleta, significados fixos.** Dourado para carteira/positivo, vermelho para risco, cinza para referência.
5. **Consistência geométrica.** Mesmo grid, mesmo raio, mesma rail e mesmos componentes em todas as páginas.

---

## 2. Paleta

| Token | Hex | Uso |
|---|---|---|
| `page` | `#121417` | Fundo do canvas e da rail. |
| `card` | `#1B1E23` | Fundo de cards, gráficos e tabelas. |
| `cardAlt` | `#14171B` | Variação de superfície e linhas de tabela. |
| `border` | `#2E2A24` | Borda de cards e componentes. |
| `grid` | `#2A2F36` | Gridlines e divisores. |
| `text` | `#F2EEE6` | Texto primário. |
| `textSecondary` | `#E8E3D8` | Texto de apoio e valores secundários. |
| `label` | `#C9C2B5` | Rótulos de eixos e legendas. |
| `muted` | `#A6A29A` | Metadados, subtítulos e textos auxiliares. |
| `gold` | `#C9A86A` | Cor principal: carteira, série positiva e destaque. |
| `goldLight` | `#E8C98A` | Realce e comparação. |
| `goldDark` | `#8C6B3F` | Profundidade e contraste do dourado. |
| `sand` | `#D9C7A3` | Série auxiliar. |
| `risk` | `#E5484D` | Inadimplência, atraso e negativo. |
| `positive` | `#5BB98C` | Quitação e variação positiva. |
| `neutral` | `#6E6A63` | Referência e séries neutras. |
| `shadow` | `#000000` | Sombra dos cards (transparência alta). |

As cores de dados seguem a ordem: dourado, dourado claro, vermelho, dourado escuro, cinza, verde, areia e grafite.

> A cor **não é o único canal**: os valores têm sinal, unidade e rótulo; os status são textuais e as metas aparecem como linhas de referência.

---

## 3. Tipografia

| Nível | Fonte | Tamanho | Cor |
|---|---|---|---|
| KPI / callout | Segoe UI Semibold | 22–26 pt | `text` |
| Título de página | Segoe UI Semibold | 18–21 pt | `text` |
| Título de visual | Segoe UI Semibold | 10–11 pt | `text` |
| Cabeçalho de tabela | Segoe UI Semibold | 9 pt | `muted` |
| Rótulo de eixo / legenda | Segoe UI | 9 pt | `label` |
| Corpo de tabela | Segoe UI | 8–9 pt | `textSecondary` |
| Metadados / rodapé | Segoe UI | 7–8 pt | `muted` |

Regras:

- no máximo dois pesos por bloco;
- evitar texto abaixo de 8 pt em conteúdo analítico;
- não usar caixa alta em blocos longos; reservar para rótulos curtos e subtítulos.

---

## 4. Grid e layout

- Canvas **1512 × 810 px** em todas as páginas.
- Rail de navegação de **72 px** à esquerda.
- Grade de **12 colunas**, margem de **24 px**.
- Cards com raio de **14 px** e borda de **1 px**.
- Cabeçalho fixo com logo, título da página, subtítulo, contexto da base e filtros.
- Faixa de KPIs no topo, seguida de visuais analíticos e rodapé de contexto.

### Zonas da página

| Zona | Conteúdo |
|---|---|
| Rail | Navegação entre as quatro páginas, meta de inadimplência, gap vs. meta e responsável. |
| Header | Logo completo, título da página, subtítulo, período, atualização e filtros. |
| KPIs | Quatro cartões com indicador, valor e referência. |
| Análise | Gráficos de tendência, composição, ranking e tabelas/matrizes. |
| Rodapé | Fonte, data de atualização, versão e nota de uso interno. |

> A rail **não possui logo isolada** no topo. A marca aparece no cabeçalho, junto do texto. A remoção da logo isolada foi uma decisão de design para reduzir repetição visual.

---

## 5. Componentes

### 5.1 Rail

- Fundo `page`, largura 72 px.
- Ícones de navegação: visão geral, carteira, risco e clientes.
- Item ativo em dourado; itens inativos em cinza.
- Blocos inferiores: meta de inadimplência, gap vs. meta e responsável.
- A rail não deve voltar a exibir a logo isolada; a marca fica no header.

### 5.2 Header

- Logo completo (`credifacil-logo-onyx.svg`) à esquerda.
- Título da página em Segoe UI Semibold.
- Subtítulo com a pergunta de negócio da página.
- Contexto da base: período, atualização e “uso interno”.
- Filtros alinhados à direita: ano, segmento, canal/UF/região conforme a página.
- Abas de página na base do header.

### 5.3 KPIs

- Quatro cartões por página.
- Rótulo em caixa alta curta, valor grande e linha de contexto.
- Dourado para carteira; vermelho para risco; neutro para volume/contexto.
- Sempre exibir unidade e período.

### 5.4 Gráficos

| Pergunta | Visual | Regra |
|---|---|---|
| Evolução mensal | Linha/coluna | Série principal em dourado; comparação em dourado claro; risco em vermelho. |
| Composição | Donut | Até 4 categorias; percentual dentro/fora com contraste; centro com total. |
| Ranking | Barra horizontal | Ordenado pela medida; eixo de valor oculto; rótulo compacto. |
| Comparação | Barras verticais | Até 6 categorias; rótulos no topo. |
| Detalhe | Tabela/matriz | Cabeçalho escuro, linhas alternadas, total destacado e colunas alinhadas à direita. |

### 5.5 Filtros

- Dropdowns compactos, fundo `card`, borda `border` e raio 6 px.
- Valor padrão “Todos”.
- Filtros sincronizados quando fizer sentido entre páginas.
- Não esconder o período: a base e a data de atualização ficam no header/rodapé.

### 5.6 Fundo

- `dashboard-bg.png` aplica a textura onyx do painel.
- A página usa fundo escuro sólido por trás dos cards; não usar imagens claras no meio do tema.
- A logo e os ícones são recursos registrados em `RegisteredResources`.

---

## 6. Semântica de cores

- **Dourado:** carteira, valor pago, série principal, destaque de total.
- **Vermelho:** inadimplência, valor em risco, atraso, gap negativo.
- **Verde:** quitação e variações positivas.
- **Cinza:** referência, meta, comparação neutra e metadados.
- **Areia:** série auxiliar, sem competir com o dourado principal.

Evitar:

- usar dourado como decoração sem significado;
- usar vermelho para categorias que não sejam risco;
- combinar muitas cores na mesma página;
- depender apenas da cor para indicar status.

---

## 7. Acessibilidade

- **Tab order:** definido nos **117 visuais** do relatório.
- **Alt text:** presente em 28 visuais, principalmente elementos decorativos e de navegação (fundo, logo e ícones). Os visuais analíticos ainda precisam de alt text descritivo — este é o principal gap de acessibilidade do projeto.
- **Contraste:** texto creme sobre onyx, dourado sobre onyx e vermelho de risco sobre superfícies escuras. Validar contraste ao introduzir novas cores.
- **Hierarquia:** títulos descritivos, subtítulos com a pergunta de negócio e rótulos com unidade.
- **Leitura sem cor:** status, sinais (+/-) e valores numéricos acompanham as cores.
- **Fontes:** evitar abaixo de 8 pt em conteúdo analítico; 9 pt é o padrão de eixos e legendas.

### Próximos passos de acessibilidade

1. Adicionar alt text descritivo aos visuais analíticos.
2. Revisar a ordem de tabulação após qualquer novo visual.
3. Conferir contraste dos rótulos sobre dourado.
4. Testar a navegação por teclado nas quatro páginas.

---

## 8. O que não usar

- Fundos claros no meio do tema onyx sem hierarquia.
- Cards com sombra pesada; o sistema usa borda e sombra sutil.
- Gráficos 3D, brilho, gradientes fora do padrão ou efeitos decorativos.
- Rótulos com valores completos em milhões; preferir `R$ 66,2 mi`.
- KPIs sem unidade, período ou referência.
- Texto justificado ou caixa alta em blocos longos.
- Logo isolada repetida na rail; a marca já está no header.

---

## 9. Manutenção do tema

- Tema customizado: `CrediFacil.Report/StaticResources/RegisteredResources/CrediCorporativo.json`.
- Tema base: `Fluent2-CY26SU10` em `SharedResources/BaseThemes/`.
- Logo completa: `credifacil-logo-onyx.svg`.
- Marca isolada: `credifacil-mark-onyx.svg` (não usada na rail atualmente).
- Fundo: `dashboard-bg.png`.
- Ícones da rail: `icon-nav-*.svg`.
- Fontes: Segoe UI / Segoe UI Semibold.

### Checklist antes de publicar

1. Rodar `powerbi-report-author validate "CrediFacil.pbip"`.
2. Conferir os quatro KPIs de cada página com a base.
3. Verificar se nenhum rótulo foi cortado.
4. Revisar tab order e alt text.
5. Conferir contraste e tamanho mínimo de fonte.
6. Confirmar que a logo isolada não voltou para a rail.
7. Conferir se a logo do README está coerente com a do painel.
