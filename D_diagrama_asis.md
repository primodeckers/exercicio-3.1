# D — Diagrama da Jornada AS-IS
**Serviço:** Obter Passaporte Comum — Polícia Federal
**Formato:** Mermaid (sequenceDiagram + flowchart)
**Referência cruzada:** [C_blueprint_asis.md](C_blueprint_asis.md)

---

## 1. Diagrama de interações entre atores (sequenceDiagram)

Mostra **quem faz o quê para quem** em cada etapa da jornada.
Setas sólidas = ação iniciada; setas tracejadas = resposta/retorno.

```mermaid
sequenceDiagram
    actor C as Cidadão
    participant S as SINPA / Gov.br
    participant R as Receita Federal
    participant B as Banco / PagTesouro / STN
    participant O as Operador do Posto
    participant PF as Policial Federal
    participant CMB as Casa da Moeda

    Note over C,S: ── E1 — Formulário ──
    C->>S: preenche formulário (CPF, filiação, RG, título)
    S->>R: valida dados cadastrais do CPF [C: mecanismo não público]
    R-->>S: retorna status cadastral [C]
    S-->>C: protocolo gerado

    Note over C,B: ── E2 — Pagamento da GRU ──
    C->>B: paga GRU R$ 257,25 (boleto / Pix)
    B-->>S: arquivo de retorno de compensação (24–72h úteis)
    Note right of S: ⚠️ FP-2 — janela de compensação<br/>bloqueia agendamento

    Note over C,S: ── E3 — Agendamento ──
    C->>S: seleciona posto, data e horário disponíveis
    Note right of S: ⚠️ FP-4 — vagas esgotadas (dias a meses)
    S-->>C: comprovante de agendamento (PDF)

    Note over C,CMB: ── E4 — Comparecimento ao Posto ──
    C->>O: apresenta documentos originais + comprovante
    O->>C: coleta biometria (digitais, foto, assinatura)
    Note right of O: ⚠️ FP-6 — doc recusado ou digital ilegível
    O->>S: registra dados biográficos e biométricos no sistema [C]
    PF->>S: homologa atendimento (ato restrito à carreira PF)
    O-->>C: protocolo de entrega impresso
    S->>CMB: transmite dados criptografados para fabricação

    Note over CMB,C: ── E5 — Fabricação e Consulta ──
    CMB-->>CMB: fabrica caderneta (laser + chip ICAO)
    Note right of CMB: ⚠️ FP-8 — atraso por insumos ou orçamento
    CMB->>O: envia lote via logística segura [C: detalhes contratuais]
    O->>S: atualiza status para "Disponível para Entrega"
    C->>S: consulta status (CPF + protocolo)
    S-->>C: status atualizado

    Note over C,O: ── E6 — Retirada ──
    C->>O: apresenta RG original + protocolo
    O->>C: coleta biometria de confirmação
    O-->>C: entrega caderneta do passaporte
    O->>S: registra entrega e baixa o documento
    Note right of S: ⚠️ FP-3 — cancelamento + trituração se > 90 dias
```

---

## 2. Mapa de responsabilidades por etapa (RACI simplificado)

| Etapa | Cidadão | SINPA / Gov.br | Banco / STN | Operador Posto | Policial PF | CMB |
|---|---|---|---|---|---|---|
| E1 Formulário | **R** executa | **A** valida e processa | — | — | — | — |
| E2 Pagamento | **R** paga | **I** recebe baixa | **A** compensa e notifica | — | — | — |
| E3 Agendamento | **R** escolhe | **A** aloca vaga | — | **I** configura grade | — | — |
| E4 Comparecimento | **R** comparece | **I** armazena | — | **R** coleta e triagem | **A** homologa | — |
| E5 Fabricação | **I** consulta | **I** recebe status | — | **I** recebe lote | — | **R/A** fabrica e envia |
| E6 Retirada | **R** comparece | **I** registra | — | **R/A** entrega | — | — |

> R = Responsável pela execução · A = Autoriza / responde pelo resultado · I = Informado

---

## 3. Fail points no fluxo de interação entre atores

