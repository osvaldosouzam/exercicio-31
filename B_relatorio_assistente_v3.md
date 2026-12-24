# Relatório Final Consolidado da Operação Atual (AS-IS): Atendimento ao Seguro-Desemprego pela URA 0800 726 0207 (Atendimento CAIXA Cidadão)

**Objeto:** Atendimento telefônico ao Seguro-Desemprego (recorte: trabalhador formal dispensado sem justa causa), com foco na consulta de parcelas e pagamentos pela URA `0800 726 0207` da Caixa Econômica Federal  
**Referencial Metodológico:** Service Blueprint Clássico (G. Lynn Shostack, 1984; Bitner, Ostrom & Morgan, 2008) `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`  
**Versão do Artefato:** `B_relatorio_assistente_v3.md` (versão final consolidada pós-segunda auditoria adversarial — 16 falhas `N01–N16` e 31 achados parciais tratados; pronta para `/grill-me` — Parte C)  
**Data de Corte da Verificação Documental:** 23 de dezembro de 2026 (horário de Brasília)

> **Escopo e Limite Epistêmico:** Esta `v3` é uma **reconstrução documental auditada**, realizada **sem chamadas de teste à URA, sem acesso a sistemas internos, sem transações em produção e sem pedidos LAI protocolados**. Separam-se rigorosamente quatro planos: **(1)** o que é divulgado oficialmente (Caixa, MTE, Gov.br); **(2)** o que decorre de **norma ou desenho contratual histórico** (`Contrato nº 11/2021`, `05/04/2021–05/04/2026`) versus **vigente** (`Contrato nº 07/2026`, iniciado em `16/04/2026`; `Contrato nº 20/2024`, `06/09/2024–06/09/2027`); **(3)** o que foi **observado pelo TCU** em seus recortes específicos (`Acórdão 135/2024–Plenário` e `Acórdão 1.621/2026–Plenário`, código `AC-1621-24/26-P`, cuja permanência em dez./2026 **ainda carece de confirmação**); e **(4)** o que depende das **10 portas de fechamento (`G1–G10`)** para passar de reconstrução documental a operação verificada.

---

## 1. Resumo Executivo e Contexto Institucional

O telefone **`0800 726 0207` (Atendimento CAIXA Cidadão)** **não concentra todo o ciclo de vida do Seguro-Desemprego**. A Caixa o associa à orientação e consulta de parcelas e pagamentos `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA — F01]`, enquanto requerimento, acompanhamento administrativo, contestação e recurso tramitam pelos canais do **Ministério do Trabalho e Emprego (MTE)** e rede associada (**Carteira de Trabalho Digital**, **Portal Emprega Brasil**, **Central Alô Trabalho 158**, **SINE**, **SRTEs/GRTEs/ARTEs**) `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA — F02, F03, F17]`.

A arquitetura institucional separa:
* **MTE** (gestão central pela Secretaria de Proteção ao Trabalhador e Departamento de Gestão de Benefícios — `Decreto 12.764/2025`, Anexo I, arts. 24 e 25 `[F17]`): titularidade, habilitação, processamento/emissão de lotes (`art. 65` da `Res. 957/2022` `[F15]`), análise de recursos e decisão de mérito.
* **Dataprev** (contrato TIC `20/2024` `[F05]`): apoio tecnológico nos sistemas `SD Transacional` e `Base de Gestão`, sem que a previsão contratual de TIC comprove, isoladamente, o SLA da locução telefônica do `0800`.
* **Caixa Econômica Federal**: agente pagador (`Res. 957/2022, art. 64, § 1º` `[F15]`), executora de pagamentos, bloqueios preventivos quando acionados nos termos contratuais (`PB 11/2021, 7.1.23.1–3` `[F04]`) e canais de consulta associados.

### Síntese das Correções Estruturais Consolidadas até a `v3`

1. **Topologia de atendimento humano na fila SD é condicional:** o instrumento histórico (`Contrato 11/2021`, `PB 7.1.8.20` `[F04]`) caracterizava o telesserviço contratado como **exclusivamente eletrônico via URA**. Fila humana terceirizada, N1/N2, transbordo e *screen-pop* CTI permanecem `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` até fechamento de `G1–G4`.
2. **Sentido real dos arquivos históricos (`N04`):** no `PB 11/2021` (p. 11 do PDF `[F04]`), o **movimento liquidado** (`7.1.8.17`) vai no sentido **`Caixa → Dataprev/SEPRT`** (dias úteis), enquanto o **retorno sintético** (`7.1.8.18`, diariamente) e o **retorno analítico de rejeições** (`7.1.8.19`) vão no sentido **`contratante → Caixa`**, em setas separadas.
3. **Eventos eSocial corrigidos (`N03`):** **desligamento** = `S-2299`; **nova admissão/readmissão** = `S-2200`; **reintegração/outro provimento** = `S-2298` `[F20]`. A duplicação observada pelo TCU no item `9.1` diz respeito ao **desligamento**, não à reintegração.
4. **Temporalidade rigorosa dos achados do TCU (`N01`):** todas as falhas registradas no `Acórdão 1.621/2026–Plenário` (ex.: reunião com gestores em **12/09/2025** na seção `2.1.1`) são reportadas como **observadas pelo TCU, com permanência em dez./2026 a confirmar** (`G6`/`G10`).
5. **Janela contratual aparente em abril/2026 (`N15`):** entre a vigência original do `Contrato 11/2021` (**`05/04/2021–05/04/2026`**) e o início do `Contrato 07/2026` (**`16/04/2026`**), há uma janela documental aparente de **`06/04/2026 a 15/04/2026`**, sem evidência de interrupção ou execução sem cobertura (`G4`).
6. **Remuneração diferenciada (histórico `11/2021`):** o valor genérico "R$ 2,25" da `v1` foi descartado. O `8º apostilamento` `[F18]` registra: agência `R$ 12,40`; crédito em conta `R$ 1,88`; canais eletrônicos `R$ 4,89`; TED `R$ 2,54`; poupança social digital `R$ 2,53`; **URA `R$ 0,53` (original) → `R$ 0,71` (8º apost.)**.

---

## 2. Metodologia, Rotulagem Estrita e Limites da Verificação

Cada afirmação operacional, regra, sistema ou métrica recebe exatamente uma etiqueta:
* **`[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`**: afirmação sustentada diretamente por lei, decreto, portaria, resolução, contrato, PB/TR, acórdão/relatório do TCU, PDET ou portal oficial — **com `Fxx` + dispositivo/item/página + período/escopo**. Nunca aplicada em bloco sobre atribuições inferidas de implementação.
* **`[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`**: literatura acadêmica ou estudo empírico identificado (nesta `v3`, restrito a **Shostack, 1984** e **Bitner, Ostrom & Morgan, 2008** para a técnica de Service Blueprint).
* **`[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`**: qualquer detalhe operacional não demonstrado diretamente até **23/12/2026** (árvore DTMF, voz/ASR, campos/prompts exatos, consulta geral sem identificação vs. autenticada, fila humana no ramo SD, CTI, locuções literais, métricas do `0800`, cláusulas não acessíveis do `07/2026`).

**Trilha de conferência documental:** as 44 URLs listadas na `v2` foram conferidas na `audit_v2` (§4), distinguindo fontes diretas lidas, páginas dinâmicas/indexadas e anexos referenciados sem íntegra localizada (ver Seção 11).

---

## 3. Etapas da Jornada na Ótica do Cidadão (E1–E8, De Fora para Dentro)

| Etapa | Denominação | O que é Documentado vs. Condicional | Atritos / Riscos (Temporalidade Explícita) | Evidência |
| :--- | :--- | :--- | :--- | :--- |
| **E1** | Gatilho Pré-Chamada | Acompanhamento de requerimento/processo na **CTPS Digital / Emprega Brasil** (MTE) e movimentação de conta/crédito no **CAIXA Tem** conforme modalidade `[F01, F02]`. | **Observado pelo TCU no digital MTE (permanência em dez./2026 a confirmar — `G6/G10`):** mensagens agrupando motivos, orientação insuficiente, atraso na captura de eventos (ex.: nova admissão `S-2200` / reintegração `S-2298`) e divergência percebida entre status exibido e crédito `[F08]`. **Em aberto:** prevalência de ligação após vencimento e relatos verbais de agência/lotérica/158. | Primária (canais `F01–F02`; achado histórico digital `F08`) / Hipótese (gatilho telefônico) |
| **E2** | Descoberta e Discagem | Opções publicadas: `0800 726 0207` (consulta de parcelas/pagamentos), `0800 726 2492` (acessível auditivo/fala) e videochamada interpretada **ICOM Libras** `[F01, F09]`. | **Em aberto (`G3`):** taxa de erro de escolha entre canais e equivalência funcional (horário, autonomia, consulta, autenticação, encaminhamento) de `0800 726 2492` e `ICOM Libras`. *(Nota: número `111` excluído por falta de vínculo documental ao recorte.)* | Primária (existência publicada `F01–F03, F09`) / Hipótese (confusão e equivalência) |
| **E3** | Recepção e Navegação na URA | Árvore DTMF/voz exata, níveis, uso de voz/ASR, *timeout* e tratamento de erro não são públicos. | Possível atrito por entrada inválida, silêncio, *timeout* ou erro de ASR (caso voz seja oferecida) — **sem constatação empírica datada (`G1`)**. | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E4** | Identificação, Prova e Autenticação | **Não presumida como obrigatória em todo ramo:** pode haver consulta geral sem identificação ou fluxos distintos por estado (`G1–G2`). Regra legal: **Lei nº 14.534/2023** fixa CPF como chave suficiente de identificação, ressalvados dados adicionais justificados e autenticação `[F10]`. | **Em aberto (`G1–G2`):** se e quais identificadores são pedidos em cada ramificação, ordem, finalidade, prova exigida, autenticação e *fallback* em divergência cadastral. | Primária (regra CPF `F10`) / Hipótese (prompts, obrigatoriedade e *fallback*) |
| **E5** | Entrega da Resposta Automatizada | **Histórico (`11/2021`):** consulta eletrônica de parcelas/pagamentos via URA `[F04]`. **Digital MTE (`F08`):** mensagens opacas no digital (não extensíveis ao áudio da Caixa). | **Em aberto (`G1, G5`):** teor literal das locuções atuais por estado, clareza de causa/órgão/prazo e existência de SMS, e-mail ou comprovante escrito complementar. | Primária (escopo histórico `F04`; digital `F08`) / Hipótese (áudio e comprovantes atuais) |
| **E6** | Transbordo e Fila Humana *(Condicional)* | No histórico `PB 11/2021`, item `7.1.8.20`, o serviço era **exclusivamente eletrônico via URA** `[F04]`. Grade horária genérica da Caixa não prova transbordo no ramo SD `[F01]`. | **Em aberto (`G1–G4`):** existência de fila humana para SD, comportamento dentro/fora de expediente/sábado/domingo/feriado, espera, abandono em fila vs. saída pré-fila vs. queda técnica vs. encerramento automático. | Primária (`F04` histórico) / Hipótese (fila e transbordo atuais) |
| **E7** | Interação com Atendimento Humano *(Condicional)* | **Condicional à confirmação de E6.** Sem evidência pública de perfis N1/N2 dedicados, *scripts* rígidos, *hold* ou telas específicas de CRM/CAIXA Tem. | **Em aberto (`G2–G3`):** se houver transbordo, testar causas concorrentes de eventual repetição de dados (perda de contexto CTI vs. reautenticação exigida vs. divergência vs. mudança de finalidade) e medir *hold* separadamente. | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E8** | Desfechos e Opções Publicadas Subsequentes | Três trilhas distintas: **(a)** consulta concluída ou encaminhamento ao órgão competente; **(b)** **opções publicadas de reclamação bancária** (`SAC 0800 726 0101` / `Ouvidoria 0800 725 7474`, sem presumir transferência nem nova ligação obrigatória — `N10`); **(c)** **correção de base / defesa / recurso no MTE** (`CTPS Digital`, `Emprega Brasil`, `SRTE/GRTE/ARTE/SINE`). | **Em aberto (`G8–G9`):** protocolo FCR (coorte, denominador, horizonte e confirmação de solução), frequência de recontato por motivo/episódio e ida-e-volta circular (*ping-pong*). | Primária (competências e opções publicadas `F01–F03, F14–F15, F17`) / Hipótese (taxas e circularidade) |

