# Transcript — Sessão /grill-me
**Exercício 3.1 | Serviço: Passaporte Comum — Polícia Federal**
**Aluno:** Rene Estevam Deckers
**Metodologia referência:** G. Lynn Shostack (Service Blueprint AS-IS)
**Rodadas realizadas:** 8
**Data:** 2026-06-14

---

## Rodada 1 — Linha de Visibilidade

**Examinador:** Você usou a metodologia de G. Lynn Shostack como referência para o Blueprint AS-IS, com três camadas: frontstage, backstage e suporte. Mas olhando o seu mapeamento, a "linha de visibilidade" entre frontstage e backstage está implícita — nunca é declarada explicitamente. Onde você traça a linha de visibilidade neste serviço? O que exatamente o cidadão *vê* versus o que acontece sem que ele saiba — e qual é o critério que você usou para separar essas duas zonas?

**Aluno:** A linha de visibilidade separa tudo que ocorre no balcão do posto — o guichê, o atendente, a câmera — do que ocorre nos sistemas da PF, na CMB e na STN. O critério é: o cidadão consegue observar aquela ação sem ajuda? Se não, é backstage.

---

## Rodada 2 — Ambiguidade da Linha de Visibilidade: equipamento vs. processo

**Examinador:** Pelo seu critério ("o cidadão consegue observar sem ajuda?"), o computador do atendente é frontstage — o cidadão vê a tela no guichê. Mas a validação biométrica no motor AFIS é backstage — acontece em Brasília, invisível. Porém há um caso ambíguo: o cidadão vê o leitor biométrico coletar suas digitais, mas não vê o resultado da consulta antifraude que ocorre em tempo real. O equipamento é visível; o processo, não. Equipamento visível com processo invisível — isso é frontstage, backstage, ou você precisaria de uma sub-categoria? E como isso afeta a utilidade do Blueprint para quem quer diagnosticar falhas?

**Aluno:** É frontstage na coleta, backstage no processamento — e isso importa porque o fail point real está no backstage, não no equipamento. O Blueprint precisa modelar os dois momentos separadamente, senão você esconde onde a falha realmente ocorre.

---

## Rodada 3 — Integração com TSE e Quitação Eleitoral

**Examinador:** Na v1, o Assistente 1 afirmou que o SINPA "conecta via API com a base do TSE" — a auditoria sinalizou como fato inventado e a v2 removeu. Na v3, a integração com o TSE some completamente do mapeamento. O que *de fato* é verificado sobre o cidadão antes do agendamento, e com quais bases? Se a integração com o TSE foi removida por falta de evidência, como você trata a quitação eleitoral no fluxo — ela existe como requisito, some junto, ou fica como lacuna explícita?

**Aluno:** Antes do agendamento, o que está com evidência documentada é o preenchimento do formulário (com validações cadastrais na web, sobretudo CPF/Receita, e erros de divergência visíveis ao cidadão), a compensação da GRU via PagTesouro/STN e, só então, a liberação da vaga — o agendamento em si não faz nova consulta a bases externas, apenas confere taxa paga e disponibilidade. A integração "via API com o TSE" da v1 foi corretamente derrubada pela auditoria por falta de prova técnica; a v2 tratou TSE/Receita/SERPRO como caixa-preta [Tratamento C], mas a v3 piorou ao remover o TSE do mapeamento e reintroduzi-lo como fato na divergência de nome. A quitação eleitoral não deve sumir do blueprint como requisito (o cidadão informa título de eleitor e a PF dispensa o comprovante físico em diversas situações), porém o mecanismo de verificação — consulta automática ao TSE ou outro — permanece lacuna explícita [Tratamento C], não fato operacional.

---

## Rodada 4 — Critério para Fail Points e Mercado Cinza

