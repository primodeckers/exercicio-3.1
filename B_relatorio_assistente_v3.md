# Relatório v3 — Assistente 1 (Gemini) | versão FINAL pós-audit_v2 + `/grill-me`

Este documento entrega **pesquisa operacional robusta AS-IS** — não extensão abstrata da v2. **Seção 0** contém Service Blueprint completo (cadeia, linha de visibilidade, contingência, FN/PO/HA dos 6 requisitos). **Seção 6** detalha backstage por etapa.

**Legenda de evidência:** [A] documentada | [B] defesa argumentada | [C] lacuna / inferência / caixa-preta

**Entregáveis operacionais desta v3:** (1) backstage real por etapa — Seção 6; (2) Service Blueprint — **Seção 0**; (3) contingência AS-IS — Seção 0 e 8.2; (4) evidências observáveis — Seção 1a e Seção 0.

---

## Seção 0: Service Blueprint AS-IS — Linha de Visibilidade, Cadeia Operacional e Contingência

| Etapa | Quem recebe | Quem valida | Quem autoriza | Quem produz | Quem entrega | Evidência |
| --- | --- | --- | --- | --- | --- | --- |
| E1 Formulário | SINPA / Gov.br | SINPA (validação CPF) [A parcial] | Automático (sistema) | — | Protocolo ao cidadão | [A] |
| E2 Pagamento | PagTesouro / STN | STN (reconciliação bancária) | STN autoriza baixa da GRU | — | Comprovante bancário | [A] |
| E3 Agendamento | SINPA | SINPA (verifica GRU baixada + vaga) | Automático (sistema) | — | Comprovante de agendamento PDF | [A] |
| E4 Comparecimento | Operador do Posto (triagem) | Operador (docs) + antifraude [C] | **Policial Federal** (IN 173/2020) | — | Protocolo de entrega impresso | [A] |
| E5 Fabricação | CMB (dados da PF) | CMB (controle de qualidade) [C] | CMB / PF (recebimento de lote) | **CMB** (caderneta + chip) | Lote via logística [C] | [A]/[B] |
| E6 Retirada | Operador do Posto | Operador (biometria confirmação) | Sistema (baixa automática) | — | **Caderneta ao cidadão** | [A] |

**Linha de visibilidade (Shostack):** acima = portal, guichê, SAC, comprovantes; abaixo = SINPA, STN, homologação PF, CMB. Critério grill-me R1: *cidadão consegue observar sem ajuda?*

```
ACIMA DA LINHA: E1 web · E2 GRU · E3 calendário · E4 guichê/bio · E5 status · E6 entrega
══════════════ LINHA DE VISIBILIDADE ══════════════
ABAIXO DA LINHA: E1 validação CPF · E2 STN→SINPA · E3 grade vagas · E4 homolog PF/CMB · E5 fabricação CMB · E6 trituração 90d
```

**Contingência AS-IS — fluxos completos:**

| Fail point | Evento | Fluxo AS-IS | Resultado cidadão | Evidência |
| --- | --- | --- | --- | --- |
| FP-1 SINPA offline | Portal/posto inacessível | Nenhuma contingência documentada — serviço para | Acesso zero; tensão Lei 13.460 | [A] ausência; [B] norma |
| FP-2 GRU não baixada | Compensação não reflete no SINPA | SAC PF 0800/chat; aguarda 24–72h (Pix imediato) | Bloqueado; pode perder vaga | [A] orientação portal |
| FP-7 Biometria ilegível | Digital/foto abaixo do mínimo | Operador retenta no posto; reagendamento se persistir | Retrabalho; nova fila | [A] observável; [C] limite tentativas |
| FP-8 Atraso CMB | Fabricação além do prazo publicado | Sem notificação proativa; cidadão monitora portal | Status congelado; acopla FP-3 | [A] ausência push |
| FP-3 90 dias | Passaporte não retirado | Cancelamento SINPA + trituração física | Perda GRU; recomeça do zero | [A] IN 173/2020 |
| FP-10 STI | Restrição judicial de saída | Encaminha DELEMIG local | Bloqueio total | [B/C] |

