# Parte D — Diagrama da Jornada AS-IS (Mermaid)

- **Serviço:** Atendimento ao Seguro-Desemprego pela URA da Caixa (`0800 726 0207` — trabalhador formal dispensado sem justa causa)
- **Base:** [C_blueprint_asis.md](C_blueprint_asis.md) e decisões da sessão `/grill-me` ([C_grill_transcript.md](C_grill_transcript.md), Rodada 7: dois diagramas Mermaid separados — `flowchart LR` + `sequenceDiagram`)
- **Legenda visual:** setas sólidas (`-->`) representam fluxos/handoffs principais; setas tracejadas (`-.->`) representam dependências ocultas, verificações ou *fail points* (`FP-01` a `FP-08`). Nós com `[CONDICIONAL]` indicam operação não confirmada publicamente (`G1–G4`).

---

## 1. Fluxograma da Jornada `E1–E8` e *Fail Points* (`flowchart LR`)

```mermaid
flowchart LR
  subgraph CIDADAO["Camada: Cidadão / Frontstage Perceptual (E1–E8)"]
    E1["E1. Gatilho pré-chamada\n(CTPS Digital / Emprega Brasil / CAIXA Tem)"]
    E2["E2. Descoberta e discagem\n(0800 726 0207)"]
    E2A["Acessibilidade\n(0800 726 2492 / ICOM Libras)"]
    E3["E3. Navegação na URA\n(DTMF / voz)"]
    E4["E4. Identificação / autenticação\n(CPF / dados do ramo)"]
    E5["E5. Resposta automatizada\n(status de parcelas/pagamentos)"]
    E6["E6. Transbordo e fila humana\n[CONDICIONAL / EM ABERTO]"]
    E7["E7. Atendente humano Caixa\n[CONDICIONAL / EM ABERTO]"]
    E8A(["E8a. Consulta concluída"])
    E8B["E8b. Reclamação bancária\n(SAC 0800 726 0101 / Ouvidoria 0800 725 7474)"]
    E8C["E8c. Trilha MTE\n(158 / CTPS Digital / SINE / SRTE / ARTE)"]
  end

  subgraph FAILPOINTS["Principais Fail Points (Observados vs. Hipóteses)"]
    FP01["FP-01a/b/c [OBSERVADO TCU - confirmar dez/2026]\nDupla submissão S-2299 + Empregador Web;\nmensagens agrupadas; atraso S-2200/S-2298"]
    FP02["FP-02 [HIPÓTESE G3]\nEquivalência/autonomia acessível"]
    FP03["FP-03 [HIPÓTESE G1]\nÁrvore extensa / timeout"]
    FP04["FP-04 [HIPÓTESE G1-G2]\nBarreira de autenticação / fallback"]
    FP05["FP-05a [HIPÓTESE G1/G5]\nLocução genérica / sem comprovante"]
    FP05B["FP-05b [OBSERVADO TCU - G10]\nJuntada só após protocolar no digital"]
    FP06["FP-06 [HIPÓTESE G1-G4]\nFila fechada ou sem previsão"]
    FP07["FP-07b/c [HIPÓTESE G2-G3]\nRepetição pós-transbordo / hold"]
    FP08["FP-08 [HIPÓTESE G8-G9]\nPossível ping-pong Caixa <-> MTE"]
  end

  %% Fluxo principal do cidadão
  E1 -->|"dúvida / atraso / pendência"| E2
  E1 -.->|"alternativa PcD auditiva/fala"| E2A
  E2 -->|"discagem 0800"| E3
  E3 -->|"seleciona opção SD"| E4
  E4 -->|"consulta ramo"| E5
  E5 -->|"dúvida simples resolvida"| E8A
  E5 -->|"não resolveu / exceção"| E6
  E6 -->|"dentro do horário [se existir]"| E7
  E6 -->|"abandono / fora do horário"| E1
  E7 -->|"orientação conclusiva"| E8A
  E7 -->|"insatisfação bancária (opção publicada)"| E8B
  E7 -->|"bloqueio de mérito / recurso"| E8C
  E5 -->|"opção publicada reclamação"| E8B
  E5 -->|"opção publicada recurso/correção"| E8C
  E2A -.->|"mediação em Libras"| E8B
  E8C -.->|"encaminhamento de retorno"| E2

  %% Associação dos fail points
  FP01 -.-> E1
  FP02 -.-> E2A
  FP03 -.-> E3
  FP04 -.-> E4
  FP05 -.-> E5
  FP05B -.-> E8C
  FP06 -.-> E6
  FP07 -.-> E7
  FP08 -.-> E8C
  FP08 -.-> E8B

  classDef obs fill:#ffe5e5,stroke:#c0392b,color:#1a1a1a;
  classDef hip fill:#fff4db,stroke:#d48806,color:#1a1a1a;
  classDef cond fill:#eef5ff,stroke:#3b82f6,stroke-dasharray: 5 5,color:#1a1a1a;
  class FP01,FP05B obs;
  class FP02,FP03,FP04,FP05,FP06,FP07,FP08 hip;
  class E6,E7 cond;
```

