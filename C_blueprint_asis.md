# Service Blueprint AS-IS — Passaporte Comum (PF)

**Metodologia:** G. Lynn Shostack  
**Serviço:** Obter passaporte comum para brasileiro  
**Gestor:** Polícia Federal (DPas) | **Base:** v3 + sessão `/grill-me`  
**Legenda:** [A] evidência documentada | [B] defesa / tensão normativa | [C] lacuna ou inferência

---

## 1. Espinha dorsal (happy path) — 6 etapas na ótica do cidadão + 5 camadas Shostack

**Aspecto rubrica — Etapas E1–E6 (óptica cidadão):** formulário → pagamento GRU → agendamento → comparecimento → consulta status → retirada.

Macro-jornada com as 5 camadas Shostack identificadas. Detalhamento por camada na Seção 3.

```
C1 EVIDÊNCIAS   │ tela web  │ PDF GRU   │ calendário│ guichê,   │ portal    │ caderneta
   FÍSICAS       │ protocolo │ comprov.  │ comprov.  │ biométr.  │ status    │ passaporte
─────────────────────────────────────────────────────────────────────────────────────────
C2 AÇÕES DO     │ preenche  │ paga GRU  │ seleciona │ apresenta │ consulta  │ retira
   CIDADÃO       │ formulário│ R$257,25  │ vaga/hora │ docs+bio  │ status    │ passaporte
─────────────────────────────────────────────────────────────────────────────────────────
C3 AÇÕES DO     │ SAC/chat  │ caixa     │ SAC orienta│ triagem + │ SAC status│ entrega +
   ATENDENTE     │ PF [A]    │ bancária  │ reagend.   │ biométria │ congelado │ biometria
                 │           │ externa   │ [A]        │           │ [A parc.] │
═════════════════════════════ LINHA DE VISIBILIDADE ══════════════════════════════════════
C4 BACKSTAGE    │ validação │ compens.  │ grade     │ homolog.  │ fabricação│ baixa +
                │ CPF [C]   │ STN [A]   │ NUPAS [C] │ PF+CMB[A] │ CMB [C]   │ trituração
─────────────────────────────────────────────────────────────────────────────────────────
C5 SUPORTE      │ SINPA     │ PagTesouro│ SINPA +   │ IN 173/20 │ contrato  │ IN 173/20
                │ LGPD [A]  │ Funapol   │ IN 173 [A]│ ICAO [A]  │ CMB [B]   │ Lei 13.460
```

Adulto, primeira emissão ou renovação sem impedimento (happy path). Variantes na Seção 2.

---

## 2. Trilhas variantes (overlays)

Cada trilha bifurca nas **etapas 1 e/ou 4**. No diagrama, marcar com tags nos fail points.

| Trilha | Gatilho | Etapas afetadas | Documentos / sistemas extras | Evidência |
| --- | --- | --- | --- | --- |
| **Renovação** | Passaporte anterior válido/vencido | 1, 4 | Apresentação + perfuração (IN 173/2020) | [A] |
| **Menor de idade** | Idade < 18 | 1, 4 | Representação por responsável legal; formulários específicos PF; **passaporte ≠ autorização de viagem** (CNJ 131 regula o deslocamento, não a emissão) | [A] |
| **Impedimento STI** | Restrição judicial / saída do país | 1 e 4 | STI → DELEMIG | [B/C] gate duplo: consulta provável na formalização web (E1) e confirmação na triagem presencial (E4) |
| **Extravio** | Passaporte anterior extraviado | 1, 2 | BO; GRU em dobro se sem BO | [A] IN 173 |
| **Urgência** | Viagem iminente comprovada | 1, 2, 3 | Taxa majorada; documentação motivo | [B] |
| **Mudança de nome** | Casamento/divórcio | 1, 4 | Certidão civil; retificação cadastral RFB | [A] |
| **Exclusão digital** | Incapacidade de usar portal | 1, 3 | Intermediário informal (despachante) | [A]/[C] |
| **Retificação / restituição** | Erro material ou GRU duplicada | paralela | PagTesouro/STN | [A] v2 |

---

## 3. Blueprint por camadas (Shostack) — Matriz completa

> Leitura: colunas = etapas da jornada; blocos = camadas Shostack separadas pelas linhas divisórias de Shostack.

### Camada 1 — Evidências Físicas
*(o que o cidadão vê, toca ou recebe em cada etapa)*

