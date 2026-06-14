Este relatório apresenta uma pesquisa estruturada e profunda sobre a operação atual do serviço de emissão de passaporte comum para brasileiros pela Polícia Federal (PF). O foco é mapear a realidade operacional (**AS-IS**) para subsidiar a construção de um *Service Blueprint* baseado na metodologia de G. Lynn Shostack.

As informações foram levantadas a partir de bases normativas, portais institucionais (Gov.br, Polícia Federal), relatórios de auditoria (TCU/CGU), reportagens jornalísticas sobre falhas sistêmicas e análises operacionais.

---

## Seção 1 — Etapas da jornada na ÓTICA DO CIDADÃO

A jornada do usuário é composta por 6 macroetapas sequenciais. Abaixo, detalha-se a experiência sob a perspectiva do cliente (*frontstage*).

### 1. Preenchimento do Formulário

* **Canal utilizado:** Web (Portal Gov.br / Sistema de Passaporte da PF).
* **Ação concreta do cidadão:** Acessar o site, inserir dados pessoais (nome, filiação, nacionalidade, local de nascimento), documentos (RG, CPF, título de eleitor, passaporte anterior, situação militar se homem) e dados de contato.
* **Evidências físicas encontradas:** Telas do navegador, campos de validação visual, mensagem de sucesso e geração do número de protocolo.
* **Tempo médio / prazo estimado:** 10 a 20 minutos.
* **Fail points visíveis:** Mensagens de erro por divergência cadastral (ex: nome da mãe diferente no CPF e no RG); travamento do formulário no navegador; perda de dados por oscilação de internet; preenchimento incorreto de dados que passam sem validação rígida na tela (como inversão de sobrenomes).
* *Fonte: Portal Gov.br (Manual do Usuário).*

### 2. Pagamento da Taxa (GRU)

* **Canal utilizado:** Web (Internet Banking, aplicativos bancários) ou agências bancárias/lotéricas, além de carteiras digitais Pix.
* **Ação concreta do cidadão:** Fazer o download do boleto da Guia de Recolhimento da União (GRU) ou copiar o código Pix/Código de Barras e efetuar o pagamento do valor padrão (atualmente R$ 257,25).
* **Evidências físicas encontradas:** Arquivo PDF da GRU, tela de confirmação do banco e comprovante de pagamento bancário (físico ou digital).
* **Tempo médio / prazo estimado:** Imediato para Pix; de 24 a 72 horas úteis para compensação bancária tradicional de boleto.
* **Fail points visíveis:** Pagamento agendado pelo banco para a data de vencimento (fazendo o cidadão achar que já pagou, impedindo o agendamento); indisponibilidade do sistema Pix de arrecadação do Tesouro; perda do prazo de vencimento da GRU, exigindo nova emissão.
* *Fonte: Orientações de Pagamento da PF / Relatos de usuários em ouvidorias.*

### 3. Agendamento do Atendimento

* **Canal utilizado:** Web (Portal Gov.br / Sistema de Passaporte da PF).
* **Ação concreta do cidadão:** Retornar ao sistema após a compensação da taxa, selecionar o estado, o posto de atendimento de preferência, escolher a data e o horário disponíveis e confirmar.
* **Evidências físicas encontradas:** Tela de calendário de agendamento, tela de confirmação e a folha impressa/digital do "Comprovante de Agendamento".
* **Tempo médio / prazo estimado:** 5 a 10 minutos (se houver vaga disponível). O prazo de espera para a vaga varia de 1 dia a mais de 60 dias a depender da localidade e da época do ano (alta temporada).
* **Fail points visíveis:** Mensagem de "taxa não paga" mesmo após o pagamento realizado (janela de compensação); ausência absoluta de vagas em postos próximos; indisponibilidade de horários compatíveis com a rotina do cidadão; necessidade de refazer o agendamento por perda do horário anterior.
* *Fonte: Sistema de Agendamento PF / Matérias jornalísticas sobre filas em postos.*

### 4. Comparecimento ao Posto da PF

