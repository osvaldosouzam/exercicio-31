# Auditoria adversarial da v1 do relatório AS-IS

**Objeto** — Seguro-Desemprego do trabalhador formal dispensado sem justa causa, com foco na URA 0800 726 0207 da Caixa.  
**Data de corte da verificação** — 23 de dezembro de 2026.  
**Parecer** — A v1 é insuficiente como descrição validada da operação. Há evidência pública direta para a consulta de parcelas e pagamentos pelo telefone, para o processamento do benefício e para partes importantes do bastidor contratual. A árvore da URA, o transbordo específico, as credenciais exigidas, os sistemas acessados pelo atendente e a frequência das falhas foram tratados com uma certeza que o material apresentado não sustenta.

A auditoria confronta os trechos literais com atos oficiais, contratos, relatórios de fiscalização e páginas dos serviços. Para omissões, o trecho funciona como ponto de ancoragem na v1. Uma regra jurídica ou cláusula documenta uma obrigação ou desenho formal. A execução observada, o cumprimento e a permanência desse desenho em dezembro de 2026 exigem evidência própria. A verificação foi documental, sem chamadas de teste, acesso a sistemas internos ou processos de atendimento individuais. As fontes identificadas por **F** estão reunidas ao final.

## Achados

### 1. §1

> centralizado no número **0800 726 0207 (Atendimento CAIXA Cidadão)**

**Falha.** Escopo funcional superestimado. A Caixa publica o 0800 como canal de consulta, enquanto requerimento, acompanhamento administrativo e recurso têm canais próprios. A redação induz a tratar a central como porta principal de todo o serviço.

**Correção ou evidência necessária.** Delimitar o 0800 como canal estudado para orientação/consulta de parcelas e pagamentos. Identificar CTPS Digital, Emprega Brasil, SINE/SRTE e 158 conforme a função comprovada. F01–F03.

### 2. §1

> interface de contato de primeira linha (URA e central terceirizada)

**Falha.** A v1 atribui uma topologia e um vínculo trabalhista à fila específica. O Projeto Básico do 11/2021, item 7.1.8.20, caracterizava o telesserviço contratado para o programa como atendimento eletrônico exclusivamente via URA. Os horários genéricos de atendimento divulgados pela Caixa e o contrato amplo de telesserviços não demonstram uma fila humana de Seguro-Desemprego, sua terceirização ou a passagem da URA para ela.

**Correção ou evidência necessária.** Confrontar o TR e a execução do 07/2026 com teste da opção Seguro-Desemprego, mapa de filas e escopo por fornecedor. Documentar os limites do achado histórico. F01, F04, F06.

### 3. §1

> a URA e o teleatendente humano de Nível 1 (N1) conseguem consultar o *status* do pagamento e eventuais críticas sistêmicas de forma rasa

**Falha.** A capacidade de exibir situação de parcelas e pagamentos está documentada para a URA histórica. A consulta a críticas sistêmicas, a existência desse perfil N1 e a profundidade atribuída à resposta ficaram sem evidência para a fila específica.

**Correção ou evidência necessária.** Obter matriz de permissões por perfil, exemplos anonimizados de respostas e evidência do caminho que chega ao atendimento humano. F01, F04.

### 4. §1

> recontatos sucessivos motivados por mensagens automatizadas opacas, falta de previsibilidade na fila humana e ausência de protocolos unificados

**Falha.** A etiqueta empírica é indevida. A v1 omite estudo, amostra, recorte e método de atribuição causal. Um novo contato pode tratar de parcela diferente ou de acompanhamento legítimo.

**Correção ou evidência necessária.** Medir recontato pelo mesmo motivo e episódio, em janela definida, com identificadores pseudonimizados, e verificar as causas por amostra de registros e jornadas. Vincular o TCU 1.621/2026 ao seu recorte digital. F08.

### 5. §1 e §3/E8

> redirecionamento circular do trabalhador entre a Caixa

**Falha.** As fontes públicas sustentam competências distintas e orientações de procura de canais. Circularidade, redirecionamento indevido e frequência são alegações adicionais.

**Correção ou evidência necessária.** Rastrear ida e volta do mesmo caso, prazo, diagnóstico, orientação recebida e perda de informação. Distinguir encaminhamento correto, ausência de transferência e ciclo efetivo. F01–F03, F08.

### 6. §2

> A investigação utilizou triangulação entre fontes documentais públicas oficiais

**Falha.** A trilha de auditoria é insuficiente. As referências acadêmicas fundamentam a técnica de blueprint e deixam sem lastro as alegações empíricas sobre o 0800. Várias linhas mesclam publicidade do canal, tecnologia inferida e incidentes alegados sob um único rótulo.

**Correção ou evidência necessária.** Criar matriz afirmação–fonte–página/item–período–escopo, registrar buscas e limitações e rotular cada proposição. Tratar o acórdão, seu relatório e sua coleta empírica como documentação oficial sobre o objeto que efetivamente examinam. F04, F07–F08.

### 7. §3/E1

> O trabalhador raramente liga para o

**Falha.** A comparação de preferência pelo telefone não traz dado, período, denominador ou grupo de usuários. O mesmo problema afeta a narrativa de ansiedade e acionamento típico depois do vencimento.

**Correção ou evidência necessária.** Obter pesquisa de primeira escolha e dados de motivo de contato. Distinguir data prevista, disponibilização, crédito e expiração. Entrevistas podem sustentar experiências individuais, sem estimar prevalência.

### 8. §3/E1

> Falha/inconsistência nos apps (*Benefícios Sociais CAIXA*, *CAIXA Tem*, *CTPS Digital*) ou encaminhamento vago de agência/lotérica/158.

**Falha.** A v1 equipara telas e fontes de verdade distintas e não apresenta registros desses encaminhamentos. A CTPS Digital acompanha o processo do MTE e o CAIXA Tem exibe movimentação/conta conforme a forma de pagamento.

**Correção ou evidência necessária.** Conferir a denominação e a cobertura atual de cada app, anexar telas datadas e vincular cada uma ao estado exibido. Identificar fonte e alcance dos relatos sobre lotérica, agência e 158. F01–F03, F08.