**Examinador:** No mapeamento de fail points, você inclui o "mercado cinza de despachantes que monitoram o sistema de madrugada para capturar vagas". Na v3, isso virou [Tratamento C — Hipótese de Design / Inferência], com a nota de que não há relatório público da PF que certifique o método técnico. Mas aqui está o problema: um fail point sem evidência ainda pode entrar num Blueprint AS-IS? Qual é o critério que você usaria para decidir se um fail point entra no Blueprint como fato operacional, como hipótese sinalizada, ou é descartado? E o mercado de despachantes, pelo seu próprio critério, merece entrar — ou deveria ser cortado?

**Aluno:** Sim, pode entrar — mas não da forma como estava na v1. O critério seria em três níveis: (A) fato operacional quando há evidência rastreável (norma, portal, manual, ouvidoria/Fala.br, reportagem citável ou fail point observável pelo cidadão); (C) hipótese sinalizada quando o fenômeno é plausível e recorrente na experiência do usuário, mas o mecanismo ou a causalidade não estão comprovados; descartado quando é especulação de bastidor sem fonte. Pelo critério, o mercado de despachantes não deveria ser cortado por inteiro: a exclusão digital e a dependência de intermediário informal entram no Blueprint como fricção de failure demand [C], ligadas ao fail point documentável de vagas esgotadas [A]; o que deve ser cortado ou rebaixado é só o trecho da automação técnica de captura de vagas — isso é inferência de bastidor, não fail point AS-IS comprovado. Em suma: mantém-se o efeito visível ao cidadão; retira-se o mecanismo não comprovado.

---

## Rodada 5 — Verificação de Citações e Ponto Cego do Pipeline

**Examinador:** Na Seção 6 do v1, você cita o Acórdão 2715/2017-Plenário do TCU como evidência de que a arrecadação da GRU superava o custo real do serviço e que o dinheiro era desviado via DRU — argumento forte para explicar a crise crônica da CMB. Você verificou se esse acórdão existe e se o conteúdo está correto? Ou foi uma referência gerada pelo Assistente 1 que passou pela auditoria sem ser contestada? E o que isso revela sobre o processo adversarial v1→audit→v2→v3 que você usou — onde está o ponto cego do pipeline?

**Aluno:** Não verifiquei na hora — e o pipeline também não. Consulta ao LexML não localiza o Acórdão 2715/2017-Plenário; não há registro público de que esse número trate de passaporte, GRU, DRU ou crise da CMB. O argumento parece confabulação do Assistente 1: mistura uma narrativa plausível (taxa acima do custo, verbas via Funapol/DRU, atrasos na CMB — tem eco em MPF, artigos jurídicos e reportagens de 2017) com uma citação inventada apresentada como "Evidência Documentada", sem URL nem ementa. A auditoria v1 não contestou esse trecho nominalmente; só exigiu genericamente "acórdão específico" entre fontes não rastreáveis — e a v2 apagou a Seção 6 inteira sem registrar correção, enquanto a v3 nem retomou o tema. Isso revela o ponto cego do pipeline adversarial: ele caça bem backstage técnico inventado (API TSE, SINPA, AFIS), mas trata referências bibliográficas que "parecem oficiais" com rigor menor. A correção estrutural seria uma etapa explícita de verificação negativa de citações (número resolve? ementa confere?) antes de qualquer claim normativo-controle entrar no Blueprint.

---

## Rodada 6 — Decomposição em 6 Etapas e Variantes de Jornada

**Examinador:** Você estruturou a jornada do cidadão em 6 etapas sequenciais: formulário → pagamento → agendamento → comparecimento → consulta → retirada. Mas um cidadão que vai renovar o passaporte já tem passaporte anterior — o que ativa a obrigação de apresentação e inutilização (perfuração, IN 173/2020). Um cidadão com filho menor tem uma jornada diferente já no formulário. Um cidadão com restrição judicial no STI para na etapa 4 antes de entrar no guichê. A sua decomposição em 6 etapas lineares é a melhor representação para um Blueprint AS-IS — ou ela esconde variantes de jornada que mudam o mapa de fail points inteiro? O que você sacrificou ao escolher o fluxo principal e como isso deveria aparecer no Blueprint final?

