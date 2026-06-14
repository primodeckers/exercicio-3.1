# Service Blueprint AS-IS — Passaporte Comum (PF)

**Metodologia:** G. Lynn Shostack  
**Serviço:** Obter passaporte comum para brasileiro  
**Gestor:** Polícia Federal (DPas) | **Base:** v3 + sessão `/grill-me`  
**Legenda:** [A] evidência documentada | [B] defesa / tensão normativa | [C] lacuna ou inferência

---

## 1. Espinha dorsal (happy path)

Macro-jornada linear — adulto, primeira emissão ou renovação sem impedimento:

```
Formulário → GRU → Agendamento → Comparecimento → Consulta status → Retirada
   (web)     (web)     (web)        (presencial)      (web)         (presencial)
```

---

## 2. Trilhas variantes (overlays)

Cada trilha bifurca nas **etapas 1 e/ou 4**. No diagrama, marcar com tags nos fail points.

| Trilha | Gatilho | Etapas afetadas | Documentos / sistemas extras | Evidência |
| --- | --- | --- | --- | --- |
| **Renovação** | Passaporte anterior válido/vencido | 1, 4 | Apresentação + perfuração (IN 173/2020) | [A] |
| **Menor de idade** | Idade < 18 | 1, 4 | Autorização viagem CNJ 131; formulários PF | [A] |
| **Impedimento STI** | Restrição judicial / saída do país | 1 ou 4 (?) | STI → DELEMIG | [B/C] |
| **Extravio** | Passaporte anterior extraviado | 1, 2 | BO; GRU em dobro se sem BO | [A] IN 173 |
| **Urgência** | Viagem iminente comprovada | 1, 2, 3 | Taxa majorada; documentação motivo | [B] |
| **Mudança de nome** | Casamento/divórcio | 1, 4 | Certidão civil; retificação cadastral RFB | [A] |
| **Exclusão digital** | Incapacidade de usar portal | 1, 3 | Intermediário informal (despachante) | [A]/[C] |
| **Retificação / restituição** | Erro material ou GRU duplicada | paralela | PagTesouro/STN | [A] v2 |

---

## 3. Blueprint por camadas (Shostack) — Matriz completa

> Leitura: colunas = etapas da jornada; linhas = camadas Shostack.
> A linha de visibilidade separa C2 de C3; a linha de interação interna separa C3 de C4.