* **Canal utilizado:** Presencial (Posto de Emissão de Passaportes - PEP da Polícia Federal, frequentemente localizados em shoppings ou unidades integradas como Poupatempo/Vapt Vupt).
* **Ação concreta do cidadão:** Deslocar-se ao posto com antecedência de 15 minutos, portando toda a documentação original em ótimo estado de conservação, o passaporte anterior (se houver) e o comprovante de agendamento. Apresentar-se na triagem, aguardar a chamada por senha, sentar-se com o atendente, validar os documentos, coletar impressões digitais, assinatura digital e tirar a foto no local.
* **Evidências físicas encontradas:** Posto físico da PF, painel de senhas, cadeiras de espera, guichê de atendimento, câmera fotográfica, leitor biométrico, e o "Protocolo de Entrega do Passaporte" impresso pelo atendente.
* **Tempo médio / prazo estimado:** Permanência no posto varia de 20 a 60 minutos (dependendo do fluxo do dia).
* **Fail points visíveis:** Documentação em mau estado rejeitada (ex: RG com mais de 10 anos ou rasgado); falta de algum documento obrigatório; recusa da foto devido a adereços ou cabelos cobrindo o rosto; dificuldade na coleta das digitais (dedos sem biometria legível); longas filas de espera mesmo com horário marcado; atrasos causados por quedas intermitentes do sistema local.
* *Fonte: Instrução Normativa nº 173/2020-DG/PF.*

### 5. Consulta do Status

* **Canal utilizado:** Web (Portal Gov.br / Link de consulta da PF) ou e-mail automatizado.
* **Ação concreta do cidadão:** Acessar o link de consulta de andamento, preencher o número do protocolo e o CPF para verificar se o passaporte já foi confeccionado e entregue no posto.
* **Evidências físicas encontradas:** Tela do sistema exibindo mensagens de status (ex: "Em processamento", "Enviado para fabricação", "Disponível para entrega").
* **Tempo médio / prazo estimado:** Prazo oficial de fabricação de até 6 a 10 dias úteis após o atendimento, com consultas esporádicas feitas pelo cidadão (1 a 2 minutos por consulta).
* **Fail points visíveis:** Status congelado por semanas devido a problemas de insumos ou greves; falta de atualização clara no site; ausência de e-mail de aviso forçando o cidadão a consultar repetidamente.
* *Fonte: Portal de Serviços Gov.br.*

### 6. Retirada do Passaporte

* **Canal utilizado:** Presencial (obrigatoriamente o mesmo posto onde foi realizado o atendimento).
* **Ação concreta do cidadão:** Deslocar-se ao posto portando documento de identidade original com foto e o protocolo impresso recebido no atendimento. Passar pela triagem de retirada, aguardar o chamado, conferir os dados impressos na caderneta física na presença do agente, coletar a biometria para validação de entrega e assinar o termo de recebimento/passaporte.
* **Evidências físicas encontradas:** Guichê de entrega, leitor biométrico, o documento do passaporte físico em mãos e o canhoto de recebimento.
* **Tempo médio / prazo estimado:** 10 a 20 minutos no posto. O cidadão tem o prazo máximo de **90 dias** para retirar o documento, sob pena de cancelamento.
* **Fail points visíveis:** Erro de impressão no passaporte constatado na hora da retirada (ex: nome grafado incorretamente); não reconhecimento da biometria no momento da entrega; esquecimento do documento de identidade exigido para a entrega; cancelamento do passaporte por decurso do prazo de 90 dias se o usuário esquecer de buscá-lo.
* *Fonte: Decreto nº 1.983/1996 e IN nº 173/2020-DG/PF.*

---

## Seção 2 — Processos de BACKSTAGE (fora da vista do cidadão)

Os processos de *backstage* ocorrem abaixo da "linha de visibilidade" do cidadão e garantem que o fluxo avance sistêmica e operacionalmente.

```
[Fase Web] --------> [Fase Financeira] ------> [Fase de Posto] -------> [Fase Industrial]
Formulário           Pagamento Tesouro         Validação e Coleta       Fabricação CMB
(SINPA / CPF)        (PagTesouro / SERPRO)     (SIAR-PF / AFIS)         (Logística Segura)

```