**Aluno:** A decomposição em 6 etapas não é errada, mas é incompleta: ela funciona como espinha dorsal do happy path (primeira emissão, adulto, sem impedimento, sem urgência) — exatamente o que o meta-prompt pediu e o que Shostack costuma usar como macro-jornada —, porém esconde variantes que reescrevem fail points, documentos, atores e até o momento do bloqueio. Ao escolher o fluxo principal, você sacrificou o ramificamento condicional: renovação com perfuração (IN 173/2020) desloca fail points para a etapa 4; menores bifurcam já no formulário (autorização CNJ 131, formulários distintos); extravio muda a GRU; urgência abre trilha paralela; STI pode barrar na formalização web ou na triagem pré-guichê — ponto que a v3 fixa cedo demais sem evidência rastreada. No Blueprint final, a resposta correta não é abandonar as 6 etapas, e sim mantê-las como coluna central e sobrepor trilhas variantes (renovação, menor, impedimento STI, urgência, retificação/restituição) com rótulos e nós de decisão nas etapas 1 e 4, onde a operação real diverge. Sem isso, o AS-IS vira um fluxo único que parece completo, mas apaga justamente onde o serviço mais quebra na prática.

---

## Rodada 7 — Digital-Only e Conformidade Legal (normativa)

**Examinador:** O serviço é 100% digital na entrada — não existe contingência em papel se o SINPA cai. Isso aparece no seu mapeamento como fail point, mas você o trata como dado operacional neutro. O Decreto 1.983/1996 e a Lei 13.460/2017 (Carta de Serviços) criam alguma obrigação que tornaria esse digital-only juridicamente problemático? Ou seja — a PF não ter canal alternativo quando o sistema cai é apenas uma má prática operacional, ou é também uma falha de conformidade legal? E se você estivesse desenhando o TO-BE, esse ponto mudaria por razão técnica, por razão legal, ou por ambas — e qual das duas você priorizaria e por quê?

**Aluno:** O Decreto 1.983/1996 não resolve isso: ele fixa competência da PF e regras do documento, mas não exige canal digital único nem prevê contingência em papel — logo, sozinho, não torna o digital-only ilegal nem o absolve. Já a Lei 13.460/2017 muda o quadro: o art. 4º impõe continuidade, efetividade e generalidade no atendimento, e a Carta de Serviços (arts. 7º e 23) transforma compromissos publicados em referência de conformidade mensurável. Ausência de canal alternativo quando o SINPA cai não é violação expressa, mas deixa de ser só má prática quando a indisponibilidade impede o acesso ao serviço — aí há tensão de conformidade com continuidade/generalidade e, se a Carta prometer disponibilidade que não se cumpre, descumprimento de compromisso institucional [Tratamento B]. No AS-IS, tratar isso como dado neutro é erro metodológico: é fail point operacional com dimensão de conformidade. Para o TO-BE, priorizaria a razão legal. A continuidade e os direitos do usuário (13.460) definem o que o serviço deve garantir — acesso mesmo com falha sistêmica, transparência sobre indisponibilidade, canal de escape documentado. A razão técnica (redundância, modo degradado, fila offline no posto) é como cumprir. Priorizar só técnica vira projeto de TI sem mandato; priorizar legal ancora o investimento na Carta e transforma a solução técnica de opcional em obrigação de conformidade.

---

## Rodada 8 — Síntese: Top 3 Fail Points para o TO-BE

**Examinador:** Você mapeou ao longo de todo o pipeline um conjunto considerável de fail points: GRU não reconhecida, SINPA indisponível, 90 dias com cancelamento e trituração, divergência de dados CPF/TSE, fila invisível de agendamento, atraso da CMB, biometria com falha. Se você tivesse que escolher os 3 fail points mais críticos para priorizar num TO-BE — não os mais frequentes, mas os de maior impacto sistêmico sobre o cidadão e sobre a conformidade legal —, quais seriam e por quê? E qual o critério que você usou para ranquear?