### 9. §3/E2

> Confusão entre canais

**Falha.** Existência de múltiplos telefones não prova erro de escolha. O 111 aparece sem fonte que o relacione ao recorte ou sem explicação de por que seria confundido com o 0800.

**Correção ou evidência necessária.** Documentar a finalidade publicada de cada canal, a origem do número encontrado pelo usuário e amostras de chamadas mal direcionadas. F01–F03.

### 10. §3/E2

> Pessoas com deficiência auditiva ou de fala são segregadas para o canal

**Falha.** Uma alternativa acessível publicada não demonstra segregação, equivalência ou diferença no resultado. ICOM é interpretariado por videochamada, um canal com natureza e dependências próprias. O link abreviado deveria apontar para a página verificável.

**Correção ou evidência necessária.** Referenciar o endereço oficial e testar se a mesma consulta de parcelas, autenticação e encaminhamento estão disponíveis, em que horário, com quais pré-requisitos e grau de autonomia. F01, F09.

### 11. §4/E2

> Roteamento telefônico (PABX / ACD) diferenciando tráfego padrão e tráfego acessível.

**Falha.** A linha foi rotulada como evidência primária, mas a publicação de telefones e de um canal em vídeo não demonstra PABX, ACD compartilhado, segmentação de tráfego ou o contrato de acessibilidade mencionado na mesma linha.

**Correção ou evidência necessária.** Obter diagrama aprovado ou documento técnico de telefonia e instrumento aplicável ao serviço de Libras. Tratar o vídeo como fluxo paralelo até demonstrar conexão com a URA. F09.

### 12. §3/E3

> a literatura de engenharia de URA bancária pública aponta

**Falha.** O estudo está sem identificação e a transposição para o 0800 é injustificada. Uso de ASR, árvore extensa, concorrência no mesmo nível, temporizador e encerramento após erro também exigem constatação separada.

**Correção ou evidência necessária.** Obter árvore e versão, transcrever rotas datadas e testar entrada DTMF inválida, silêncio, repetição e voz quando a locução oferecer essa modalidade. Separar indisponibilidade, abandono e desligamento pelo sistema.

### 13. §3/E4

> A URA exige identificadores como CPF e/ou NIS/PIS e eventualmente data de nascimento

**Falha.** A formulação mistura identificação, autenticação e possíveis dados do vínculo. O relatório evolui para a certeza de NIS obrigatório e ausência de recuperação sem mostrar prompts, alternativas ou erro observado.

**Correção ou evidência necessária.** Registrar campos e ordem em cada ramificação, finalidade e fallback. Aplicar a Lei 14.534/2023 ao uso de CPF como chave de identificação no serviço público, separando dados adicionais legalmente justificados e autenticação. F10.

### 14. §4/E4

> base do Cartão Cidadão, SISDE/SIISO

**Falha.** A identificação pública do SISDE como sistema do Seguro-Desemprego não confirma consulta pela URA, integração a Cartão Cidadão ou conexão com SIISO. Registrar os nomes juntos dá aparência de cadeia técnica comprovada.

**Correção ou evidência necessária.** Exigir catálogo de aplicações, relacionamento por interface e versão, dono dos dados e evidência de quais respostas alimentam a URA. F11.

### 15. §3/E5

> a locução limita-se a mensagens genéricas de redirecionamento

**Falha.** Atribuição empírica sem amostra, áudio ou transcrição. O TCU identificou mensagens opacas no serviço digital do MTE, o que não valida as locuções da Caixa.

**Correção ou evidência necessária.** Coletar locuções anonimizadas por estado, publicar matriz mensagem–origem do estado–orientação–prazo e informar cobertura. Atribuir separadamente a evidência digital. F04, F08.

### 16. §4/E5

> ausência de SMS, e-mail ou protocolo escrito.

**Falha.** Ausência afirmada sem observar o caminho completo. Pode haver registro interno, protocolo de reclamação e notificação do MTE no mesmo episódio por canais distintos.

**Correção ou evidência necessária.** Verificar entrega por voz, suporte escrito, consulta posterior e notificações externas à URA. Registrar comprovantes observados e distinguir status de protocolo e de notificação de decisão. F08, F12.

### 17. §3/E6

> a chamada é encerrada após o aviso de horário, gerando retorno no próximo dia útil

**Falha.** A grade pública genérica de atendimento humano não prova a ação da URA, a ausência de retorno ao menu ou o comportamento do usuário. “Noites” tampouco é uma janela horária precisa.

**Correção ou evidência necessária.** Citar a grade com o cabeçalho do serviço correspondente; testar dentro e fora de horário, fim de semana e feriado. Verificar se a consulta eletrônica segue disponível e se o transbordo existe para este assunto. F01.

### 18. §4/E6

> balanceamento de carga e regras de transbordo para ilhas terceirizadas

**Falha.** A arquitetura de ACD/CTI e as ilhas são inferidas. A v1 também presume música, falta de posição, abandono e fila imprevisível sem logs ou observação. Abandono do usuário, queda técnica e encerramento automático são eventos diferentes.

**Correção ou evidência necessária.** Obter regras de roteamento, eventos da plataforma, série de espera e transcrições. Comparar por faixa e separar saída antes da fila, abandono em fila, atendimento e queda.

### 19. §3/E7

> O atendente realiza consultas sequenciais com períodos de espera em mudo (*hold*) e segue *scripts* rígidos de contenção

**Falha.** Etiqueta secundária sem fonte. Tampouco estão sustentadas a existência de N1/N2, as telas específicas de CAIXA Tem e o registro em CRM tratados como arquitetura em E7.

**Correção ou evidência necessária.** Obter roteiro versionado, perfis, telas mascaradas e traces de atendimento, com eventos de espera e motivo. F04, F06.

### 20. §8.1/FP-07

> por falha/ausência de CTI *screen-pop*

**Falha.** A causa presumida não decorre da repetição de informação. Pode haver contexto disponível com revalidação exigida, falta de contexto, divergência, ou mudança de finalidade. Espera em mudo é fricção separada.