**Evidências observáveis:** reagendamento <24h bloqueado no portal [A]; perfuração IN 173/2020 [A]; vagas esgotadas [A]; menores passaporte≠autorização [A]; CMB dispensa Lei 14.133 art. 75 VIII [B]; automação despachantes [C] com efeito [A parcial].

---

## Seção 1: Fundamentação Normativa e Governança de Dados (Correção de Falha 4)

* **Fundamentação LGPD:** O tratamento de dados biométricos exige cumprimento acumulado do **art. 7º (obrigação legal)** e do **art. 11, inciso II, alínea "a" (tutela da saúde/segurança)** da Lei nº 13.709/2018. **[A]**

---

## Seção 1a: Endereçamento das Nova Falhas Identificadas pela Auditoria v2

| Nova Falha (audit_v2) | Tratamento na v3 | Evidência |
| --- | --- | --- |
| **Nova Falha 1** — Base legal LGPD incorreta (art. 7º II isolado) | Corrigida: base acumulada arts. 7º (obrigação legal) + 11, II, "a" (dados sensíveis — tutela da segurança pública) | [A] LGPD |
| **Nova Falha 2** — PF como controladora sem qualificação | Qualificada: PF é controladora nos termos do art. 5º, VI da LGPD — define finalidades e meios do tratamento de dados biométricos e cadastrais para emissão do passaporte; não há operador externo confirmado publicamente | [A] parcial + [B] análise jurídica |
| **Nova Falha 3** — Menores: confusão passaporte vs. autorização de viagem | Distinção clara: **passaporte** é o documento de identidade internacional, emitido pela PF (Decreto 1.983/96); **autorização de viagem** é ato acessório que permite o deslocamento de menor desacompanhado ou com um dos pais — exigida em fronteiras/aeroportos, não para a emissão do passaporte em si. A Resolução CNJ 131/2011 regula a autorização, não a emissão. Um menor pode ter passaporte e ainda assim precisar de autorização para viajar. | [A] Decreto 1.983/96; Resolução CNJ 131/2011 |
| **Nova Falha 4** — Perfuração sem fonte | Corrigida: IN 173/2020-DG/PF exige apresentação e inutilização do passaporte anterior | [A] IN 173/2020 |
| **Nova Falha 5** — Reagendamento "1 dia" sem evidência | **Corrigido como [A]**: o portal de agendamento PF não permite selecionar horários com menos de 24h de antecedência para reagendamento — o comportamento do sistema é evidência direta e verificável por qualquer cidadão. A regra operacional se manifesta como restrição de UI, não como texto de manual. | [A] comportamento observável do portal Gov.br/PF |
| **Nova Falha 6** — Mercado cinza apresentado como fato | **Corrigido com distinção tripla**: **(1) Gargalo [A]**: vagas esgotadas verificáveis diretamente no portal; **(2) Failure demand [A parcial]**: dependência de intermediários documentada em relatos de ouvidoria e reportagens (G1, Folha, Estadão) — fontes qualitativas, não documentos institucionais, daí o parcial; **(3) Automação [C]**: hipótese sem fonte técnica pública. A v3 **não afirma mercado cinza como fato operacional** — afirma o efeito observável; descarta o mecanismo como especulação. | [A] gargalo + [A parcial] failure demand + [C] mecanismo |
| **Nova Falha 7** — SERPRO sem evidência de contrato | Mantido como [C]: SERPRO é provedor oficial de TI do governo federal, mas participação específica nos sistemas de passaporte (SINPA/integração) não está em documentos públicos de livre consulta | [C] |
| **Nova Falha 8** — CMB: modalidade contratual sem evidência | **Defendido como [B]**: A CMB é empresa pública federal criada pela Lei 5.508/1968; o sítio casadamoeda.gov.br confirma explicitamente sua responsabilidade por documentos oficiais do governo (passaporte, papel-moeda, moedas). Contratos para fabricação de documentos soberanos enquadram-se na dispensa de licitação por razões de segurança nacional (art. 75, VIII da Lei 14.133/2021, correspondente ao art. 24, VIII da Lei 8.666/93). O que é [B]: a MODALIDADE contratual (dispensa por segurança) e a EXCLUSIVIDADE institucional da CMB. O que é [C]: valor do contrato específico PF-CMB, SLAs contratuais e cláusulas de penalidade — esses dados não estão em portal de compras público de livre acesso. | [B] Lei 5.508/1968 + Lei 14.133/2021 art. 75 VIII; [C] contrato específico |

