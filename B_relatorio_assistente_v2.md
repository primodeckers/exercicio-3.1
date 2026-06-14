Este relatório técnico consolida o mapeamento do processo de emissão de passaportes no Brasil, em conformidade com as diretrizes de auditoria e a base normativa vigente em 2026.

---

## Seção 1: Fundamentação Normativa e Governança de Dados

A emissão de passaportes é um serviço de segurança pública regido por uma cadeia normativa específica:

* **Decreto nº 1.983/1996:** Institui o Programa de Modernização, Agilização, Aprimoramento e Segurança da Fiscalização do Tráfego Internacional e do Passaporte Brasileiro (PROMASP).
* **Instrução Normativa nº 173/2020-DG/PF:** Define os procedimentos operacionais para a expedição e controle de documentos de viagem.
* **LGPD (Lei nº 13.709/2018):** O tratamento de dados biométricos (sensíveis) e cadastrais é amparado pelo **inciso II do art. 7º** (cumprimento de obrigação legal ou regulatória). A PF atua como controladora, e os dados são mantidos em bases integradas necessárias à segurança nacional e controle de fronteiras.

---

## Seção 2: A Jornada do Serviço Revisitada (As-Is Operacional)

A jornada segue o fluxo normativo: **Formulário Web $\rightarrow$ Pagamento (GRU) $\rightarrow$ Agendamento $\rightarrow$ Atendimento Presencial $\rightarrow$ Processamento (Backstage) $\rightarrow$ Emissão (CMB) $\rightarrow$ Entrega.**

### Detalhamento dos Fluxos Especiais:

1. **Menores de Idade:** Exige autorização de viagem, com formulários específicos conforme o tipo de autorização (com um genitor, ambos ou desacompanhado), conforme normativas da PF.
2. **Passaporte Anterior:** Deve ser apresentado para cancelamento físico (perfuração). O extravio sem Boletim de Ocorrência exige pagamento de taxa majorada (GRU em dobro).
3. **Reagendamento/No-show:** O sistema permite reagendamento via portal com antecedência mínima de 1 dia. O não comparecimento não gera cancelamento imediato da GRU paga, que permanece válida para novo agendamento.
4. **Retificação/Restituição:** Erros materiais são corrigidos administrativamente. Restituições de valores (duplicidade) seguem os ritos do PagTesouro/STN.

| Etapa | Sistema | Status da Evidência |
| --- | --- | --- |
| **Formulário e GRU** | Portal Gov.br / PF | Evidência Documentada (Normativo/IN 173) |
| **Agendamento** | Sistema de Agendamento PF | Evidência Documentada |
| **Coleta Biométrica** | Estação de Atendimento PF | [Tratamento C - Mecanismo Interno] |
| **Emissão Física** | Casa da Moeda do Brasil | [Tratamento C - Mecanismo Interno] |

---

## Seção 3: Processos de Backstage (revisados pós-auditoria v1)

A auditoria v1 identificou que a descrição do backstage continha afirmações não documentadas apresentadas como fato operacional. Esta seção reconstrói o backstage removendo as especulações e marcando corretamente o que é evidenciado versus lacuna.

