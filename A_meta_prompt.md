# Meta-prompt — Exercício 3.1 (Parte A)

## Contexto do serviço

Estou elaborando um **Service Blueprint AS-IS** do serviço **"Obter passaporte comum para brasileiro"**, prestado pela **Polícia Federal (PF)** com canais web (Gov.br / SINPA) e atendimento presencial em postos PF.

No exercício anterior (2.1) mapeei os seguintes atores principais:

| Ator | Papel resumido |
|---|---|
| Cidadão requerente | Solicita, paga, comparece, retira |
| Sistema SINPA | Formulário, agendamento, consulta de andamento |
| Rede de arrecadação (PagTesouro / SIAR-PF) | Emissão e compensação da GRU |
| Operador de posto PF | Triagem documental, coleta biométrica, entrega |
| Casa da Moeda do Brasil (CMB) | Fabricação da caderneta e chip |
| Despachantes | Intermediário informal (exclusão digital) |
| Ouvidoria PF | Registro de manifestações / failure demand |
| Receita Federal (base CPF) | Validação cadastral |
| Cartórios e notários | Cadeia documental (certidões, autorizações de menores) |
| DPas / PF | Gestor/normatizador do serviço |

A jornada tem **seis etapas** na ótica do cidadão:
1. Preencher formulário (web / SINPA)
2. Pagar taxa GRU (PagTesouro / PIX / boleto — R$ 257,25)
3. Agendar atendimento (web)
4. Comparecer presencialmente (biometria + triagem documental)
5. Consultar andamento (web)
6. Retirar o passaporte (presencial, mesmo posto)

---

## Meta-prompt (texto a colar no Assistente 1 com Deep Research)

Preciso de uma **pesquisa estruturada e profunda** sobre a **operação atual** do serviço "Obter passaporte comum para brasileiro" (Polícia Federal). O objetivo é sustentar a construção de um **Service Blueprint AS-IS** segundo a metodologia de G. Lynn Shostack — que exige mapear não apenas o que o cidadão vê (frontstage), mas os bastidores (backstage) e os processos de suporte ocultos.

**Este é um exercício de diagnóstico (AS-IS), não de redesenho.** Preciso de um retrato fiel da operação atual, com honestidade sobre os pontos de falha — não de uma visão idealizada.

Por favor, produza uma pesquisa estruturada com as seções abaixo. Para cada item, **cite fonte** (gov.br, PF, legislação, TCU/CGU, jornalismo, estudos). Marque claramente o que é evidência documentada vs. inferência razoável vs. pendente de fonte.

---

### Seção 1 — Etapas da jornada na ÓTICA DO CIDADÃO

Para cada uma das seis etapas (formulário → pagamento → agendamento → comparecimento → consulta → retirada):
- Canal utilizado (web, presencial, telefone, app)
- O que o cidadão precisa fazer concretamente
- Evidências físicas que o cidadão encontra (tela, recibo, SMS, comprovante, etc.)
- Tempo médio / prazo estimado
- O que pode dar errado do ponto de vista do cidadão (**fail points** visíveis)

### Seção 2 — Processos de BACKSTAGE (fora da vista do cidadão)

Para cada etapa da jornada, descreva o que acontece nos bastidores:
- Qual sistema processa a ação (SINPA, SIAR-PF, PagTesouro, base CPF da Receita Federal, etc.)
- Qual ator humano ou sistêmico age sem o cidadão ver
- Quais integrações de sistemas ocorrem (e onde estão os pontos de falha de integração)
- Processos de fabricação e logística da caderneta (CMB → PF → posto)
- Procedimentos internos do posto PF que antecedem ou sucedem o atendimento presencial

### Seção 3 — Processos de SUPORTE (infraestrutura que sustenta o serviço)

- Sistemas de TI: SINPA, SIAR-PF, PagTesouro — quem os mantém? Quais os SLAs conhecidos?
- Normativos aplicáveis: Decreto 1.983/1996, IN PF 173/2020, portarias relevantes, Lei 13.460/2017
- Contratos de fornecimento (CMB, possível SERPRO ou terceiros de TI)
- Dimensionamento de postos: quantos postos PF no Brasil? Qual a capacidade de agendamento?
- Mecanismos de controle de qualidade / auditoria (CGU, TCU, ouvidoria PF)

### Seção 4 — FAIL POINTS conhecidos (fora dos fluxogramas oficiais)

Liste os pontos de falha documentados ou frequentemente relatados, incluindo:
- GRU paga mas não reconhecida / janela de compensação (24–72h) e agendamentos prematuros
- Indisponibilidade do SINPA (sem procedimento presencial alternativo — digital-only)
- Cancelamento automático por não retirada em 90 dias (e perda da taxa)
- Exclusão digital → dependência de despachantes
- Erro na coleta biométrica no posto (retificação, retorno)
- Atraso na fabricação pela CMB
- Divergência de dados CPF/Cartório que trava o protocolo
- Fila de agendamento: postos com vagas esgotadas por semanas ou meses
- Restrições e casos especiais: menores de 18 anos, nome social, urgência, passaporte danificado

### Seção 5 — EVIDÊNCIAS FÍSICAS por etapa

Liste os artefatos concretos que existem em cada etapa:
- Telas de sistema (SINPA, Gov.br)
- Documentos emitidos (GRU, comprovante de agendamento, protocolo)
- Ambientes físicos (sala de espera, guichê, área biométrica)
- Comunicações automáticas (e-mail, SMS, notificações)
- O livrete físico do passaporte (especificações técnicas e de segurança)

### Seção 6 — NORMATIVOS e controle aplicável

- Base legal completa do serviço
- Obrigações do Decreto 1.983/1996 e IN PF 173/2020
- Papel da Lei 13.460/2017 (Carta de Serviços ao Usuário) para o serviço
- Indicadores que a PF é obrigada a publicar / transparência ativa
- Últimas auditorias ou acórdãos do TCU/CGU sobre o serviço (se existirem)

### Seção 7 — LACUNAS que ficam pendentes

Sinalize explicitamente o que não tem fonte pública disponível:
- Organograma operacional interno da PF / DPas
- Detalhes dos contratos de TI e biometria
- SLAs internos dos sistemas
- Dados de volume de atendimento desagregados por posto

---

**Formato esperado:** prosa estruturada com as sete seções numeradas; tabela-resumo ao final com as etapas × fail points × evidências físicas × processos de backstage; fontes com URLs quando disponíveis.

**Restrições:** foco em passaporte comum no Brasil (não diplomático/oficial, não no exterior); português do Brasil; não inventar dados operacionais — marcar como inferência razoável ou pendente se não houver fonte pública.