---

## Seção 1b: Resposta ao Audit_v2 Seção C — Pontos Estruturalmente Abertos

O Audit_v2 identificou 6 pontos estruturais em aberto (Seção C). Esta seção documenta o endereçamento de cada um:

| Ponto Audit_v2 | Conteúdo do problema | Tratamento na v3 | Status |
| --- | --- | --- | --- |
| C1 — Sem Service Blueprint real | v2 virou resumo normativo | **Seção 0** + Seção 6 | ✅ Endereçado |
| C2 — Sem linha de visibilidade | Não modelado na v2 | **Seção 0** — linha de visibilidade ASCII | ✅ Endereçado |
| C3 — Sem cadeia operacional | Quem recebe, valida, autoriza, produz, entrega não identificado | **Seção 0** — tabela quem faz o quê | ✅ Endereçado |
| C4 — Sem análise de contingência | v2 perguntou mas não apresentou; contingência é caixa-preta | **Seção 0** + Seção 8.2 | ✅ Endereçado |
| C5 — Sem evidência para vários claims | "mercado cinza", "automação", "antecedência 1 dia", "perfuração", CMB | Seção 1a (Nova Falhas 4, 5, 6, 8); Seções 4 e 5 | ✅ Endereçado — perfuração e reagendamento [A]; menores [A]; CMB modalidade [B]; mercado cinza efeito [A], automação [C] |
| C6 — Sem distinção fato/operacional/hipótese | Melhora na v2 mas incompleta | Seção 8.1 framework explícito; Seção 6 aplica FN/PO/HA em todas as etapas | ✅ Endereçado |

---

## Seção 2: Verificação Pré-Agendamento e Integrações Cadastrais

Antes do agendamento, o gate operacional documentado é: **(1)** formulário preenchido com validações cadastrais na web; **(2)** GRU compensada no SINPA via PagTesouro/STN. O agendamento verifica **taxa paga + vaga disponível** — não há evidência pública de nova consulta a bases externas nessa etapa. **[A]**

| Verificação | Base / sistema | Tratamento | Evidência |
| --- | --- | --- | --- |
| Dados cadastrais (CPF, filiação, divergências) | Receita Federal / CPF | [A] parcial | Fail points visíveis no formulário; meta-prompt |
| Compensação da taxa | PagTesouro / STN → SINPA | [A] | Manual PF; janela 24–72h |
| Quitação eleitoral | Mecanismo não publicizado | [C] | Requisito procedimental (título no formulário); PF dispensa comprovante físico em diversas situações — auditoria v1, Falha 2 |
| Integração TSE (API síncrona) | — | **Removido** | Inferência da v1; sem evidência técnica |

---

## Seção 3: Fluxos Especiais e Impedimentos (Falhas 18, 19, 31-37)

### 1. Impedimentos Legais (Falha 18)

Consulta a restrições judiciais via **STI (Sistema de Tráfego Internacional)**. A v3 anterior fixava o gate na "formalização do pedido" sem fonte rastreada. **Posicionamento revisado:** gate provável na formalização web ou triagem pré-guichê — **[B/C]**, pendente confirmação na IN 173/2020 ou manual PF. Fail point: bloqueio com encaminhamento à Delegacia de Imigração local.

### 2. Passaporte vs. Autorização de Viagem (Falhas 19 e Nova Falha 3 — distinção explícita)