---

## 4. Arquitetura Consolidada do Service Blueprint AS-IS (5 Camadas × 3 Linhas Divisórias)

### 4.1. Blueprint Principal — Canal Telefônico `0800 726 0207` (Separação Célula a Célula — `N02`)

Cada célula separa explicitamente: **`[Norma/Contrato]`**, **`[Observado TCU — data]`**, **`[Implementação/Amostra]`** e **`[Hipótese/Em Aberto]`**.

| Etapa | Evidências Físicas / Artefatos | Ações do Cidadão | — Linha de Interação — | Frontstage (Visível ao Cidadão) | — Linha de Visibilidade — | Backstage (Invisível ao Cidadão) | — Linha de Interação Interna — | Processos de Suporte e Governança | Fail Points |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :--- | :--- |
| **E1. Gatilho Pré-Chamada** | `[Norma/Público]` Requerimento com número (`F08` Fig. 1; `F16`), telas CTPS Digital/Emprega Brasil (`F02`), notificações, recibos, extrato/tela CAIXA Tem (`F01`). *Amostras datadas pendentes (`G10`).* | Trabalhador formal dispensado sem justa causa identifica dúvida, atraso, pendência ou divergência e decide ligar. | — | `[Público]` Interfaces prévias ao `0800`: CTPS Digital / Emprega Brasil (`MTE`) e CAIXA Tem / canais bancários (`Caixa`). | — | `[Norma]` Empregador informa `S-2299` / `S-2200` / `S-2298` (`F20`) e requerimento (`F16`). `[Observado TCU — permanência a confirmar]` Dupla submissão de **desligamento** e atrasos (`F08`). `[Contrato TIC]` `SD Transacional` / `Base de Gestão` (`F05`). `[Hipótese]` Interface exata de cada evento e conciliação causal (`G5–G6`). | — | `[Norma]` **CODEFAT** / **FAT** (`F15`); gestão central **MTE** (`Dec. 12.764`, Anexo I, arts. 24–25 `[F17]`). `[Contrato vigente]` **20/2024 MTE–Dataprev** (`F05`, metas TIC ≠ URA). | **FP-01a**, **FP-01b**, **FP-01c**, **FP-01d**, **FP-05b** |
| **E2. Descoberta e Discagem** | `[Público]` Páginas oficiais da Caixa (`0800 726 0207`, `0800 726 2492`, `Atendimento em Libras` `[F01, F09]`) e MTE (`158` `[F03]`). | Escolhe o canal e disca `0800 726 0207` (ou acessa `0800 726 2492` / vídeo **ICOM Libras**). | — | `[Público]` Recepção inicial do canal selecionado: **URA `0800 726 0207`**, canal acessível **`0800 726 2492`** ou intérprete de vídeo **ICOM Libras** (fluxo paralelo). | — | `[Hipótese]` Topologia de telecomunicações de cada canal; **não comprovado** PABX/ACD compartilhado segregando tráfego padrão e acessível (`G3`). | — | `[Hipótese/Pendente]` Gestão de canais e contratos de telefonia/acessibilidade da **Caixa** (instrumento específico de Libras e `0800 726 2492` em `G3`). | **FP-02** |
| **E3. Navegação na URA** | `[Hipótese]` Tom de linha, locução e teclado DTMF *(uso de voz/ASR pendente em `G1`)*. | Ouve menus e insere DTMF *(ou voz, se ofertada)*. | — | `[Hipótese]` Árvore de menus eletrônicos da **URA `0800 726 0207`**. | — | `[Hipótese]` Lógica IVR/URA, *timeout*, tentativas inválidas e eventual motor ASR (`G1`). | — | `[Hipótese/Pendente]` Dono, versionamento, homologação e controle de mudança das locuções da URA (`G3`). | **FP-03** |
| **E4. Identificação, Prova e Autenticação** | `[Hipótese]` Eventual prompt solicitando identificadores *(pode haver consulta geral sem identificação — `G1–G2`)*. | Informa dados exigidos pela ramificação (se solicitados). | — | `[Hipótese]` Eventual coleta/validação conforme o ramo (sem presumir validação audível universal). | — | `[Hipótese]` Consulta à base de pagamentos da Caixa (`SISDE` consta apenas no inventário `F11`, p. 78; **sem prova de uso pelo `0800`**; vínculo com `SIISO`/Cartão Cidadão não comprovado). | — | `[Norma]` **Lei 14.534/2023** (CPF `[F10]`), **LGPD** (`F13`), **LC 105/2001** (operações financeiras `[F13]`). `[Pendente]` Matriz de dados, base legal e permissões por canal (`G2, G7`). | **FP-04** |
| **E5. Entrega da Resposta Automatizada** | `[Contrato histórico]` Consulta de parcelas/pagamentos (`F04`). `[Hipótese]` SMS, e-mail ou protocolo escrito **não verificados** (`G1`). | Ouve a resposta e busca compreender estado, data e próxima ação. | — | `[Contrato histórico]` Leitura parametrizada de parcelas/pagamentos pela URA (`F04`). `[Hipótese]` Teor literal atual por estado (`G1, G5`). | — | `[Hipótese]` Tradução de estados/retornos em áudio; tabela `código → estado → locução` não publicada (`G5`). | — | `[Contrato histórico]` Relatório analítico mensal das chamadas (`PB 11/2021`, `7.1.8.21`) e meio **SIRCA** (`7.1.22` `[F04]`). `[Pendente]` Equivalente vigente no **`07/2026`**, base de conhecimento e gestão de incidentes (`G3–G5, G8`). | **FP-05a** |
| **E6. Transbordo e Fila Humana *(Condicional)*** | `[Hipótese]` Mensagem de espera ou aviso de horário *(não verificados para SD)*. | Aguarda humano, desiste ou retorna *(apenas se transbordo existir)*. | — | `[Contrato histórico]` **`PB 11/2021, 7.1.8.20`**: exclusivamente eletrônico via URA (`F04`). `[Hipótese]` Transbordo atual no ramo SD (`G1–G2`). | — | `[Hipótese]` Roteamento ACD/CTI, balanceamento e filas terceirizadas (`G2–G3`). | — | `[Contrato amplo]` **`6059/2021` Caixa–Plansul** (multissítio, aditivos DOU `[F06]`, pista de 19º aditivo 2026) — **sem prova de alocação à fila SD** (`G3–G4`). | **FP-06** |
| **E7. Interação com Atendente *(Condicional)*** | `[Hipótese]` Voz do atendente; eventual protocolo verbal. | Explica a demanda, responde confirmações e aguarda verificação. | — | `[Hipótese]` Atendimento humano Caixa *(perfis N1/N2 não comprovados — `G2–G3`)*. | — | `[Hipótese]` Consultas internas, CRM, *scripts* e *hold* *(não verificados — `G2–G3`)*. | — | `[Institucional]` Treinamento, monitoria de qualidade e controle interno da **Caixa** *(não exercidos pelo TCU)*. `[Pendente]` Roteiros versionados e gestão de incidentes (`G3`). | **FP-07b**, **FP-07c** |
| **E8. Desfechos e Trilhas Externas** | `[Público/Norma]` Eventual protocolo de SAC/Ouvidoria (`F01, F12, F14`); recibo/protocolo de recurso MTE (`F02, F08`). | **(a)** Conclui consulta; **(b)** usa **opções publicadas** de reclamação bancária; ou **(c)** inicia correção/defesa/recurso no **MTE**. | — | `[Público]` Encerramento na URA/Caixa; em trilhas próprias: **SAC/Ouvidoria Caixa** e canais **MTE/SRTE/GRTE/ARTE/SINE**. | — | `[Norma/Histórico]` Trilhas paralelas **§4.2.A** (Pagamento/Conciliação) e **§4.2.B** (Defesa/Recurso MTE). | — | `[Norma]` Fiscalização contratual (`MTE/Caixa/Dataprev`), `Res. CMN 4.860/2020` (`F14`), `Dec. 13.135/2026` se aplicável (`F12`), controle externo (`TCU`, fora da chamada ordinária) e **DPO/ANPD** (`LGPD arts. 41, 48`, fora da chamada). | **FP-08** |