**Correção ou evidência necessária.** Testar se os dados chegam, se foram validados e por que são recolhidos novamente. Confrontar exigência com finalidade, segurança, minimização e base normativa. Medir espera em separado. F10, F13.

### 21. §3/E8

> Resolução no 1º contato (minoria em casos complexos)

**Falha.** Há uma comparação quantitativa sem dados e sem definir “resolução”. Saber uma data, encaminhar corretamente e efetivar a liberação são resultados diferentes.

**Correção ou evidência necessária.** Definir coorte, motivo, janela de retorno e evidência de solução. Separar sucesso de consulta, resolução efetiva, encaminhamento, abandono e retorno por nova parcela.

### 22. §3/E8

> *Escalonamento de 2ª instância:*

**Falha.** A rubrica pode confundir SAC/Ouvidoria com instância recursal do benefício. A própria §5 fala em nova ligação, enquanto §4 trata ambos como escalonamento no fluxo da chamada.

**Correção ou evidência necessária.** Representar reclamação bancária, Ouvidoria e recurso do MTE em trilhas próprias. Identificar gatilho, registro, prazo, canal, responsável e eventual transferência efetiva. F01–F03, F12, F14.

### 23. §4

> os **15 atores validados**

**Falha.** O relatório não demonstra validação. Mistura pessoas, interfaces, entidades externas, instâncias normativas e fundo financeiro. Deixa de fora o empregador e não distingue SINE, 158 e unidades regionais.

**Correção ou evidência necessária.** Classificar participantes por função. Incluir empregador como origem do requerimento, SINE/SRTE como atendimento e suporte conforme competência, FAT como fonte/conta e CODEFAT/TCU/ANPD como governança ou controle conforme o evento. F02, F07–F08, F15.

### 24. §4/E1

> papel de encaminhamento de agência/lotérica.

**Falha.** Artefato presumido e omissão de evidências concretas. O requerimento do empregador e seu número, notificações e telas de situação do benefício, recibos de recurso e comprovantes/extratos do crédito permitem rastrear a jornada; telefone e teclado sozinhos não cumprem essa função.

**Correção ou evidência necessária.** Anexar modelos públicos datados e capturas anonimizadas. Distinguir o que é visto pelo trabalhador, o que é apenas registro interno e o que ainda precisa ser observado. F02, F04, F08, F16.

### 25. §4/E8

> Troca diária de arquivos em lote (*batch*) de movimento liquidado/rejeições

**Falha.** O bastidor de pagamento foi colocado ao final da chamada, como se fosse reflexo do contato. A Resolução 957, art. 65, prevê lotes semanais de DSD. O Projeto Básico do 11/2021 distingue movimento em dias úteis, relatório sintético de retorno e retorno analítico de rejeições. O sentido da troca e a periodicidade não são uniformes.

**Correção ou evidência necessária.** Desenhar a trilha de pagamento paralela à URA, com emissor, destinatário, sentido, calendário, confirmação e vínculo ao estado consultado. Confirmar vigência no 07/2026 e distinguir envio, processamento e publicação. F04, F15.

### 26. §5

> *Batch* / API interna

**Falha.** A disponibilidade contratual de tecnologia de API não prova o modo de integração particular entre eSocial, CNIS, sistema transacional e Base de Gestão. O TCU identificou defasagens e falta de captura automática em eventos específicos.

**Correção ou evidência necessária.** Vincular cada seta ao contrato, leiaute, interface ou registro datado; listar proprietário da fonte, chave de conciliação, evento e frequência. F05, F08.

### 27. §5

> Prazo longo de resposta

**Falha.** O SIRCA é documentado no projeto histórico 11/2021, item 7.1.22, mas o uso atual, o SLA e a demora em chamados originados na URA não estão demonstrados. Há diferença entre comunicação institucional, ofício de faturamento e encaminhamento do usuário.

**Correção ou evidência necessária.** Citar a cláusula histórica, obter regra vigente, filas, tipologias, monitoramento e casos anonimizados. Usar série de cumprimento de SLA para qualificar o prazo. F04.

### 28. §4/E8

> **MTE/SRTEs** (Ator 9) e proteção de dados

**Falha.** Classificar toda a atuação regional como suporte apaga a análise substantiva de recursos e as respostas diretas ao cidadão. Auditoria externa e fiscalização da ANPD também não são etapas do encerramento ordinário da chamada.

**Correção ou evidência necessária.** Desdobrar atendimento visível fora da URA, análise e regularização de cada caso no backstage e credenciamento, capacitação, gestão contratual e controle em suporte. Posicionar SINE, GRTE e ARTE conforme atribuição. F17.

### 29. §4/E7

> sob controle do **TCU**

**Falha.** A redação aproxima o controle externo de gestão de scripts, credenciais e monitoria de rotina. A v1 também usa “fiscalizadas por DPOs” e representa DPO → ANPD como handoff automático.

**Correção ou evidência necessária.** Nomear responsáveis operacionais, segregação de acessos, administração da base de conhecimento e controle interno. Distinguir o papel do encarregado e a comunicação de incidente pelo controlador quando cabível, conforme LGPD arts. 41 e 48. F13.

### 30. §5

> Remuneração por parcela paga

**Falha.** Erro material. O 11/2021 cobrava por modalidade de pagamento e previa item específico de telesserviços URA: R$ 0,53 no instrumento original e R$ 0,71 no 8º apostilamento. Este também listava R$ 12,40 agência, R$ 1,88 crédito em conta, R$ 4,89 canais eletrônicos, R$ 2,54 TED e R$ 2,53 poupança social digital. A referência genérica de R$ 2,25 e a inferência de que se paga apenas parcela não se sustentam.

**Correção ou evidência necessária.** Separar recursos do benefício, remuneração por canal e fiscalização da prestação. Usar a tabela vigente do 07/2026 para inferir incentivos, com unidade de medição, glosa e indicadores. F04, F18.

### 31. §4/E5 e §7

> SLA do **Contrato nº 07/2026 MTE–Caixa**

**Falha.** A v1 converte existência do contrato de pagamentos em evidência sobre SLA da locução e do 0800. O MTE confirma processo 19965.202436/2025-28, vigência de 16/04/2026 a 16/04/2031, objeto e valor global estimado de R$ 383.325.207,75. Os registros localizados não confirmam um SLA da URA ou a cláusula de tratamento de dados citada.

