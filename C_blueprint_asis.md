# Parte C — Service Blueprint AS-IS

- **Serviço analisado:** Atendimento ao Seguro-Desemprego pela URA da Caixa (`0800 726 0207` — Atendimento CAIXA Cidadão; recorte: trabalhador formal dispensado sem justa causa)
- **Referencial metodológico:** G. Lynn Shostack (1984) e Bitner, Ostrom & Morgan (2008) — 5 camadas horizontais, 3 linhas divisórias críticas e linha de *fail points*
- **Base documental:** [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) (data de corte documental: 23/12/2026)
- **Decisões de escopo (rastreabilidade com [C_grill_transcript.md](C_grill_transcript.md)):**
  - **Rodada 1:** **8 etapas completas (`E1–E8`)** na ótica do cidadão, do gatilho pré-chamada até os desfechos e trilhas externas.
  - **Rodada 2:** **Linha de Visibilidade estritamente perceptual** (auditiva/visual) — acima ficam telas/interfaces/vozes percebidas diretamente; abaixo ficam toda a lógica IVR/ASR, tradução de códigos, consultas, roteamento PABX/ACD/CTI e CRM.
  - **Rodada 3:** elementos sem confirmação pública atual (`E6–E7`, `SISDE/SIISO`, `Contrato nº 6059/2021` Plansul e cláusulas detalhadas do `Contrato nº 07/2026`) mantidos com selo **`[CONDICIONAL / EM ABERTO]`**.
  - **Rodada 4:** incluídas **acessibilidade** (`0800 726 2492` e `ICOM Libras` em `E2`), **segunda instância bancária** (`SAC CAIXA` e `Ouvidoria da Caixa`) e **trilha administrativa** (`MTE / 158 / CTPS Digital / Portal Emprega Brasil / SINE / SRTE / Setores de Benefícios / ARTE`) em `E8` como **opções publicadas**.
  - **Rodada 5:** incluídas **Trilha A** (Pagamento, Retornos `7.1.8.17–19` em direções corrigidas e devolução ao `FAT`) e **Trilha B** (Defesa e Recurso Administrativo no `MTE`) como subseções acopladas ao Blueprint.
  - **Rodada 6:** todos os *fail points* (**`FP-01` a `FP-08`**) listados na matriz, separando **`[OBSERVADO TCU — permanência a confirmar]`** de **`[HIPÓTESE / PENDENTE G1–G10]`**.
  - **Rodada 7:** representação visual em **dois diagramas Mermaid** em [D_diagrama_asis.md](D_diagrama_asis.md) (`flowchart LR` + `sequenceDiagram`).
  - **Rodada 8:** conjunto completo da `v3` incluído na camada **Processos de Suporte** (`CODEFAT`, `FAT`, `Dec. 12.764/2025`, `Contrato nº 20/2024` `MTE–Dataprev`, `Lei 14.534/2023`, `LGPD` com `DPO` e `ANPD`, `LC 105/2001`, meio `SIRCA`, `Res. CMN 4.860/2020`, `Dec. 13.135/2026` e `TCU`).

---

## 1. Matriz Principal — Service Blueprint AS-IS (`E1`–`E8`)

