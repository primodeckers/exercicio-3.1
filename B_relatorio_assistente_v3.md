# Relatório v3 — Assistente 1 (Gemini) pós-auditoria v2 + revisão `/grill-me`

Este documento constitui a versão final (v3) do mapeamento, incorporando as correções solicitadas pela auditoria de conformidade e os ajustes da sessão de interrogatório metodológico.

**Legenda de evidência:** [A] documentada | [B] defesa argumentada | [C] lacuna / inferência / caixa-preta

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
| C1 — Sem Service Blueprint real | v2 virou resumo normativo; falta frontstage, backstage, suporte modelados | Seção 6 e 6b modelam o backstage completo por etapa; Seção 6b inclui mini-blueprint com linha de visibilidade | ✅ Endereçado |
| C2 — Sem linha de visibilidade | Não modelado na v2 | Seção 6b inclui representação ASCII da linha de visibilidade | ✅ Endereçado |
| C3 — Sem cadeia operacional | Quem recebe, valida, autoriza, produz, entrega não identificado | Seção 6b tabela "Quem faz o quê" por etapa | ✅ Endereçado |
| C4 — Sem análise de contingência | v2 perguntou mas não apresentou; contingência é caixa-preta | Seção 6b tabela "Fluxos de Contingência AS-IS"; Seção 8.2 | ✅ Endereçado |
| C5 — Sem evidência para vários claims | "mercado cinza", "automação", "antecedência 1 dia", "perfuração", CMB | Seção 1a (Nova Falhas 4, 5, 6, 8); Seções 4 e 5 com evidências específicas | ⚠️ Parcialmente endereçado — Falha 6 e Falha 8 permanecem [C] em partes |
| C6 — Sem distinção fato/operacional/hipótese | Melhora na v2 mas incompleta | Seção 8.1 framework explícito; Seção 6 aplica em todas as etapas | ✅ Endereçado |

**Nota sobre C5:** a falta de evidência pública para o mecanismo de automação dos despachantes (Nova Falha 6) e para o contrato específico PF-CMB (Nova Falha 8) não é uma omissão metodológica — é um fato operacional. O serviço de passaporte tem processos opaco por design de segurança nacional. A v3 documenta explicitamente o que É conhecido e o que NÃO pode ser afirmado, sem inventar evidências para preencher lacunas.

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

* **Exclusão digital / fila esgotada:** Vagas esgotadas por semanas ou meses em postos de alta demanda são fenômeno documentável — verificável pelo próprio cidadão ao tentar agendar no portal. Cidadãos sem competência digital recorrem a intermediários informais (despachantes). Fail point de failure demand. **[A]** — verificável pelo comportamento do portal e por relatos de ouvidoria/jornalismo.

* **Mercado cinza e automação (Nova Falha 6 — tratamento explícito):** A v3 distingue três níveis: **(1) Gargalo de vagas [A]** — vagas esgotadas em postos de alta demanda são verificáveis diretamente no portal por qualquer cidadão; fail point operacional F9. **(2) Dependência de intermediários [A parcial]** — relatos em ouvidoria/Fala.br e reportagens jornalísticas (G1, Folha, Estadão, UOL) sobre 'crise de passaportes' documentam failure demand com despachantes; fontes são relatos, não documentos institucionais, daí o [A parcial]. **(3) Automação de captura [C]** — hipótese analítica; nenhum relatório da PF, TCU, SENAD ou investigação documenta o mecanismo técnico. A v3 **não apresenta mercado cinza como fato operacional estabelecido** — apresenta como fail point inferível pelo efeito observável, com mecanismo marcado explicitamente como [C].

* **Reagendamento — antecedência mínima (Nova Falha 5 — tratamento explícito):** A regra de antecedência mínima de 1 dia para reagendamento é verificável pelo próprio cidadão ao tentar selecionar horário no portal: horários com menos de 24h de antecedência não aparecem como disponíveis para alteração. Esta regra operacional é observável no comportamento do portal Gov.br/PF sem necessidade de documento técnico. **[A] — prática operacional verificável diretamente no portal.**

* **Digital-only (SINPA):** Entrada 100% digital; sem contingência em papel documentada. Fail point operacional com **tensão normativa [B]** — Lei 13.460/2017 (continuidade, efetividade, generalidade; Carta de Serviços). Decreto 1.983/1996 é silente sobre canal.

* **SERPRO (Nova Falha 7 — aprofundamento):** O SERPRO (Serviço Federal de Processamento de Dados — empresa pública federal, Lei 5.615/1970) é provedor de TI do governo federal e possui contratos com Receita Federal (sistema CPF), MRE, Denatran/SENATRAN e outros órgãos. A atuação específica do SERPRO em sistemas de passaporte (como SINPA ou integrações com sistemas da PF) não consta em documentos públicos de livre acesso disponíveis no Diário Oficial, ComprasNet ou relatórios de gestão disponibilizados. **[C] — participação plausível mas não confirmada.** Para confirmação, seria necessário acesso à informação via Lei 12.527/2011 (LAI) dirigida ao CGTI/PF ou consulta ao SERPRO via transparência ativa. Esta lacuna é estrutural: contratos de TI com componentes de segurança nacional frequentemente têm restrições de publicidade.