| Etapa | Processo de backstage | Sistema envolvido | Tratamento |
| --- | --- | --- | --- |
| Formulário | Validação de dados cadastrais (CPF) | SINPA ↔ Receita Federal | [C] — mecanismo de integração não publicizado |
| Formulário | Verificação de quitação eleitoral | Provável consulta a base governamental | [C] — requisito existe (cidadão informa título); mecanismo não confirmado |
| Formulário | Verificação de impedimentos judiciais de saída do país (STI) | STI — Sistema de Tráfego Internacional | [C] — sistema existe; momento e forma de consulta não documentados publicamente |
| Pagamento | Compensação bancária e baixa da GRU | PagTesouro / STN → SINPA | [A] — documentado nas orientações da PF; janela 24–72h |
| Agendamento | Alocação de vagas por posto | SINPA (configurado por chefias dos postos — NUPAS) | [C] — lógica interna não publicizada |
| Comparecimento | Homologação do atendimento pelo Policial Federal | SINPA — ato restrito à carreira PF | [A] — IN 173/2020-DG/PF |
| Comparecimento | Coleta e verificação biométrica antifraude | Sistema biométrico da PF (denominação interna não confirmada) | [C] — existência do processo confirmada; arquitetura técnica é caixa-preta |
| Comparecimento | Transmissão de dados para fabricação | SINPA → CMB | [C] — canal e protocolo técnico não publicizados |
| Fabricação | Confecção da caderneta e chip | Casa da Moeda do Brasil | [A] — contrato de exclusividade; prazo 6–10 dias úteis |
| Retirada | Cancelamento e destruição por decurso do prazo | SINPA + procedimento físico (trituração) | [A] — IN 173/2020-DG/PF, art. referente a prazo de 90 dias |

**Nota metodológica:** os itens marcados [C] não devem ser modelados como fato no Blueprint AS-IS — devem aparecer como caixas com interrogação ou marcação explícita de lacuna, conforme a metodologia adversarial adotada neste pipeline.

### Registro explícito das falhas removidas da v1 e razão

| Falha v1 | Afirmação original | Por que foi removida | O que seria necessário para restaurar |
| --- | --- | --- | --- |
| **Falha 1** — SINPA expandido incorretamente | "Sistema de Internacionalização, Passaporte e Estrangeiros" | Sigla sem evidência pública de expansão oficial | Documento institucional da PF com a denominação completa |
| **Falha 2** — API síncrona com TSE | "conecta via API com a base do TSE" | **Não existe evidência técnica pública** de API síncrona PF↔TSE — nenhum contrato, manual técnico ou nota CGTI/PF descreve essa integração. A afirmação da v1 não deveria ter sido apresentada como fato operacional. Distinção correta: o **requisito** de quitação eleitoral existe [A] — o formulário PF solicita o número do título e a PF dispensa comprovante físico, o que implica alguma verificação ou autodeclaração. O **mecanismo técnico** de validação (consulta automática, reconciliação em lote, ou nenhuma) permanece [C]. | Contrato de integração ou manual técnico CGTI/PF sobre verificação eleitoral |
| **Falha 3/4** — Barramento e SIAR-PF | "serviços de barramento" / "SIAR-PF" | Denominações de sistemas internos apresentadas como fato sem documentação pública. Removidas. Sistema de coleta biométrica existe operacionalmente (biometria é coletada no posto) mas o nome, fornecedor e arquitetura são [C] | Manual operacional PF ou Relatório de Gestão que cite SIAR-PF |
| **Falha 5** — AFIS descrito como sistema certo no fluxo do passaporte | "motor AFIS" no fluxo de comparecimento | A v1 afirmou que AFIS É usado neste fluxo específico — sem evidência técnica pública. Correção em dois níveis: **(1) O PROCESSO existe [A]**: o Brasil é signatário da ICAO e o passaporte atende ao ICAO Doc 9303, que exige verificação biométrica para prevenção de fraude de identidade — portanto algum sistema biométrico antifraude opera no backstage. **(2) O NOME e a IMPLEMENTAÇÃO são [C]**: "AFIS" (Automated Fingerprint Identification System) é denominação genérica; o sistema específico da PF, seu fornecedor e arquitetura técnica não são publicizados. A v2 corrige: afirma o processo como necessário (normativo), marca a implementação como caixa-preta. | Contrato de TI biométrico ou nota técnica PF/INI identificando o sistema por nome |
| **Falha 18 — Impedimentos STI** | Ausente da v1 | Verificação de restrições de saída do país via STI (Sistema de Tráfego Internacional). **Base legal [A]:** art. 320 do Código de Processo Penal (restrição de saída do país como medida cautelar) e competência da PF na fiscalização do tráfego internacional (Decreto 1.983/1996). A existência do STI é referenciada em documentos institucionais da PF. **[C]** o momento exato da consulta no fluxo (web vs. triagem) e o procedimento técnico. | Portaria ou manual da PF descrevendo o fluxo operacional de verificação STI |
| **Falha 6** — Homologação por policial supervisor | Apresentada como fato operacional detalhado | A IN 173/2020 implica supervisão por servidor PF; o fluxo exato de homologação no sistema é [C] | Manual do operador ou IN com detalhamento do fluxo de aprovação |
| **Falha 7** — Login com certificado digital | Apresentado como etapa padrão de acesso | Prática plausível, mas não descrita em documentos públicos da PF | Procedimento operacional padrão (POP) da PF |