### 4.2. Trilhas Paralelas de Bastidor (Independentes do Encerramento da Chamada)

#### A. Pagamento, Conciliação, Suprimento e Devolução ao FAT (`N04`, `N06`, `N07`, `N12`)

1. **Emissão de Lote DSD (`MTE` — norma `art. 65` `[F15]`, com apoio TIC `Dataprev` `[F05]`):** envio **semanal** de lotes de Documento de Seguro-Desemprego (**DSD**) ao agente pagador *(implementação/sistema emissor exato a confirmar em `G5–G6`)*.
2. **Programação Financeira e Insuficiência de Suprimento (`FAT/MTE → Caixa`):** autorização/programação de recursos. No histórico **`PB 11/2021, itens 18.9–18.13`** `[F04]`, havia fluxo próprio para insuficiência de suprimento financeiro *(equivalente no `07/2026` pendente em `G4–G5`)*.
3. **Execução do Pagamento e Ordem de Contingência (`Res. 957/2022, art. 20` `[F15]` — `N07`):**
   * **Passo 1:** conta informada de titularidade do trabalhador;
   * **Passo 2:** pesquisa de outra conta / crédito em conta digital quando aplicável;
   * **Passo 3:** outras formas de pagamento quando impossível creditar. *(TED é meio de crédito em outra instituição, **não** alternativa geral a toda recusa bancária.)*
4. **Retornos em Setas Separadas (`PB 11/2021, itens 7.1.8.17–19`, p. 11 do PDF `[F04]` — `N04`):**
   * **Movimento liquidado (`7.1.8.17`):** **`Caixa → Dataprev/SEPRT`** *(dias úteis)*;
   * **Retorno sintético (`7.1.8.18`):** **`contratante → Caixa`** *(diariamente)*;
   * **Retorno analítico de registros rejeitados (`7.1.8.19`):** **`contratante → Caixa`** *(seta separada; frequência exata depende da cláusula, sem transportar "diariamente" automaticamente)*.
   * *(Vigência dessas direções e leiautes no **`Contrato 07/2026`** pendente em `G5`.)*
5. **Bifurcação de Liquidação vs. Devolução ao FAT (`N06`):**
   * **Ramo 1 — Liquidado:** crédito em conta ou saque bem-sucedido **encerra a liquidação ordinária** (não vai para devolução!).
   * **Ramo 2 — Não sacado (disponível sem recebimento):** após **67 dias** contados da **disponibilização para saque** (`Res. 957, art. 21` `[F15]`), ocorre fechamento do lote e restituição do saldo ao FAT até o **1º decêndio do mês subsequente ao vencimento** (`art. 65, §§ 1º e 3º`).
   * **Reemissão:** a pedido ou por decisão judicial, em **até 2 anos da emissão** (`art. 21, § 2º`).
6. **Bloqueio Preventivo (`PB 11/2021, 7.1.23.1–3` `[F04]` — `N12`):** a **Caixa executa** o bloqueio preventivo e reporta motivo e parcelas; o **contratante (MTE)** pode solicitar/manifestar que não bloqueie ou ordenar desbloqueio *(não confundir ordem com execução operacional; vigência no `07/2026` pendente em `G5`)*.

#### B. Correção de Base, Defesa e Recurso Administrativo no MTE (`N05`, `N08`, `N09`)

1. **Ramos distintos por fato gerador (`N05`):** **(i) Exigência / Retificação** (ajuste cadastral/evento pelo empregador ou cidadão); **(ii) Notificação / Ciência** (ato de comunicação, não estado!); **(iii) Defesa (30 dias, `Res. 957, art. 24`, na hipótese do `art. 23, § 4º`)**; **(iv) Recurso administrativo (`120 dias`, `art. 27`, para decisões recursáveis do *caput*, observado o `§ 4º`)**; **(v) Novo recurso (`30 dias`, nas condições do `art. 28, § 2º`)**; contagem conforme **`art. 30`**.
2. **Protocolo e sequência de juntada (`N09`):** via **CTPS Digital / Emprega Brasil** ou unidades presenciais (`SRTE/GRTE/ARTE/SINE`). **Observado pelo TCU (`AC-1621-24/26-P`, seção 2, apêndice C figs. 11–12 e item `9.2.2` `[F08]` — permanência em dez./2026 a confirmar em `G10`):** **obrigação de protocolar antes de permitir a juntada completa**; limites informados pelo MTE de **500 caracteres**, **até 10 arquivos de 1 MB cada (10 MB no total)**, além de fragmentação de canais. *(A ficha do Gov.br `[F02]` admite anexação posterior, mas não resolve a exigência de protocolar antes.)*
3. **Análise de mérito e unidades competentes (`N08`):** **Setores de Benefícios das SRTEs** (`Portaria MTE 2.130/2026, art. 28, I–VIII`), **Gerências Regionais (`art. 36`)**, **Agências Regionais — ARTEs (`art. 37`, inclusive inciso XI: cadastrar e analisar recursos, sem estender credenciamento/suporte regional às ARTEs sem delegação)**, autoridade da **SRTE (`art. 38`)** e **SINE** conforme atribuição local `[F17]`.
4. **Prazos de análise e pós-decisão:** a ficha oficial do Gov.br `[F02]` informa estimativa usual de análise em torno de **30 dias** (dependente da notificação), distinta do prazo legal de **até 30 dias pós-instrução** (prorrogável por igual período com motivação expressa — `Lei 9.784/1999, art. 49` `[F22]`). Recurso procedente segue regramento próprio do **`art. 29` da `Res. 957/2022`** `[F15]`.

---

## 5. Taxonomia de Participantes (Por Função) e Handoffs Corrigidos

| Categoria Funcional | Participante | Papel Específico e Limite Normativo | Evidência / Base |
| :--- | :--- | :--- | :--- |
| **Usuário e Origem** | **Trabalhador formal dispensado sem justa causa** | Titular do direito; requer, acompanha, consulta parcelas e apresenta defesa/recurso. | Primária (`F02, F15`) |
| **Usuário e Origem** | **Empregador** | Informa **desligamento (`S-2299`)**, **nova admissão/readmissão (`S-2200`)** ou **reintegração (`S-2298`)** no `eSocial` (`F20`) e emite requerimento no `Empregador Web` (`F16`). | Primária (`F08, F16, F20`) |
| **Canais / Interfaces** | **URA `0800 726 0207` (Caixa)** | Canal de orientação e consulta de parcelas/pagamentos. | Primária (`F01, F04`) |
| **Canais / Interfaces** | **`0800 726 2492` e `ICOM Libras`** | Canais acessíveis publicados pela Caixa (telefonia adaptada e videochamada interpretada). | Primária (`F01, F09`) |
| **Canais / Interfaces** | **Atendimento Humano Caixa** *(condicional)* | **Existência na fila SD pendente de confirmação (`G1–G4`).** | Hipótese (`F04, F06`) |
| **Canais / Interfaces** | **SAC (`0800 726 0101`) e Ouvidoria (`0800 725 7474`)** | **Opções publicadas** de reclamação bancária e última instância interna da Caixa (`N10`). | Primária (`F01, F14`) |
| **Canais / Interfaces** | **Central `158` e Canais Digitais** | Orientação trabalhista do MTE (`158` — `F03`); requerimento/acompanhamento/recurso (`CTPS Digital`, `Emprega Brasil` — `F02`); conta/crédito (`CAIXA Tem` — `F01`). | Primária (`F01–F03`) |
| **Execução e Operação** | **Caixa Econômica Federal** | Agente pagador (`Res. 957, art. 64, § 1º`), executa pagamentos e bloqueio preventivo (`PB 11/2021, 7.1.23`). | Primária (`F04, F15, F19`) |
| **Execução e Operação** | **Dataprev** | Apoio TIC (`Contrato 20/2024`: `SD Transacional` e `Base de Gestão`). | Primária (`F05, F07`) |
| **Execução e Operação** | **MTE (SPT / Departamento de Gestão de Benefícios)** | Gestão central, supervisão e articulação com SINE (`Dec. 12.764/2025`, Anexo I, **arts. 24 e 25**). | Primária (`F17`) |
| **Execução e Operação** | **Setores de Benefícios das SRTEs / GRTEs** | Operação em sistemas oficiais, recursos, apuração, demandas judiciais/controle, capacitação, credenciamento e respostas digitais (`Portaria 2.130/2026`, **arts. 28 e 36**; autoridade SRTE no **art. 38**). | Primária (`F17`) |
| **Execução e Operação** | **ARTEs (Agências Regionais)** | Competências próprias do **art. 37** (inclui **inciso XI**: cadastrar e analisar recursos). **Não** replica automaticamente credenciamento/suporte regional sem delegação (`N08`). | Primária (`F17`) |
| **Execução e Operação** | **SINE / Postos credenciados** | Atendimento e suporte conforme atribuição local/convênio. | Primária (`F02, F17`) |
| **Financiamento e Norma** | **FAT e CODEFAT** | **FAT:** fonte de recursos/custeio. **CODEFAT:** delibera regras (ex.: `Res. 957/2022`). | Primária (`F15`) |
| **Controle e Dados** | **TCU** | Controle externo (`135/2024`, `1.621/2026`). Não gere scripts/monitoria de rotina. | Primária (`F07–F08`) |
| **Controle e Dados** | **DPOs e ANPD** | DPO (`LGPD art. 41`); comunicação de incidente pelo **Controlador** à **ANPD** quando cabível (`art. 48`). | Primária (`F13`) |