### Bastidores por etapa da Jornada:

* **No preenchimento do formulário:** O sistema web da PF se conecta via API com a base do Cadastro de Pessoas Físicas (CPF) da **Secretaria da Receita Federal** e com a base do Tribunal Superior Eleitoral (TSE). O objetivo é cruzar e validar se o CPF informado está regular e obter a quitação eleitoral automaticamente.
* *Sistemas envolvidos:* **SINPA** (Sistema de Internacionalização, Passaporte e Estrangeiros - módulo web) conectado às bases externas (RFB e TSE) gerenciadas por serviços de barramento de dados.
* *Falha de integração:* Se o barramento com a Receita Federal ou TSE falhar, o formulário bloqueia a evolução do cidadão ou emite erro alegando dados incorretos, mesmo que estejam certos.


* **No processamento do pagamento:** Quando o cidadão paga a GRU, o dinheiro entra na conta do Tesouro Nacional através do Banco do Brasil ou de outras instituições conveniadas ao **PagTesouro** (gerenciado pela Secretaria do Tesouro Nacional - STN).
* *Sistemas envolvidos:* Sistema de Arrecadação da STN, PagTesouro, processamento pelo **SERPRO** (prestador de TI) e comunicação com o **SINPA**.
* *Atores/Processos:* Arquivos de compensação bancária (arquivos de retorno) são enviados pelos bancos ao Tesouro e este notifica a PF para "dar baixa" na GRU dentro do SINPA.
* *Falha de integração:* O atraso ou falha no processamento do arquivo de retorno faz com que a GRU permaneça com o status "pendente", impedindo o agendamento mesmo com o dinheiro debitado da conta do cidadão.


* **No agendamento:** O SINPA calcula a capacidade operacional configurada para cada posto (horas de atendimento × número de guichês ativos).
* *Atores/Processos:* Os chefes de cada Núcleo de Passaporte (NUPAS) ou Delegacia de Polícia Federal alimentam o sistema previamente com a escala de servidores, terceirizados e os horários disponíveis de atendimento no posto.


* **No atendimento presencial (Posto da PF):** Antes da abertura do posto, os operadores realizam o *login* em duas camadas de segurança (rede interna da PF e certificação digital). Durante o atendimento, os dados biográficos, fotos e impressões digitais coletadas no guichê são empacotados digitalmente.
* *Sistemas envolvidos:* **SIAR-PF** (Sistema de Sistema de Identificação e Autenticação Biométrica) e o módulo interno do **SINPA**.
* *Atores/Processos:* O atendente (frequentemente um funcionário terceirizado contratado via licitação) faz a conferência documental e a coleta. No entanto, a aprovação do passaporte é um ato administrativo restrito ao **Policial Federal** (Agente ou Delegado) que atua como supervisor do posto, realizando a validação final em lote ou em tempo real (*clearance*). As digitais passam pelo motor de busca biométrica (**AFIS** da PF) para verificar duplicidades ou fraudes de identidade.


* **Na fabricação e logística da caderneta:** Uma vez homologado o atendimento pelo policial supervisor, o arquivo digital com os dados criptografados do cidadão é transmitido eletronicamente para a **Casa da Moeda do Brasil (CMB)**, no Rio de Janeiro.
* *Sistemas envolvidos:* Linha de Produção Automatizada da CMB integrada ao SINPA-Envio.
* *Processos industriais:* A CMB realiza a gravação dos dados a laser na página de policarbonato do passaporte, insere os chips eletrônicos, costura a caderneta e faz o controle de qualidade físico.
* *Logística:* Os lotes de passaportes prontos são despachados para os postos da PF por meio de um contrato de logística segura de alta segurança (geralmente via **Correios** com rastreamento especial ou transportadoras de valores). Ao chegarem ao posto de destino, um servidor da PF faz a conferência física e altera o status no sistema para "Disponível para Entrega", o que gera a notificação automática ao cidadão.



---

## Seção 3 — Processos de SUPORTE (infraestrutura que sustenta o serviço)

A infraestrutura oculta envolve a sustentação tecnológica, arranjos contratuais e governança regulatória.