---

## 2. Diagrama de Sequência — *Handoffs* e Trilhas Paralelas A/B (`sequenceDiagram`)

> Este diagrama evidencia os **handoffs institucionais e sistêmicos** entre Frontstage e Backstage, incluindo as **direções corrigidas dos arquivos históricos** do `PB 11/2021` (`itens 7.1.8.17–19`) e a separação entre liquidação e devolução ao **FAT** (`Res. 957/2022`, arts. 20–21 e 65).

```mermaid
sequenceDiagram
  autonumber
  actor Cid as Trabalhador Formal
  participant URA as URA 0800 726 0207
  participant Atend as Atendente Caixa [CONDICIONAL]
  participant Caixa as Caixa (Agente Pagador / Backstage)
  participant MTE as MTE (SRTE / Benefícios / ARTE)
  participant DP as Dataprev (TIC / Bases)
  participant FAT as FAT (Financiamento)

  Note over MTE,Caixa: Trilha A — Pré-chamada e Pagamento (Res. 957, arts. 20 e 65)
  MTE->>DP: Regras / eventos (S-2299, S-2200, S-2298)
  DP-->>MTE: Apoio ao processamento / Base de Gestão
  MTE->>Caixa: Envio semanal de lote DSD (art. 65)
  FAT-->>Caixa: Programação / suprimento financeiro

  Note over Cid,Atend: Jornada Telefônica (E2–E8)
  Cid->>URA: Disca 0800 726 0207 (DTMF/voz)
  URA->>Caixa: Consulta status de parcelas/pagamentos [detalhe técnico em G5]
  Caixa-->>URA: Situação disponível
  URA-->>Cid: Locução automatizada (FP-05a se genérica)
  opt Transbordo humano existe [CONDICIONAL G1–G3]
    URA->>Atend: Roteamento ACD/CTI (FP-06 / FP-07)
    Atend->>Caixa: Consulta telas internas / CRM
    Caixa-->>Atend: Dados de pagamento
    Atend-->>Cid: Orientação verbal ou opção publicada (SAC/Ouvidoria/MTE)
  end

  Note over Caixa,DP: Trilha A — Retornos (PB 11/2021, 7.1.8.17–19 — direções corrigidas)
  Caixa->>DP: 7.1.8.17 Movimento liquidado (dias úteis)
  MTE->>Caixa: 7.1.8.18 Retorno sintético (diariamente)
  MTE->>Caixa: 7.1.8.19 Retorno analítico de rejeições (seta separada)

  alt Parcela creditada ou sacada
    Caixa-->>Cid: Crédito (art. 20) ou saque concluído
  else Parcela disponível sem saque (art. 21 / art. 65)
    Caixa->>FAT: Fechamento de lote e devolução ao FAT
  end

  Note over Cid,MTE: Trilha B — Defesa / Recurso Administrativo (Res. 957 / Portaria 2.130)
  opt Pendência de mérito / indeferimento / defesa
    Cid->>MTE: Defesa (30d), Recurso (120d) ou Novo recurso (30d)
    MTE->>MTE: Análise por Setor de Benefícios (arts. 28/36) ou ARTE (art. 37, XI)
    MTE-->>Cid: Decisão administrativa (fora da alçada da Caixa)
  end
```