### Handoffs Corrigidos (Sentido, Artefato e Status)

| Origem | Destino | Gatilho / Artefato | Meio / Canal | Periodicidade / Modo | Evidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Empregador** | **MTE / Dataprev** | **Desligamento** *(duplicação observada pelo TCU — `N01, N03`)* | `eSocial` (`S-2299`) e `Empregador Web` | Eletrônico (`permanência a confirmar — G6`) | Primária histórica (`F08, F16, F20`) |
| **Empregador** | **MTE / Dataprev** | **Nova admissão (`S-2200`) / Reintegração (`S-2298`) / Retificação** | `eSocial` (`F20`) | Eletrônico *(efeito exato no SD Transacional em `G6`)* | Primária (leiaute `F20`) / Hipótese (efeito SD) |
| **Trabalhador** | **URA `0800 726 0207`** | Dúvida/atraso/bloqueio de parcela | Telefonia 0800 | Síncrona | Primária (`F01`) |
| **URA `0800 726 0207`** | **Humano Caixa** | Falha na retenção *(se existir)* | PABX/ACD/CTI *(hipótese)* | **Não comprovado no ramo SD** (`G1–G2`) | Hipótese (`F04`) |
| **Trabalhador** | **SAC / Ouvidoria Caixa** | Reclamação sobre serviço bancário | **Opções publicadas** (`0800 726 0101` / `0800 725 7474` — `N10`) | Canal independente *(sem presumir transferência ou ligação obrigatória)* | Primária (`F01, F14`) |
| **Caixa (orientação)** | **MTE / Rede** | Pendência de mérito/habilitação | **Orientação institucional** (`F01–F03`; *locução real não observada — `N10`*) | Manual *(via cidadão)* | Primária (regras `F01–F03`) / Hipótese (execução) |
| **MTE** *(norma `art. 65`, apoio Dataprev)* | **Caixa** | Lotes de **DSD** emitidos | Troca eletrônica em lote | **Semanal** (`Res. 957, art. 65`) | Primária normativa (`F15`) |
| **Caixa** | **Dataprev / SEPRT** | **Movimento liquidado** (`PB 11/2021, 7.1.8.17` — `N04`) | Arquivo em lote | **Dias úteis** *(histórico; confirmar `07/2026`)* | Primária histórica (`F04`) |
| **Contratante (MTE)** | **Caixa** | **Retorno sintético** (`PB 11/2021, 7.1.8.18` — `N04`) | Arquivo em lote | **Diariamente** *(histórico; confirmar `07/2026`)* | Primária histórica (`F04`) |
| **Contratante (MTE)** | **Caixa** | **Retorno analítico de rejeições** (`PB 11/2021, 7.1.8.19` — `N04`) | Arquivo em lote | **Seta separada** *(frequência na cláusula; confirmar `07/2026`)* | Primária histórica (`F04`) |
| **MTE ↔ Caixa** *(meio)* | *(Comunicação institucional)* | Demandas / ocorrências via **SIRCA** (`PB 11/2021, 7.1.22` — **meio**, não destinatário) | **SIRCA** | Assíncrona *(uso atual e sucessor em `G5`)* | Primária histórica (`F04`) / Hipótese (atual) |

---

## 6. Taxonomia de Estados, Prazos, Contingência, Judiciais e Códigos

### 6.1. Matriz de Estados e Prazos (`N05`, `N06`, `N07`, `N12`)

| Estado / Ato | Natureza / Fato Gerador | Prazo e Termo Inicial | Remédio / Contingência | Unidade Competente | Evidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Requerimento fora da janela** | Pedido do formal fora do período regulamentar. | **7º ao 120º dia** contado da data subsequente à dispensa (`Res. 957, art. 41` — `N05`). | Análise de exceção / recurso se cabível. | MTE / SRTE | Primária (`F15`) |
| **Exigência / Retificação** | Dado divergente ou pendente de ajuste cadastral. | Conforme notificação/exigência aplicável. | Saneamento ou retificação de evento (`eSocial` / `Empregador Web`). | Empregador / MTE | Primária (`F02, F15`) |
| **Notificação / Ciência** | **Ato de comunicação** (não é estado de indeferimento!). | Marca o início do prazo de defesa/recurso (`Res. 957, arts. 8º, 24, 27, 30`). | Permite manifestação, anuência, defesa ou recurso. | MTE / Dataprev | Primária (`F15`) |
| **Defesa** | Hipótese específica do **`art. 23, § 4º`** (`N05`). | **30 dias** (`Res. 957, art. 24`). | Juntada de documentos/alegações de defesa. | MTE / SRTE | Primária (`F15`) |
| **Indeferimento** | Não atendimento de requisito de elegibilidade (`Res. 957, art. 35`; `Lei 7.998, arts. 3º, 7º, 8º`). | **Recurso em 120 dias** da notificação (`art. 27`, *caput* e `§ 4º`, contagem `art. 30`). | Recurso administrativo (`CTPS Digital`, `Emprega Brasil`, `SRTE/GRTE/ARTE/SINE`). | MTE / SRTE / GRTE / ARTE | Primária (`F02, F15, F17`) |
| **Suspensão** | Ex.: novo vínculo/reemprego (`Res. 957, art. 22`). | Enquanto durar o impedimento *(admite retomada de saldo nos termos legais)*. | Reativação/retomada quando cessar a causa. | MTE / SRTE | Primária (`F15`) |
| **Cancelamento** | Hipóteses próprias da `Res. 957, art. 23` (distintas de suspensão!). | Novo recurso em **30 dias** nas condições do **`art. 28, § 2º`** (quando aplicável). | Defesa/recurso conforme o caso; contagem **`art. 30`**. | MTE / SRTE | Primária (`F15`) |
| **Rejeição de crédito** | Falha ao creditar em conta informada (`N07`). | Conforme ciclo de pagamento/retorno. | **Ordem `art. 20`:** (1) conta informada de titularidade → (2) pesquisa de outra conta / conta digital → (3) outras formas quando impossível creditar. | Caixa | Primária (`F01, F04, F15`) |
| **Bloqueio preventivo de parcela** | Inconsistências de empresa/trabalhador no pagamento (`PB 11/2021, 7.1.23.1–3` — `N12`). | Enquanto não houver ordem de desbloqueio. | **Caixa executa** e reporta motivo/parcelas; **contratante (MTE)** solicita não bloquear ou desbloquear. | Caixa (execução) / MTE (solicitação) | Primária histórica (`F04`) / Hipótese atual (`G5`) |
| **Bloqueio de conta bancária** | Segurança/fraude em conta ou cartão (não equivale a bloqueio da parcela). | Conforme análise de segurança bancária. | Regularização bancária própria na Caixa. | Caixa | Hipótese no ramo SD |
| **Parcela disponível sem saque → Devolução** | Parcela emitida/disponibilizada sem recebimento (`N06`). | **67 dias** da disponibilização para saque (`art. 21`); restituição ao FAT até 1º decêndio do mês subsequente ao vencimento (`art. 65, §§ 1º e 3º`). | **Reemissão** a pedido ou decisão judicial em **até 2 anos da emissão** (`art. 21, § 2º`). | Caixa → FAT / MTE | Primária (`F15`) |
| **Decisão judicial** | **(i)** Concessão/habilitação/pagamento (`Res. 957, art. 7º`); **(ii)** sucessores (`art. 34`); **(iii)** ordem de bloqueio/controversa bancária *(recebimento, instrução, cumprimento, comprovação e ciência detalhados em `G10`)*. | Conforme comando judicial. | Cumprimento administrativo/bancário conforme ofício/sentença. | Judiciário + MTE / Caixa | Primária (`F07, F15`) / Pendente (`G10`) |

### 6.2. Relógios do Benefício e Bifurcação (`N06`)

```text
Dispensa ──(7º ao 120º dia, art. 41)──> Requerimento ──(30 dias, art. 12, I)──> 1ª Parcela Emitida (DSD)
   │                                                                                  │
   └── Parcelas subsequentes: intervalo contado da emissão anterior (art. 12, § ún.) ┘
   │   [Conciliação pendente com texto literal "saque" na FAQ da Caixa — F01 / G5]
   ▼
Disponibilização para Saque / Crédito
   ├── Ramo A (Liquidado): Crédito em conta ou saque efetivado ──> FIM ORDINÁRIO (não devolve!)
   └── Ramo B (Não recebido): 67 dias da disponibilização (art. 21) ──> Fechamento e Devolução ao FAT
                                                                        (1º decêndio mês subseq., art. 65, §§ 1º e 3º)
                                                                        └── Reemissão até 2 anos da emissão (art. 21, § 2º)
   * Ramo especial pós-recurso procedente: cronograma próprio do art. 29 da Res. 957/2022.
```

### 6.3. Códigos Públicos e Inventário de Artefatos do Cidadão (`G10`)

* **Eventos eSocial (`S-1.3`, NT 07/2026 `[F20]`):** `S-2299` (Desligamento), `S-2200` (Admissão/Readmissão), `S-2298` (Reintegração/outro provimento).
* **Chave do requerimento:** Número gerado no **Empregador Web** (`F08` Fig. 1; `F16` manual histórico 2014).
* **Artefatos por estágio:** **Localizáveis publicamente** (figura do requerimento em `F08`, fichas `F02`, manual `F16`); **a observar em teste** (telas atuais CTPS Digital, notificações, recibo de recurso com anexos, comprovante de crédito); **internos** (anexos I, III, IV e V referenciados no `PB 11/2021` sem íntegra no PDF, e tabela `código → estado → locução` — `G5/G10`).

---

## 7. Quadro Normativo, Contratual, Regime de Dados e TCU

### 7.1. Quadro Normativo e Incidência do `Decreto 13.135/2026` (`N11`)

