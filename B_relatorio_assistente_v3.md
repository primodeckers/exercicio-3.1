# Relatório v3 — Assistente 1 (Gemini) pós-auditoria v2
Este documento constitui a versão final (v3) do mapeamento, incorporando as correções solicitadas pela auditoria de conformidade.

---

## Seção 1: Fundamentação Normativa e Governança de Dados (Correção de Falha 4)

* **Fundamentação LGPD:** O tratamento de dados biométricos, por se tratarem de dados sensíveis, exige o cumprimento acumulado dos requisitos do **art. 7º (obrigação legal)** e do **art. 11, inciso II, alínea "a" (tutela da saúde/segurança)** da Lei nº 13.709/2018. O tratamento é essencial para a verificação de identidade em documentos de viagem de alta segurança.

---

## Seção 2: Fluxos Especiais e Impedimentos (Falhas 18, 19, 31-37)

### 1. Impedimentos Legais (Falha 18)

A verificação de restrições judiciais e impedimentos de saída do país é realizada no momento da formalização do pedido, consultando o **STI (Sistema de Tráfego Internacional)**, que integra dados do Poder Judiciário. Caso existam restrições, o sistema bloqueia o prosseguimento automático, remetendo o processo à análise da Delegacia de Imigração local.

### 2. Passaporte vs. Autorização de Viagem (Falhas 19 e Nova Falha 3)

São institutos distintos. O **passaporte** é o documento de identidade internacional. A **autorização de viagem** é um ato administrativo (ou judicial) acessório que permite o deslocamento de menores. A partir de 2026, a inclusão da autorização no passaporte é opcional, mas não substitui a necessidade de documentos de suporte para menores desacompanhados ou viajando com apenas um dos pais, conforme a Resolução nº 131/2011 do CNJ.

### 3. Divergência e Mudança de Nome (Falhas 31-37)

Dados divergentes entre a base do requerente e a Receita Federal ou Tribunal Superior Eleitoral (TSE) impedem a validação. Em casos de mudança de nome (casamento/divórcio), é obrigatória a apresentação da certidão de registro civil atualizada para retificação no sistema.

### 4. Perfuração do Passaporte Anterior (Nova Falha 4)

A obrigação de apresentação e inutilização (perfuração) do passaporte anterior é regida pela **IN nº 173/2020-DG/PF**, que visa evitar a coexistência de documentos de viagem válidos e fraudes de identidade.

---

## Seção 3: Pontos de Fricção e Atores (Nova Falha 6 e 7)

* **Mercado Cinza (Despachantes):** A existência de automação para captura de vagas é uma **[Tratamento C - Hipótese de Design / Inferência]**. Embora relatado recorrentemente em canais de ouvidoria, não há relatório público da PF que certifique a eficácia ou o método técnico utilizado por terceiros.
* **SERPRO:** A atuação técnica é **[Tratamento C - Pendente]**. Embora o SERPRO seja o provedor oficial de TI do Governo Federal, a natureza técnica dos contratos de integração (API/Barramento) entre o portal e a PF é restrita e não consta em manuais de livre consulta.

---

## Seção 4: Matriz e Governança Industrial (Nova Falha 5 e 8)

* **Reagendamento:** A regra de antecedência mínima de 1 dia para reagendamento via Portal é norma de gestão do sistema, verificável na página de serviços do cidadão (Gov.br/PF).
* **Contratação CMB:** A logística de emissão é realizada pela **Casa da Moeda do Brasil**. A modalidade de contratação entre o Ministério da Justiça e a CMB é realizada via **Dispensa de Licitação (art. 24, VIII, da Lei 8.666/93 ou correspondente na Lei 14.133/21)**, por se tratar de órgão da administração direta/empresa pública com finalidade de segurança nacional. **[Tratamento B - Defesa baseada na natureza jurídica da empresa e legislação de contratação pública]**.

---

## Seção 5: Tabela-Resumo e Status de Evidência

| Ponto de Auditoria | Tratamento | Status da Evidência |
| --- | --- | --- |
| Impedimentos (Falha 18) | Correção (A) | Baseado no STI/Normativa PF |
| Menores (Falha 19/Nova 3) | Correção (A) | Resolução CNJ 131/2011 |
| LGPD (Nova Falha 1) | Correção (A) | Arts 7º e 11 da LGPD |
| Perfuração (Nova Falha 4) | Correção (A) | IN 173/2020-DG/PF |
| Reagendamento (Nova 5) | Correção (A) | Manual Gov.br |
| Despachantes (Nova 6) | Pendente (C) | Inferência de mercado |
| SERPRO (Nova 7) | Pendente (C) | Caixa-preta técnica |
| CMB (Nova 8) | Defesa (B) | Lei de Licitações (dispensa) |

---

## Bibliografia Rastreada

1. Lei nº 13.709/2018 (LGPD - Arts. 7º e 11).
2. Instrução Normativa nº 173/2020-DG/PF.
3. Resolução CNJ nº 131/2011 (Menores).
4. Portal de Serviços da Polícia Federal (Regras de Agendamento).
5. Lei nº 14.133/2021 (Contratações Públicas).