**Correção ou evidência necessária.** Anexar os registros diretos da contratação no MTE/PNCP, obter TR assinado, contrato, anexos, aditivos, tabela e relatórios de fiscalização. Identificar indicadores, unidade e cláusulas antes de desenhar obrigações específicas. F19.

### 32. §7

> sucessor do **Contrato nº 11/2021**

**Falha.** A sequência de objetos é plausível e documentável, mas a versão omite o instrumento histórico e seu Projeto Básico. Sem um quadro de vigência e cláusulas, a v1 transfere desenho antigo para o atual.

**Correção ou evidência necessária.** Citar o 11/2021 com a União, originalmente pelo Ministério da Economia, e seus instrumentos publicados pelo MTE. Comparar expressamente objeto, duração, exclusividade eletrônica, anexos, transição e remuneração com o 07/2026. F04, F18–F19.

### 33. §4/E5

> **Contrato nº 20/2024 MTE–Dataprev**.

**Falha.** O vínculo é real, mas a v1 usa seu número como se fosse prova de SLA da resposta falada. O processo 19958.203556/2024-51 tem objeto amplo de TIC e vigência de 06/09/2024 a 06/09/2027. Seu anexo cobre SD Transacional e Base de Gestão com parâmetros próprios, inclusive CAT02, disponibilidade de 98% e limiar de duas horas na tabela correspondente.

**Correção ou evidência necessária.** Anexar o contrato, TR, catálogo, aditamentos e quadro de glosas, separando processamento e disponibilidade dos sistemas do 0800. Registrar metas como contratuais, sem apresentá-las como resultado observado. F05.

### 34. §4/E6

> **Contrato nº 6059/2021 Caixa–Plansul** ou sucessores

**Falha.** O contrato amplo é real. O DOU liga a Plansul ao Pregão 130/5688-2021 e ao processo 5688.01.0416.0/2021. A abrangência multissítio não comprova dimensionamento, fila de Seguro-Desemprego, metas de abandono ou prestação em dezembro de 2026.

**Correção ou evidência necessária.** Anexar extrato, edital/TR, termos vigentes, lote/site, carteira de serviços, mapa de atendimento e medição. Cruzar com o contrato de pagamento que delimita a URA. F04, F06, F19.

### 35. §6

> em três grandes famílias de responsabilidade

**Falha.** Taxonomia mistura estado da parcela, causa, meio de pagamento e órgão competente. As fontes estão em páginas iniciais ou não demonstram o mapeamento para a URA. Uma rejeição bancária pode acionar fallback, e um bloqueio preventivo da Caixa no pagamento beneficia-se de tratamento com o MTE; não equivale a bloquear a conta.

**Correção ou evidência necessária.** Usar matriz estado × fato gerador × origem × efeito × responsável × ação seguinte × mensagem e nível de validação. Separar indeferimento, exigência, suspensão, cancelamento, rejeição de crédito, bloqueio preventivo de parcela, bloqueio de conta e retorno ao FAT. F01, F04, F07, F15.

### 36. §6

> Bloqueio preventivo por suspeita de fraude na movimentação da Poupança Social Digital

**Falha.** O exemplo adota bloqueio da conta/cartão como explicação de bloqueio da prestação. O Projeto Básico 11/2021 documenta também bloqueio preventivo de parcelas por inconsistências da empresa/trabalhador, comunicação motivada e faculdade de desbloqueio pelo contratante, itens 7.1.23.1–3.

**Correção ou evidência necessária.** Mapear segregadamente antifraude de pagamento, fraude/irregularidade administrativa do Programa e segurança da conta. Verificar os procedimentos e critérios atuais, inclusive a defesa cabível. F04, F07, F15.

### 37. §6

> Divergência de dados bancários, conta encerrada ou inconsistência de titularidade

**Falha.** A descrição para no erro e deixa de fora a contingência. A Resolução 957, art. 20, e a Caixa descrevem rotas de crédito e alternativas, o que afeta diagnóstico e orientação.

**Correção ou evidência necessária.** Mapear conta informada de mesma titularidade, crédito/TED, alternativas Caixa/conta digital e saque em canal cabível. Identificar a causa da recusa, quando há nova tentativa ou troca de canal e o comprovante disponível. F01, F04, F15.

### 38. §6

> Indício de reemprego, percepção de benefício incompatível (ex.: auxílio-doença/aposentadoria), falta de confirmação de vínculo ou requerimento fora do prazo (7 a 120 dias após dispensa).

**Falha.** A lista confunde indício, fato impeditivo e eventos de momentos diferentes. Reemprego pode suspender benefício já concedido, e a retomada do saldo pode ocorrer em situação prevista. O prazo do formal é do 7º ao 120º dia contado da data subsequente à dispensa. Benefício previdenciário continuado tem exceções legais e outros casos exigem avaliar renda.

**Correção ou evidência necessária.** Vincular a Lei 7.998, arts. 3º, 7º e 8º, e a Resolução 957, arts. 22–24 e 35–43. Incluir casos de readmissão/retificação, regra da retomada e estados correspondentes. F07–F08, F15.

### 39. §6

> Ordens judiciais de bloqueio/penhora ou ações trabalhistas com impacto na liberação de parcelas.

**Falha.** A categoria pressupõe bloqueio quando decisões judiciais também podem comprovar direito, ordenar habilitação ou pagamento. Não há demonstração de mensagem própria de penhora na URA nem de impossibilidade técnica ou jurídica de qualquer detalhamento.

**Correção ou evidência necessária.** Separar ordem de bloqueio, controvérsia de conta e concessão/execução judicial. Mapear quem recebe o comando, executa, prova cumprimento e informa o cidadão. Usar Resolução 957 arts. 7º e 34 e TCU 135/2024, sem dar como típica a ramificação de penhora. F07, F15.

### 40. §6

> O mapeamento exato desses códigos e de suas mensagens correspondentes na URA permanece registrado

