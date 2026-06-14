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

## Seção 3: Análise de Pontos de Fricção (Failure Demand)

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