### Sistemas de TI e Sustentação

* **SINPA (Sistema de Internacionalização, Passaporte e Estrangeiros):** É o core business da operação de passaportes. Desenvolvido e mantido pela Coordenação-Geral de Tecnologia da Informação e Inovação da Polícia Federal (**CGTI/PF**), com suporte técnico de desenvolvimento de empresas de TI contratadas. Os SLAs (Service Level Agreements) internos de disponibilidade são críticos (estimados em **99,5%** de *uptime*), mas interrupções em nível nacional ocorrem durante atualizações ou sobrecargas da rede interna (VPN da PF).
* **Processamento Biométrico (ABIS/AFIS):** Motor automatizado de identificação por impressões digitais e reconhecimento facial que previne a emissão de passaportes com identidades falsas. Sustentado pelo Instituto Nacional de Identificação (**INI/PF**).

### Normativos Aplicáveis

* **Decreto nº 1.983/1996:** Regulamenta a expedição de documentos de viagem e define as competências da Polícia Federal na emissão do passaporte comum.
* **Instrução Normativa nº 173/2020-DG/PF:** Normatiza detalhadamente os procedimentos operacionais relativos à concessão, controle e entrega de passaportes pelas unidades da PF, estabelecendo critérios para casos de urgência, perdas e erros de preenchimento.
* **Lei nº 13.460/2017 (Lei de Defesa do Usuário do Serviço Público):** Exige que a PF publique a Carta de Serviços ao Usuário, contendo compromissos de prazos, padrões de atendimento e acessibilidade.

### Contratos de Fornecimento

* **Casa da Moeda do Brasil (CMB):** Contrato administrativo plurianual de exclusividade estabelecido com a Polícia Federal para o fornecimento do papel de segurança, insumos, chips, personalização e impressão gráfica das cadernetas. Oscilações orçamentárias da União podem gerar atrasos crônicos no repasse de verbas à CMB, gerando suspensão da fabricação (como ocorreu notoriamente nos anos de 2017, 2022 e episódios de 2024).
* **Contratos de Terceirização de Mão de Obra:** Empresas terceirizadas ganham licitações locais ou regionais para fornecer os atendentes de balcão (atendimento ao público, triagem e digitação), reduzindo a necessidade de policiais em funções puramente burocráticas.

### Dimensionamento de Postos

* A PF conta com mais de **120 postos de emissão de passaporte (PEPs)** distribuídos pelas capitais e principais cidades do interior do Brasil. A capacidade máxima diária de agendamentos de cada posto é estritamente atada ao número de guichês físicos e ao número de servidores disponíveis para a supervisão obrigatória.
* *Inferência razoável:* Postos localizados em grandes capitais (como o do Shopping Eldorado em São Paulo ou Aeroporto do Galeão no Rio) concentram a maior fatia de capacidade e sofrem gargalos imediatos na alta temporada (novembro a janeiro).



### Mecanismos de Controle de Qualidade e Auditoria

* **Ouvidoria da Polícia Federal:** Canal para denúncias, reclamações e elogios via plataforma Fala.BR.
* **CGU (Controladoria-Geral da União) e TCU (Tribunal de Contas da União):** Realizam auditorias periódicas focadas na governança de TI, execução orçamentária dos fundos da PF (como o Funapol) e na eficiência do atendimento prestado face às metas fixadas no Plano Plurianual (PPA).

---

## Seção 4 — FAIL POINTS conhecidos (fora dos fluxogramas oficiais)

Os pontos de falha abaixo representam os atritos invisíveis e as quebras de processo vivenciadas rotineiramente na operação real:

* **GRU Paga e Não Reconhecida (Janela de Compensação):** O cidadão efetua o pagamento via boleto em uma sexta-feira à noite e tenta agendar no sábado de manhã. O sistema da PF exibe o erro de que a taxa não foi paga porque o processamento bancário da STN ocorre apenas em dias úteis. Em casos de erros de comunicação entre o banco e o PagTesouro, a compensação pode falhar de forma definitiva, exigindo que o cidadão abra um processo administrativo de restituição e pague uma nova taxa para conseguir agendar.
* **Indisponibilidade Total do SINPA (Digital-Only):** Por ser um serviço 100% digitalizado em sua entrada, se o sistema SINPA cai, o posto de atendimento fica de "mãos atadas". Não existe contingência em papel. Se o sistema cai enquanto o cidadão está no guichê, o atendimento para, impedindo a captura de biometria e a consulta de dados, gerando reagendamentos forçados e revolta dos usuários.
* **Cancelamento Automático por Não Retirada (Regra dos 90 dias):** De acordo com a IN 173/2020-DG/PF, o passaporte não retirado em 90 dias a contar do atendimento é **cancelado no sistema e destruído fisicamente (triturado)**. O cidadão perde integralmente o valor pago da GRU e precisa reiniciar todo o processo do zero (novo formulário, novo pagamento, novo atendimento).
* **Divergência de Dados CPF × Cartório / TSE:** Se a cidadã casou e alterou o sobrenome no cartório de registro civil, mas não atualizou seu cadastro na Receita Federal ou no TSE, a validação automática do formulário acusa erro ou o atendente recusa os documentos no posto por incongruência. O processo trava e exige que o cidadão resolva a pendência em outro órgão público antes de retornar à PF.
* **Erro na Coleta Biométrica e Retificação:** Caso a foto tirada no posto sofra um borrão digital ou as digitais colhidas falhem na checagem automática do motor AFIS em Brasília, o passaporte fica travado na etapa de homologação interna. O cidadão precisa ser convocado a retornar ao posto unicamente para recoletar a biometria, reiniciando o prazo de entrega.
* **Fila Invisível de Agendamento:** Oficialmente, o serviço promete entrega em poucos dias, mas omite que a "fila oculta" para conseguir uma data livre em postos de alta demanda (ex: capitais do Nordeste e Sudeste) pode durar semanas ou meses. Isso empurra os usuários para a dependência de despachantes (que monitoram o sistema de madrugada para capturar vagas abertas por desistência) ou força a busca pelo "Passaporte de Urgência" (que custa R$ 334,42 e exige comprovação documental estrita de motivos de trabalho, saúde ou catástrofe).
* **Atrasos Estruturais por Insumos (Casa da Moeda):** Falhas no fluxo de importação de capas de segurança, chips eletrônicos ou atrasos orçamentários do Governo Federal interrompem a linha de montagem industrial da CMB. O atendimento continua sendo feito nos postos, contudo o estoque acumulado retém a entrega final por tempo indeterminado.

---

## Seção 5 — EVIDÊNCIAS FÍSICAS por etapa

Os artefatos e ambientes tangíveis associados ao serviço que moldam as percepções de qualidade do usuário incluem:

### 1. Pré-Atendimento (Telas e Documentos Digitais)

* **Formulário Eletrônico:** Interface web responsiva com campos de entrada estruturados no domínio `gov.br/pf`.
* **Boleto da GRU:** Arquivo em PDF com o brasão da República, código de barras padrão Febraban, chave de pagamento Pix (QR Code), dados do pagador e o código da unidade arrecadadora da PF.
* **Comprovante de Agendamento:** Página gerada para impressão contendo data, hora, endereço completo do posto selecionado, lista de documentos obrigatórios a portar e um código de barras de leitura local.

### 2. Atendimento Presencial (Ambiente Físico do Posto)

* **Posto de Emissão (PEP):** Balcão de atendimento, placas de sinalização visual da Polícia Federal, cadeiras dispostas em fileiras, telas de chamada de senha (totem eletrônico na entrada).
* **Equipamento do Guichê:** Computador do operador rodando a interface interna do SINPA/SIAR, câmera digital ajustável em altura fixada no balcão, coletor de assinatura eletrônica (pad digital) e scanner biométrico de mesa para rolagem dos 10 dedos.
* **Protocolo de Entrega:** Uma folha de papel sulfite de meia página impressa na hora pelo atendente, contendo os dados do cidadão, a data prevista para entrega, o número do protocolo e o código de barras para leitura rápida na retirada.