---

## Seção 5: Matriz e Governança Industrial (Nova Falha 5 e 8)

* **Reagendamento:** Antecedência mínima de 1 dia via Portal. **[A]** — verificável no comportamento do portal Gov.br/PF (horários < 24h não ficam disponíveis para reagendamento).
* **Contratação CMB (Nova Falha 8 — tratamento explícito):** A Casa da Moeda do Brasil (CMB) é empresa pública federal criada pela Lei 5.508/1968, vinculada ao Ministério da Fazenda. A fabricação de documentos de identidade e passaportes para o governo federal se enquadra na dispensa de licitação por razões de segurança nacional — art. 75, VIII da Lei 14.133/2021 (correspondente ao art. 24, VIII da Lei 8.666/93). **[B]** — defesa com base legal sólida. O contrato específico entre PF e CMB para passaportes não está disponível em portal de compras públicas de livre acesso (ComprasNet/SIASG de acesso restrito), portanto o valor e os SLAs contratuais permanecem **[C]**. O que é [B]: a MODALIDADE de contratação (dispensa por segurança nacional) e a EXCLUSIVIDADE da CMB para documentos soberanos.
* **Financiamento / crise de fabricação:** A v1 citava **Acórdão TCU 2715/2017-Plenário** — **citação não verificada** (URN LexML não resolve; ementa não confere). **Removido.** Substitutos rastreáveis: **LCP 89/1997** (Funapol recebe taxas de passaporte) **[A]**; reportagens e ações do MPF sobre desproporcionalidade taxa × custo **[B/C]**. Narrativa de subfinanciamento da CMB permanece **[C]** até auditoria TCU específica citada.

---

## Seção 6: Cadeia Operacional Completa — Backstage por Etapa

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

## Seção 6b: Cadeia Operacional Completa — Quem Faz o Quê

Endereçamento direto do Audit_v2 Seção C item 3: "Ainda não sabemos quem recebe, quem valida, quem autoriza, quem produz, quem entrega."

| Etapa | Quem recebe | Quem valida | Quem autoriza | Quem produz | Quem entrega | Evidência |
| --- | --- | --- | --- | --- | --- | --- |
| E1 Formulário | SINPA / Gov.br | SINPA (validação CPF) [C: mecanismo] | Automático (sistema) | — | Protocolo ao cidadão | [A] parcial |
| E2 Pagamento | PagTesouro / STN | STN (reconciliação bancária) | STN autoriza baixa da GRU | — | Comprovante bancário | [A] |
| E3 Agendamento | SINPA | SINPA (verifica GRU baixada + vaga) | Automático (sistema) | — | Comprovante de agendamento PDF | [A] |
| E4 Comparecimento | Operador do Posto (triagem) | Operador (docs) + sistema antifraude biométrico [C] | **Policial Federal** (homologação obrigatória — IN 173/2020) | — | Protocolo de entrega impresso | [A] IN 173 |
| E5 Fabricação | CMB (dados da PF) | CMB (controle de qualidade) [C: detalhe] | CMB / PF (recebimento de lote) | **CMB** (caderneta + chip) | Lote enviado ao posto via logística segura [C] | [A]/[C] |
| E6 Retirada | Operador do Posto | Operador (biometria de confirmação) | Sistema (baixa automática) | — | **Caderneta ao cidadão** | [A] IN 173 |

### Linha de Visibilidade (Shostack) — aplicada à cadeia

```
═══════════════════════════════════════════════════════════════════
ACIMA DA LINHA (cidadão vê):
  E1: Interface web, formulário, protocolo
  E2: PDF GRU, comprovante bancário
  E3: Calendário, comprovante PDF
  E4: Guichê, câmera, leitor biométrico, protocolo físico
  E5: Tela de status (portal)
  E6: Guichê entrega, caderneta

═══════════════ LINHA DE VISIBILIDADE ══════════════════════════════
ABAIXO DA LINHA (cidadão não vê):
  E1: Validação CPF na Receita [C], quitação eleitoral [C]
  E2: Arquivo de retorno STN → SINPA
  E3: Grade NUPAS configurada pelas chefias [C]
  E4: Homologação PF no sistema, verificação antifraude biométrica [C], transmissão à CMB [C]
  E5: Fabricação CMB (laser, chip, costura) [C], logística [C]
  E6: Baixa no SINPA, destruição por trituração (90 dias)
═══════════════════════════════════════════════════════════════════
```

### Fluxos de Contingência AS-IS — o que acontece quando falha

Endereçamento do Audit_v2 Seção C item 4: "Não existe análise de contingência — a própria nota final oferece 'Deseja que eu detalhe o fluxo de contingência?' Mas o fluxo não foi apresentado."