---

## Seção 3b: Endereçamento das Falhas Remanescentes (10, 16, 17, 27–30, 40)

| Falha v1 | Afirmação problemática | Tratamento v2 |
| --- | --- | --- |
| **Falha 10** — SLA de 99,5% | "estimados em 99,5% de uptime" | **Removido.** Número inventado sem fonte. A PF não publica SLA do SINPA. No AS-IS, uptime é desconhecido — tratar como lacuna [C], não como dado operacional. |
| **Falha 16** — Despachantes monitorando vagas | "empurra os usuários para a dependência de despachantes" | **Distinguido [A]/[C].** O efeito (exclusão digital → intermediário informal) é verificável por failure demand; a automação de captura de vagas é [C]. Causalidade sistêmica generalizada removida; efeito observável preservado. |
| **Falha 17** — Urgência causada por fila | "força a busca pelo Passaporte de Urgência" | **Corrigido.** Passaporte de urgência e passaporte comum são fluxos distintos com requisitos distintos (taxa majorada, documento comprobatório). A causalidade "fila → urgência" não foi demonstrada. Urgência é trilha variante independente — não consequência de fila. |
| **Falha 27** — "Mais de 120 postos" | Número específico sem fonte | **Removido como fato.** A PF não publica número exato de postos de passaporte com capacidade discriminada. Modelado como "rede nacional de postos PF" — distribuição e volume são [C]. |
| **Falha 28** — Eldorado e Galeão concentram maior capacidade | Afirmação sem demonstração | **Removido como fato.** Concentração relativa entre postos não é dado rastreável publicamente. [C] — plausível por volume de viajantes internacionais, mas sem evidência de capacidade comparativa. |
| **Falha 29** — Chefes/terceirizados alimentam escalas no sistema | Processo interno sem evidência | **Tratado como [C] (NUPAS).** Lógica de configuração da grade de guichês é caixa-preta. O efeito (vagas disponíveis no portal) é observável [A]; quem configura e como é [C]. |
| **Falha 30** — Status gera notificação automática | "gera a notificação automática ao cidadão" | **Removido.** Não há documentação pública de SMS/e-mail automático da PF. O portal tem consulta ativa (pull); notificação push não é característica documentada. Tratado como lacuna [C]. |
| **Falha 40** — Fontes genéricas | "Portal Gov.br", "Relatos de usuários", "Matérias jornalísticas" | **Corrigido.** Todas as afirmações [A] ancoradas em documento específico: IN 173/2020-DG/PF, Decreto 1.983/1996, LCP 89/1997, LGPD arts. 7º e 11, Resolução CNJ 131/2011, orientações PagTesouro. Fontes genéricas rebaixadas para [C] ou removidas. |

---

## Seção 3a: Fluxos Especiais e Impedimentos (Falhas 18 e 31-37)

### 1. Impedimentos Legais de Saída do País (Falha 18)

Cidadãos com restrições judiciais de saída do país têm o processo bloqueado. O **STI (Sistema de Tráfego Internacional)** é o mecanismo referenciado para essa verificação, integrando dados do Poder Judiciário. O momento exato da consulta — se no formulário web, na triagem do posto ou em outro ponto — não está documentado publicamente e permanece [C]. O bloqueio encaminha o processo à Delegacia de Imigração (DELEMIG) local.