| Ato Normativo | Dispositivo e Aplicação Exata | Fonte |
| :--- | :--- | :--- |
| **Constituição / Lei 7.998/1990** | `CF art. 7º, II`; `Lei 7.998`: elegibilidade/suspensão/cancelamento (`arts. 3º, 7º, 8º`) e pagamento por bancos oficiais/postos credenciados (`art. 15`). | `F15` |
| **Res. CODEFAT 957/2022** *(texto original; ver índice FAT)* | `arts. 7º, 34` (judicial/sucessores); `8º` (notificação/anuência); `12, I e § ún.` (emissão/intervalo); `20` (ordem de contingência); `21 e § 2º` (67 dias / reemissão 2 anos); `22` (suspensão); `23` (cancelamento); `24` (defesa 30d); `27 e § 4º` (recurso 120d); `28, § 2º` (novo recurso 30d); `29` (procedência); `30` (contagem); `35` (elegibilidade formal); `41` (janela 7–120d); `64, § 1º` (Caixa agente pagador); `65, §§ 1º e 3º` (DSD semanal/devolução); `66` (remuneração). *(`Res. 1.031/2025` versa sobre resgatado.)* | `F15` |
| **Decreto 12.764/2025** | Regimental do MTE: Anexo I, **`arts. 24 e 25`** (Secretaria de Proteção ao Trabalhador e **Departamento de Gestão de Benefícios**, supervisão/execução e articulação com SINE). | `F17` |
| **Portaria MTE 2.130/2026** | Regimento Interno das SRTEs (`02/12/2026`): **`arts. 28 e 36`** (Setores de Benefícios SRTE/GRTE); **`art. 37, XI`** (ARTEs: cadastrar/analisar recursos, sem replicar credenciamento); **`art. 38`** (autoridade SRTE). | `F17` |
| **Lei 14.129/2021 / 14.534/2023 / Dec. 9.094/2017 / Dec. 8.373/2014** | Governo Digital (`art. 2º, II`; `art. 3º, IX–XIV` — inciso XIII veda nova prova de fato já comprovado); CPF suficiente (`14.534/2023`); simplificação (`9.094/2017`); eSocial (`8.373/2014`). | `F10` |
| **Lei 13.460/2017** | **`arts. 4º, 5º e 7º`** (Carta de Serviços, etapas, canais, prazos estimados e andamento). *(`art. 10-A` trata de CPF, **não** de prazos de Carta de Serviços.)* | `F10` |
| **Lei 9.784/1999** | **`art. 49`**: decisão em até **30 dias** após o fim da instrução, prorrogáveis por igual período com motivação expressa. | `F22` |
| **Res. CMN 4.860/2020** | Ouvidorias bancárias: demandas não solucionadas pelos canais primários; prazo geral de até **10 dias úteis** (ressalvada prorrogação). | `F14` |
| **LGPD / LC 105/2001 / Dec. 10.046/2019** | `LGPD`: papéis funcionais (`arts. 5º, 6º, 23–26, 37, 39, 41, 48`); `LC 105/2001, art. 1º` (operações financeiras vs. dados administrativos); `Dec. 10.046/2019` interpretado conforme `STF ADI 6.649 / ADPF 695` (finalidade, compatibilidade, necessidade, salvaguardas). **Matriz por operação e dado pendente em `G7`.** | `F13, F21` |

#### Quadro de Incidência Condicional do `Decreto nº 13.135/2026` (DOU 13/10/2026; revoga `Dec. 11.034/2022` — `N11`)

> **Condição prévia (`arts. 1º e 3º`):** as regras abaixo aplicam-se **apenas se e onde a demanda for enquadrada como relação de consumo / SAC**. Não se imputam automaticamente ao `0800 726 0207` (`G9`).

| Dispositivo | Meio / Objeto | Regra Prevista (se enquadrado) |
| :--- | :--- | :--- |
| **`art. 13`** | Canais **eletrônicos** de comunicação | Limite de níveis dos canais eletrônicos *(não é limite automático da árvore DTMF sem checar `art. 3º`)*. |
| **`art. 14, § 1º`** | Atendimento **humano** | Disponibilidade mínima das **8h às 20h, 7 dias por semana**. |
| **`art. 15`** | Acesso humano **telefônico** | Tempos de **20 s** (≥80% das demandas atendidas) e **300 s** (restantes), nas condições do artigo. |
| **`arts. 18–19`** | Registro e rastreabilidade | Histórico, protocolo e retenção de gravações. |
| **`art. 21`** | Resposta à demanda **não urgente** | Prazo geral de **7 dias corridos** *(distinto de tempo de espera em linha)*. |

### 7.2. Comparativo Contratual e Janela de Transição (`N15`)