| **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|
| Interface web gov.br/pf; campos de formulário; número de protocolo | PDF GRU com QR Code / código Febraban; comprovante bancário ou Pix | Calendário de vagas; PDF Comprovante de Agendamento (endereço + lista de docs) | Posto PF (PEP): totem de senha, cadeiras, guichê, câmera, leitor biométrico, pad assinatura; Protocolo impresso | Tela de status ("Em processamento", "Disponível para entrega") | Guichê de entrega; leitor biométrico; caderneta física; canhoto de recebimento |

### Camada 2 — Ações do Cidadão (Frontstage — usuário)
*(o que o cidadão faz ativamente)*

| **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|
| Acessa portal; preenche dados pessoais (CPF, filiação, RG, título de eleitor, situação militar); envia formulário. ⚠️ F5 divergência cadastral; ⚠️ F6 quitação eleitoral [C]; ⚠️ F10 STI [B/C — gate pode ocorrer aqui ou em E4] | Baixa PDF GRU; efetua pagamento (boleto/Pix/banco); guarda comprovante. ⚠️ F2 janela de compensação | Retorna ao portal após compensação; seleciona posto, data e hora; confirma; imprime comprovante. Reagendamento: portal bloqueia horários com < 24h de antecedência [A]. ⚠️ F1 SINPA fora; ⚠️ F4 sem vagas | Comparece com docs originais + comprovante; aguarda senha; apresenta docs; coleta digitais, foto e assinatura digital. ⚠️ F7 biometria falha | Acessa portal; informa CPF + protocolo; verifica status. ⚠️ F8 status congelado (atraso CMB) | Comparece ao mesmo posto; apresenta RG + protocolo; confere dados na caderneta; coleta biometria de entrega; assina recebimento. ⚠️ F3 90 dias |

---
> ### ═══ LINHA DE VISIBILIDADE ═══
> *Acima: o cidadão vê. Abaixo: o cidadão não vê.*

---

### Camada 3 — Ações do Atendente (Frontstage — funcionário)
*(ações visíveis do operador ou canal humano de atendimento — presencial ou remoto)*

> **Nota metodológica:** nas etapas digitais (E1–E3, E5), o atendente PF atua via SAC/Ouvidoria remota [A], não no guichê. E2 inclui caixa bancário como frontstage de outro órgão. Todas as 6 etapas possuem ação de atendente identificável.

| **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|
| SAC/Ouvidoria PF (chat, 0800, Fala.br): orienta dúvidas sobre campos do formulário, documentos exigidos e erros de validação visíveis na tela [A]. Sem atendimento presencial nesta etapa. | Caixa bancário / correspondente: recebe pagamento presencial da GRU quando cidadão não usa Pix digital [A]. SAC PF orienta sobre GRU não reconhecida após compensação [A]. | SAC PF: orienta cidadão sobre vagas esgotadas, reagendamento (< 24h bloqueado [A]) e exclusão digital [A parcial]. Chefia do posto configura grade de vagas (backstage). | Operador do posto PF (triagem documental visível ao cidadão): câmera, leitor biométrico, digitação no sistema, impressão protocolo. ⚠️ F6 · ⚠️ F7 | SAC PF / Ouvidoria: recebe manifestações quando status permanece "Em processamento" além do prazo publicado [A parcial]. Cidadão consulta portal (autoatendimento). | Operador: verifica identidade, entrega caderneta, coleta biometria de confirmação, registra recebimento. ⚠️ F3 |

---
> ### ═══ LINHA DE INTERAÇÃO INTERNA ═══
> *Acima: contato com o cidadão (direto ou indireto). Abaixo: processos sem qualquer contato.*

---

### Camada 4 — Processos de Backstage
*(processos invisíveis ao cidadão que sustentam cada etapa)*

| **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|
| SINPA valida CPF contra base Receita Federal — mensagens de erro visíveis ao cidadão comprovam validação automática [A parcial]; quitação eleitoral: requisito no formulário [A], mecanismo TSE não publicizado [C] | PagTesouro/STN recebe compensação; arquivo de retorno enviado ao SINPA para baixa automática da GRU [A]. Orientação PF publica janela 24–72h úteis para boleto [A]. ⚠️ F2 (root cause: janela de compensação) | SINPA cruza grade de guichês configurada pelas chefias dos postos [C: NUPAS]; portal exibe vagas por posto/data — verificável pelo cidadão [A]. ⚠️ F4 (root cause: capacidade de vagas) | Policial Federal homologa (ato restrito à carreira — IN 173/2020) [A]; coleta biométrica visível no guichê [A]; verificação antifraude em sistema interno PF [C: nome não publicado]; dados transmitidos à CMB [C: protocolo técnico]. ⚠️ F7 (root cause: coleta frontstage + processamento backstage) | CMB: fabricação de caderneta com chip ICAO [A por output observável]; prazo 6–10 dias úteis publicado no portal [A]; status "Disponível para Entrega" quando lote chega [A]. ⚠️ F8 (root cause: atraso CMB) | Servidor PF confere lote recebido; atualiza status "Disponível para Entrega"; passaportes não retirados em 90 dias cancelados e triturados [A — IN 173/2020]. ⚠️ F3 (root cause: prazo + trituração) |