**Aluno:** Para ranquear, usei quatro critérios combinados — bloqueio de acesso (impede iniciar ou concluir o serviço), irreversibilidade do dano (perda de dinheiro ou reinício total do processo), propagação sistêmica (um ponto frágil derruba a cadeia ou acopla fail points downstream) e exposição à conformidade legal (Lei 13.460: continuidade, efetividade, generalidade; compromissos da Carta de Serviços). Frequência ficou de fora de propósito.

**1. SINPA indisponível sem contingência (digital-only na entrada)** — Ponto único de falha: derruba formulário, agendamento e, no extremo, paralisa o posto no guichê. Impacto sistêmico máximo sobre o cidadão (acesso zero) e maior tensão normativa com continuidade e generalidade da 13.460. No TO-BE, é o que exige desenho de contingência e compromisso publicado na Carta.

**2. GRU paga e não reconhecida (janela de compensação PagTesouro)** — O pagamento é o gate entre intenção e agendamento; falha aqui gera revolta documentada, failure demand e bloqueio mesmo com débito no banco. Propagação sistêmica alta (trava etapas 3–6), dano econômico imediato e conflito com efetividade do serviço. TO-BE: reconciliação em tempo quase real, prazo suspenso durante indisponibilidade, trilha clara de restituição.

**3. Cancelamento automático aos 90 dias com trituração e perda integral da GRU** — É o fail point mais irreversível: cidadão pagou, compareceu, esperou — e perde tudo por decurso de prazo, frequentemente acoplado a atraso da CMB (fail point upstream que o cidadão não controla). Impacto por desproporcionalidade e por transformar problema logístico institucional em penalidade individual. TO-BE: prazo condicionado ao status real de fabricação, notificação proativa, extensão automática quando fabricação atrasa.

Ficaram de fora do top 3, mas relevantes: fila invisível de agendamento (impacto enorme, porém mais fricção de capacidade que conformidade); divergência CPF/TSE (alto atrito, mas localizado e interinstitucional); biometria com falha (impacto individual, não sistêmico). A lógica do ranking: priorizar o que nega acesso, destrói valor já pago ou concentra risco legal institucional — não o que mais aparece em reclamação isolada.

---

## Parecer Final do Examinador

**Pontos fortes**

- Separação correta frontstage/backstage com critério operacional; distinção coleta/processamento biométrico aplicada sem dica.
- Diagnóstico preciso do ponto cego do pipeline adversarial: captura backstage técnico inventado, mas não faz verificação negativa de citações bibliográficas.
- Raciocínio normativo sólido: distinção Decreto 1.983/96 (competência, silente sobre canal) vs. Lei 13.460/2017 (continuidade, Carta como referência mensurável).
- Identificação espontânea da inconsistência interna da v3: TSE removido do mapeamento geral e reintroduzido como fato na seção de divergência de nome.
- Ranking de fail points com critérios explícitos, recusando frequência de reclamação como proxy de impacto.

**Lacunas detectadas**

- Verificação negativa de citações ausente no processo: Acórdão 2715/2017 entrou como "Evidência Documentada" e sobreviveu às duas auditorias sem ser contestado pelo número.
- Respostas das rodadas 1–2 dependentes de âncora (resposta sugerida reproduzida literalmente); raciocínio independente apareceu consistentemente a partir da rodada 3.
- Gate STI identificado como mal posicionado na v3, mas sem proposta de localização alternativa ou fonte que o ancora.
- Blueprint final (`C_blueprint_asis.md`, `D_diagrama_asis.md`) ainda não materializado.

**Nota sugerida (uso interno / calibração):** 8,0 / 10
*(Nota simulada para fins de autoavaliação — não representa avaliação oficial do programa.)*