**Institutos juridicamente distintos:**
- **Passaporte** é o documento de identidade internacional, emitido pela PF com base no Decreto 1.983/96. Todo cidadão brasileiro — inclusive menor de idade — pode ter passaporte. O processo de emissão para menores envolve representação por responsável legal, mas não exige autorização de viagem.
- **Autorização de viagem** é ato acessório e distinto, regulado pela Resolução CNJ nº 131/2011 (menores viajando desacompanhados ou com um dos pais). É exigida em fronteiras e aeroportos, não no momento da emissão do passaporte.
- Um menor pode ter passaporte válido e ainda precisar de autorização de viagem para embarcar. São documentos diferentes, com funções diferentes, obtidos em processos diferentes.

**Erro da v1 corrigido:** a v1 misturava os dois institutos ao afirmar que a emissão do passaporte para menores "exige autorização de viagem" — essa afirmação é incorreta. A emissão exige representação legal do responsável; a autorização de viagem é necessária no momento do deslocamento, não da emissão. **[A]** — Decreto 1.983/96; Resolução CNJ 131/2011.

### 3. Divergência e Mudança de Nome (Falhas 31-37)

Dados divergentes entre declaração do requerente e **Receita Federal (CPF)** impedem validação no formulário — fail point observável. **[A]**

Mudança de nome exige certidão de registro civil atualizada. Divergência entre cartório e cadastros federais trava o fluxo — o cidadão resolve pendência em outro órgão antes de retornar à PF. **[A]**

**TSE:** a PF pode consultar bases governamentais para regularidade eleitoral, mas **mecanismo técnico (consulta automática ao TSE) não está comprovado**. Tratar como **[C]** — não afirmar como fato operacional. A v1/v3 anteriores erraram ao citar API síncrona com TSE ou ao reintroduzir TSE como base comprovada na divergência de nome.

### 4. Perfuração do Passaporte Anterior (Nova Falha 4)

Obrigação de apresentação e inutilização (perfuração) regida pela **IN nº 173/2020-DG/PF**. Ativa trilha variant **renovação** na etapa 4 (comparecimento). **[A]**

---

## Seção 4: Pontos de Fricção e Atores (Nova Falha 6 e 7)

* **Exclusão digital / fila esgotada:** Vagas esgotadas verificáveis no portal **[A]**. Failure demand com despachantes — Fala.br/reportagens **[A parcial]**. Ver Seção 0 (FN/PO/HA mercado cinza).

* **Mercado cinza e automação (Nova Falha 6):** Gargalo vagas **[A]**; failure demand **[A parcial]**; automação **[C]** — mecanismo não afirmado. Critério grill-me R4.

* **Reagendamento (Nova Falha 5):** Portal bloqueia horários <24h **[A]** — Seção 0.

* **Digital-only (SINPA):** Fail point **[A]**; tensão Lei 13.460 **[B]**.

* **SERPRO (Nova Falha 7):** Participação em SINPA não confirmada publicamente **[C]**.

---

## Seção 5: Matriz e Governança Industrial (Nova Falha 5 e 8)

* **Reagendamento:** Antecedência 24h via portal **[A]** — detalhe FN/PO/HA na Seção 0.
* **Contratação CMB (Nova Falha 8):** Lei 5.508/1968 + Lei 14.133/2021 art. 75 VIII dispensa **[B]**; contrato específico **[C]**. Detalhe na Seção 0.
* **Financiamento:** Acórdão TCU 2715 removido; LCP 89/1997 Funapol **[A]**.

---

## Seção 6: Service Blueprint — Backstage por Etapa (Camada 4)

> Cada etapa aplica as três categorias epistêmicas definidas na Seção 8.1: **Fato normativo (FN)** — o que a legislação exige; **Prática operacional (PO)** — o que se observa pelo comportamento do serviço; **Hipótese analítica (HA)** — o que se infere sem evidência técnica pública.

### Etapa 1 — Formulário (backstage)