**Falha.** A ressalva sobre a tabela interna exaustiva é adequada. A falha é usar essa ausência como ponto final para toda codificação. Existem campos de rejeição e leiautes identificados no 11/2021, a chave do requerimento usada no portal e eventos operacionais públicos do eSocial. São objetos distintos.

**Correção ou evidência necessária.** Catalogar só códigos demonstráveis, com sistema e versão. Por exemplo, S-2299 Desligamento e S-2298 Reintegração no eSocial são eventos a montante, e o protocolo de requerimento é uma chave de entrada. Para o retorno de pagamento, citar 7.1.8.17–21 e anexos I, III, IV e V do Projeto Básico; obter inteiro teor dos leiautes e buscar código→estado→locução por LAI. F04, F08, F16, F20.

### 41. §7

> art. 64 § 1º sobre devoluções/rejeições e fluxos operacionais

**Falha.** Citação materialmente errada. O § 1º nomeia a Caixa agente pagador. O art. 21 trata do prazo de disponibilidade e devolução, e os arts. 64–66 cobrem recursos, DSD, retorno e remuneração em seus respectivos dispositivos. O intervalo 27–34 também inclui matérias distintas de recurso, como recebimento por sucessores no art. 34.

**Correção ou evidência necessária.** Usar texto direto da Resolução 957, associar cada artigo ao fato correspondente e registrar a versão e alterações pertinentes ao recorte. A alteração da Resolução 1.031/2025 versa sobre trabalhador resgatado. F15.

### 42. §7

> define as atribuições legais entre MTE/CODEFAT e agente pagador (Caixa).

**Falha.** Em vez de discriminar a base de cada competência, a v1 comprime Lei 7.998, resolução e contratação. O art. 15 da lei admite pagamento por bancos oficiais e postos credenciados, ao passo que a regra específica da Caixa aparece no art. 64, § 1º, da Resolução 957.

**Correção ou evidência necessária.** Amarrar Constituição art. 7º, II, Lei 7.998 (elegibilidade, gestão do FAT e pagamento), Resolução 957 e contrato de execução. F04, F15, F19.

### 43. §7

> Marco regulamentar federal recente citado no ecossistema de gestão/governança

**Falha.** O Decreto 12.764/2025 é regimental. A fórmula vaga esconde que seu Anexo I distribui competências do MTE em vez de normatizar o menu telefônico da Caixa.

**Correção ou evidência necessária.** Referenciar o decreto direto e seus dispositivos de estrutura, Secretaria de Proteção ao Trabalhador e competências de gestão de benefícios, em conjunto com a Portaria 2.130/2026. F17.

### 44. §7

> Disciplina as atribuições dos Setores de Benefícios das SRTEs na análise de recursos administrativos e pendências

**Falha.** A Portaria MTE 2.130, de 2/12/2026, existe e tem link direto. O art. 28, I–VIII, cobre também operação em sistemas oficiais, apoio à apuração, capacitação, demandas judiciais e dos órgãos de controle, apoio ao SINE/GRTE/ARTE, credenciamento e respostas digitais. O art. 36 distingue setores das Gerências Regionais.

**Correção ou evidência necessária.** Vincular dispositivo e ator a cada fase; verificar corte temporal e distinguir função regimental de interface ou procedimento concreto do 0800. F17.

### 45. §7

> vedação à exigência repetida de dados já custodiados pela Administração Pública

**Falha.** Paráfrase alarga o art. 3º, XIII, da Lei 14.129: a vedação recai sobre exigir nova prova de fato já comprovado mediante documento ou informação válida. Os incisos IX–XIV cobrem aspectos relacionados e o art. 2º, II, delimita aplicação a estatais prestadoras de serviço público. Uma reautenticação necessária e proporcional exige análise própria.

**Correção ou evidência necessária.** Aplicar art. 3º, IX–XIV, e conferir Lei 13.460, arts. 4º e 10-A, Lei 14.534/2023 e Decreto 9.094/2017 conforme o agente e o caso. Usar os fundamentos do item 9.1 do TCU para a duplicação a montante. F08, F10.

### 46. §7

> base para interoperabilidade MTE ↔ Dataprev ↔ Caixa

**Falha.** Decreto 10.046/2019 não demonstra que exista integração nem autoriza indiscriminadamente o compartilhamento de dados pessoais. O STF condicionou a interpretação a finalidade específica, compatibilidade, necessidade e salvaguardas.

**Correção ou evidência necessária.** Verificar alcance do decreto para cada entidade/operação, decisões da ADI 6.649 e ADPF 695, elementos do instrumento de compartilhamento e regras de segurança. F13, F21.

### 47. §7

> **MTE como Controlador** e **Caixa como Operadora**

**Falha.** A LGPD define papéis funcionais. A cláusula 5.3.24 citada está sem lastro documental e o quadro combina hipótese com evidência primária. O mesmo agente pode ter papéis distintos em pagamento sob instrução, operação de conta e prevenção a fraude.

**Correção ou evidência necessária.** Obter o TR do processo identificado e matriz de tratamento por finalidade, instruções, acesso, retenção, subcontratação e responsabilidades por incidente. Incluir Dataprev e operadores do atendimento quando pertinentes. F05, F13, F19.

### 48. §7

> estabelece a distinção regulatória entre central de autoatendimento/relacionamento

**Falha.** O Decreto 13.135/2026 regulamenta o SAC nas relações de consumo e não classifica telefones da Caixa pelo número. A v1 usa o ato para firmar distinção categórica sem testar o enquadramento da demanda de consumo, além de omitir data e transição do Decreto 11.034/2022.

**Correção ou evidência necessária.** Citar diretamente o Decreto 13.135, com vigência e revogação. Onde aplicável, testar limite de níveis do art. 13, telefone e acesso humano dos arts. 14–15 e regras de registro e encaminhamento. Fundamentar à parte o tratamento de consulta de política pública e de reclamação sobre serviço bancário. F12.

### 49. §7

