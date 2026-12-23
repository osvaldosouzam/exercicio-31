# Exercício 3.1 — Service Blueprint AS-IS de um Serviço Público

- **Aluno:** Osvaldo Souza Menezes Júnior
- **Disciplina:** IDP-TD 2026
- **Serviço escolhido:** Atendimento ao Seguro-Desemprego pela URA da Caixa (`0800 726 0207` — Atendimento CAIXA Cidadão; recorte: trabalhador formal; órgãos: Caixa Econômica Federal / Ministério do Trabalho e Emprego)
- **Assistente 1 (Pesquisa):** Gemini (Deep Research)
- **Assistente 2 (Auditoria adversarial):** ChatGPT

---

## Índice dos entregáveis

### Parte A — Meta-prompt
- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt usado para iniciar a deep research que subsidia o blueprint AS-IS (≥ 200 palavras)

### Parte B — Deep research adversarial (v1 → audit_v1 → v2 → audit_v2 → v3)
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa original do assistente 1 sobre como o serviço opera hoje (≥ 300 palavras)
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — auditoria rigorosa da v1 pelo assistente 2 (≥ 300 palavras)
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — revisão do assistente 1 após `audit_v1` (≥ 300 palavras)
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria sobre a v2 pelo assistente 2 (≥ 300 palavras)
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final do assistente 1 após `audit_v2` (≥ 300 palavras)

### Parte C — Service Blueprint AS-IS via `/grill-me`
- [C_grill_transcript.md](C_grill_transcript.md) — transcript integral da sessão `/grill-me` (≥ 6 rodadas)
- [C_blueprint_asis.md](C_blueprint_asis.md) — Service Blueprint **AS-IS** elaborado conceitualmente (5 camadas + 3 linhas divisórias + fail points, ≥ 5 etapas)

### Parte D — Diagrama
- [D_diagrama_asis.md](D_diagrama_asis.md) — diagrama da jornada AS-IS a partir dos itens da Parte C (Mermaid com relações explícitas)

---

## Configuração do autograder

- Marcador presente: [`.autograde-exercise`](.autograde-exercise) (conteúdo: `3.1`)

Para validar localmente:

```bash
autograde validar 3.1
```
