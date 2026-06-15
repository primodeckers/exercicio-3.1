# Service Blueprint AS-IS — Passaporte Comum (PF)

**Metodologia:** G. Lynn Shostack  
**Serviço:** Obter passaporte comum para brasileiro  
**Gestor:** Polícia Federal (DPas) | **Base:** v3 + sessão `/grill-me`  
**Legenda:** [A] evidência documentada | [B] defesa / tensão normativa | [C] lacuna ou inferência

---

## 1. Espinha dorsal (happy path) — Visão Shostack 5 Camadas

Macro-jornada com as 5 camadas Shostack identificadas. Detalhamento por camada na Seção 3.

```
C1 EVIDÊNCIAS   │ tela web  │ PDF GRU   │ calendário│ guichê,   │ portal    │ caderneta
   FÍSICAS       │ protocolo │ comprov.  │ comprov.  │ biométr.  │ status    │ passaporte
─────────────────────────────────────────────────────────────────────────────────────────
C2 AÇÕES DO     │ preenche  │ paga GRU  │ seleciona │ apresenta │ consulta  │ retira
   CIDADÃO       │ formulário│ R$257,25  │ vaga/hora │ docs+bio  │ status    │ passaporte
─────────────────────────────────────────────────────────────────────────────────────────
C3 AÇÕES DO     │     —     │     —     │     —     │ triagem + │     —     │ entrega +
   ATENDENTE     │ (digital) │ (bancário)│ (digital) │ biométria │           │ biometria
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
| **Impedimento STI** | Restrição judicial / saída do país | 1 ou 4 (?) | STI → DELEMIG | [B/C] |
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
| Acessa portal; preenche dados pessoais (CPF, filiação, RG, título de eleitor, situação militar); envia formulário. ⚠️ F5 divergência cadastral; ⚠️ F6 quitação eleitoral [C]; ⚠️ F10 STI [B/C — gate pode ocorrer aqui ou em E4] | Baixa PDF GRU; efetua pagamento (boleto/Pix/banco); guarda comprovante. ⚠️ F2 janela de compensação | Retorna ao portal após compensação; seleciona posto, data e hora; confirma; imprime comprovante. ⚠️ F1 SINPA fora; ⚠️ F4 sem vagas | Comparece com docs originais + comprovante; aguarda senha; apresenta docs; coleta digitais, foto e assinatura digital. ⚠️ F7 biometria falha | Acessa portal; informa CPF + protocolo; verifica status. ⚠️ F8 status congelado (atraso CMB) | Comparece ao mesmo posto; apresenta RG + protocolo; confere dados na caderneta; coleta biometria de entrega; assina recebimento. ⚠️ F3 90 dias |

---
> ### ═══ LINHA DE VISIBILIDADE ═══
> *Acima: o cidadão vê. Abaixo: o cidadão não vê.*

---

### Camada 3 — Ações do Atendente (Frontstage — funcionário)
*(ações visíveis do operador durante o atendimento presencial)*

| **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|
| — autoatendimento digital | — canal bancário externo | — autoatendimento digital | Operador (frequentemente terceirizado [C]): triagem documental, câmera, leitor biométrico, digitação no sistema, impressão protocolo. ⚠️ F6 (root cause: triagem rejeita doc) · ⚠️ F7 (root cause: coleta biométrica falha — frontstage) | — autoatendimento digital | Operador: verifica identidade, entrega caderneta, coleta biometria de confirmação, registra recebimento. ⚠️ F3 (root cause: prazo 90 dias — atendente verifica vencimento) |

---
> ### ═══ LINHA DE INTERAÇÃO INTERNA ═══
> *Acima: contato com o cidadão (direto ou indireto). Abaixo: processos sem qualquer contato.*

---

### Camada 4 — Processos de Backstage
*(processos invisíveis ao cidadão que sustentam cada etapa)*

| **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|
| SINPA valida CPF (Receita Federal) [C: mecanismo não público]; quitação eleitoral — mecanismo de verificação é lacuna [C] | PagTesouro/STN recebe compensação; arquivo de retorno enviado ao SINPA para baixa automática da GRU [A]. ⚠️ F2 (root cause: janela de compensação 24–72h) | SINPA cruza grade de guichês configurada pelas chefias dos postos (NUPAS) com disponibilidade [C]. ⚠️ F4 (root cause: capacidade de vagas) | Policial Federal homologa (ato restrito à carreira — IN 173/2020) [A]; verificação antifraude biométrica — sistema interno PF [C: nome e arquitetura não publicados]; dados transmitidos à CMB [C: protocolo]. ⚠️ F7 (root cause: processo de coleta e verificação) | CMB: gravação laser em policarbonato, inserção chip ICAO, costura, controle de qualidade [C: detalhes industriais]; lote despachado via logística segura [C: contrato]. ⚠️ F8 (root cause: capacidade/atraso CMB) | Servidor PF confere lote recebido; atualiza status "Disponível para Entrega"; passaportes não retirados em 90 dias cancelados e triturados [A — IN 173/2020]. ⚠️ F3 (root cause: prazo + trituração) |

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
| F8 | Atraso fabricação CMB | 5–6 | C4 Backstage | — | Status congelado; acopla F3 | [C] | R8 |
| F9 | Exclusão digital → failure demand via despachante | 1, 3 | C2 Cidadão + C5 Suporte | exclusão digital | Equity; automação [C] | [A]/[C] | R4 |
| F10 | Impedimento judicial STI | 1 ou 4 | C4 Backstage | STI | Bloqueio legal; encaminha DELEMIG | [B/C] | R6 |

### Top 3 prioritários para TO-BE (impacto sistêmico, não frequência)

1. **F1 — SINPA digital-only** — ponto único de falha + conformidade 13.460 *(R7, R8)*
2. **F2 — GRU não reconhecida** — gate da jornada + efetividade *(R8)*
3. **F3 — 90 dias** — dano irreversível; acoplado a F8 *(R8)*

**Critérios de ranking** (discutidos na Rodada 8 do grill-me): bloqueio de acesso · irreversibilidade · propagação sistêmica · exposição legal. Frequência de reclamação foi deliberadamente excluída como critério.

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

## 6. Lacunas explícitas (não modelar como fato)

- API síncrona TSE / barramento SERPRO  
- Acórdão TCU 2715/2017 (citação v1 inválida)  
- Automação de despachantes para captura de vagas  
- Momento exato do gate STI (formulário vs. triagem)  
- SLAs e capacidade por posto  

---

## 7. Rastreabilidade com o Transcript `/grill-me` — Consistência por Rodada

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

## 8. Referência cruzada

| Artefato | Conteúdo |
| --- | --- |
| [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) | Pesquisa operacional final (v3) |
| [D_diagrama_asis.md](D_diagrama_asis.md) | Diagrama Mermaid com sequenceDiagram, flowchart e linha de visibilidade |
| [A_meta_prompt.md](A_meta_prompt.md) | Escopo original e meta-prompt de deep research |
| [C_grill_transcript.md](C_grill_transcript.md) | Transcript da sessão /grill-me (8 rodadas — rastreabilidade Seção 7) |