### Camada 5 — Processos de Suporte
*(infraestrutura tecnológica, normativa e contratual que sustenta o serviço)*

| **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|
| SINPA (CGTI/PF — sem contingência documentada) [A ausência]; base CPF/Receita Federal [A parcial]; Gov.br (ponto de entrada único); LGPD arts. 7º e 11 [A]. ⚠️ F1 (root cause: SINPA digital-only, Lei 13.460/2017 art. 4º tensão continuidade) | PagTesouro (STN — arrecadação federal); sistema bancário conveniado (reconciliação 24–72h boleto; Pix imediato); SINPA (recebe arquivo de retorno baixa GRU); Funapol (LCP 89/1997 — destinação de taxas ao fundo PF) [A] | SINPA (único canal agendamento); grade operacional configurada pelas chefias de posto [C: NUPAS/mecanismo]; IN 173/2020 (parâmetros de atendimento) [A]. ⚠️ F1 (root cause); ⚠️ F9 (root cause: exclusão digital — sem canal offline alternativo) | IN 173/2020-DG/PF (coleta biométrica obrigatória; homologação por PF; inutilização passaporte anterior; padrão ICAO) [A]; Decreto 1.983/1996 (competência PF; validade 10 anos) [A]; LGPD arts. 7º e 11 (biometria = dado sensível; base acumulada) [A]; contrato CMB — Dispensa de Licitação por segurança nacional [B — Lei 14.133/2021 art. 75, VIII; Lei 5.508/1968] | Contrato CMB (dispensa licitação, segurança nacional) [B]; ICAO Doc 9303 Parte 9 (padrões chip biométrico) [A]; SINPA (portal de status "Em processamento" / "Disponível para Entrega") [A]; logística sigilosa PF→CMB→Posto [C: transportadora e escolta não publicizadas]; controle de qualidade industrial CMB [C: detalhe] | IN 173/2020-DG/PF (prazo 90 dias; cancelamento; trituração) [A]; Decreto 1.983/1996 (encerramento do ciclo de emissão) [A]; Lei 13.460/2017 (continuidade, efetividade e direitos do usuário) [A]; SINPA (registro de entrega; baixa automática) [A] |

---

## 4. Fail points mapeados