```mermaid
flowchart LR
    subgraph CIDADAO ["Cidadão"]
        C1([Decide\nobter passaporte])
        C2([Paga GRU])
        C3([Agenda])
        C4([Comparece\nao posto])
        C5([Consulta\nstatus])
        C6([Retira\npassaporte])
    end

    subgraph SISTEMAS ["SINPA / Gov.br / STN"]
        S1[Valida formulário\ne gera protocolo]
        S2[Recebe compensação\nbaixa da GRU]
        S3[Aloca vaga\nno posto]
        S5[Atualiza status\nDisponível]
        S6[Registra entrega]
        FP1[⚠️ FP-1\nSINPA fora do ar\nsem contingência]
        FP2[⚠️ FP-2\nJanela de compensação\n24-72h bloqueio]
    end

    subgraph POSTO ["Posto PF (Operador + Policial)"]
        P4[Triagem +\ncoleta biométrica]
        P4b[Homologação PF\nato restrito]
        P6[Entrega\ncaderneta]
        FP6[⚠️ FP-6\nDoc recusado\nou digital ilegível]
    end

    subgraph FABRICACAO ["Casa da Moeda (CMB)"]
        CMB5[Fabrica caderneta\ngrava laser + chip]
        FP9[⚠️ FP-8\nAtraso CMB\nstatus congelado]
        FP11[⚠️ FP-3 CRÍTICO\n90 dias → cancelamento\n+ trituração + perda GRU]
    end

    C1 -->|preenche| S1
    S1 -->|protocolo| C2
    C2 -->|paga| S2
    S2 -->|compensação falha| FP2
    FP2 -.->|bloqueio agendamento| C3
    S2 -->|baixa confirmada| C3
    C3 -->|seleciona vaga| S3
    S3 -->|SINPA falha| FP1
    S3 -->|comprovante| C4
    C4 -->|docs + biometria| P4
    P4 -->|rejeita doc| FP6
    FP6 -.->|reagenda| C4
    P4 -->|dados registrados| P4b
    P4b -->|homologa → envia CMB| CMB5
    P4b -->|protocolo| C5
    CMB5 -->|atraso| FP9
    FP9 -.->|status congelado| C5
    CMB5 -->|lote pronto| S5
    S5 -->|disponível| C6
    C6 -->|prazo vencido| FP11
    C6 -->|retira| P6
    P6 -->|entrega| S6

    classDef fp fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef critico fill:#fca5a5,stroke:#b91c1c,color:#7f1d1d,font-weight:bold
    class FP1,FP2,FP6,FP9 fp
    class FP11 critico
```

---

## 4. Handoffs entre atores — prosa estruturada

Cada handoff abaixo descreve a transferência de responsabilidade entre dois atores, o artefato que muda de mãos e o fail point associado quando aplicável.

### E1 — Formulário
- **Cidadão → SINPA/Gov.br:** o cidadão insere seus dados pessoais (CPF, filiação, RG, título de eleitor) no portal e submete o formulário. O SINPA recebe e processa o pedido.
- **SINPA → Receita Federal [C]:** o sistema consulta a base do CPF para validação cadastral. Mecanismo técnico exato não é público.
- **Receita Federal → SINPA [C]:** retorna status de regularidade do CPF. Divergência bloqueia o formulário (*⚠️ FP-5*).
- **SINPA → Cidadão:** emite número de protocolo confirmando o cadastro.

### E2 — Pagamento da GRU
- **Cidadão → Banco / PagTesouro:** efetua o pagamento da GRU (boleto ou Pix). O dinheiro entra na conta do Tesouro Nacional via instituição financeira conveniada.
- **Banco → PagTesouro/STN:** envia arquivo de retorno de compensação (24–72h úteis para boleto; imediato para Pix). *⚠️ FP-2* — janela de compensação bloqueia o agendamento.
- **PagTesouro/STN → SINPA:** notifica a baixa automática da GRU, liberando o cidadão para agendar.

### E3 — Agendamento
- **Chefias NUPAS → SINPA [C]:** as chefias dos postos (NUPAS) configuram previamente no sistema a grade de guichês e horários disponíveis por posto.
- **Cidadão → SINPA:** acessa o portal e seleciona posto, data e horário. *⚠️ FP-4* — vagas esgotadas; *⚠️ FP-1* — SINPA indisponível.
- **SINPA → Cidadão:** emite comprovante de agendamento em PDF com endereço do posto e lista de documentos.