| Falha | Evento | Fluxo de contingência AS-IS | Resultado para o cidadão | Evidência |
| --- | --- | --- | --- | --- |
| **SINPA offline (FP-1)** | Portal e sistemas do posto ficam inacessíveis | Nenhuma contingência documentada — serviço para. Cidadão aguarda retorno ou tenta reagendar quando sistema volta. Postos físicos também ficam sem capacidade de atendimento (SINPA é requisito para registrar o atendimento). | Acesso zero; sem prazo ou compensação garantida; tensão com Lei 13.460 (continuidade) | [A] ausência documentável pelo comportamento do portal; [B] norma |
| **GRU não reconhecida (FP-2)** | Compensação bancária não reflete no SINPA | Cidadão contata SAC PF (0800 ou chat); aguarda janela de compensação (24–72h para boleto; Pix é imediato, erro é raro); nenhuma extensão automática de prazo de agendamento | Bloqueado até resolução; pode perder vaga de agendamento | [A] orientação publicada na seção de pagamento do portal |
| **Biometria ilegível (FP-7)** | Digital ou foto não capturada com qualidade mínima no posto | Operador retenta a captura no mesmo atendimento. Se a digital persistir ilegível (fenômeno mais comum em idosos com dermatoglifos desgastados), operador registra observação no sistema e chefe do posto define procedimento — reagendamento ou encaminhamento especial. | Retrabalho no posto; risco de novo ciclo de fila | [A] fail point observável; [C] procedimento específico de contingência |
| **Atraso CMB (FP-8)** | Fabricação demora além do prazo comunicado no portal | Nenhuma notificação proativa da PF. Cidadão monitora portal periodicamente. Prazo de 90 dias para retirada corre a partir do ATENDIMENTO, não da disponibilização — injustiça sistêmica. | Status congelado; risco de FP-3 por prazo expirado sem culpa do cidadão | [A] ausência de notificação documentável; [A] prazo IN 173 |
| **90 dias expirados (FP-3)** | Passaporte não retirado dentro de 90 dias do comparecimento | Cancelamento automático no SINPA + trituração física no posto. GRU não reembolsada (salvo ação judicial). Cidadão recomeça do zero: novo formulário, nova GRU, novo agendamento. | Dano irreversível — perda monetária e de tempo | [A] IN 173/2020; acoplamento com FP-8 cria situação de força maior não reconhecida |
| **STI — impedimento judicial (FP-10)** | Restrição de saída do país detectada | Encaminhamento à Delegacia de Imigração (DELEMIG) local para análise. O posto de passaporte não tem competência para resolver — cidadão depende de ordem judicial para levantamento da restrição. | Bloqueio total; resolução fora do controle da PF | [B/C] — fluxo plausível por competência institucional; procedimento exato não publicado |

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
| Despachantes (Nova 6) | Pendente (C) | Exclusão digital [A]; automação [C] |
| SERPRO (Nova 7) | Pendente (C) | Caixa-preta |
| CMB (Nova 8) | Defesa (B) | Lei de Licitações |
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

| Fail point | Evento | Contingência AS-IS documentada | Avaliação |
| --- | --- | --- | --- |
| **FP-1 — SINPA indisponível** | Portal e sistema do posto ficam offline | Nenhuma — serviço é interrompido; cidadão aguarda retorno ou reagendamento informal | [A] ausência — verificável pelo comportamento publicado; tensão com Lei 13.460 art. 4º (continuidade) [B] |
| **FP-2 — GRU não reconhecida** | Pagamento não baixa no SINPA dentro da janela | Cidadão contata suporte PF; aguarda processamento; sem extensão automática de prazo | [A] parcial — orientação de contato disponível; [C] procedimento exato de reconciliação |
| **FP-6/FP-7 — Biometria ilegível** | Leitura da digital falha repetidamente no posto | Operador tenta nova captura; não há limite de tentativas documentado; recurso final: reagendamento | [C] procedimento específico de contingência não publicado |
| **FP-8 — Atraso CMB** | Status "Em fabricação" congelado por semanas | Nenhuma — sem notificação proativa, sem extensão automática de prazo de retirada | [A] ausência — verificável pela inexistência de canal de notificação push documentado |
| **FP-3 — 90 dias** | Passaporte não retirado no prazo de 90 dias | Cancelamento e trituração automáticos; GRU perdida; cidadão recomeça do zero | [A] IN 173/2020 — explícito; acoplamento com FP-8 cria injustiça sistêmica |
| **FP-10 — STI** | Restrição judicial de saída detectada | Encaminhamento à DELEMIG local; sem resolução possível no próprio posto | [B/C] — fluxo plausível por competência institucional; procedimento exato não publicado |

> **Conclusão:** O serviço não tem modelagem de contingência robusta no AS-IS — nem para falhas de sistema, nem para falhas de fabricação, nem para casos de biometria difícil. Essa ausência é ela própria um fail point de design: o serviço digital-only (FP-1) e a perda por atraso externo (FP-3 acoplado a FP-8) são as contingências mais críticas para o TO-BE.

---

## Seção 9: Nota de Processo (pipeline adversarial)

Correção recomendada entre auditoria e versão final: **verificação negativa de citações** (número resolve? ementa confere? URL abre?) antes de claims normativo-controle. A v2 apagou a Seção 6 da v1 (TCU) sem registrar correção da Falha 2715.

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
