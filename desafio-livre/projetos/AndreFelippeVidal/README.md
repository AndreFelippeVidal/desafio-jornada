---
projeto: "Atlas Recarga"
autor: "André Felippe Vidal"
usuario: AndreFelippeVidal
dominio: "Telecom (recarga pré-paga)"
repositorio: https://github.com/AndreFelippeVidal/atlas-recarga
plataforma: https://suajornadadedados.curseduca.pro/m/community/posts/d880911e-6a5f-4fad-9a35-94d55bd488ff
---

# Atlas Recarga

Plataforma de dados e IA no Databricks Free Edition para a rede de recarga da **Eaí? Telecom** (empresa fictícia, dados 100% sintéticos).

![Dashboard do Atlas: KPIs de outubro de 2026 e mapa do Rio de Janeiro por variação contra o mês anterior](dashboard-demo.png)

## O projeto em três linhas

Helena Duarte, diretora comercial, descobre quedas regionais com 9 dias de atraso, espera dias por respostas do BI que nem sempre batem com o financeiro e fecha a comissão de canal em planilhas de 40 abas. Em março, uma fórmula arrastada errado custou R$ 212 mil a mais para um distribuidor.

O Atlas mostra a recarga num mapa (UF, depois município), responde perguntas em linguagem natural com a fonte de cada número e fecha a comissão com cálculo determinístico, reconciliação independente e **duas aprovações humanas**.

O medo da Helena virou regra de arquitetura: a IA ajuda a ver, nunca calcula nem aprova comissão.

## Arquitetura

```mermaid
flowchart LR
    cli["load_data.py + atlas-cli<br/>dados sintéticos"] --> landing[("raw.landing<br/>Volume UC")]
    landing --> pipe["atlas_medallion<br/>bronze → silver → gold"]
    pipe --> gold[("gold")]
    gold --> mv[("semantic<br/>metric views")]
    gold --> calc["comissão<br/>cálculo + reconciliação"]
    calc --> human{{"2 aprovações humanas"}}
    human --> locked[("commission.locked_lines<br/>append-only")]
    mv --> aibi["AI/BI + Genie"]
    mv --> agent["atlas-agent<br/>(App, só leitura)"]
    mv --> mcp["atlas-mcp<br/>(App, só leitura)"]
    mv --> web["atlas-web<br/>(App, FastAPI + React)"]
    web -->|chat| agent
    mcp --> claude["Claude Code / Desktop"]
```

Nenhum agente de IA escreve. O humano entra em um ponto só: o fechamento da comissão, que exige duas pessoas distintas e gera um resultado imutável. Todos os consumidores (dashboards, Genie, agente, MCP e app React) leem **apenas** a camada semântica.

## Stack

| Camada | Escolha | Por quê |
|---|---|---|
| Plataforma | Databricks Free Edition + Unity Catalog | Governança e linhagem sem custo |
| Pipeline | Lakeflow Spark Declarative Pipelines | Medalhão com expectations e linhagem |
| Semântica | UC metric views (YAML) | Uma definição por métrica |
| Agente | LangGraph + Mosaic AI Agent Framework | Somente leitura, cita a fonte, traces no MLflow |
| MCP | FastMCP | As mesmas métricas dentro do Claude, com lista fechada e parâmetros vinculados |
| Web | FastAPI + React + d3-geo | Mapa coroplético UF → município |
| Avaliação | MLflow 3 GenAI + golden set | Acurácia medida, com gate no CI |

## Harness

Claude Code, com o repositório preparado para ele: constituição em `docs/specs` (missão com 9 princípios, tech-stack e roadmap), um `CLAUDE.md` que manda o agente ler a spec antes de escrever código, um subagente `spec-reviewer` que revisa cada diff contra a spec, e um hook (`guard.py`) que **bloqueia** o que o agente não pode fazer: merge de PR, push na `main`, `--no-verify`, ler segredos, deploy em produção. O limite é aplicado pela ferramenta, não só pedido em texto. Uma task, uma branch, um PR, e o merge é sempre meu.

## As decisões mais difíceis

Todas têm ADR com alternativas descartadas.

- **IA fora do cálculo e da aprovação da comissão** ([ADR-0010](https://github.com/AndreFelippeVidal/atlas-recarga/blob/main/docs/adr/0010-commission-human-in-the-loop.md)). Um agente poderia propor o fechamento. Descartei: o pagamento não tem Ctrl+Z, e a Helena pediu isso explicitamente.
- **Uma camada semântica, nenhum consumidor lê gold** ([ADR-0005](https://github.com/AndreFelippeVidal/atlas-recarga/blob/main/docs/adr/0005-metric-views-semantic-layer.md)). Resolve o "cada área calcula receita de um jeito". O custo: toda métrica nova passa por uma metric view antes de aparecer em qualquer lugar.
- **Dashboard sem Lakebase** ([ADR-0022](https://github.com/AndreFelippeVidal/atlas-recarga/blob/main/docs/adr/0022-dashboard-read-path-connection-reuse.md)). Cada consulta levava ~3,4 s. Testei o Lakebase e descartei: o gargalo era abrir uma conexão nova por consulta. Reaproveitá-la levou o p50 a 343 ms.
- **PII mascarada no App, não no gateway** ([ADR-0021](https://github.com/AndreFelippeVidal/atlas-recarga/blob/main/docs/adr/0021-agent-gateway-limits-and-pii-fallback.md)). A Free Edition não oferece guardrail de PII no gateway.

## Os medos do cliente

| Medo da Helena | Virou |
|---|---|
| "A IA inventar um número" | Sem número sem fonte: toda resposta cita metric view, medidas, filtros e período. Golden set com gate no CI |
| "IA mexer em comissão" | Agente e MCP somente leitura. Nenhuma IA no cálculo ou na aprovação |
| "Pagamento errado não volta" | Duas aprovações de atores distintos e `locked_lines` append-only. Correção é sempre um novo lote |
| "Cada área com um número" | Uma metric view, cinco consumidores |

Ficou para depois: forecast (v2, quando houver histórico para backtest).

## Resultados medidos

| Métrica | Meta | Medido |
|---|---|---|
| Acurácia do agente no golden set | ≥ 90% | 93,5 / 90,3 / 90,3% em 3 rodadas (média 91,4%) |
| Divergência da comissão × reconciliação | R$ 0,00 | R$ 0,00 em 4.798 linhas |
| Dashboard React | p95 < 3 s | p95 1.457 ms a frio |
| Consistência entre consumidores | 100% | `gross_revenue` de 2026-10 igual nos 5 consumidores. As demais métricas **não** foram conferidas nos 5 |

O que não foi medido ou ficou pela metade está escrito no [README do repositório](https://github.com/AndreFelippeVidal/atlas-recarga#6-m%C3%A9tricas-medidas-prd-4). Por exemplo: só existe um ator no workspace, então a 2ª aprovação usou `demo_override` e dois atores distintos nunca foram exercidos.

## O que aprendi

- **O gargalo estava na conexão, não no banco.** Eu estava pronto para trocar a tecnologia de leitura. Medir primeiro evitou isso.
- **A Free Edition não tem tudo que o desenho previa.** Sem guardrail de PII no gateway e com o production monitoring do MLflow (Beta) sem anexar avaliação aos traces, o plano B virou o plano real.
- **Spec primeiro evita retrabalho, mas mente se ninguém executa.** Só marquei uma task depois de conferir no workspace. O que ficou sem conferir está escrito no roadmap.
- **O harness precisa de dente.** Pedir ao agente "não faça merge" é uma frase. Um hook que nega é uma garantia.