| Instrumento | Vigência / Corte Documental | Processo / Referência | Escopo Comprovado | Tarifas / Parâmetros | Pendência (`G4/G6`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Contrato 11/2021** (União/ME → MTE – Caixa) + **8º Apost.** | **Histórico:** **`05/04/2021 a 05/04/2026`** *(extrato p. 6 do PDF `F04`)* | `PB 11/2021` (`7.1.8.17–21`, `7.1.22–23`, `18.9–18.13`) | Pagamentos; URA exclusivamente eletrônica (`7.1.8.20`); relatório mensal (`7.1.8.21`); `SIRCA` (`7.1.22`). | Agência `R$ 12,40`; Conta `R$ 1,88`; Canais eletr. `R$ 4,89`; TED `R$ 2,54`; Poupança digital `R$ 2,53`; **URA `R$ 0,53 → R$ 0,71`** (`F18`). | Ato de transição ME→MTE e cobertura da **janela `06/04–15/04/2026`**. |
| **Janela documental aparente** | **`06/04/2026 a 15/04/2026`** | Entre `F04` (fim `05/04`) e `F19` (início `16/04`) | **Nenhuma prova de interrupção ou execução sem cobertura.** | — | Solicitar prorrogação/continuidade/base jurídica (`G4`). |
| **Contrato 07/2026** (MTE – Caixa) | **Vigente:** **`16/04/2026 a 16/04/2031`** (`F19`) | Proc. `19965.202436/2025-28` | Operacionalização de pagamentos. Valor global estimado: `R$ 383.325.207,75`. | **Não confirmados** nos registros acessíveis. | Íntegra, TR, anexos, tabela, SLA, LGPD (`G4`). |
| **Contrato 20/2024** (MTE – Dataprev) | **Vigente:** **`06/09/2024 a 06/09/2027`** (`F05`) | Proc. `19958.203556/2024-51` *(cadastro lista renegociação e supressão)* | Escopo amplo TIC (`SD Transacional` e `Base de Gestão`). | Parâmetros contratuais (`CAT02`, disponibilidade `98%`, limiar de `2 h` para glosa ≠ prazo ao cidadão). | Cotejo dos termos de renegociação/supressão e glosas (`G6`). |
| **Contrato 6059/2021** (Caixa – Plansul) | **Amplo multissítio** (`2º` em 2022; `10º` em 2024; pista **19º aditivo 20/07/2026** — `F06`) | Pregão `130/5688-2021`; Proc. `5688.01.0416.0/2021` | Telesserviços gerais à Caixa. | Não comprova fila SD nem metas em dez./2026. | Lote/site, carteira SD, vigência e aditivo 19º (`G3–G4`). |

---

## 8. Fail Points, Evidências Quantitativas e Métricas (`N01`, `N03`, `N09`, `N13`)

### 8.1. Catálogo Final de Fail Points

* **`FP-01a` (Dupla entrada de desligamento — `N01, N03`):** `[Observado pelo TCU — reunião 12/09/2025, AC-1621-24/26-P, 2.1.1 e 9.1; permanência em dez./2026 a confirmar em G6]` empregador obrigado a informar desligamento (`S-2299`) no `eSocial` e no `Empregador Web`.
* **`FP-01b` (Dependência do número do requerimento):** `[Observado pelo TCU — F08 Fig. 1; permanência a confirmar em G10]` trabalhador depende da chave emitida pelo empregador.
* **`FP-01c` (Latência de eventos — `N03`):** `[Observado pelo TCU — permanência a confirmar em G6]` atraso no processamento de eventos (ex.: **nova admissão `S-2200`**, distinta de **reintegração `S-2298`** e **desligamento `S-2299`**).
* **`FP-01d` (Status exibido vs. crédito):** `[Observado pelo TCU no digital; causalidade técnica não atribuída à Caixa sem prova — G5/G6]`.
* **`FP-02` (Acessibilidade — canais separados):** `[Primária: existência F01, F09; Hipótese: equivalência funcional — G3]`.
* **`FP-03` (Navegação URA):** `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO — G1]`.
* **`FP-04` (Identificação/prova/autenticação):** `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO — G1/G2]`.
* **`FP-05a` (Opacidade eventual da locução da URA):** `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO — G1/G5]`.
* **`FP-05b` (Fricções digitais do MTE — `N01, N09`):** `[Observado pelo TCU — AC-1621-24/26-P, seção 2, apêndice C figs. 11–12 e itens 9.2.1–3, 9.2.7; permanência em dez./2026 a confirmar em G10]` motivos agrupados, orientação insuficiente, fragmentação, **obrigação de protocolar antes de permitir a juntada completa**, **500 caracteres**, **até 10 arquivos de 1 MB (10 MB no total)** e demora de análise.
* **`FP-06` (Fila/indisponibilidade humana — condicional):** `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO — G1/G2/G3]`.
* **`FP-07a` (*Once-only* — desligamento duplicado):** `[Observado pelo TCU — itens 2.1.1 e 9.1, determinação 180 dias; sem afirmar vencimento sem data de ciência — G6]`.
* **`FP-07b` (Repetição de dados no telefone — condicional):** `[HIPÓTESE — causas concorrentes em G2]`.
* **`FP-07c` (Espera em mudo / *hold* — condicional):** `[HIPÓTESE — G2]`.
* **`FP-08` (Risco de *ping-pong*):** `[Primária: competências divididas F01–F03; Hipótese: circularidade e perda de contexto — G8]`.

### 8.2. Evidências Quantitativas e Delimitação de Busca (`N13`)

Na busca documental realizada até **23/12/2026** (portais Caixa, MTE, Gov.br, PDET, TCU e PNCP), **não foram localizados** relatórios abertos desagregados da fila de Seguro-Desemprego no `0800 726 0207` nem séries públicas abertas da Central `158` — o que **não** prova inexistência universal de relatórios em outras bases.

| Fonte / Recorte | O que Mede | Dados / Estado Documentado | Limite de Comparabilidade |
| :--- | :--- | :--- | :--- |
| **PDET (`F23`)** | Benefício (requerentes, segurados, parcelas) | Índice e ficha oficial acessíveis (`G8` se extrair séries). | **Não** mede chamadas do `158` nem da URA Caixa. |
| **Recursos MTE (`F08`, §152)** | Duração da análise de recursos em **2025** | **113.809 / 479.226 (24%, arred.) > 30 dias**; **SP: 51%**. | Indicador de duração: **não prova isoladamente violação do `art. 49` da `Lei 9.784`** em cada instrução nem mede espera/recontato no `0800`. |
| **Central `158` (`F08`, item `9.2.6`)** | Prazos e medição da Central `158` e canais do MTE | TCU recomendou estabelecer prazos/medição (`9.2.6`). **Série pública aberta não localizada** nesta busca. | Recorte distinto da URA Caixa (`G8`). |
| **URA `0800 726 0207` (`F04`, `7.1.8.21`)** | Relatório mensal histórico de chamadas | Previsto no contrato histórico `11/2021`; **equivalente no `07/2026` a confirmar (`G4/G8`)**. | **Sem dados abertos localizados.** |

**Protocolo de Métricas para `G8`:** unidades distintas (`tentativa → chamada → atendimento → episódio pseudonimizado por motivo`); desfechos separados (**saída pré-fila | abandono em fila | queda técnica | encerramento automático | contenção URA | sucesso de consulta | encaminhamento correto | decisão executada**); **FCR** sobre episódios elegíveis com coorte, denominador, horizonte e confirmação de solução; **failure demand** validado por amostra (não CPF repetido); **ping-pong** rastreado pelo mesmo motivo com retorno injustificado e perda de contexto.

---

## 9. As 10 Portas de Fechamento (`G1–G10`) — Insumo Direto para `/grill-me` (Parte C)

> **Princípio `N14`:** todos os pedidos abaixo buscam **o instrumento vigente e o que de fato existir** (sem presumir que o `Contrato 07/2026` repete itens, relatórios ou `SIRCA` do `11/2021`). Se inexistir cláusula/item, solicita-se resposta oficial indicando o instrumento aplicável ou a inexistência.

| Porta | Escopo (LACs) | Meio de Verificação | Evidência Mínima para Fechar |
| :--- | :--- | :--- | :--- |
| **`G1`** | Rota pública e retorno da URA (`LAC-01/05`) | Teste de chamada (dia útil, fora de grade, sáb./dom., feriado; consulta geral, erro, silêncio, voz se houver) + LAI | Data/hora (Brasília), teclas/opções, locução transcrita sem dados pessoais, estado, alternativa e desfecho. |
| **`G2`** | Identidade, fila humana e *once-only* (`LAC-01/02/07`) | Chamada (se houver transbordo) + LAI (diagrama, perfis, tela mascarada) | Campos coletados/validados/transferidos/reexigidos, motivo formal, *fallback*, acessibilidade e *hold* separado. |
| **`G3`** | Suporte e acessibilidade (`LAC-07/11`) | LAI (contratos voz/Libras, lote/site, *scripts*, mudança/incidentes) + teste `0800 726 2492` / `ICOM` | Matriz por canal (horário, idioma, autonomia, consulta, autenticação, protocolo, encaminhamento) e dono da locução. |
| **`G4`** | Contrato `07/2026` e transição (`LAC-04/07`) | PNCP / LAI (Proc. `19965.202436/2025-28` + transição **`06/04–15/04/2026`** + `19º aditivo 6059/2021`) | Instrumento assinado, TR, anexos, tabela de itens/unidades, SLA vigente (ou resposta de inexistência) e continuidade ME→MTE. |
| **`G5`** | Pagamento, conciliação, `SIRCA` e locuções (`LAC-05/10`) | LAI (MTE/Caixa/Dataprev) | Leiautes vigentes, origens/destinos, agendas, rejeições, contingência, ferramenta de demandas atual (ou sucessora do `SIRCA`), 3 casos anonimizados (crédito, recusa, devolução). |
| **`G6`** | Integração e item `9.1` do TCU (`LAC-08/09`) | TCU / LAI (MTE/Dataprev) | Data de ciência do `AC-1621-24/26-P`, implantação/monitoramento, captura de `S-2299`/`S-2200`/`S-2298`, aditivos e glosas `20/2024`. |
| **`G7`** | Governança de dados (`LAC-02/06`) | LAI (MTE/Caixa/Dataprev) | Instrumentos de compartilhamento e matriz por finalidade/dado (bancário vs. administrativo, titular/procurador, base, retenção, acesso, incidentes). |
| **`G8`** | Métricas, recontato, ciclo e `158` (`LAC-03`) | LAI (Caixa/MTE) | Relatórios vigentes (12 meses, se existentes) + série separada do `158`, dicionário, denominadores, amostra de *failure demand* e *ping-pong*. |
| **`G9`** | SAC, Ouvidoria e transferência (`LAC-12`) | LAI / Consulta normativa | Matriz `canal × demanda × dispositivo (Dec. 13.135 / Res. 4.860) × prazo × protocolo`, histórico/gravações e tempos telefônicos. |
| **`G10`** | Evidências do cidadão e rito MTE (`LAC-09`) | Coleta pública / teste em ambiente autorizado / LAI | Capturas datadas (requerimento, notificação, recurso, anexos, decisão, judicial), conferência dos 500 caracteres / 1 MB / 10 arquivos / ordem de juntada. |

---

## 10. Tabela Obrigatória de Deltas `v2 → v3` (Falhas `N01–N16` e 31 Achados Parciais)

### 10.1. As 16 Falhas Transversais e Regressões (`N01` a `N16`)

| ID | Gatilho na `audit_v2` | Alteração Realizada na `v3` (ou Motivo de Permanecer em Aberto) | Fonte / Porta |
| :---: | :--- | :--- | :--- |
| **`N01`** | `Gatilho: audit_v2 N01` (temporalidade dos achados do TCU revertida) | Todos os achados do `AC-1621-24/26-P` foram ancorados temporalmente (reunião **12/09/2025**, §`2.1.1`) como *"observado pelo TCU; permanência em dez./2026 a confirmar"*, sem afirmar vencimento dos 180 dias sem data de ciência. | `F08` · **`G6`** |
| **`N02`** | `Gatilho: audit_v2 N02` (etiqueta documental em implementação inferida) | Reescrita a matriz **§4.1 célula a célula**, separando `[Norma]`, `[Observado TCU]`, `[Contrato histórico/TIC]`, `[Público]` e `[Hipótese]`. | `F04, F05, F15` · **`G3, G5, G6`** |
| **`N03`** | `Gatilho: audit_v2 N03` (readmissão confundida com reintegração) | Separados **`S-2299`** (desligamento), **`S-2200`** (nova admissão/readmissão) e **`S-2298`** (reintegração) em §1, §3/E1, §4.1/E1, §5, §6.3 e `FP-01c`. Duplicação TCU restrita ao desligamento. | `F08, F20` · **`G6`** |
| **`N04`** | `Gatilho: audit_v2 N04` (sentido invertido de retornos históricos) | Quebrado em **3 setas independentes** em §4.2.A e §5: `7.1.8.17` (`Caixa → Dataprev/SEPRT`, dias úteis), `7.1.8.18` (`contratante → Caixa`, diariamente) e `7.1.8.19` (`contratante → Caixa`, seta separada). | `F04` (p. 11) · **`G5`** |
| **`N05`** | `Gatilho: audit_v2 N05` (prazos/classificações aplicados ao estado errado) | Separados em §4.2.B, §6.1 e §7.1: exigência, notificação (comunicação!), defesa (**30d, `art. 24`**), indeferimento, suspensão (`art. 22`), cancelamento (`art. 23`), recurso (**120d, `art. 27`**), novo recurso (**30d, `art. 28, § 2º`**), contagem (`art. 30`), elegibilidade (`art. 35`) e janela formal (**7–120d, `art. 41`**). | `F02, F15` · **`G10`** |
| **`N06`** | `Gatilho: audit_v2 N06` (devolução após crédito e prazos confundidos) | Refeito o fluxo de relógios em **§4.2.A e §6.2**: devolução apenas no ramo *não recebido* (67 dias da disponibilização, `art. 21`; 1º decêndio, `art. 65, §§ 1º e 3º`), separados de liquidação, `art. 12, I e § ún.`, reemissão em 2 anos (`art. 21, § 2º`), `art. 29` e confronto com FAQ Caixa. | `F01, F15` · **`G5`** |
| **`N07`** | `Gatilho: audit_v2 N07` (contingência bancária achatada) | Ordenada segundo o **`art. 20`** da `Res. 957` em §4.2.A e §6.1 (conta informada → pesquisa/conta digital → outras formas quando impossível creditar), retirando TED como alternativa geral. | `F01, F04, F15` · **`G5`** |
| **`N08`** | `Gatilho: audit_v2 N08` (ARTEs com atribuições de outros setores) | Desdobradas em linhas próprias em §5 e §7.1: Setores de Benefícios (**`arts. 28 e 36`**), ARTEs (**`art. 37, XI`**, sem replicar credenciamento), autoridade SRTE (**`art. 38`**) e SINE. | `F17` · **`G10`** |
| **`N09`** | `Gatilho: audit_v2 N09` (sequência de juntada invertida) | Corrigido em §4.2.B e `FP-05b`: **obrigação de protocolar antes de permitir a juntada completa**; limites **500 caracteres / até 10 arquivos de 1 MB (10 MB total)** (`apêndice C figs. 11–12`, `9.2.2`), contrastado com a ficha `F02`. | `F02, F08` · **`G10`** |
| **`N10`** | `Gatilho: audit_v2 N10` (canal publicado convertido em ligação obrigatória) | Substituído por **`"opções publicadas"`** em §3/E8, §4.1/E8 e §5; orientação institucional separada de locução/*handoff* executado. | `F01–F03, F12, F14` · **`G1, G9`** |
| **`N11`** | `Gatilho: audit_v2 N11` (SAC sem distinguir modalidade e objeto do prazo) | Adicionado quadro específico em §7.1 para **`Dec. 13.135/2026`** (`art. 13` eletrônicos; `art. 14, § 1º` 8h–20h/7d; `art. 15` 20s/300s telefônico; `arts. 18–19` protocolo/histórico/gravações; `art. 21` 7 dias corridos), condicionado aos `arts. 1º e 3º`. | `F12, F14` · **`G9`** |
| **`N12`** | `Gatilho: audit_v2 N12` (bloqueio preventivo atribuído ao MTE na execução) | Corrigido em §4.2.A e §6.1: **Caixa executa** e reporta motivo/parcelas; **contratante (MTE)** solicita não bloquear ou desbloquear (`PB 11/2021, 7.1.23.1–3`). | `F04, F19` · **`G5`** |
| **`N13`** | `Gatilho: audit_v2 N13` (negativa universal de painéis e `158` ausente) | Substituída em §8.2 por delimitação de busca até 23/12/2026 + linha própria da **Central `158`** (`item 9.2.6` do TCU) + ressalva de que **24%** é indicador de duração, não prova isolada de violação do `art. 49`. | `F04, F08, F22, F23` · **`G8`** |
| **`N14`** | `Gatilho: audit_v2 N14` (LAI presumindo que `07/2026` repete `11/2021`) | Reescrita §9 (`G1–G10`) com princípio explícito de pedir *"o instrumento vigente e o que de fato existir"* (ou resposta oficial de inexistência). | `F04, F19` · **`G3–G5, G8`** |
| **`N15`** | `Gatilho: audit_v2 N15` (janela de transição `06/04–15/04/2026` omitida) | Registrada em §1 e §7.2 a vigência original do `11/2021` (**`05/04/2021–05/04/2026`**) e a **janela documental aparente de `06/04 a 15/04/2026`** antes do `07/2026` (`16/04/2026`). | `F04, F18, F19` · **`G4`** |
| **`N16`** | `Gatilho: audit_v2 N16` (fontes de localização vs. íntegra) | Reescrita **§11** conforme §4 da `audit_v2`: separando fontes diretas lidas, páginas dinâmicas/indexadas (**`AC-1621-24/26-P`**), **anexos referenciados sem íntegra localizada** (`F04`, `F19`), `F11`/`F14`/`F21` e `Res. 957` original vs. alterações. | `F01–F23` · **`G4–G6`** |

### 10.2. Os 31 Achados Classificados como **Parciais** na `audit_v2`

| Achado | Gatilho na `audit_v2` | Alteração Realizada na `v3` (ou Motivo de Permanecer em Aberto) | Fonte / Porta |
| :---: | :--- | :--- | :--- |
| **6** | `Gatilho: audit_v2 Achado 6` (`N01, N02, N16`) | Trilha de consulta registrada (§2 e §11); matriz §4.1 desagregada célula a célula. | `F04, F07, F08` · `G3, G5, G6` |
| **13** | `Gatilho: audit_v2 Achado 13` (validação audível presumida) | E4 (§3 e §4.1) reescrita sem presumir coleta/validação universal; separados identificação, prova e autenticação. | `F10` · `G1–G2` |
| **21** | `Gatilho: audit_v2 Achado 21` (protocolo FCR e desfecho encaminhamento) | §8.2 inclui **encaminhamento correto** como desfecho próprio e protocolo FCR (coorte, denominador, horizonte, confirmação). | — · `G8` |
| **22** | `Gatilho: audit_v2 Achado 22` (`N10`: nova ligação obrigatória) | Substituído por **opções publicadas** em §3/E8, §4.1/E8 e §5; prazos e canais alternativos remetidos a `G9`. | `F01, F12, F14` · `G9` |
| **24** | `Gatilho: audit_v2 Achado 24` (artefatos sem âncoras/separação) | §6.3 separa artefatos públicos localizáveis, a observar em teste e internos; amostras datadas pendentes. | `F02, F08, F16` · `G10` |
| **25** | `Gatilho: audit_v2 Achado 25` (`N04`: sentido dos retornos) | Setas corrigidas (`7.1.8.17` vs. `7.1.8.18–19`) em §4.2.A e §5; vínculo envio→publicação em `G5`. | `F04, F15` · `G5` |
| **26** | `Gatilho: audit_v2 Achado 26` (`N02–N04`: cadeia documental em bloco) | Etiquetas separadas célula a célula em §4.1/E1 e §4.2.A; chaves/interfaces vigentes pendentes em `G5–G6`. | `F04, F05, F15` · `G5–G6` |
| **27** | `Gatilho: audit_v2 Achado 27` (`SIRCA` como destinatário) | `SIRCA` reposicionado como **meio** histórico (`7.1.22`) em §5; sucessor, tipologias e SLA em `G5`. | `F04` · `G5` |
| **28** | `Gatilho: audit_v2 Achado 28` (`N08`: ARTEs com bloco único) | Separadas SRTEs/GRTEs (`arts. 28, 36`), ARTEs (`art. 37, XI`), SRTE (`art. 38`) e SINE em §5. | `F17` · `G10` |
| **32** | `Gatilho: audit_v2 Achado 32` (`N15`: vigência e transição `11/2021`) | Incluída vigência **`05/04/2021–05/04/2026`**, janela **`06/04–15/04/2026`** e data de corte em §7.2. | `F04, F18, F19` · `G4` |
| **33** | `Gatilho: audit_v2 Achado 33` (renegociação/supressão `20/2024`) | §7.2 registra que `CAT02`/2h é limiar de glosa (≠ prazo ao cidadão) e menciona renegociação/supressão do cadastro `2024`. | `F05` · `G6` |
| **35** | `Gatilho: audit_v2 Achado 35` (`N05–N07`: estados misturados) | §6.1 separa exigência, notificação, defesa, indeferimento, suspensão, cancelamento, rejeição, bloqueio e devolução. | `F01, F04, F15` · `G5, G10` |
| **37** | `Gatilho: audit_v2 Achado 37` (`N07`: ordem `art. 20`) | Contingência reordenada conforme `art. 20` da `Res. 957` em §4.2.A e §6.1. | `F01, F04, F15` · `G5` |
| **38** | `Gatilho: audit_v2 Achado 38` (`N03, N05`: readmissão/arts.) | Readmissão (`S-2200`) separada de reintegração (`S-2298`); `arts. 22, 23, 37, 41` aplicados em suas funções. | `F15, F20` · `G6, G10` |
| **39** | `Gatilho: audit_v2 Achado 39` (tipologia judicial sem donos) | §6.1 distingue concessão (`art. 7º`), sucessores (`art. 34`) e bloqueio/controvérsia; fluxo detalhado de cumprimento em `G10`. | `F07, F15` · `G10` |
| **41** | `Gatilho: audit_v2 Achado 41` (`N05`: `arts. 22–24` e `35, 41`) | §7.1 corrige `arts. 22` (suspensão), `23` (cancelamento), `24` (defesa 30d), `35` (elegibilidade formal) e `41` (janela 7–120d). | `F15` · `G10` |
| **43** | `Gatilho: audit_v2 Achado 43` (dispositivos `Dec. 12.764`) | §1, §4.1/E1, §5 e §7.1 citam **Anexo I, `arts. 24 e 25`** (Departamento de Gestão de Benefícios). | `F17` · — |
| **46** | `Gatilho: audit_v2 Achado 46` (`Dec. 10.046` por operação) | §7.1 mantém ressalva `ADI 6.649/ADPF 695`; aplicabilidade e instrumento por entidade/operação em **`G7`**. | `F13, F21` · `G7` |
| **50** | `Gatilho: audit_v2 Achado 50` (matriz bancário vs. administrativo) | §7.1 separa escopo da `LC 105/2001` e remete matriz `dado × canal × titular/procurador` a **`G2/G7`**. | `F13` · `G2, G7` |
| **51** | `Gatilho: audit_v2 Achado 51` (`art. 10-A` incorreto) | Corrigido em §7.1 (`arts. 4º, 5º e 7º`; removido `10-A` como fonte de prazo). Confronto de fichas em `G9–G10`. | `F02, F10, F22` · `G9–G10` |
| **52** | `Gatilho: audit_v2 Achado 52` (`N01, N16`: TCU em presente) | §7.3/§8.1 marcam estado como observado pelo TCU e código `AC-1621-24/26-P`; monitoramento em `G6/G10`. | `F07, F08` · `G6, G10` |
| **53** | `Gatilho: audit_v2 Achado 53` (`N01–N03`: `FP-01c/d`) | `FP-01c` corrigido (`S-2200` vs. `S-2298`) e `FP-01d` sem atribuição causal exclusiva à Caixa sem prova. | `F08, F20` · `G5–G6` |
| **54** | `Gatilho: audit_v2 Achado 54` (`FP-07a` sem data de observação) | `FP-07a` ancorado no `AC-1621-24/26-P` (12/09/2025, permanência a confirmar); reapresentação no recurso/saneamento incluída em `G7`. | `F08, F10` · `G6–G7` |
| **55** | `Gatilho: audit_v2 Achado 55` (`N05, N07–N08`: rito pós-encaminhamento) | §4.2.B e §6.1 detalham defesa (30d), novo recurso (`art. 28, § 2º`), unidade competente e `art. 29`. | `F02, F15, F17` · `G10` |
| **56** | `Gatilho: audit_v2 Achado 56` (`N01, N09`: ordem de juntada) | `FP-05b` corrigido: protocolar **antes** de juntar tudo; limites `10 arquivos / 1 MB / 10 MB`; estado atual em `G10`. | `F02, F08` · `G10` |
| **57** | `Gatilho: audit_v2 Achado 57` (`N06`: seta devolução e FAQ) | §6.2 separa liquidação vs. devolução (67d), `art. 12`, `art. 21, § 2º` e confronto literal com FAQ Caixa (`G5`). | `F01, F15` · `G5` |
| **58** | `Gatilho: audit_v2 Achado 58` (`N04`: entradas/saídas/erros) | §4.2.A separa as 3 direções históricas e remete validação completa de aceites/erros/reflexo na URA a `G5`. | `F04, F05, F15` · `G5` |
| **59** | `Gatilho: audit_v2 Achado 59` (`N02`: dono/mudança/incidentes) | §4.1/E3–E5 explicita como pendentes dono, versionamento, mudança e incidentes da locução (`G3/G8`); `9.2.4–9.2.8` mantidos como recomendações ao MTE. | `F04, F05, F08` · `G3, G8` |
| **60** | `Gatilho: audit_v2 Achado 60` (`N13`: negativa universal + `158`) | §8.2 delimita busca, separa linha da Central `158` (`9.2.6`) e ressalva os 24% >30d. | `F04, F08, F23` · `G8` |
| **62** | `Gatilho: audit_v2 Achado 62` (`G2`: acessibilidade no handoff) | `G2` exige evidência combinada de prompt, tela mascarada, justificativa e opções acessíveis no *handoff*. | `F12, F13` · `G2` |
| **63** | `Gatilho: audit_v2 Achado 63` (`N14`: LAI presumindo `07/2026 = 11/2021`) | §9 reescrita com princípio não presuntivo (`G3–G5, G8`), incluindo incidentes, sucessor do `SIRCA` e fiscalização. | `F04–F06, F08, F19` · `G3–G5, G8` |

---

## 11. Referências Bibliográficas e Status de Verificação de Links (`N16`)

Conforme a conferência da §4 da `audit_v2`, as fontes abaixo distinguem **(a) leitura direta confirmada**, **(b) página dinâmica/indexada** e **(c) anexos/íntegras não localizadas**.

### 11.1. Fontes Primárias e Oficiais (`F01–F23`)

| ID | Fonte e URL | Status de Conferência (`audit_v2`, §4) |
| :--- | :--- | :--- |
| **F01** | Caixa — [Seguro-Desemprego](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx) · [FAQ](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx) · [Atendimento](https://www.caixa.gov.br/atendimento/Paginas/default.aspx?tipo=4&uf=DF) · [SIC](https://www.caixa.gov.br/acesso-a-informacao/Paginas/sic.aspx) | **Indexada** (leitor direto não retornou; indexação oficial confirmou FAQ/Atendimento, inclusive redação com "saque"). |
| **F02** | Gov.br — [Solicitar SD](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego) · [Cadastrar recurso](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego) | **Leitura direta confirmada** (ficha de recurso traz estimativa usual de ~30 dias após notificação). |
| **F03** | MTE — [Central Alô Trabalho 158](https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2023/marco/central-alo-trabalho-158) | **Leitura direta confirmada**. |
| **F04** | MTE — [Contrato 11/2021, extrato e PB](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/11_2021.pdf) | **Leitura direta confirmada** (extrato p. 6: `05/04/2021–05/04/2026`; PB p. 11: `7.1.8.17–19`). **Anexos I, III, IV e V referenciados — íntegra não localizada no PDF.** |
| **F05** | MTE — [Contratos 2024 (índice/alterações)](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/2024) · [PDF 20/2024](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf) | **Índice lido** (com renegociação e supressão); PDF integral falhou na abertura direta (cópia indexada disponível). |
| **F06** | DOU — [2º aditivo](https://pesquisa.in.gov.br/imprensa/servlet/INPDFViewer?captchafield=firstAccess&data=04%2F05%2F2022&jornal=530&pagina=38#page=1) · [10º aditivo](https://pesquisa.in.gov.br/imprensa/servlet/INPDFViewer?captchafield=firstAccess&data=13%2F08%2F2024&jornal=530&pagina=97#page=1) · [pista: 19º aditivo, espelho DOU 20/07/2026](https://juridicoempauta.com.br/materia/1241797-extratos-de-termos-aditivos-centralizadora-nacional-gestao-formal) | **Indexação pública** (PDFs DOU não abriram diretamente no leitor; pista do 19º aditivo a confrontar com o original — `G4`). |
| **F07** | TCU — [Acórdão 135/2024–Plenário](https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/135/2024/Plen%C3%A1rio) · [Acórdão 1.606/2023–Plenário](https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/1606/2023/Plen%C3%A1rio) | **Página dinâmica / pesquisa** (`TC 013.702/2019-0`, pagamentos jan./2018–jun./2022). |
| **F08** | TCU — Código **`AC-1621-24/26-P`** · [Pesquisa](https://pesquisa.apps.tcu.gov.br/documento/acordao-completo/%2A/NUMACORDAO%253A1621%2520ANOACORDAO%253A2026/DTRELEVANCIA%2520desc%252C%2520NUMACORDAOINT%2520desc/0) · [Notícia oficial](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais) | **Pesquisa dinâmica + conteúdo indexado + notícia oficial lida** (seção 2, reunião 12/09/2025, §152, Fig. 1, apêndice C figs. 11–12, itens `9.1–9.5`). |
| **F09** | Caixa — [Atendimento em Libras (ICOM)](https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx) | **Indexada** (abertura direta não retornada; equivalência pendente em `G3`). |
| **F10** | Planalto — [Lei 14.129/2021](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14129.htm) · [Lei 13.460/2017](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm) · [Lei 14.534/2023](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2023/lei/l14534.htm) · [Dec. 9.094/2017](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/decreto/d9094.htm) · [Dec. 8.373/2014](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/decreto/d8373.htm) | **Leitura direta confirmada**. |
| **F11** | [Inventário público de sistemas da Caixa, p. 78](https://www.rj.gov.br/proderj/sites/default/files/arquivos-andamento/CONTRATOS_PART2_VERT.pdf#page=78) | **Não abriu diretamente nesta rodada** (confirma apenas denominação histórica `SISDE`; não sustenta uso atual no `0800`). |
| **F12** | Planalto — [Decreto 13.135/2026](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/decreto/d13135.htm) | **Leitura direta confirmada** (`arts. 1º, 3º, 13–15, 18–25`). |
| **F13** | Planalto — [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) · [LC 105/2001](https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp105.htm) | **Leitura direta confirmada**. |
| **F14** | BCB — [Resolução CMN 4.860/2020](https://bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=4860&tipo=RESOLU%C3%87%C3%83O+CMN) | **Página dinâmica no BCB** (referenciar texto compilado e dispositivos). |
| **F15** | [Lei 7.998/1990](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm) · [Res. CODEFAT 957/2022 (texto original)](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf) · [Índice FAT](https://portalfat.mte.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/) | **Leitura direta confirmada**. *Texto da Res. 957 é o **original**; alterações devem ser verificadas no índice oficial.* |
| **F16** | MTE — [Empregador Web](https://sd.maisemprego.trabalho.gov.br/) · [Manual histórico (2014)](https://portalfat.mte.gov.br/wp-content/uploads/2016/03/Manual_usuario_empregador_web_versao_2014.pdf) | **Manual lido**; portal redirecionou para aplicação autenticada. |
| **F17** | [Decreto 12.764/2025](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/decreto/d12764.htm) · [Portaria MTE 2.130/2026](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/institucional/regimento-interno/portaria-mte-no-2-130-de-2-de-dezembro-de-2026_regimento-interno-das-srtes.pdf) | **Leitura direta confirmada** (`arts. 24–25` do Dec.; `arts. 28, 36, 37 XI, 38` da Portaria). |
| **F18** | MTE — [8º apostilamento ao Contrato 11/2021](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/8Termo_de_Apostilamento.pdf) | **Leitura direta confirmada** (tabela de tarifas históricas). |
| **F19** | MTE — [Contratos 2026](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/2026-1) · PNCP [contratação](https://pncp.gov.br/app/editais/23612685000122/2026/7) · [contrato](https://pncp.gov.br/app/contratos/23612685000122/2026/12) | **Cadastro MTE lido**. **Íntegra do contrato, TR e anexos não localizados/não validados** no PNCP (`G4`). |
| **F20** | eSocial — [Leiautes S-1.3, NT 07/2026](https://www.gov.br/esocial/pt-br/documentacao-tecnica/leiautes-esocial-versao-s-1-3-nt-07-2026-rev-20-10-2026) | **Leitura direta confirmada** (`S-2299`, `S-2200`, `S-2298`). |
| **F21** | [Decreto 10.046/2019](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2019/decreto/d10046.htm) · STF [ADI 6.649](https://portal.stf.jus.br/processos/listarProcessos.asp?classe=ADI&numeroProcesso=6649) | `Dec. 10.046` lido; página dinâmica do STF não retornou texto diretamente (julgado com `ADPF 695`). |
| **F22** | Planalto — [Lei 9.784/1999](https://www.planalto.gov.br/ccivil_03/leis/l9784.htm) (`art. 49`) | **Leitura direta confirmada**. |
| **F23** | MTE — [PDET](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/seguro-desemprego) · [Ficha oficial](https://www.gov.br/pt-br/servicos/acessar-estatisticas-do-seguro-desemprego) | **Leitura direta confirmada** (estatísticas do benefício, não do `158` nem da URA). |

### 11.2. Referencial Metodológico (`[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`)

* **SHOSTACK, G. L.** (1984). Designing Services That Deliver. *Harvard Business Review*, 62(1), 133–139.
* **BITNER, M. J.; OSTROM, A. L.; MORGAN, F. N.** (2008). Service Blueprinting: A Practical Technique for Service Innovation. *California Management Review*, 50(3), 66–94.