| ID | Fail point | Etapa | Camada Shostack | Variante | Impacto | Evidência | Grill-me |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 | **SINPA indisponível — sem contingência** | 1–4 | C5 Suporte | todas | Bloqueio total; tensão Lei 13.460 art. 4º | [A] op.; [B] legal | R7 |
| F2 | **GRU paga não reconhecida** | 2–3 | C4 Backstage | todas | Gate financeiro; failure demand | [A] | R8 (#2) |
| F3 | **Cancelamento 90 dias + trituração + perda GRU** | 6 | C4 Backstage + C5 Suporte | todas; ↑ se F8 | Irreversível; acoplado a F8 | [A] | R8 (#3) |
| F4 | Fila invisível / vagas esgotadas | 3 | C2 Cidadão + C4 Backstage | todas; ↑ exclusão digital | Acesso retardado meses | [A] | R4; R8 |
| F5 | Divergência cadastral CPF/RG | 1, 4 | C4 Backstage | mudança nome | Trava interinstitucional | [A] | R3 |
| F6 | Quitação eleitoral — mecanismo não confirmado | 1 | C4 Backstage | — | Requisito existe [A]; verificação é [C] | [A]/[C] | R3 |
| F7 | Biometria falha ou digital ilegível → retorno | 4 | C3 Frontstage (coleta) + C4 Backstage (processamento) | — | Retrabalho; reagendamento | [A] | R2 |
| F8 | Atraso fabricação CMB | 5–6 | C4 Backstage | — | Status congelado; acopla F3 | [A] portal status + [C] detalhe industrial | R8 |
| F9 | Exclusão digital → failure demand via despachante | 1, 3 | C2 Cidadão + C5 Suporte | exclusão digital | Equity; automação [C] | [A] vagas esgotadas + [A parcial] ouvidoria | R4 |
| F10 | Impedimento judicial STI | 1 e 4 | C4 Backstage | STI | Bloqueio legal; encaminha DELEMIG | [B/C] gate duplo E1+E4 | R6 |

### Top 3 prioritários para TO-BE (impacto sistêmico, não frequência)

1. **F1 — SINPA digital-only** — ponto único de falha + conformidade 13.460 *(R7, R8)*
2. **F2 — GRU não reconhecida** — gate da jornada + efetividade *(R8)*
3. **F3 — 90 dias** — dano irreversível; acoplado a F8 *(R8)*

**Critérios de ranking** (discutidos na Rodada 8 do grill-me): bloqueio de acesso · irreversibilidade · propagação sistêmica · exposição legal. Frequência de reclamação foi deliberadamente excluída como critério.

### Consistência fail points ↔ transcript `/grill-me` (10 fail points, 8 rodadas)

| Fail point | Rodada grill-me | Consistência verificada |
| --- | --- | --- |
| F1 SINPA sem contingência | R7 (digital-only + Lei 13.460) | Tensão normativa [B] modelada; fail point operacional [A] |
| F2 GRU não reconhecida | R8 top 2 | Janela compensação 24–72h [A]; gate financeiro |
| F3 Cancelamento 90 dias | R8 top 3 | IN 173/2020 [A]; acoplamento F8 documentado |
| F4 Vagas esgotadas | R4, R8 | Portal verificável [A]; exclusão digital F9 |
| F5 Divergência CPF/RG | R3 | Erros visíveis no formulário [A] |
| F6 Quitação eleitoral | R3 | Requisito [A]; mecanismo TSE [C] — lacuna explícita |
| F7 Biometria falha | R2 | C3 coleta [A] + C4 processamento [C] — dois momentos |
| F8 Atraso CMB | R8 | Status portal [A]; detalhe industrial [C] |
| F9 Exclusão digital | R4 | Failure demand [A parcial]; automação [C] descartada |
| F10 STI | R6 | Gate duplo E1+E4; trilha variant Seção 2 |

### Nota de rastreabilidade epistemológica (sessão `/grill-me`)

**F6 — Quitação eleitoral / integração TSE (Rodada 3):** A afirmação da v1 de que o SINPA "conecta via API síncrona com a base do TSE" foi removida por ausência de evidência técnica pública — integração TSE derrubada, tratada como [C]. O **requisito** de quitação eleitoral existe [A]: cidadão informa título de eleitor no formulário. O **mecanismo de verificação** (consulta automática TSE vs. autodeclaração + verificação posterior) permanece lacuna explícita [C]. F6 modela o gap: requisito documentado, verificação caixa-preta.

**Acórdão TCU 2715/2017-Plenário (Rodada 5):** Referência gerada pelo Assistente 1 como "Evidência Documentada [A]" para justificar subfinanciamento da CMB via DRU/Funapol. Verificação negativa: URN LexML não resolve; ementa não confere. **Removido do Blueprint.** Substitutos rastreáveis mantidos: LCP 89/1997 (Funapol — [A]); narrativa de subfinanciamento CMB permanece [C] até auditoria TCU específica citável. Esta correção ilustra o ponto cego do pipeline adversarial: captura backstage técnico inventado, mas trata citações bibliográficas que "parecem oficiais" com rigor insuficiente.

---

## 5. Camada normativo-controle

| Norma | O que exige | Relação com fail points |
| --- | --- | --- |
| Decreto 1.983/1996 | PF emite passaporte; validade 10 anos | Competência; silente sobre canal digital |
| IN 173/2020 | Procedimentos, perfuração, 90 dias | F3, trilha renovação |
| Lei 13.460/2017 | Continuidade, efetividade, Carta de Serviços | F1, F4 — **[B]** até cruzar Carta PF |
| LCP 89/1997 | Taxas → Funapol | Contexto financeiro CMB [A]; sem Acórdão 2715 |
| LGPD | Biometria sensível | Etapa 4 |

---

## 6. Lacunas explícitas (fronteiras epistemológicas — não preenchidas por inferência)

Estas lacunas são **delimitações honestas do AS-IS**, não ausência de modelagem. Cada item abaixo tem fail point ou célula correspondente no Blueprint.

- API síncrona TSE / barramento SERPRO → modelado como F6 [C]  
- Acórdão TCU 2715/2017 (citação v1 inválida) → removido; LCP 89/1997 [A]  
- Automação de despachantes para captura de vagas → F9 [C]; efeito observável [A]  
- Detalhe contratual PF-CMB (valor, SLA) → modalidade dispensa [B]; contrato [C]  
- SLAs e capacidade por posto → F4 [A] efeito; grade interna [C]  

---

## 7. Evidências observáveis — temas do grill-me (substância operacional)

| Tema (grill-me) | Evidência observável no AS-IS | Classificação | Onde no Blueprint |
| --- | --- | --- | --- |
| **Reagendamento 24h** | Portal Gov.br/PF não exibe horários com < 24h de antecedência para alteração | [A] comportamento verificável | E3 Camada 2; v3 Seção 1a NF5 |
| **Menores: passaporte ≠ autorização** | Decreto 1.983/96 regula emissão; CNJ 131/2011 regula deslocamento — processos distintos | [A] normativo | Seção 2 trilha Menor; F sem confusão |
| **Mercado cinza / automação** | Vagas esgotadas verificáveis no portal [A]; relatos ouvidoria/jornalismo sobre despachantes [A parcial]; automação técnica não documentada [C] | [A]/[A parcial]/[C] | F4 + F9; Seção 2 Exclusão digital |
| **Modalidade contratual CMB** | CMB Lei 5.508/1968; dispensa art. 75 VIII Lei 14.133/2021 por segurança nacional | [B] base legal | Camada 5 E4/E5; Seção 5 normativo-controle |
| **Backstage E4 detalhado** | Triagem → coleta [A] → homologação PF [A] → transmissão CMB [C]; 6 subprocessos na v3 Seção 6 | [A]/[C] por subprocesso | Camada 3+4 E4; v3 Seção 6 |

---

## 8. Rastreabilidade com o Transcript `/grill-me` — Consistência por Rodada

| Rodada | Tema central | Elemento no Blueprint |
| --- | --- | --- |
| **R1** | Linha de visibilidade e critério operacional | Seção 3: LINHA DE VISIBILIDADE explícita entre C3 (frontstage atendente) e C4 (backstage); critério = "cidadão consegue observar sem ajuda?" |
| **R2** | Coleta biométrica (frontstage) vs. verificação antifraude (backstage) — caso ambíguo do leitor | F7 modelado em **C3 Frontstage** (coleta = visível ao cidadão) **+ C4 Backstage** (processamento antifraude = invisível) — dois momentos distintos na mesma etapa |
| **R3** | Integração TSE / quitação eleitoral — fato vs. lacuna | F6: requisito quitação eleitoral [A] + mecanismo de verificação TSE [C]; TSE na Seção 6 (lacuna explícita — API síncrona removida da v1 por ausência de evidência) |
| **R4** | Critério de inclusão de fail points / mercado cinza | F4 (vagas esgotadas [A]) + F9 (exclusão digital [A]/automação [C]); Seção 6 (lacuna): automação de captura descartada como fato operacional |
| **R5** | Acórdão TCU 2715/2017 — verificação negativa de citação e ponto cego do pipeline | Nota de rastreabilidade pós-Seção 4: referência inválida removida; LCP 89/1997 (Funapol) como substituto rastreável [A] |
| **R6** | Variantes de jornada escondem fail points distintos | Seção 2: 8 trilhas variantes (renovação, menor, STI, urgência, extravio, mudança de nome, exclusão digital, retificação) com etapas afetadas e evidência |
| **R7** | Digital-only e conformidade Lei 13.460/2017 | F1 com tensão normativa [B]: Lei 13.460 art. 4º (continuidade, efetividade, generalidade); Seção 5: Camada normativo-controle; TO-BE deve resolver por razão legal, não apenas técnica |
| **R8** | Top 3 fail points por impacto sistêmico (critério: não frequência) | Top 3 e critérios de ranking: bloqueio de acesso · irreversibilidade · propagação sistêmica · exposição legal — frequência deliberadamente excluída |

---

## 9. Referência cruzada

| Artefato | Conteúdo |
| --- | --- |
| [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) | Pesquisa operacional final (v3) |
| [D_diagrama_asis.md](D_diagrama_asis.md) | Diagrama Mermaid com sequenceDiagram, flowchart e linha de visibilidade |
| [A_meta_prompt.md](A_meta_prompt.md) | Escopo original e meta-prompt de deep research |
| [C_grill_transcript.md](C_grill_transcript.md) | Transcript da sessão /grill-me (8 rodadas — rastreabilidade Seção 7) |