| Camada \ Etapa | **E1. Gatilho Pré-Chamada** | **E2. Descoberta e Discagem** | **E3. Recepção e Navegação na URA** | **E4. Identificação, Prova e Autenticação** | **E5. Entrega da Resposta Automatizada** | **E6. Transbordo e Fila Humana** `[CONDICIONAL / EM ABERTO]` | **E7. Interação com Atendente** `[CONDICIONAL / EM ABERTO]` | **E8. Desfechos e Trilhas Externas** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Evidências Físicas** | Requerimento com número; telas `CTPS Digital` / `Portal Emprega Brasil` e `CAIXA Tem`; notificações e recibos *(amostras datadas pendentes — `G10`)*. | Telefone do cidadão; páginas oficiais Caixa (`0800 726 0207`, `0800 726 2492`, `caixa.gov.br/libras`) e `MTE` (`158`). | Tom de linha; locução da URA; teclado DTMF `[HIPÓTESE G1]`. | Eventual prompt solicitando CPF/identificadores *(pode haver consulta geral sem identificação)* `[HIPÓTESE G1–G2]`. | Áudio da resposta sobre parcelas/pagamentos; eventual SMS/e-mail/protocolo **não verificados** `[HIPÓTESE G1]`. | Música/mensagem de espera ou aviso de horário **não verificados para SD** `[CONDICIONAL / EM ABERTO]`. | Voz do atendente; eventual protocolo verbal `[CONDICIONAL / EM ABERTO]`. | Protocolo de `SAC`/`Ouvidoria` (se acionados); recibo/protocolo de recurso `MTE`; orientações publicadas. |
| **Ações do Cidadão** | Trabalhador formal percebe atraso, pendência ou divergência e decide ligar. | Escolhe canal e disca `0800 726 0207`, `0800 726 2492` ou acessa vídeo `ICOM Libras`. | Ouve menus e insere opções DTMF *(ou voz, se ofertada)*. | Informa dados solicitados pela ramificação (se aplicável). | Escuta status/data e tenta compreender causa e próxima ação. | Aguarda na fila, desiste (abandono) ou tenta retornar depois *(se transbordo existir)*. | Explica a demanda, repete/confirma dados e aguarda verificação. | **(a)** Conclui consulta; **(b)** aciona `SAC`/`Ouvidoria` *(opção publicada)*; ou **(c)** inicia correção/defesa/recurso no `MTE`. |
| **— *Linha de Interação* —** | *Separa ações do cidadão das interfaces percebidas* | | | | | | | |
| **Frontstage** *(estritamente perceptual — visível/audível)* | Telas prévias: `CTPS Digital` / `Portal Emprega Brasil` (`MTE`) e `CAIXA Tem` (`Caixa`). | Recepção inicial do canal: voz da `URA 0800 726 0207`, canal acessível `0800 726 2492` ou intérprete de vídeo `ICOM Libras` *(fluxo paralelo)*. | Árvore de menus audíveis e locuções da `URA 0800 726 0207` `[HIPÓTESE G1]`. | Prompts audíveis de coleta/validação conforme o ramo `[HIPÓTESE G1–G2]`. | Locução parametrizada de situação de parcelas e pagamentos `[PB 11/2021; teor atual em G1/G5]`. | Aviso audível de espera/horário `[CONDICIONAL / EM ABERTO — PB 11/2021 7.1.8.20 previa só URA]`. | Voz do atendente humano Caixa *(perfis N1/N2 não comprovados)* `[CONDICIONAL / EM ABERTO]`. | Encerramento na URA/Caixa; em trilhas próprias publicadas: `SAC CAIXA 0800 726 0101`, `Ouvidoria da Caixa 0800 725 7474`, `158`, `SINE`, `SRTE` / `ARTE`. |
| **— *Linha de Visibilidade* —** | *Separa o palco percebido dos bastidores ocultos* | | | | | | | |
| **Backstage** *(invisível ao cidadão)* | Empregador declara `S-2299` (desligamento), `S-2200` (nova admissão) ou `S-2298` (reintegração); processamento `SD Transacional` / `Base de Gestão` (`MTE`/`Dataprev`). | Topologia de telefonia de cada canal *(PABX/ACD compartilhado segregando acessível **não comprovado** — `G3`)*. | Lógica IVR/URA, *timeout*, tentativas inválidas e eventual motor ASR `[HIPÓTESE G1]`. | Consulta à base de pagamentos da Caixa *(`SISDE`/`SIISO` apenas em inventário histórico — sem prova no `0800`)* `[CONDICIONAL / EM ABERTO]`. | Tradução de códigos/estados em áudio *(tabela `código → estado → locução` não publicada — `G5`)*. | Roteamento PABX/ACD/CTI, balanceamento e filas terceirizadas `[CONDICIONAL / EM ABERTO — G2–G3]`. | Consultas internas, telas CRM, *scripts* e espera em mudo (*hold*) `[CONDICIONAL / EM ABERTO — G2–G3]`. | Acionamento das **Trilhas Paralelas A** (Pagamento/Retornos/FAT) e **B** (Defesa/Recurso MTE) — detalhadas na Seção 2. |
| **— *Linha de Interação Interna* —** | *Separa execução operacional do suporte e governança* | | | | | | | |
| **Processos de Suporte** | `CODEFAT`/`FAT`; gestão central `MTE` (`Dec. 12.764/2025`, arts. 24–25); **`Contrato nº 20/2024` `MTE`–`Dataprev`** *(TIC ≠ SLA URA)*. | Gestão de canais e contratos de telefonia/acessibilidade da `Caixa` *(instrumento `ICOM`/`0800 726 2492` pendente — `G3`)*. | Versionamento, homologação e controle de mudança das locuções da URA `[PENDENTE G3]`. | `Lei 14.534/2023` (CPF), `LGPD` (`DPO`/`ANPD`) e `LC 105/2001` *(matriz de permissões pendente — `G2, G7`)*. | Relatório mensal histórico (`PB 11/2021, 7.1.8.21`) e meio `SIRCA` (`7.1.22`); equivalente no **`Contrato nº 07/2026`** `[CONDICIONAL / EM ABERTO — G4–G5]`. | Histórico **`Contrato nº 6059/2021` `Caixa`–`Plansul`** *(multissítio; sem prova de alocação à fila SD)* `[CONDICIONAL / EM ABERTO — G3–G4]`. | Treinamento, monitoria de qualidade e gestão de incidentes internos da `Caixa` `[PENDENTE G3]`. | Fiscalização contratual (`MTE`/`Caixa`/`Dataprev`); `Res. CMN 4.860/2020`; `Dec. 13.135/2026` *(se aplicável)*; `TCU` e `DPO`/`ANPD` *(fora da chamada ordinária)*. |
| **⚠ Fail Points** | **`[OBSERVADO TCU — permanência a confirmar]`** `FP-01a` (dupla submissão `S-2299` + Empregador Web — *once-only*, `Ac. 1.621/2026` item `9.1`, `G6`); `FP-01b` (mensagens digitais agrupando motivos); `FP-01c` (atrasos na captura `S-2200`/`S-2298`). | **`[HIPÓTESE / PENDENTE G3]`** `FP-02` (equivalência funcional/horário/autonomia pendente em `0800 726 2492` e `ICOM Libras`). | **`[HIPÓTESE / PENDENTE G1]`** `FP-03` (árvore DTMF/ASR extensa, *timeout* ou erro sem confirmação datada). | **`[HIPÓTESE / PENDENTE G1–G2]`** `FP-04` (barreira de identificação/autenticação e *fallback* cadastral). | **`[HIPÓTESE / PENDENTE G1, G5]`** `FP-05a` (locução genérica sem causa/órgão/prazo nem comprovante escrito). **`[OBSERVADO TCU — G10]`** `FP-05b` (juntada após protocolar no digital MTE). | **`[HIPÓTESE / PENDENTE G1–G4]`** `FP-06` (fila humana inexistente, fechada fora do horário ou sem previsão de espera). | **`[HIPÓTESE / PENDENTE G2–G3]`** `FP-07b` (eventual repetição pós-transbordo: CTI vs. reautenticação); `FP-07c` (espera em *hold*). | **`[HIPÓTESE / PENDENTE G8–G9]`** `FP-08` (eventual *ping-pong* circular `Caixa` ↔ `MTE`, perda de protocolo/contexto e recontato). |