### E4 — Comparecimento ao Posto
- **Cidadão → Operador do Posto:** apresenta documentos originais. O operador (frequentemente terceirizado) realiza triagem e coleta de biometria (digitais, foto, assinatura). *⚠️ FP-6* — documento recusado ou digital ilegível.
- **Operador → SINPA/SIAR-PF [C]:** registra dados biográficos e biométricos no sistema interno do posto.
- **Policial Federal → SINPA:** homologa o atendimento — ato administrativo restrito à carreira PF, que autoriza o envio dos dados para fabricação [A — IN 173/2020].
- **Operador → Cidadão:** imprime e entrega o protocolo de entrega com prazo estimado.
- **SINPA → CMB:** transmite eletronicamente os dados criptografados do cidadão para a Casa da Moeda fabricar a caderneta.

### E5 — Fabricação e Consulta
- **CMB → CMB:** fabrica a caderneta (gravação laser em policarbonato, inserção do chip ICAO, costura, controle de qualidade). *⚠️ FP-8* — atraso por insumos ou contingenciamento orçamentário.
- **CMB → Posto PF:** envia lote de passaportes prontos via logística segura [C: detalhes contratuais].
- **Servidor PF → SINPA:** confere o lote fisicamente e atualiza o status para "Disponível para Entrega".
- **Cidadão → SINPA:** consulta status periodicamente informando CPF e protocolo.
- **SINPA → Cidadão:** retorna status atual (Em processamento / Disponível para entrega).

### E6 — Retirada
- **Cidadão → Operador do Posto:** comparece ao mesmo posto com RG original e protocolo. Deve ocorrer dentro de 90 dias do comparecimento — *⚠️ FP-3 CRÍTICO* se o prazo vencer.
- **Operador → Cidadão:** coleta biometria de confirmação de identidade e entrega a caderneta. O cidadão confere os dados impressos na presença do operador.
- **Operador → SINPA:** registra biometria de entrega e baixa o documento no sistema, encerrando o processo.

---

## 5. Acoplamento crítico FP-8 → FP-3

```mermaid
sequenceDiagram
    actor C as Cidadão
    participant CMB as Casa da Moeda
    participant S as SINPA / PF
    participant T as Trituração

    CMB-->>CMB: atraso (orçamento / insumos)
    Note right of CMB: ⚠️ FP-8 — semanas a meses
    CMB-->>S: status permanece "Em fabricação"
    C->>S: consulta repetida — sem previsão de entrega
    Note over C,S: 90 dias correm a partir do atendimento<br/>não da disponibilização do passaporte
    S->>S: prazo de 90 dias expira
    S->>T: cancela e destrói passaporte (trituração)
    S-->>C: ⚠️ FP-3 CRÍTICO — passaporte cancelado<br/>GRU perdida — reiniciar do zero
```

> **Injustiça sistêmica:** o cidadão é penalizado por uma falha upstream (CMB) que não controla. No TO-BE, o prazo deveria contar a partir da disponibilização do documento no posto, não do comparecimento.

---

## 5. Linha de visibilidade (Shostack)

```
══════════════════════════════════════════════════════════════════
  C1 EVIDÊNCIAS FÍSICAS  │ telas web · PDF GRU · comprovante · senha
                         │ guichê · câmera · leitor biométrico · passaporte
══════════════════════════════════════════════════════════════════
  C2 AÇÕES DO CIDADÃO    │ preencher · pagar · agendar · comparecer
                         │ consultar · retirar
──────────────────────────────────────────────────────────────────
  C3 FRONTSTAGE (Posto)  │ Operador: triagem documental · coleta biométrica
                         │ Policial PF: homologação · entrega caderneta
══════════════ LINHA DE VISIBILIDADE ═════════════════════════════
  C4 BACKSTAGE           │ SINPA ↔ Receita Federal · PagTesouro/STN
                         │ Policial PF homologa em sistema · CMB fabrica
                         │ STI restrições judiciais [C] · trituração 90 dias
──────────────────────────────────────────────────────────────────
  C5 SUPORTE             │ IN 173/2020 · Decreto 1.983/1996
                         │ Lei 13.460/2017 · LGPD arts. 7 e 11
                         │ Contrato CMB [B] · Funapol (LCP 89/1997)
══════════════════════════════════════════════════════════════════
```

---

## 6. Legenda

| Símbolo / cor | Significado |
|---|---|
| ⚠️ FP-X vermelho claro | Fail point — ver Blueprint seção 4 |
| ⚠️ FP-X vermelho forte | Fail point crítico (impacto sistêmico máximo) |
| Seta → sólida | Ação iniciada pelo ator |
| Seta -->> tracejada | Resposta / retorno / efeito |
| [C] | Mecanismo não publicizado — não afirmar como fato |
| R / A / I | Responsável / Autoriza / Informado (tabela RACI) |