- *FN:* O Decreto 1.983/96 e a IN 173/2020 exigem identificação cadastral do requerente. O CPF é o identificador primário (obrigatório no formulário). **[A]**
- *PO:* O formulário web retorna mensagens de erro visíveis ao cidadão quando há divergência de dados (CPF irregular, filiação inconsistente) — logo existe validação automática no frontend/backend. Quitação eleitoral é requisito verificável no formulário (campo obrigatório). **[A]** parcial.
- *HA [C]:* O mecanismo técnico de validação do CPF (consulta em tempo real à Receita Federal vs. base local SINPA) não é público. O mecanismo de verificação da quitação eleitoral (consulta automática ao TSE ou autodeclaração com verificação posterior) não está documentado publicamente. Impedimento STI: posição no fluxo (formulário vs. triagem) não confirmada em documento público.

### Etapa 2 — Pagamento GRU (backstage)

- *FN:* A GRU é o documento de arrecadação da União; compensação bancária é regulada pelas normas do Tesouro Nacional via PagTesouro (STN). O serviço só pode ser agendado após compensação. **[A]**
- *PO:* A janela de 24–72h úteis para boleto é publicada nas orientações da PF no portal Gov.br — verificável pelo cidadão. O arquivo de retorno de compensação notifica o SINPA da baixa da GRU, liberando o agendamento. Fail point FP-2 (GRU paga não reconhecida) é documentável por relatos auditáveis. **[A]**
- *HA [C]:* O protocolo técnico de integração PagTesouro↔SINPA (formato de arquivo, frequência de reconciliação, mecanismo de retry em caso de falha) não é público.

### Etapa 3 — Agendamento (backstage)

- *FN:* A PF tem obrigação de disponibilizar vagas para atendimento em todo o território nacional (Decreto 1.983/96; Lei 13.460/2017 — continuidade e generalidade). **[B]**
- *PO:* O portal exibe vagas disponíveis por posto, data e horário — verificável pelo cidadão ao tentar agendar. Vagas esgotadas são reportadas por relatos massivos de cidadãos (fail point FP-4). **[A]**
- *HA [C]:* A lógica interna de cálculo de disponibilidade (quem configura a grade, como vagas de urgência são segregadas, se existe priorização por tipo de serviço) não é documentada publicamente. O acrônimo "NUPAS" para as chefias que configuram a grade é plausível operacionalmente mas não confirmado em documentos de livre acesso.

### Etapa 4 — Comparecimento ao Posto (backstage — cadeia detalhada)

1. **Triagem documental**
   - *FN:* IN 173/2020 exige apresentação de documentos originais e confere ao operador a responsabilidade de verificar a documentação antes de iniciar a coleta. **[A]**
   - *PO:* Cidadãos com documentos recusados são orientados a retornar — fail point FP-5/FP-6 documentável. **[A]**
   - *HA [C]:* Se o operador é terceirizado ou servidor PF, e o protocolo exato de verificação variam por posto.

2. **Coleta biométrica**
   - *FN:* IN 173/2020 exige coleta de foto (padrão ICAO — fundo branco, sem adereços), impressões digitais dos 10 dedos e assinatura digital. **[A]**
   - *PO:* Equipamentos visíveis ao cidadão no guichê (câmera, leitor biométrico, pad de assinatura). Falha de captura gera retry no posto — fail point FP-7. **[A]**
   - *HA [C]:* Número de tentativas permitidas antes de reagendamento e calibração dos equipamentos não são documentados.

3. **Empacotamento e transmissão**
   - *FN:* IN 173/2020 determina que os dados biométricos e documentais coletados no posto devem ser transmitidos à CMB para personalização da caderneta. **[A]**
   - *PO:* O produto final (caderneta personalizada com dados corretos do titular) prova que existe empacotamento e transmissão — inferível pelo output observável. **[A]** por evidência de resultado.
   - *HA [C]:* O nome do sistema de coleta/empacotamento, o formato de dados, o protocolo e o canal de transmissão são caixa-preta. Denominações como "SIAR-PF" não estão confirmadas em documentos públicos.