---

## 2. Trilhas Paralelas de Bastidor (Acopladas ao Blueprint — Rodada 5)

### Trilha A — Pagamento, Retornos em Lote e Devolução ao `FAT` (`Res. 957/2022` e `PB 11/2021`)

1. **Emissão de Lote DSD (`MTE`/`Dataprev` → `Caixa`):** envio semanal de lotes de Documento de Seguro-Desemprego (`Res. 957`, art. 65 `[F15]`).
2. **Programação Financeira (`FAT`/`MTE` → `Caixa`):** autorização e eventual fluxo de insuficiência de suprimento *(histórico `PB 11/2021`, itens `18.9–18.13`; equivalente vigente no `Contrato nº 07/2026` em aberto — `G4–G5`)*.
3. **Execução e Contingência Bancária (`Res. 957`, art. 20):** (1º) conta informada de titularidade do trabalhador → (2º) pesquisa de outra conta / conta digital → (3º) outras formas quando impossível creditar *(TED é meio de crédito, não alternativa geral a toda recusa)*.
4. **Retornos em Direções Corrigidas (`PB 11/2021`, itens `7.1.8.17–19` — histórico; confirmar no `07/2026` em `G5`):**
   - **Movimento liquidado (`7.1.8.17`):** `Caixa → Dataprev/SEPRT` *(dias úteis)*;
   - **Retorno sintético (`7.1.8.18`):** `contratante (MTE/Dataprev) → Caixa` *(diariamente)*;
   - **Retorno analítico de rejeições (`7.1.8.19`):** `contratante (MTE/Dataprev) → Caixa` *(seta separada; periodicidade a confirmar na cláusula)*.