> **[Resolução CMN nº 4.860/2020](https://www.bcb.gov.br/)**

**Falha.** A homepage do BCB é um link genérico e a competência da Ouvidoria não foi ligada a dispositivo, condição de acesso ou prazo.

**Correção ou evidência necessária.** Usar o normativo direto no BCB, verificar regra para demanda não solucionada pelos canais primários e prazo de resposta em regra de até dez dias úteis, ressalvadas as condições de prorrogação. A página da Caixa comprova o telefone. F01, F14.

### 50. §7

> limita o que pode ser detalhado por telefone sem autenticação robusta e o escopo de compartilhamento

**Falha.** A LC 105/2001 protege operações financeiras. Ela não prescreve, por si, fator de autenticação da URA, sigilo uniforme de todos os dados administrativos do benefício ou proibição genérica de explicar critérios ao titular.

**Correção ou evidência necessária.** Relacionar dados de conta/extrato e dados administrativos com normas e finalidades próprias. Identificar política específica, base legal e autorização para informar o titular ou procurador. F13.

### 51. §7

> garante direito à informação clara, atendimento adequado e previsão de prazos.

**Falha.** A descrição abstrata da Lei 13.460 perde critérios verificáveis. O relatório não confronta a Carta de Serviços, etapas, canais, requisitos, prazo e mecanismos para consultar o andamento; também confunde prazo estimado com garantia individual de solução.

**Correção ou evidência necessária.** Usar arts. 4º, 5º e 7º e a ficha oficial do serviço. Verificar prazos/contexto por caso e, para decisão após instrução, Lei 9.784, art. 49, que prevê até 30 dias a partir do fim da instrução, prorrogáveis por igual período com motivação expressa. Comparar com as recomendações de monitoramento do TCU, observando seus destinatários. F02, F08, F10.

### 52. §7

> fiscalização sobre controles, governança de dados e execução contratual dos serviços do Seguro-Desemprego.

**Falha.** Apresentação conjunta descaracteriza os dois acórdãos. O 135/2024 examina regularidade/eficiência dos pagamentos com recorte de janeiro de 2018 a junho de 2022. Traz fragilidades de controles e governança Dataprev, reemprego, vínculos públicos, acúmulo e acompanhamento de recursos/concessões judiciais. O 1.621/2026 examina a qualidade digital do MTE no Portal e na CTPS Digital.

**Correção ou evidência necessária.** Citar inteiro teor, escopo e achados aplicáveis individualmente. Relacionar o 135/2024 aos controles a montante e o 1.621/2026 a dados duplicados, comunicação, recursos e canais do MTE. Procurar monitoramento e execução das deliberações; não tratar diagnóstico histórico como estado persistente verificado. F07–F08.

### 53. §8.1/FP-01

> Latência de atualização ou divergência entre eSocial, Empregador Web, CNIS/Dataprev e apps da Caixa

**Falha.** O FP agrupa falhas com donos e causas diferentes. O TCU documentou obrigação duplicada do empregador, requerimento dependente do número gerado por ele e atraso no processamento de eventos como a readmissão. Divergência entre status exibido e crédito no banco é outro mecanismo, também abordado pelo TCU.

**Correção ou evidência necessária.** Criar pontos distintos para dupla entrada, dependência do número, captura/retificação de evento, conciliação de pagamento e desatualização de interface. Para cada um, registrar sintoma, origem, responsável, impacto e evidência datada. F08, F16, F20.

### 54. §1 e §8.1/FP-07

> exigência de redigitação ou reinformação de CPF, NIS/PIS e data de nascimento

**Falha.** A v1 elege hipótese telefônica como exemplo recorrente e omite o caso mais bem documentado de *once-only*: o mesmo desligamento prestado pelo empregador em dois sistemas. Também deixa sem exame a exigência de prova já disponível durante saneamento ou recurso.

**Correção ou evidência necessária.** Registrar o achado comprovado nos itens 2.1.1 e 9.1 do TCU 1.621/2026 e o prazo de 180 dias da determinação. Distinguir nova prova evitável, perda de contexto, reautenticação e necessidade de documento novo. Obter evidência de implementação e auditar casos de reapresentação antes de afirmar outras violações. F08, F10.

### 55. §3/E8 e §6

> O trabalhador é remetido ao MTE (158, Carteira de Trabalho Digital ou SRTEs)

**Falha.** A orientação omite o fluxo que começa após o encaminhamento: diferença entre correção de base, defesa e recurso, canal por hipótese, intimação, juntada, análise e nova decisão. A demora e a ausência de acompanhamento são passíveis de gerar novas chamadas.

**Correção ou evidência necessária.** Mapear notificação/anuência (art. 8º), prazo recursal de 120 dias contados da notificação (art. 27, § 2º), hipótese específica de novo recurso (art. 28, § 2º) e defesa por indício de fraude. Verificar rotas da CTPS Digital/Emprega Brasil e SRTE/SINE segundo o caso e o prazo pós-instrução da Lei 9.784. F02, F08, F15, F22.

### 56. §8.1/FP-05

> omite a causa-raiz, o órgão responsável (Caixa vs. MTE) e o prazo de solução.

**Falha.** Além da hipótese de locução, ficou ausente uma sequência de falhas documentadas pelo TCU no digital: mensagens que agrupam motivos, orientação insuficiente de correção/reprocessamento, recursos em canais fragmentados, limite de 500 caracteres e 1 MB por anexo, juntada após protocolar, demora da análise e pouca previsibilidade.

**Correção ou evidência necessária.** Catalogar como falhas do entorno digital e potenciais gatilhos para o telefone, com referência aos itens 9.2.1–3 e 9.2.7. Confirmar versões vigentes e medir quais de fato motivam chamadas ao 0800. F08.

### 57. §3/E5

> data de liberação e canal de crédito

**Falha.** A v1 não modela relógios nem condições que geram dúvidas. Habilitação, parcela emitida, disponibilização, crédito ou saque, devolução e eventual reemissão têm consequências distintas. A FAQ da Caixa e a Resolução devem ser conciliadas quando a redação sobre as parcelas subsequentes parecer divergir.

**Correção ou evidência necessária.** Usar arts. 12, 20–21 e 64–66 e o projeto contratual para identificar data do requerimento, cronograma, crédito, prazo de 67 dias e retorno ao FAT. Atribuir estados diferentes aos dados do MTE, ao aviso da URA e ao crédito efetivo. F01, F04, F15.

### 58. §4/E8

> movimento liquidado/rejeições

**Falha.** A v1 omite a preparação anterior ao retorno: programação de recursos e de lotes, validação e recebimento, direcionamento do crédito ou saque, rejeição, ajuste, conciliação, extratos e ateste. Também não trata falhas em lote, falha/refação de processamento ou insuficiência de suprimento como hipóteses distintas.

**Correção ou evidência necessária.** Acrescentar trilhas de autorização financeira, processamento e conciliação. Identificar entradas, saídas, responsáveis, tratamento de exceções, comprovação e reflexo no status. O histórico documenta o processo e o caminho de insuficiência nos itens 18.9–18.13; validar equivalentes vigentes. F04–F05, F15.

### 59. §4/E5

> Normativos operacionais internos e SLA

**Falha.** Faltam processos de suporte que tornam a operação auditável: gestão e versionamento das locuções, base de conhecimento, treinamento, monitoria e análise de reclamações, gestão de níveis de serviço, reporte ao contratante e correção de falhas. A evidência pública histórica inclui relatório analítico mensal das chamadas e leiaute, omitidos pela v1.

**Correção ou evidência necessária.** Separar configuração/validação da URA, produção de conhecimento, observabilidade técnica, gestão de incidente e fiscalização/ateste. Citar o Projeto Básico, itens 7.1.8.21 e 7.1.22, e o TCU 1.621/2026, itens 9.2.4–9.2.8 para os canais do MTE. Pedir equivalentes atuais da Caixa. F04–F05, F08.

### 60. §8.2

> Não existem painéis públicos abertos em tempo real

**Falha.** Uma alegação universal de ausência esconde o alcance da busca, e a falta de painel em tempo real não implica falta de evidência periódica. A v1 não identifica os “relatórios públicos disponíveis” que invoca, ignora o reporte contratual histórico e omite estatísticas do PDET e dados empíricos do TCU. No parágrafo 152 do relatório do Acórdão 1.621/2026, dados consolidados do MTE para 2025 apontam 113.809 dos 479.226 recursos analisados (24%, arredondados) concluídos em mais de 30 dias. Em São Paulo, a proporção foi de 51%. O indicador mede análise de recursos, sem estimar recontato ou espera no 0800.

**Correção ou evidência necessária.** Registrar fontes consultadas, separar estatísticas do benefício, indicadores do 158 e da URA Caixa. Usar dados do PDET para contexto (requerentes/segurados/parcelas conforme metadados) e os apêndices do TCU para experiência digital e prazos; reportar os limites de cada amostra. Pedir relatório mensal anonimizado da URA por assunto e versão do leiaute. F04, F08, F23.

### 61. §8.2

> percentual de chamadas repetidas pelo mesmo CPF (*failure demand*)

**Falha.** A unidade é conceitualmente errada: repetição por CPF não demonstra falha nem que se trata do mesmo problema. Também faltam definições de retenção, abandono, TME/TMA e tratamento de quem desliga antes de se identificar.

**Correção ou evidência necessária.** Pedir dicionário de eventos e denominadores, por etapa, assunto, horário e modalidade. Distinguir tentativa, chamada, atendimento e episódio; usar correlação pseudonimizada e motivo, quando admissível. Separar contenção, sucesso da consulta e abandono, com distribuição de tempos.

### 62. §9/LAC-02

> ou exige-se nova coleta verbal?

**Falha.** A pergunta LAI é binária e pode excluir casos em que existe *screen-pop* acompanhado de validação necessária, transferência parcial ou exceção. Também deixa de fora o histórico do mesmo caso entre contatos.

**Correção ou evidência necessária.** Pedir documentos existentes sobre campos transferidos/mascarados, registro de autenticação, meios acessíveis, justificativa de nova coleta, identificadores de demanda e trilha por canal. Se SAC aplicável, testar art. 18 do Decreto 13.135 quanto a protocolo e histórico. F12–F13.

### 63. §9/LAC-04

> Qual o valor unitário atualizado pago pelo FAT à Caixa por parcela

**Falha.** A pergunta pressupõe uma tarifa única e um SLA do 0800 no novo contrato. A tabela histórica contradiz a unidade única. As cinco perguntas da v1 também deixam sem artefato alvo o controle de recursos, a conciliação, a integração determinada pelo TCU e a cobertura do contrato de atendimento.

**Correção ou evidência necessária.** Pedir documentos existentes: Contrato 07/2026, TR, anexos, tabela por item, medição de URA, gestão de mudanças e conciliação; à Dataprev/MTE, leiautes, relatórios de glosa e implantação do item 9.1; à Caixa, TR e mapa de serviços de atendimento, scripts, requisitos de acessibilidade e catálogo de incidentes em forma anonimizada. F04–F06, F08, F18–F19.

## Fontes verificadas e referências para correção

| ID | Fonte e localização relevante |
| --- | --- |
| F01 | Caixa [Seguro-Desemprego](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx), [FAQ do Seguro-Desemprego](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx), [Atendimento](https://www.caixa.gov.br/atendimento/Paginas/default.aspx) e [SIC](https://www.caixa.gov.br/acesso-a-informacao/Paginas/sic.aspx). A página geral cobre vários serviços. A FAQ associa a consulta de parcelas ao 0800. |
| F02 | Gov.br [Solicitar o Seguro-Desemprego](https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego) e [Cadastrar recurso relativo ao Seguro-Desemprego](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego). |
| F03 | MTE [Central Alô Trabalho 158](https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2023/marco/central-alo-trabalho-158). |
| F04 | MTE [Contrato 11/2021, extrato e Projeto Básico](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/11_2021.pdf), cláusula 5, Projeto Básico 7.1.8.17–21, 7.1.22–23, seção 18 e relação de anexos. Instrumento histórico. |
| F05 | MTE [Contrato 20/2024 e Termo de Referência](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf) e [cadastro com alterações](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/2024). Tabelas de níveis de serviço, disponibilidade e glosas do Seguro-Desemprego. |
| F06 | DOU [10º aditivo Caixa–Plansul](https://pesquisa.in.gov.br/imprensa/servlet/INPDFViewer?captchafield=firstAccess&data=13%2F08%2F2024&jornal=530&pagina=97#page=1) e [2º aditivo](https://pesquisa.in.gov.br/imprensa/servlet/INPDFViewer?captchafield=firstAccess&data=04%2F05%2F2022&jornal=530&pagina=38#page=1), relativos ao Contrato 6059/2021. O extrato comprova objeto geral de telesserviços. |
| F07 | TCU [Acórdão 135/2024–Plenário](https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/135/2024/Plen%C3%A1rio), TC 013.702/2019-0, relatório, voto e deliberação. Complemento histórico sobre contratação da Dataprev em [Acórdão 1.606/2023–Plenário](https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/1606/2023/Plen%C3%A1rio). |
| F08 | TCU [Acórdão 1.621/2026–Plenário e relatório](https://pesquisa.apps.tcu.gov.br/documento/acordao-completo/%2A/NUMACORDAO%253A1621%2520ANOACORDAO%253A2026/DTRELEVANCIA%2520desc%252C%2520NUMACORDAOINT%2520desc/0), em especial seção 2 e itens 9.1–9.5, e [notícia institucional com escopo e achados](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais). A Pesquisa Integrada usa página dinâmica; também foi consultado o texto indexado. |
| F09 | Caixa [Atendimento em Libras](https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx). |
| F10 | [Lei 14.129/2021](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14129.htm), [Lei 13.460/2017](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13460.htm), [Lei 14.534/2023](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2023/lei/l14534.htm), [Decreto 9.094/2017](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/decreto/d9094.htm), [Decreto 8.373/2014](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/decreto/d8373.htm). |
| F11 | [Documento público com inventário de sistemas da Caixa, p. 78](https://www.rj.gov.br/proderj/sites/default/files/arquivos-andamento/CONTRATOS_PART2_VERT.pdf#page=78). Confirma a denominação do SISDE no inventário, sem provar seu uso pelo 0800. |
| F12 | [Decreto 13.135/2026](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/decreto/d13135.htm), DOU de 13/10/2026, arts. 1º, 13–15 e 18–25. Revoga o Decreto 11.034/2022, com vigência 20 dias após publicação. Para SAC enquadrado, art. 14, § 1º, prevê humano das 8h às 20h, sete dias por semana; art. 15 traz tempos; arts. 18–19 disciplinam histórico, protocolo e gravações; art. 21, prazo geral de sete dias corridos para demandas não urgentes. Esses parâmetros não foram imputados automaticamente ao 0800. |
| F13 | [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm), arts. 5º, 6º, 23–26, 37, 39, 41 e 48, e [LC 105/2001](https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp105.htm), art. 1º. |
| F14 | BCB [Resolução CMN 4.860/2020](https://bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=4860&tipo=RESOLU%C3%87%C3%83O+CMN). |
| F15 | [Lei 7.998/1990](https://www.planalto.gov.br/ccivil_03/leis/l7998.htm), [Resolução CODEFAT 957/2022, texto original](https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf) e [índice de resoluções e alterações do FAT](https://portalfat.mte.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/). |
| F16 | MTE [Empregador Web](https://sd.maisemprego.trabalho.gov.br/) e [manual oficial do Empregador Web](https://portalfat.mte.gov.br/wp-content/uploads/2016/03/Manual_usuario_empregador_web_versao_2014.pdf), de versão histórica. O TCU reproduz a tela do número do requerimento na figura 1 do relatório de F08. |
| F17 | [Decreto 12.764/2025](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/decreto/d12764.htm), Anexo I, e [Portaria MTE 2.130/2026, Regimento Interno das SRTEs](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/institucional/regimento-interno/portaria-mte-no-2-130-de-2-de-dezembro-de-2026_regimento-interno-das-srtes.pdf), arts. 28 e 36. |
| F18 | MTE [8º apostilamento ao Contrato 11/2021](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/8Termo_de_Apostilamento.pdf), tabela de tarifas reajustadas. Quantidades na tabela são projeções multianuais de contrato, distintas de volumes observados da fila. |
| F19 | MTE [registro do Contrato 07/2026](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/pca/2026-1), processo 19965.202436/2025-28, e referências de consulta no PNCP [contratação](https://pncp.gov.br/app/editais/23612685000122/2026/7) e [contrato](https://pncp.gov.br/app/contratos/23612685000122/2026/12). O cadastro oficial do MTE foi lido. A íntegra do novo instrumento e de seu TR não foi validada nos documentos acessíveis, o que limita a conclusão sobre seu conteúdo. |
| F20 | eSocial [leiautes S-1.3, NT 07/2026](https://www.gov.br/esocial/pt-br/documentacao-tecnica/leiautes-esocial-versao-s-1-3-nt-07-2026-rev-20-10-2026), eventos S-2298 e S-2299. |
| F21 | [Decreto 10.046/2019](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2019/decreto/d10046.htm) e STF [ADI 6.649](https://portal.stf.jus.br/processos/listarProcessos.asp?classe=ADI&numeroProcesso=6649), julgada com a ADPF 695. |
| F22 | [Lei 9.784/1999](https://www.planalto.gov.br/ccivil_03/leis/l9784.htm), art. 49. |
| F23 | MTE [Estatísticas do Seguro-Desemprego – PDET](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/seguro-desemprego) e [ficha oficial de acesso](https://www.gov.br/pt-br/servicos/acessar-estatisticas-do-seguro-desemprego). |

## Limite de aceitação da v1

Para uso como AS-IS verificável, o blueprint precisa demonstrar todos os caminhos atribuídos à URA e preservar a distinção entre o que a Caixa publica, o que o contrato exige, o que o TCU observou no MTE e o que foi visto numa chamada real. A reconstituição prioritária começa com o contrato e o projeto histórico já públicos, o TR vigente, a árvore de atendimento datada e os fluxos de pagamento e de recurso rastreados por estado e ator. Até essa verificação, o transbordo humano no ramo de Seguro-Desemprego e seus detalhes operacionais devem constar como pontos em aberto.