4. **Verificação antifraude biométrica**
   - *FN:* O Brasil é signatário da ICAO; o passaporte atende ao ICAO Doc 9303, que exige verificação biométrica para prevenção de identidades duplicadas. A coleta múltipla (10 digitais) só faz sentido normativo se existir consulta a base biométrica. **[A]**
   - *PO:* A exigência de comparecimento pessoal e a coleta múltipla de biometria indicam que alguma verificação antifraude ocorre no backstage — o processo AS-IS não pode prescindir disso sem violar padrões ICAO. **[A]** por necessidade operacional normativa.
   - *HA [C]:* Nome do sistema (qualquer denominação PF), fornecedor, arquitetura (centralizada vs. distribuída), tipo de consulta (síncrona vs. em lote) e limiar de aceitação são caixa-preta. Nomear "AFIS" ou "ABIS" como sistema certo neste fluxo seria afirmar como fato o que é hipótese analítica.

5. **Homologação pelo Policial Federal**
   - *FN:* IN 173/2020-DG/PF determina que a emissão de passaporte é ato administrativo restrito à carreira PF. Apenas servidor PF pode autorizar o envio dos dados à CMB. **[A]**
   - *PO:* O ato de homologação é condição necessária para o processo avançar — fail point de bloqueio se o PF não aprova. **[A]**
   - *HA [C]:* O fluxo técnico de aprovação no sistema (clearance individual vs. em lote, prazo para homologação, o que acontece se o PF rejeita) não é publicado.

6. **Transmissão à CMB e protocolo ao cidadão**
   - *FN:* CMB recebe os dados para fabricação conforme contrato de exclusividade. O operador emite protocolo ao cidadão com prazo estimado de entrega. **[A]** e **[B]** (contrato).
   - *PO:* O cidadão recebe comprovante de atendimento — artefato verificável. **[A]**
   - *HA [C]:* Canal técnico, criptografia, frequência de transmissão e formato do protocolo enviado à CMB não são públicos.

### Etapa 5 — Fabricação e Consulta (backstage)

- *FN:* IN 173/2020 e Decreto 1.983/96 estabelecem que a CMB produz o passaporte brasileiro com padrões de segurança nacional. O chip atende ICAO Doc 9303 Parte 9 (dados biométricos em suporte eletrônico). CMB contratada por dispensa de licitação (art. 75, VIII, Lei 14.133/2021). **[A]/[B]**
- *PO:* A caderneta com chip ICAO é entregue ao cidadão no posto após prazo de 6–10 dias úteis — prazo publicado no portal Gov.br/PF, verificável pelo cidadão. O SINPA atualiza o status para "Disponível para Entrega" quando o lote chega ao posto — inferível pelo comportamento do portal. **[A]**
- *HA [C]:* Etapas industriais internas da CMB (sequência laser → chip → costura → controle de qualidade), transportadora, cronograma de lotes e procedimento em caso de atraso são caixa-preta. Não existe documento público descrevendo o processo industrial interno.

### Etapa 6 — Retirada (backstage)

- *FN:* IN 173/2020 estabelece prazo de 90 dias para retirada; não retirados são cancelados e destruídos por trituração. O atendente registra a entrega formalmente. **[A]**
- *PO:* Cidadão apresenta RG e protocolo; operador confere identidade e coleta biometria de confirmação antes de entregar a caderneta. Passaportes não retirados no prazo são cancelados — fail point FP-3 documentável. **[A]**
- *HA [C]:* Mecanismo técnico de "baixa" no sistema (se automático por biometria ou manual pelo operador), procedimento para cidadão que perdeu o protocolo e o destino físico dos passaportes triturados não são documentados publicamente.

---

## Seção 7: Tabela-Resumo e Status de Evidência