### 3. Pós-Atendimento e Produto Final

* **Tela de Consulta:** Barra de progresso visual no site da PF mostrando o estágio atual do documento.
* **O Livrete do Passaporte Comum:** Documento físico de alta segurança que segue os padrões internacionais da OACI (Organização de Aviação Civil Internacional).
* *Especificações técnicas:* Capa azul-escura com relevo dourado do Brasão das Armas da República; folha de dados biográficos confeccionada em **policarbonato** rígido com gravação de imagens e textos por laser (tecnologia que impede a raspagem ou alteração de dados); fundo de segurança impresso com tintas opticamente variáveis e luminescentes reativas à luz ultravioleta (UV); costura com fios de segurança; e a inserção interna de um **microchip (IC)** que armazena os dados biográficos e biométricos do titular de forma criptografada para leitura em portões eletrônicos de aeroportos (*e-Gates*).



---

## Seção 6 — NORMATIVOS e controle aplicável

A estrutura de conformidade legal que dita as balizas de funcionamento do serviço está assentada sobre os seguintes pilares:

### Base Legal e Obrigações Operacionais

* **Decreto nº 1.983 de 14 de agosto de 1996:** Estabelece de forma definitiva que o passaporte comum é o documento de viagem oficial de propriedade da União, sendo concedido ao cidadão brasileiro no território nacional por intermédio exclusivo do Departamento de Polícia Federal (DPF). Determina o prazo máximo de validade de **10 anos** para maiores de 18 anos.
* **Instrução Normativa nº 173/2020-DG/PF:** Define rigorosamente as matrizes de competência dos servidores na emissão. Obriga o escaneamento de todos os documentos originais apresentados para formação de um prontuário digital e estipula que a guarda física de passaportes emitidos é de responsabilidade estrita da chefia do posto, devendo ser mantidos em cofres fechados até a entrega ou destruição por decurso de prazo.

### Lei nº 13.460/2017 e Transparência

* A Lei de Proteção e Defesa do Usuário do Serviço Público obriga a PF a manter sua **Carta de Serviços** atualizada. A PF cumpre essa norma disponibilizando os requisitos e os prazos estimados no painel central do portal unificado Gov.br.
* **Indicadores de Desempenho e Transparência Ativa:** A PF é obrigada a reportar dados estatísticos consolidados de emissão de passaportes no seu Relatório de Gestão Anual apresentado ao TCU. Os indicadores incluem o volume anual de passaportes emitidos e o índice de satisfação do usuário colhido na plataforma Gov.br. Contudo, dados detalhados em tempo real de ocupação de vagas e tempo de espera por unidade individualizada **não** são abertos de forma ativa ao público geral.

### Auditorias e Jurisprudência do TCU

O Tribunal de Contas da União fiscaliza rotineiramente a gestão do passaporte, principalmente sob a ótica da execução orçamentária da Casa da Moeda do Brasil e do repasse das taxas recolhidas (GRU).

* *Evidência Documentada:* Acórdãos do TCU (ex: Acórdão 2715/2017-Plenário e fiscalizações subsequentes sobre contingenciamento de fundos) já apontaram que a arrecadação da taxa de passaporte superava o custo real do serviço, sendo desviada para o caixa geral da União por meio da Desvinculação de Receitas da União (DRU), gerando a falta crônica de verbas que por vezes paralisava a fabricação dos documentos pela CMB. O TCU recomendou historicamente o alinhamento orçamentário para que o valor pago na GRU seja efetivamente revertido na manutenção continuada e sem interrupções do serviço de passaportes.

---

## Seção 7 — LACUNAS que ficam pendentes

Para fins de modelagem perfeita de um *Service Blueprint*, há dados operacionais sensíveis e protegidos por sigilo institucional ou comercial que constituem lacunas de informação pública:

* **Organograma Operacional Interno da Divisão de Passaportes (DPas/PF):** A distribuição exata de cargos técnicos de governança, o contingente exato de Policiais Federais dedicados exclusivamente à supervisão de cada posto e o fluxo hierárquico exato de resolução de incidentes tecnológicos de segurança interna não são divulgados por motivos de segurança orgânica da PF.
* **SLAs Detalhados e Contratos de TI:** Os tempos de resposta contratuais (SLA) assinados entre a PF e empresas de TI privadas ou estatais (como o SERPRO) para manutenção do SINPA, do barramento de dados biográficos e do motor de processamento biométrico (AFIS) permanecem em sigilo estratégico de infraestrutura crítica.
* **Capacidade Operacional Desagregada por Posto:** A Polícia Federal não divulga publicamente planilhas com a capacidade máxima diária nominal de atendimentos configurada no SINPA para cada um de seus mais de 120 postos. Sabe-se da capacidade de forma indireta apenas pela visualização empírica de vagas abertas no calendário de agendamento do cidadão.
* **Métricas de Erros Internos:** O volume de passaportes que sofrem erro de impressão na Casa da Moeda, o índice de rejeição de biometria colhida nos guichês e a taxa exata de passaportes destruídos por decurso de prazo de 90 dias não são expostos em painéis de transparência pública, sendo tratados como dados internos de monitoramento de qualidade.

---

## Tabela-Resumo: Jornada × Fail Points × Evidências × Backstage

A matriz abaixo condensa os achados da pesquisa para transposição direta ao esqueleto do *Service Blueprint*.

| Etapa da Jornada | Fail Points Visíveis (Frontstage) | Evidências Físicas / Artefatos | Processos de Backstage (Bastidores) |
| --- | --- | --- | --- |
| **1. Preenchimento do Formulário** | • Travamento de tela<br>

<br>• Erro de divergência de dados | • Interface web `gov.br`<br>

<br>• Número do protocolo gerado | • Integração síncrona via API com a base do CPF (Receita Federal) e TSE para validação de regularidade. |
| **2. Pagamento da Taxa** | • Demora na compensação<br>

<br>• Pagamento agendado por erro do usuário | • PDF da Guia GRU<br>

<br>• Comprovante bancário/Pix | • Processamento bancário via PagTesouro (STN).<br>

<br>• Geração do arquivo de retorno para baixa automática no SINPA. |
| **3. Agendamento** | • Falta de vagas no posto<br>

<br>• Mensagem de taxa não paga | • Calendário web de vagas<br>

<br>• Comprovante de Agendamento | • Cálculo interno do SINPA cruzando horários de guichês cadastrados pelas chefias dos postos. |
| **4. Comparecimento / Posto** | • Rejeição de RG antigo/danificado<br>

<br>• Falha na captura da digital | • Posto físico da PF / Senhas<br>

<br>• Câmera, Coletores biométricos<br>

<br>• Protocolo impresso | • Triagem e digitação por terceirizados.<br>

<br>• Execução do sistema SIAR-PF.<br>

<br>• Homologação administrativa restrita ao Policial Supervisor via certificação digital.<br>

<br>• Consulta antifraude no sistema AFIS. |
| **5. Consulta de Status** | • Mensagens vagas (status congelado)<br>

<br>• Falta de notificação de entrega | • Tela de consulta de andamento no portal da PF | • Exportação de lote de dados criptografados para a Casa da Moeda (CMB).<br>

<br>• Impressão física e gravação a laser na CMB.<br>

<br>• Transporte via logística segura dos Correios até o PEP. |
| **6. Retirada** | • Erro de digitação na caderneta<br>

<br>• Não reconhecimento da biometria<br>

<br>• Perda do prazo de 90 dias | • Guichê de entrega no PEP<br>

<br>• Leitor biométrico de validação<br>

<br>• Caderneta do Passaporte físico | • Conferência física do lote recebido por servidor da PF.<br>

<br>• Atualização de status para entrega.<br>

<br>• Coleta biométrica final do portador para baixa do documento no SINPA.<br>

<br>• Trituração de passaportes vencidos há mais de 90 dias. |

---

*Nota metodológica: Este diagnóstico reflete as regras e arquiteturas vigentes na operação regular e centralizada da Polícia Federal e da Casa da Moeda do Brasil, servindo como base empírica e normativa sólida para a plotagem das raias de visibilidade de Shostack.*