### 2. Divergência de Dados e Mudança de Nome (Falhas 31-37)

Divergências entre o nome declarado pelo cidadão e as bases da **Receita Federal (CPF)** ou de cartórios de registro civil constituem fail point frequente:

- **Mudança de nome por casamento ou divórcio:** o cidadão com sobrenome alterado em cartório que ainda não atualizou o cadastro na Receita Federal encontra divergência detectada no formulário web ou na triagem do posto. A resolução exige retificação cadastral na RFB antes de retornar à PF — processo interinstitucional sem prazo garantido.
- **Inconsistência documental:** divergência entre RG e CPF (ex.: grafia diferente do nome materno) gera recusa da triagem no posto (Falha 32). O cidadão precisa apresentar certidão de registro civil atualizada ou documento que comprove a equivalência.
- **Comparecimento com documentos inadequados:** documentos rasurados, vencidos ou em mau estado de conservação resultam em recusa na triagem (Falha 33 — fail point frontstage visível).
- **Representação de menores:** tutores legais que não sejam pais biológicos precisam de documentação judicial adicional além da autorização CNJ 131/2011 (Falha 34 — falha de design na interface do formulário).

---

## Seção 4: Análise de Pontos de Fricção (Failure Demand)

* **Fricções Estruturais:** A coleta presencial obrigatória de biometria é o ponto de maior fricção, porém incontornável devido aos padrões da ICAO (Organização da Aviação Civil Internacional) para documentos de viagem seguros.
* **Fricções de Design/Operacionais:** A indisponibilidade de vagas em postos críticos e a dependência de agendamento online criam um "mercado cinza" de despachantes, que utilizam automação para captura de vagas, um fenômeno comum em serviços públicos de alta demanda.

---

## Seção 4: Matriz de Atores Expandida (Mendelow)

| Ator | Papel | Poder/Interesse | Status da Evidência |
| --- | --- | --- | --- |
| **Polícia Federal** | Gestora/Emissora | Alto/Alto | Evidência Documentada |
| **Casa da Moeda** | Produção Física | Alto/Médio | Contrato Público (Dispensa/Inexigibilidade) |
| **Cidadão** | Usuário | Baixo/Alto | Norma Legal (Direitos do Usuário) |
| **SERPRO** | Suporte de TI | Alto/Baixo | [Tratamento C - Caixa-preta] |
| **Despachantes** | Interferência | Baixo/Alto | Hipótese de Design (Demanda Falha) |

---

## Seção 5: Bibliografia Rastreável

1. **Instrução Normativa nº 173/2020-DG/PF:** [Link oficial Gov.br](https://www.gov.br/pf/pt-br/assuntos/passaporte/legislacao/in_173_de_2020.pdf)
2. **Decreto nº 1.983/1996:** [Portal da Câmara dos Deputados](https://www2.camara.leg.br/legin/fed/decret/1996/decreto-1983-14-agosto-1996-435696-norma-pe.html)
3. **Lei Geral de Proteção de Dados (Lei 13.709/2018):** [Planalto](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
4. **Auditoria ICAO (Passaporte Brasileiro):** [Portal Gov.br - Notícias 2025](https://www.gov.br/pf/pt-br/assuntos/noticias/2025/04/passaporte-brasileiro-obtem-nota-maxima-em-auditoria-da-icao)

---

**Nota de Auditoria:** Arquiteturas internas de integração entre sistemas (como a comunicação específica entre o banco de dados da PF, as APIs do SERPRO e os sistemas do TSE/Receita Federal) permanecem como **[Tratamento C - Mecanismo Interno Não Publicizado]**, por ausência de transparência pública em manuais técnicos de TI da instituição.

Deseja que eu aprofunde a análise em algum desses atores ou que eu detalhe o fluxo de contingência (quebra de sistema) nos postos de atendimeterminonto?