# Relatório v3 — Assistente 1 (Gemini) pós-auditoria v2 + revisão `/grill-me`

Este documento constitui a versão final (v3) do mapeamento, incorporando as correções solicitadas pela auditoria de conformidade e os ajustes da sessão de interrogatório metodológico.

**Legenda de evidência:** [A] documentada | [B] defesa argumentada | [C] lacuna / inferência / caixa-preta

---

## Seção 1: Fundamentação Normativa e Governança de Dados (Correção de Falha 4)

* **Fundamentação LGPD:** O tratamento de dados biométricos exige cumprimento acumulado do **art. 7º (obrigação legal)** e do **art. 11, inciso II, alínea "a" (tutela da saúde/segurança)** da Lei nº 13.709/2018. **[A]**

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

### 2. Passaporte vs. Autorização de Viagem (Falhas 19 e Nova Falha 3)

Institutos distintos. Autorização de viagem para menores conforme **Resolução CNJ nº 131/2011**. Inclusão no passaporte a partir de 2026 é opcional e não substitui documentos de suporte. **[A]**

### 3. Divergência e Mudança de Nome (Falhas 31-37)

Dados divergentes entre declaração do requerente e **Receita Federal (CPF)** impedem validação no formulário — fail point observável. **[A]**

Mudança de nome exige certidão de registro civil atualizada. Divergência entre cartório e cadastros federais trava o fluxo — o cidadão resolve pendência em outro órgão antes de retornar à PF. **[A]**

**TSE:** a PF pode consultar bases governamentais para regularidade eleitoral, mas **mecanismo técnico (consulta automática ao TSE) não está comprovado**. Tratar como **[C]** — não afirmar como fato operacional. A v1/v3 anteriores erraram ao citar API síncrona com TSE ou ao reintroduzir TSE como base comprovada na divergência de nome.

### 4. Perfuração do Passaporte Anterior (Nova Falha 4)

Obrigação de apresentação e inutilização (perfuração) regida pela **IN nº 173/2020-DG/PF**. Ativa trilha variant **renovação** na etapa 4 (comparecimento). **[A]**

---

## Seção 4: Pontos de Fricção e Atores (Nova Falha 6 e 7)

* **Exclusão digital / fila esgotada:** Indisponibilidade de vagas por semanas ou meses empurra cidadãos sem competência digital a intermediários informais (despachantes). Fail point de failure demand. **[A]** relatos ouvidoria/jornalismo; **[C]** escala do fenômeno.
* **Mercado cinza (Despachantes):** Automação para captura de vagas é **[C — Hipótese de Design]**. Não há relatório público da PF que certifique método técnico. **Manter** efeito (dependência de intermediário); **cortar** bastidor técnico não comprovado.
* **Digital-only (SINPA):** Entrada 100% digital; sem contingência em papel documentada. Fail point operacional com **tensão normativa [B]** — Lei 13.460/2017 (continuidade, efetividade, generalidade; Carta de Serviços). Decreto 1.983/1996 é silente sobre canal.
* **SERPRO:** Atuação técnica **[C — Pendente]**. Contratos de integração não constam em manuais de livre consulta.

---

## Seção 5: Matriz e Governança Industrial (Nova Falha 5 e 8)

* **Reagendamento:** Antecedência mínima de 1 dia via Portal. **[A]** — Manual Gov.br/PF.
* **Contratação CMB:** Emissão pela **Casa da Moeda do Brasil** via **dispensa de licitação** (art. 24, VIII, Lei 8.666/93 ou correspondente na Lei 14.133/21). **[B]**
* **Financiamento / crise de fabricação:** A v1 citava **Acórdão TCU 2715/2017-Plenário** — **citação não verificada** (URN LexML não resolve; ementa não confere). **Removido.** Substitutos rastreáveis: **LCP 89/1997** (Funapol recebe taxas de passaporte) **[A]**; reportagens e ações do MPF sobre desproporcionalidade taxa × custo **[B/C]**. Narrativa de subfinanciamento da CMB permanece **[C]** até auditoria TCU específica citada.

---

## Seção 6: Matriz Jornada × Backstage × Evidência

| Etapa | Backstage (resumido) | Tratamento |
| --- | --- | --- |
| 1. Formulário | Validação cadastral CPF/Receita; possível consulta STI; quitação eleitoral [C] | [A]/[C] |
| 2. Pagamento GRU | PagTesouro/STN → baixa no SINPA | [A] |
| 3. Agendamento | Checagem GRU + capacidade do posto | [A] |
| 4. Comparecimento | SIAR-PF, coleta biométrica, homologação PF [C parcial] | [A]/[C] |
| 5. Consulta status | Transmissão lote → CMB | [C] |
| 6. Retirada | Conferência, biometria entrega; trituração após 90 dias | [A] IN 173 |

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

## Seção 8: Nota de Processo (pipeline adversarial)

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
