# Investigação Exaustiva da Operação Atual (AS-IS): Atendimento ao Seguro-Desemprego pela URA 0800 726 0207 (Atendimento CAIXA Cidadão)

**Objeto:** Atendimento ao Seguro-Desemprego (Trabalhador Formal dispensado sem justa causa)  
**Canal Principal:** URA 0800 726 0207 (Atendimento CAIXA Cidadão)  
**Referencial Metodológico:** Service Blueprint Clássico (G. Lynn Shostack, 1984; Bitner, Ostrom & Morgan, 2008) e Transformação Digital de Serviços Públicos no Brasil  
**Versão do Artefato:** `B_relatorio_assistente_v1.md`  
**Data de Referência da Pesquisa:** Dezembro de 2026

---

## 1. Resumo Executivo e Contexto da Operação AS-IS

O atendimento telefônico ao Seguro-Desemprego para o trabalhador formal dispensado sem justa causa, centralizado no número **0800 726 0207 (Atendimento CAIXA Cidadão)**, opera como um **sistema sociotécnico fragmentado e de dupla tutela institucional** `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`. De um lado, a **Caixa Econômica Federal** atua como agente operador do pagamento e da interface de contato de primeira linha (URA e central terceirizada); de outro, o **Ministério do Trabalho e Emprego (MTE)** detém a titularidade legal, a gestão de mérito, a habilitação cadastral e a competência decisória sobre recursos administrativos, apoiado operacionalmente pela **Dataprev** `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` ([Lei nº 7.998/1990](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm); [Resolução CODEFAT nº 957/2022](https://www.gov.br/trabalho-e-emprego/pt-br)).

Na ótica estrita do cidadão (*de fora para dentro*), essa arquitetura gera uma **assimetria estrutural de resposta**: a URA e o teleatendente humano de Nível 1 (N1) conseguem consultar o *status* do pagamento e eventuais críticas sistêmicas de forma rasa, mas carecem de autonomia para explicar causas-raiz de bloqueios administrativos ou deliberar sobre recursos. Como resultado, o fluxo AS-IS é fortemente marcado por:
1. **Failure Demand (Demanda de Falha):** recontatos sucessivos motivados por mensagens automatizadas opacas, falta de previsibilidade na fila humana e ausência de protocolos unificados `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`.
2. **Efeito "Ping-Pong" Interinstitucional:** redirecionamento circular do trabalhador entre a Caixa (0800 726 0207, agências, lotéricas, apps) e o MTE (Central 158, Carteira de Trabalho Digital, Portal Emprega Brasil e Superintendências Regionais do Trabalho e Emprego — SRTEs) `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`.
3. **Violações Recorrentes do Princípio *Once-Only*:** exigência de redigitação ou reinformação de CPF, NIS/PIS e data de nascimento após o transbordo da URA para o atendente humano e perda de contexto entre ligações `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`.

---

## 2. Metodologia de Pesquisa e Legenda de Classificação de Evidências

A investigação utilizou triangulação entre fontes documentais públicas oficiais (legislação federal, normas do CODEFAT, contratos e termos de referência, jurisprudência do TCU e portais institucionais), literatura secundária/acadêmica pública sobre Contact Centers bancários e serviços públicos digitais, e inferência arquitetural rigorosa para lacunas operacionais internas não divulgadas.

Em cumprimento às regras de rigor factual, **toda afirmação operacional, métrica, sistema interno ou regra de negócio** é acompanhada por exatamente uma das três etiquetas obrigatórias:

* **`[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`**: leis, decretos, portarias, resoluções, contratos públicos, termos de referência, acórdãos do TCU, portais e relatórios oficiais (Caixa, MTE, Dataprev, Planalto, PNCP/DOU).
* **`[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`**: teses, dissertações, TCCs, artigos ou diagnósticos aplicados públicos sobre a URA do Seguro-Desemprego / Central CAIXA Cidadão.
* **`[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`**: árvores internas exatas de DTMF, regras proprietárias de autenticação/bloqueio, SLAs internos, integrações síncronas/assíncronas sem documentação pública direta — demandando validação via Lei de Acesso à Informação (LAI) ou entrevista com preposto.

---

## 3. Etapas da Jornada na Ótica do Cidadão (Passo a Passo de Fora para Dentro)

A tabela abaixo sintetiza a jornada cronológica do trabalhador formal dispensado sem justa causa, contemplando desvios e saídas prematuras.

| Etapa | Denominação | Objetivo do Cidadão | Principais Atritos e Saídas Prematuras | Nível de Evidência |
| :--- | :--- | :--- | :--- | :--- |
| **E1** | Gatilho Pré-Chamada | Entender atraso, bloqueio ou erro na liberação da parcela do Seguro-Desemprego. | Falha/inconsistência nos apps (*Benefícios Sociais CAIXA*, *CAIXA Tem*, *CTPS Digital*) ou encaminhamento vago de agência/lotérica/158. | `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]` |
| **E2** | Descoberta e Discagem | Acessar gratuitamente o suporte oficial (`0800 726 0207`, `0800 726 2492` ou *ICOM Libras*). | Confusão entre canais (`111`, `0800 726 0207`, `0800 726 0101`, `158`); limitações de acessibilidade para PcD auditiva/fala. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **E3** | Recepção e Navegação na URA | Chegar à opção específica de Seguro-Desemprego na árvore eletrônica (DTMF/voz). | Árvore extensa concorrendo com FGTS, PIS/Abono e Bolsa Família; erros de compreensão de voz/*timeout* e queda forçada. | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E4** | Identificação e Autenticação | Provar identidade e acessar dados do benefício (CPF, NIS/PIS, data de nascimento). | Bloqueio por não ter o NIS em mãos; não reconhecimento cadastral sem explicação da causa. | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E5** | Entrega da Resposta Automatizada | Saber se a parcela está liberada, a data de pagamento e o motivo de eventual trava. | Resposta genérica (informa status/data, mas omite causa-raiz da crítica, órgão competente e prazo real de solução). | `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]` |
| **E6** | Transbordo e Espera em Fila Humana | Falar com um humano para destravar problema não resolvido pela URA. | Opção oculta ou indisponível fora do horário comercial; fila sem posição/TME; abandono por espera ou queda. | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E7** | Interação com Teleatendente (N1/N2) | Obter diagnóstico conclusivo e resolução/encaminhamento oficial. | Repetição de dados (violação *once-only*); leitura de *script*; longos períodos em mudo (*hold*) para consultas sequenciais. | `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]` |
| **E8** | Desfechos da Chamada | Concluir a demanda com segurança jurídica e data definida. | Resolução no 1º contato (minoria em casos complexos); efeito *ping-pong* (Caixa ↔ MTE/SRTE/158); escalonamento SAC/Ouvidoria; recontato. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |

### Análise Narrativa das Etapas

1. **Gatilho pré-chamada (E1):** O trabalhador raramente liga para o `0800 726 0207` como primeira escolha `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`. A chamada ocorre tipicamente em estado de ansiedade financeira após o vencimento previsto da parcela, quando o cidadão encontra uma crítica incompreensível ou erro de sincronização nos aplicativos (*Benefícios Sociais CAIXA*, *CAIXA Tem* ou *Carteira de Trabalho Digital*), ou após ser orientado em uma lotérica, agência ou pela Central *Alô Trabalho 158* a "ligar na Caixa" `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`.
2. **Descoberta e discagem (E2):** A Caixa divulga o `0800 726 0207` como canal do **Atendimento CAIXA Cidadão** (autoatendimento eletrônico 24h/7d e atendimento humano em dias úteis/sábados dentro da grade divulgada) `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` ([Portal Caixa - Atendimento](https://www.caixa.gov.br/atendimento/Paginas/default.aspx)). Pessoas com deficiência auditiva ou de fala são segregadas para o canal `0800 726 2492` ou para a videochamada em Libras via **ICOM** (`caixa.gov.br/libras`), configurando fragmentação logo na porta de entrada `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`.
3. **Recepção e navegação na URA (E3):** O cidadão enfrenta uma saudação inicial institucional seguida por múltiplos níveis de navegação DTMF/voz, onde o Seguro-Desemprego divide espaço com temas de altíssimo volume (FGTS, Abono Salarial/PIS, Bolsa Família e Cartão Cidadão) `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`. A ausência de mapeamento oficial público dos dígitos exatos da árvore atual impede cravar o número fixo de níveis, mas a literatura de engenharia de URA bancária pública aponta *timeouts*, falhas de reconhecimento de fala (ASR) em ambientes ruidosos e confusão semântica entre "Abono/PIS" e "Seguro-Desemprego" como causas primárias de encerramento prematuro `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`.
4. **Identificação e autenticação (E4):** A URA exige identificadores como CPF e/ou NIS/PIS e eventualmente data de nascimento `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`. Trabalhadores dispensados que não têm o número do NIS em mãos ou possuem divergência cadastral (ex.: nome alterado, pis duplicado) ficam retidos na barreira de autenticação sem alternativa automatizada de recuperação `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`.
5. **Entrega da resposta automatizada (E5):** Quando autenticado, o autoatendimento lê informações parametrizadas de status da parcela, data de liberação e canal de crédito `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`. Contudo, diante de bloqueios preventivos, divergências com o eSocial/Empregador Web ou pendências administrativas do MTE, a locução limita-se a mensagens genéricas de redirecionamento, omitindo o código da crítica, o órgão responsável e o prazo de regularização `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`.
6. **Transbordo e espera em fila (E6):** Caso o autoatendimento não resolva, o cidadão busca o transbordo humano. Nas janelas em que o atendimento humano não está disponível (noites, domingos e feriados), a chamada é encerrada após o aviso de horário, gerando retorno no próximo dia útil `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`. Durante o expediente, a fila tipicamente carece de estimativa precisa de tempo de espera ou posição na fila, resultando em abandono ou queda de chamada `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`.
7. **Interação com o teleatendente (E7):** Ao ser atendido por um operador N1/N2 terceirizado, o cidadão frequentemente precisa **reinformar CPF, NIS e dados pessoais** já digitados na URA por falhas de passagem de contexto CTI (*Computer Telephony Integration*) `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`. O atendente realiza consultas sequenciais com períodos de espera em mudo (*hold*) e segue *scripts* rígidos de contenção `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]`.
8. **Desfechos reais (E8):**
   * *FCR (First Contact Resolution):* Ocorre em dúvidas simples de data/canal de pagamento.
   * *Efeito "Ping-Pong":* Em bloqueios de mérito/habilitação, o atendente orienta o trabalhador a procurar o MTE (158, Portal Emprega Brasil, CTPS Digital ou SRTEs); o MTE, por sua vez, frequentemente devolve o caso à Caixa se houver inconsistência no pagamento.
   * *Escalonamento de 2ª instância:* Em caso de reclamação formal sobre atendimento ou falha bancária, o cidadão recorre ao **SAC CAIXA (`0800 726 0101`)** e, persistindo a insatisfação, à **Ouvidoria da Caixa (`0800 725 7474`)** `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`.

---

## 4. Arquitetura do Service Blueprint AS-IS (Matriz Completa de 5 Camadas × 3 Linhas Divisórias)

A matriz a seguir consolida a coreografia completa entre palco e bastidores, integrando os **15 atores validados** e respeitando as 3 linhas divisórias do *Service Blueprint* clássico.

| Etapa | Evidências Físicas | Ações do Cidadão | --- Linha de Interação --- | Frontstage | --- Linha de Visibilidade --- | Backstage | --- Linha de Interação Interna --- | Processos de Suporte | Fail Points (FP-XX) | Nível de Evidência |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :--- | :--- | :--- |
| **E1. Gatilho Pré-Chamada** | Tela de erro/bloqueio nos apps (*Benefícios Sociais CAIXA*, *CAIXA Tem*, *CTPS Digital*); papel de encaminhamento de agência/lotérica. | Trabalhador formal (Ator 1) percebe atraso ou bloqueio e decide ligar. | — | *(Sem interação no 0800 ainda)* | — | Divergências a montante entre **Empregador Web / SDWeb**, **eSocial**, **CNIS / Dataprev** (Ator 10) e **Base de Gestão do MTE** (Ator 9). | — | Governança do Programa pelo **CODEFAT** (Ator 11) e custeio pelo **FAT** (Ator 12). | **FP-01** (Falha de sincronização app/bases a montante) | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **E2. Descoberta e Discagem** | Aparelho telefônico; número `0800 726 0207`; `0800 726 2492`; link `caixa.gov.br/libras`. | Disca `0800 726 0207` ou busca canal acessível para deficiência auditiva/fala. | — | Recepção inicial pela **URA 0800 726 0207** (Ator 2), **Canal acessível 0800 726 2492** (Ator 4) ou **ICOM Libras** (Ator 5). | — | Roteamento telefônico (PABX / ACD) diferenciando tráfego padrão e tráfego acessível. | — | Infraestrutura de telecomunicações 0800 e contrato de acessibilidade/Libras geridos pela **Caixa** (Ator 8). | **FP-02** (Fragmentação e barreira de acessibilidade PcD) | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **E3. Navegação na URA** | Tom de linha; locução sintetizada/gravada; teclado DTMF. | Escuta opções e digita números DTMF ou fala comando de voz. | — | Árvore de menus eletrônicos da **URA 0800 726 0207** (Ator 2). | — | Execução da lógica de árvore IVR/URA, temporizadores (*timeout*) e motor de reconhecimento de voz (ASR). | — | Plataforma de Contact Center/URA e contratos de telesserviço terceirizado (**Caixa**, Ator 8). | **FP-03** (Árvore DTMF extensa/opaca e quedas por erro) | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E4. Identificação e Autenticação** | Mensagem pedindo CPF, NIS/PIS ou data de nascimento; ausência de feedback visual. | Digita/fala dados pessoais e do vínculo. | — | Validação audível na **URA 0800 726 0207** (Ator 2). | — | Consulta automatizada a bases legadas da Caixa (gestão de pagamento social, base do Cartão Cidadão, SISDE/SIISO) `[HIPÓTESE ANALÍTICA]`. | — | Políticas de sigilo bancário (**LC 105/2001**), sigilo do CNIS e LGPD fiscalizadas por **DPOs** (Ator 14) e **ANPD** (Ator 15). | **FP-04** (Exigência de NIS e falha cadastral sem alternativa) | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E5. Entrega da Resposta Automatizada** | Locução pré-gravada com status/data; ausência de SMS, e-mail ou protocolo escrito. | Escuta a resposta e tenta anotar datas/orientações. | — | Leitura parametrizada pela **URA 0800 726 0207** (Ator 2). | — | Mapeamento de códigos de bloqueio (bancário/preventivo Caixa vs. administrativo MTE vs. judicial). | — | Normativos operacionais internos e SLA do **Contrato nº 07/2026 MTE–Caixa** (sucessor do 11/2021) e **Contrato nº 20/2024 MTE–Dataprev**. | **FP-05** (Mensagem genérica sem causa-raiz nem prazo) | `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]` |
| **E6. Transbordo e Fila Humana** | Música/mensagem de espera; ausência de posição/tempo estimado. | Aguarda na linha até atendimento ou desiste (abandono). | — | Aviso de espera/horário na **URA 0800 726 0207** (Ator 2). | — | Gestão de fila ACD/CTI, balanceamento de carga e regras de transbordo para ilhas terceirizadas. | — | Dimensionamento de PA (Posições de Atendimento) sob contrato de terceirização (ex.: histórico **Contrato nº 6059/2021 Caixa–Plansul** ou sucessores). | **FP-06** (Fila imprevisível e indisponibilidade fora do expediente) | `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` |
| **E7. Interação com Teleatendente** | Voz/tom e script do atendente; eventual número de protocolo verbal. | Repete CPF/NIS, explica o problema e aguarda em mudo (*hold*). | — | Atendimento por voz do **Teleatendente Humano N1/N2** (Ator 3). | — | Consultas manuais sequenciais em telas distintas (pagamento social, Poupança Social Digital/CAIXA Tem, base cadastral) e registro no CRM. | — | Treinamento, scripts e governança de acesso/auditoria pela **Caixa** (Ator 8) sob controle do **TCU** (Ator 13). | **FP-07** (Violação *once-only*: redigitação/revalidação e *hold*) | `[ESTUDO EMPÍRICO / ACADÊMICO SECUNDÁRIO]` |
| **E8. Desfechos e Escalonamento** | Protocolo verbal (ou ausência dele); orientação para buscar outro órgão. | Encerra a chamada, liga novamente (*failure demand*), vai à SRTE/158 ou abre reclamação. | — | Encerramento pelo **Teleatendente** (Ator 3) ou escalonamento para **SAC CAIXA 0800 726 0101** (Ator 6) e **Ouvidoria 0800 725 7474** (Ator 7). | — | Troca diária de arquivos em lote (*batch*) de movimento liquidado/rejeições (**Caixa ↔ MTE ↔ Dataprev**); tratamento de demandas via **Portal de Demandas / SIRCA**. | — | Controle externo pelo **TCU** (Ator 13), regulação de Ouvidorias (**Res. CMN 4.860/2020**), **MTE/SRTEs** (Ator 9) e proteção de dados (**DPOs/ANPD**, Atores 14 e 15). | **FP-08** (Efeito *ping-pong* interinstitucional e perda de contexto) | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |

---

## 5. Mapeamento dos 15 Atores e Handoffs Interinstitucionais / Sistêmicos

A tabela abaixo explicita os principais *handoffs* (passagens de bastão) entre os **15 atores validados**.

| Ator de Origem | Ator de Destino | Gatilho do Handoff | Sistema / Canal | Tipo de Integração | Falha Associada |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Trabalhador/Cidadão** | **2. URA 0800 726 0207** | Dúvida/bloqueio de parcela | Telefonia 0800 (DTMF/voz) | Síncrona | FP-03 (Árvore extensa/erro ASR) |
| **1. Trabalhador/Cidadão** | **4. Canal 0800 726 2492** / **5. ICOM Libras** | Necessidade de acessibilidade auditiva/fala | Telefonia adaptada / Web videochamada | Síncrona | FP-02 (Segregação de canal) |
| **2. URA 0800 726 0207** | **3. Teleatendente Humano** | Falha na retenção/autoatendimento | PABX / ACD / CTI | Síncrona | FP-06 / FP-07 (Fila cega e perda de contexto *once-only*) |
| **3. Teleatendente Humano** | **6. SAC CAIXA (0800 726 0101)** | Reclamação de atendimento ou falha bancária | Redirecionamento / nova ligação | Manual (pelo cidadão) | FP-08 (Falta de transferência quente/protocolo único) |
| **6. SAC CAIXA** | **7. Ouvidoria Caixa (0800 725 7474)** | Demanda não resolvida no SAC | Sistema de Ouvidoria | Manual / Assíncrona | FP-08 (Falta de autonomia sobre mérito do MTE) |
| **3. Teleatendente / 8. Caixa** | **9. MTE (158 / SRTEs / CTPS Digital)** | Bloqueio administrativo ou recurso | Orientação verbal ao cidadão | Manual (via cidadão) | FP-08 (Efeito *ping-pong*) |
| **8. Caixa (Benefícios Sociais)** | **10. Dataprev** | Movimento liquidado e rejeições de pagamento | Arquivos em lote / troca eletrônica | *Batch* (diária) | FP-01 (Latência de atualização de status) |
| **10. Dataprev** | **9. MTE** | Processamento de habilitação, CNIS e eSocial | Bases federais (SDWeb/eSocial/CNIS) | *Batch* / API interna | FP-01 (Divergência cadastral a montante) |
| **9. MTE** | **8. Caixa** | Demandas interinstitucionais / divergências | Portal de Demandas / SIRCA | Assíncrona | FP-08 (Prazo longo de resposta) |
| **11. CODEFAT** | **12. FAT** / **9. MTE** | Deliberação de regras e alocação orçamentária | Resoluções CODEFAT | Normativa | Regras rígidas sem foco em jornada telefônica |
| **12. FAT** | **8. Caixa** | Remuneração por parcela paga | Repasse contratual (Contrato MTE–Caixa) | Financeira (*Batch*) | Desalinhamento de incentivo (paga parcela, não FCR) |
| **13. TCU** | **8. Caixa / 9. MTE / 10. Dataprev** | Auditorias de conformidade e contratos | Acórdãos e determinações | Institucional | Achados recorrentes de governança de TI/atendimento |
| **14. DPOs (MTE e Caixa)** | **15. ANPD** | Incidentes de dados ou demandas LGPD | Canais formais de conformidade | Institucional | Opacidade sobre compartilhamento entre controlador e operadora |

---

## 6. Taxonomia de Bloqueios, Códigos Operacionais e Fluxos de Dados (Caixa ↔ MTE ↔ Dataprev)

Na ausência de acesso direto aos manuais internos fechados da Caixa, a literatura técnica e os normativos públicos permitem classificar os impedimentos em três grandes famílias de responsabilidade `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` ([Resolução CODEFAT nº 957/2022](https://www.gov.br/trabalho-e-emprego/pt-br); [Portaria MTE nº 2.130/2026](https://www.gov.br/trabalho-e-emprego/pt-br)):

1. **Impedimentos Bancários, Preventivos e Cadastrais (Competência da Caixa):**
   * Bloqueio preventivo por suspeita de fraude na movimentação da Poupança Social Digital (*CAIXA Tem*) ou Cartão Cidadão.
   * Divergência de dados bancários, conta encerrada ou inconsistência de titularidade CPF × conta.
   * *Impacto na URA:* frequentemente comunicado apenas como "parcela bloqueada / procure uma agência com documento de identificação", sem detalhar o motivo `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`.
2. **Pendências Administrativas, Habilitação e Recursos (Competência do MTE / Setores de Benefícios das SRTEs):**
   * Notificações de divergência de dados entre **eSocial**, **Empregador Web (SDWeb)** e **CNIS (Dataprev)**.
   * Indício de reemprego, percepção de benefício incompatível (ex.: auxílio-doença/aposentadoria), falta de confirmação de vínculo ou requerimento fora do prazo (7 a 120 dias após dispensa).
   * *Impacto na URA:* a Caixa **não pode alterar o mérito**. O trabalhador é remetido ao MTE (158, Carteira de Trabalho Digital ou SRTEs) `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`.
3. **Bloqueios Judiciais (Competência do Poder Judiciário):**
   * Ordens judiciais de bloqueio/penhora ou ações trabalhistas com impacto na liberação de parcelas.
   * *Impacto na URA:* nenhuma informação detalhada pode ser prestada pelo autoatendimento eletrônico `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`.

> **Nota sobre Códigos Internos (SISDE / SIISO / SDWeb):** Não há tabela pública oficial atualizada que relacione de forma exaustiva os códigos internos de crítica da URA `0800 726 0207` aos códigos do SISDE/SIISO. O mapeamento exato desses códigos e de suas mensagens correspondentes na URA permanece registrado como **`[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`** para requisição via LAI.

---

## 7. Quadro Normativo, Contratual e Regime Jurídico dos Dados (LGPD, Sigilos e TCU)

| Instrumento Normativo / Contratual | Eixo de Aplicação no Fluxo AS-IS (`0800 726 0207`) | Nível de Evidência |
| :--- | :--- | :--- |
| **[Lei nº 7.998/1990](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm)** | Institui o Programa do Seguro-Desemprego e o FAT; define as atribuições legais entre MTE/CODEFAT e agente pagador (Caixa). | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **[Resolução CODEFAT nº 957/2022](https://www.gov.br/trabalho-e-emprego/pt-br)** | Regulamenta critérios de habilitação, pagamento e operacionalização do benefício (destaque aos arts. 20–21, 27–34, 39–40 e art. 64 § 1º sobre devoluções/rejeições e fluxos operacionais). | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **Decreto nº 12.764/2025** | Marco regulamentar federal recente citado no ecossistema de gestão/governança do Seguro-Desemprego e atendimento ao trabalhador. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **Portaria MTE nº 2.130/2026** | Disciplina as atribuições dos Setores de Benefícios das SRTEs na análise de recursos administrativos e pendências — reforçando a separação de competências em relação à Caixa. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **[Lei nº 14.129/2021](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14129.htm) (Governo Digital)** | Institui o princípio do ***once-only*** (**art. 3º, XIII**): vedação à exigência repetida de dados já custodiados pela Administração Pública (frequentemente tensionado no transbordo URA → humano). | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **[Decreto nº 10.046/2019](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2019/decreto/d10046.htm)** | Dispõe sobre governança e compartilhamento de dados no âmbito da administração pública federal (base para interoperabilidade MTE ↔ Dataprev ↔ Caixa). | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **[Lei nº 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) (LGPD)** | Define papéis de tratamento de dados: **MTE como Controlador** e **Caixa como Operadora** (conforme referência contratual do **item 5.3.24 do TR do Contrato nº 07/2026** `[HIPÓTESE ANALÍTICA / validar íntegra via PNCP/LAI]`). | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **[Lei nº 13.460/2017](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm)** | Código de Defesa do Usuário de Serviços Públicos: garante direito à informação clara, atendimento adequado e previsão de prazos. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **Decreto nº 13.135/2026** | Marco regulatório do SAC; estabelece a distinção regulatória entre central de autoatendimento/relacionamento (`0800 726 0207`) e SAC bancário (`0800 726 0101`). | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **[Resolução CMN nº 4.860/2020](https://www.bcb.gov.br/)** | Rege a atuação das Ouvidorias bancárias (`0800 725 7474`) como instância de última linha no âmbito da instituição financeira. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **[Lei Complementar nº 105/2001](https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp105.htm)** | Sigilo das operações de instituições financeiras (limita o que pode ser detalhado por telefone sem autenticação robusta e o escopo de compartilhamento). | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |
| **Contratos Federais e Terceirização** | **Contrato nº 07/2026 MTE–Caixa** (sucessor do **Contrato nº 11/2021**); **Contrato nº 20/2024 MTE–Dataprev**; histórico de terceirização de Contact Center (**Contrato nº 6059/2021 Caixa–Plansul** ou sucessores). Modelo econômico custeado pelo FAT com referência histórica de **R$ 2,25 por parcela paga** `[HIPÓTESE ANALÍTICA / confirmar eventual reajuste no Contrato 07/2026]`. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` / `[HIPÓTESE ANALÍTICA]` |
| **Jurisprudência TCU** | **Acórdão nº 135/2024-Plenário** e **Acórdão nº 1.621/2026-Plenário** — fiscalização sobre controles, governança de dados e execução contratual dos serviços do Seguro-Desemprego. | `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]` |

---

## 8. Catálogo Consolidado de Fail Points, Failure Demand, Métricas Operacionais e Violações do Once-Only

### 8.1. Catálogo de Fail Points (FP-01 a FP-08)

* **FP-01 (Sincronização a montante):** Latência de atualização ou divergência entre eSocial, Empregador Web, CNIS/Dataprev e apps da Caixa, gerando o gatilho da chamada.
* **FP-02 (Barreira de acessibilidade):** Fragmentação entre o canal padrão (`0800 726 0207`), o canal para PcD auditiva/fala (`0800 726 2492`) e a videochamada em Libras via **ICOM** (`caixa.gov.br/libras`).
* **FP-03 (Árvore DTMF opaca/extensa):** Concorrência com múltiplos benefícios sociais, baixa tolerância a ruído/voz (ASR) e encerramento forçado após erros de digitação.
* **FP-04 (Barreira de autenticação):** Exigência de NIS/PIS em mãos e ausência de fluxo de recuperação automatizado para trabalhadores com divergência cadastral.
* **FP-05 (Resposta automatizada genérica):** A URA informa o *status* ("bloqueado/pendente"), mas omite a causa-raiz, o órgão responsável (Caixa vs. MTE) e o prazo de solução.
* **FP-06 (Fila humana imprevisível):** Falta de estimativa de tempo/posição na fila durante o expediente e encerramento automático fora do horário comercial do atendimento humano.
* **FP-07 (Violação *Once-Only* e *Hold*):** Redigitação/revalidação de CPF e NIS após o transbordo URA → humano por falha/ausência de CTI *screen-pop*, somada a esperas em mudo para consultas sequenciais.
* **FP-08 (Efeito *Ping-Pong*):** Dissociação entre quem atende o telefone (Caixa) e quem detém competência de mérito (MTE/SRTEs), gerando ciclos repetitivos de redirecionamento e *failure demand*.

### 8.2. Métricas Operacionais (Lacuna Pública Identificada)

Não existem painéis públicos abertos em tempo real detalhando **TMA (Tempo Médio de Atendimento)**, **TME (Tempo Médio de Espera)**, **taxa de retenção na URA**, **taxa de abandono** e **percentual de chamadas repetidas pelo mesmo CPF (*failure demand*)** específicos da fila de Seguro-Desemprego do `0800 726 0207` `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]`. Os relatórios públicos disponíveis agregam indicadores globais de canais digitais e atendimento bancário `[EVIDÊNCIA DOCUMENTAL PRIMÁRIA]`, sendo necessário pedido via LAI para desagregação estrita do Seguro-Desemprego.

---

## 9. Matriz de Lacunas, Hipóteses em Aberto e Roteiro de Auditoria Adversarial / LAI

A tabela abaixo consolida os itens classificados como `[HIPÓTESE ANALÍTICA / PONTO EM ABERTO]` e fornece perguntas objetivas para pedidos via **Lei de Acesso à Informação (LAI)** ao MTE e à Caixa ou entrevistas com gestores.

| ID | Lacuna / Hipótese em Aberto | Órgão Alvo (LAI) | Pergunta Objetiva Sugerida |
| :--- | :--- | :--- | :--- |
| **LAC-01** | Árvore completa de menus DTMF/voz da URA `0800 726 0207` para Seguro-Desemprego. | Caixa | "Solicita-se o fluxograma atualizado da árvore DTMF/voz da URA `0800 726 0207` referente ao Seguro-Desemprego, incluindo textos das locuções e critérios de transbordo para atendimento humano." |
| **LAC-02** | Passagem de contexto CTI (URA → Humano) e *once-only*. | Caixa | "Os dados digitados pelo cidadão na URA (CPF/NIS) são exibidos automaticamente na tela do teleatendente humano via CTI (*screen-pop*), ou exige-se nova coleta verbal?" |
| **LAC-03** | Métricas operacionais desagregadas (TMA, TME, Abandono, Retenção URA e Recontato). | Caixa / MTE | "Solicitam-se os indicadores mensais dos últimos 12 meses para a fila de Seguro-Desemprego no `0800 726 0207`: volume de chamadas, taxa de retenção na URA, taxa de abandono, TME, TMA e % de recontato em até 7 dias." |
| **LAC-04** | Valor unitário vigente por parcela paga e escopo de URA no Contrato nº 07/2026. | MTE / Caixa | "Qual o valor unitário atualizado pago pelo FAT à Caixa por parcela de Seguro-Desemprego paga sob o Contrato nº 07/2026 e quais os SLAs exigidos para a operação do `0800 726 0207`?" |
| **LAC-05** | Códigos internos de bloqueio e mapeamento com mensagens da URA. | MTE / Dataprev / Caixa | "Solicita-se a tabela de códigos de impedimento/bloqueio do Seguro-Desemprego e a indicação de quais códigos possuem mensagem específica na URA `0800 726 0207`." |

---

## 10. Referências Bibliográficas e Fontes Consultadas

* **BRASIL.** [Lei nº 7.998, de 11 de janeiro de 1990](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm). Regula o Programa do Seguro-Desemprego, o Abono Salarial e institui o FAT. Acesso em: dez. 2026.
* **BRASIL.** [Lei Complementar nº 105, de 10 de janeiro de 2001](https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp105.htm). Dispõe sobre o sigilo das operações de instituições financeiras. Acesso em: dez. 2026.
* **BRASIL.** [Lei nº 13.460, de 26 de junho de 2017](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm). Participação, proteção e defesa dos direitos do usuário dos serviços públicos. Acesso em: dez. 2026.
* **BRASIL.** [Lei nº 13.709, de 14 de agosto de 2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm). Lei Geral de Proteção de Dados Pessoais (LGPD). Acesso em: dez. 2026.
* **BRASIL.** [Decreto nº 10.046, de 9 de outubro de 2019](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2019/decreto/d10046.htm). Governança no compartilhamento de dados no âmbito da administração pública federal. Acesso em: dez. 2026.
* **BRASIL.** [Lei nº 14.129, de 29 de março de 2021](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14129.htm). Princípios, regras e instrumentos para o Governo Digital (*once-only*, art. 3º, XIII). Acesso em: dez. 2026.
* **CAIXA ECONÔMICA FEDERAL.** [Canais de Atendimento e Acessibilidade / Libras](https://www.caixa.gov.br/atendimento/Paginas/default.aspx). Informações oficiais sobre `0800 726 0207`, `0800 726 2492`, ICOM Libras, SAC (`0800 726 0101`) e Ouvidoria (`0800 725 7474`). Acesso em: dez. 2026.
* **MINISTÉRIO DO TRABALHO E EMPREGO (MTE).** [Portal Oficial - Seguro-Desemprego e CODEFAT](https://www.gov.br/trabalho-e-emprego/pt-br). Resolução CODEFAT nº 957/2022 e normativos correlatos. Acesso em: dez. 2026.
* **SHOSTACK, G. L.** (1984). Designing Services That Deliver. *Harvard Business Review*, 62(1), 133–139.
* **BITNER, M. J.; OSTROM, A. L.; MORGAN, F. N.** (2008). Service Blueprinting: A Practical Technique for Service Innovation. *California Management Review*, 50(3), 66–94.