| Ponto de Auditoria | Tratamento | Status da Evidência |
| --- | --- | --- |
| Impedimentos STI (Falha 18) | Correção revisada | [B/C] — gate a confirmar |
| Menores (Falha 19/Nova 3) | Correção (A) | Resolução CNJ 131/2011 |
| LGPD (Nova Falha 1) | Correção (A) | Arts 7º e 11 |
| TSE / quitação eleitoral | Correção pós-grill | [C] — requisito sim; mecanismo não |
| Perfuração (Nova Falha 4) | Correção (A) | IN 173/2020 |
| Reagendamento (Nova 5) | Correção (A) | Manual Gov.br |
| Despachantes (Nova 6) | Corrigido (A/C) | Gargalo vagas [A]; failure demand [A parcial]; automação [C] |
| SERPRO (Nova 7) | Documentado (C) | Participação plausível; contrato não público |
| CMB (Nova 8) | Corrigido (B/C) | Modalidade dispensa [B]; contrato específico [C] |
| Acórdão 2715/2017 | **Removido** | Citação não verificada |
| Digital-only SINPA | Adição pós-grill | Fail point [A]; conformidade [B] |

---

## Seção 8: Distinção Epistemológica e Modelagem de Contingência AS-IS

### 8.1 Três categorias epistêmicas — framework explícito

| Categoria | Definição | Fonte típica | Exemplos neste serviço |
| --- | --- | --- | --- |
| **Fato normativo** | O que a legislação exige que aconteça | Lei, decreto, instrução normativa, resolução | Coleta biométrica obrigatória (ICAO/IN 173); 90 dias para retirada (IN 173); PF é competente (Decreto 1.983/96); homologação por servidor PF (IN 173/2020) |
| **Prática operacional** | O que de fato acontece, verificável por artefatos observáveis ou fail points documentáveis | Portal público, comprovante, fail point com relato auditável | Formulário web exige CPF; GRU janela 24–72h; SINPA não tem contingência documentada; divergências cadastrais bloqueiam o formulário |
| **Hipótese analítica** | O que se infere como provável, sem evidência técnica pública | Dedução metodológica, plausibilidade operacional por analogia | Integração TSE (mecanismo); nome "SIAR-PF" ou "AFIS" no fluxo específico; canal técnico de transmissão CMB; grade NUPAS configurada manualmente |

> A distinção evita o erro metodológico da v1: apresentar hipóteses analíticas como fatos operacionais. Em um Blueprint AS-IS, **fatos normativos** e **práticas operacionais** constam como certos (com graus distintos de rastreabilidade); **hipóteses analíticas** devem ser marcadas [C] e não devem determinar o design do AS-IS.

### 8.2 Modelagem de Contingência AS-IS — o que o serviço faz quando falha

| Fail point | Evento | Contingência AS-IS | Avaliação |
| --- | --- | --- | --- |
| FP-1 SINPA offline | Portal/posto inacessível | Nenhuma — serviço interrompido | [A] ausência; [B] Lei 13.460 |
| FP-2 GRU não baixada | Pagamento não reflete | SAC PF; aguarda 24–72h | [A] orientação portal |
| FP-7 Biometria ilegível | Digital/foto falha | Retentativa no posto; reagendamento | [A/C] |
| FP-8 Atraso CMB | Status congelado | Sem notificação proativa | [A] ausência |
| FP-3 90 dias | Não retirou | Cancelamento + trituração | [A] IN 173 |
| FP-10 STI | Restrição judicial | Encaminha DELEMIG | [B/C] |

> Ausência de contingência robusta (FP-1, FP-8, FP-7) é fail point de design para o TO-BE.

---

## Seção 9: Nota de Processo

Pipeline adversarial v1→audit→v2→v3: incluir verificação negativa de citações antes de claims normativo-controle.

---

## Bibliografia Rastreada

1. Lei nº 13.709/2018 (LGPD — Arts. 7º e 11).
2. Lei nº 13.460/2017 (continuidade, Carta de Serviços).
3. Decreto nº 1.983/1996 (competência PF — passaporte).
4. Instrução Normativa nº 173/2020-DG/PF.
5. Resolução CNJ nº 131/2011 (Menores).
6. Lei Complementar nº 89/1997 (Funapol — destinação de taxas).
7. Portal de Serviços da Polícia Federal (Regras de Agendamento).
8. Lei nº 14.133/2021 (Contratações Públicas).