| Camada | **E1** Formulário | **E2** Pagamento GRU | **E3** Agendamento | **E4** Comparecimento | **E5** Consulta status | **E6** Retirada |
|---|---|---|---|---|---|---|
| **C1 Evidências físicas** | Interface web gov.br/pf; campos de formulário; número de protocolo | PDF GRU com QR Code / código Febraban; comprovante bancário ou Pix | Calendário de vagas; PDF Comprovante de Agendamento (endereço + lista de docs) | Posto PF (PEP): totem de senha, cadeiras, guichê, câmera, leitor biométrico, pad assinatura; Protocolo impresso | Tela de status ("Em processamento", "Disponível para entrega") | Guichê de entrega; leitor biométrico; caderneta física; canhoto de recebimento |
| **C2 Ações do cidadão** | Acessa portal; preenche dados pessoais (CPF, filiação, RG, título, situação militar); envia formulário | Baixa PDF GRU; efetua pagamento (boleto/Pix/banco); guarda comprovante | Retorna ao portal após compensação; seleciona posto, data e hora; confirma; imprime comprovante | Comparece com docs originais + comprovante; aguarda senha; apresenta docs; coleta digitais, foto e assinatura digital | Acessa portal; informa CPF + protocolo; verifica status | Comparece ao mesmo posto; apresenta RG + protocolo; confere dados na caderneta; coleta biometria de entrega; assina recebimento |
| ✦ *Linha de Visibilidade* | | | | | | |
| **C3 Frontstage (atendente)** | — autoatendimento digital | — canal bancário externo | — autoatendimento digital | Operador (frequentemente terceirizado [C]): triagem documental, câmera, leitor biométrico, digitação no sistema, impressão protocolo | — autoatendimento digital | Operador: verifica identidade, entrega caderneta, coleta biometria de confirmação, registra recebimento |
| ✦ *Linha de Interação Interna* | | | | | | |
| **C4 Backstage** | SINPA valida CPF (Receita Federal) [C: mecanismo não público]; quitação eleitoral — mecanismo TSE é lacuna [C] | PagTesouro/STN recebe compensação; arquivo de retorno enviado ao SINPA para baixa automática da GRU [A] | SINPA cruza grade de guichês configurada pelas chefias dos postos (NUPAS) com disponibilidade [C] | Policial Federal supervisor homologa (ato restrito à carreira) [A — IN 173/2020]; verificação antifraude biométrica AFIS/ABIS — INI/PF [C]; dados criptografados transmitidos à CMB | CMB: gravação laser em policarbonato, inserção chip ICAO, costura, controle de qualidade; lote despachado via logística segura [C: detalhes contratuais] | Servidor PF confere lote recebido; atualiza status "Disponível para Entrega"; passaportes não retirados em 90 dias cancelados e triturados [A — IN 173/2020] |
| **C5 Processos de suporte** | SINPA (CGTI/PF); base CPF (Receita Federal); Gov.br; LGPD arts. 7º e 11 [A] | PagTesouro (STN); sistema bancário; SINPA; Funapol (LCP 89/1997) [A] | SINPA; grade operacional dos postos PF | IN 173/2020-DG/PF; Decreto 1.983/1996; LGPD arts. 7º e 11 (dados biométricos sensíveis) [A]; contrato CMB — Dispensa de Licitação [B — Lei 14.133/2021] | Contrato CMB; SINPA; logística segura [C] | IN 173/2020-DG/PF; Decreto 1.983/1996; Lei 13.460/2017 (continuidade e efetividade do atendimento) |

---

## 4. Fail points mapeados

| ID | Fail point | Etapa | Variante | Impacto | Evidência |
| --- | --- | --- | --- | --- | --- |
| F1 | **SINPA indisponível — sem contingência** | 1–4 | todas | Bloqueio total; tensão Lei 13.460 | [A] op.; [B] legal |
| F2 | **GRU paga não reconhecida** | 2–3 | todas | Gate financeiro; failure demand | [A] |
| F3 | **Cancelamento 90 dias + trituração + perda GRU** | 6 | todas; ↑ se atraso CMB | Irreversível | [A] |
| F4 | Fila invisível / vagas esgotadas | 3 | todas; ↑ exclusão digital | Acesso retardado meses | [A] |
| F5 | Divergência cadastral CPF/RG | 1, 4 | mudança nome | Trava interinstitucional | [A] |
| F6 | Quitação eleitoral / cadastro | 1 | — | Mecanismo [C] | [C] |
| F7 | Biometria falha → retorno posto | 4 | — | Retrabalho | [A] relatos |
| F8 | Atraso fabricação CMB | 5–6 | — | Acopla F3 | [C] |
| F9 | Exclusão digital → despachante | 1, 3 | exclusão digital | Equity; automação [C] | [A]/[C] |
| F10 | Impedimento STI | 1 ou 4 | STI | Bloqueio legal | [B/C] |

### Top 3 prioritários para TO-BE (impacto sistêmico, não frequência)

1. **F1 — SINPA digital-only** — ponto único de falha + conformidade 13.460  
2. **F2 — GRU não reconhecida** — gate da jornada + efetividade  
3. **F3 — 90 dias** — dano irreversível; acoplado a F8  

**Critérios de ranking:** bloqueio de acesso · irreversibilidade · propagação sistêmica · exposição legal.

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

## 7. Referência cruzada

| Artefato | Conteúdo |
| --- | --- |
| [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) | Pesquisa corrigida |
| [D_diagrama_asis.md](D_diagrama_asis.md) | Diagrama mermaid |
| [A_meta_prompt.md](A_meta_prompt.md) | Escopo original |