5. **Bifurcação de Liquidação vs. Devolução ao `FAT` (`Res. 957`, arts. 21 e 65):**
   - *Ramo liquidado:* crédito/saque efetivado encerra a parcela *(sem devolução ordinária)*;
   - *Ramo disponível sem saque:* parcela não sacada gera fechamento de lote e **devolução ao `FAT`** *(reemissão possível a pedido ou decisão judicial em até **2 anos** da emissão — art. 21, § 2º)*.
6. **Bloqueio preventivo:** execução pela `Caixa`; solicitação de não bloqueio/desbloqueio pelo contratante `MTE` *(histórico `PB 11/2021, 7.1.23.1–3`)*.

### Trilha B — Defesa e Recurso Administrativo (`Res. 957/2022` e `Portaria MTE nº 2.130/2026`)

| Estado / Ato | Prazo / Marco Legal | Unidade Competente | Observação |
| :--- | :--- | :--- | :--- |
| **Janela de requerimento (formal)** | **7 a 120 dias** da dispensa (`Res. 957`, art. 41) | `CTPS Digital` / `Portal Emprega Brasil` / `SINE` | Fora da alçada da `Caixa`. |
| **Exigência / Defesa prévia** | **30 dias** (`Res. 957`, art. 24 c/c art. 23, § 4º) | `MTE` (`SRTE` / `Setores de Benefícios`) | Distinta de recurso contra indeferimento. |
| **Indeferimento / Recurso administrativo** | **120 dias** (`Res. 957`, art. 27; contagem art. 30) | `Setores de Benefícios` (`arts. 28 e 36`) / `ARTEs` (`art. 37, XI`) | `FP-05b` observado pelo `TCU`: juntada após protocolar *(limites: 10 arquivos / 1 MB / 10 MB total — permanência a confirmar em `G10`)*. |
| **Novo recurso** | **30 dias** nas condições do art. 28, § 2º | `MTE` / instância superior prevista | Não confundir com `SAC`/`Ouvidoria da Caixa`. |
| **Suspensão / Cancelamento** | Conforme arts. 22–23 da `Res. 957` | `MTE` (mérito) / `Caixa` (execução de pagamento) | Estados distintos com fatos geradores próprios. |

---

## 3. Resumo de Status Documental vs. Portas de Fechamento (`G1–G10`)

- **Documentalmente sustentado na `v3`:** escopo publicado de `0800 726 0207`, `0800 726 2492`, `ICOM Libras`, `SAC`, `Ouvidoria`, `158`, `SINE`, `SRTE`/`ARTE`; competências normativas (`Lei 7.998`, `Res. 957`, `Dec. 12.764`, `Portaria 2.130`, `Lei 14.534`, `LGPD`, `LC 105`); histórico contratual `11/2021` (incluindo direções reais `7.1.8.17–19`); vigência inicial de `07/2026` (`16/04/2026`, com janela aparente `06/04–15/04/2026`); achados do `TCU` (`Ac. 135/2024` e `1.621/2026`) **ancorados temporalmente**.
- **Condicional / em aberto (exige `G1–G10`):** árvore literal DTMF/voz e locuções (`G1`), fila humana N1/N2 e *once-only* pós-transbordo (`G2`), contratos de acessibilidade/telecom/Plansul e gestão de mudança (`G3`), íntegra/TR do `Contrato nº 07/2026` (`G4`), leiautes vigentes de retorno/SIRCA (`G5`), cumprimento do item `9.1` do TCU (`G6`), matriz LGPD por tratamento (`G7`), métricas desagregadas de `TMA`/`TME`/abandono/recontato (`G8`), incidência do `Dec. 13.135/2026` (`G9`) e capturas datadas dos artefatos do cidadão (`G10`).
