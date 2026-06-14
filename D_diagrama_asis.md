# D — Diagrama da Jornada AS-IS
**Serviço:** Obter Passaporte Comum — Polícia Federal
**Formato:** Mermaid flowchart
**Referência cruzada:** [C_blueprint_asis.md](C_blueprint_asis.md)

---

## 1. Jornada principal com gates e fail points

```mermaid
flowchart TD
    START([Cidadão decide\nobter passaporte])

    subgraph E1 ["E1 — Formulário (web)"]
        F1[Preenche SINPA\nGov.br/PF]
        D1{CPF válido\ne dados ok?}
        FP5[⚠️ FP-5\nDivergência cadastral\nCPF × RG × Cartório]
        EXTERNO[Resolve em RFB\nou Cartório/TSE]
        F1_OK[Protocolo gerado]
    end

    subgraph E2 ["E2 — Pagamento GRU (web / banco)"]
        G1[Emite GRU R$ 257,25\nbaixa ou paga Pix]
        D2{Compensação\nconfirmada?}
        FP2[⚠️ FP-2\nJanela 24-72h\nbloqueio agendamento]
        FP3b[⚠️ FP-3\nFalha definitiva\nRestituição + novo pagamento]
        G_OK[GRU baixada\nno SINPA]
    end

    subgraph E3 ["E3 — Agendamento (web)"]
        A1[Seleciona posto\ne data no portal]
        D3{Situação\ndas vagas?}
        FP1[⚠️ FP-1 CRÍTICO\nSINPA fora do ar\nsem contingência]
        FP4[⚠️ FP-4\nFila invisível\ndias a meses]
        A_OK[Comprovante de\nagendamento emitido]
    end

    subgraph E4 ["E4 — Comparecimento (presencial)"]
        C1[Triagem documental\npelo operador do posto]
        D4{Docs\naceitáveis?}
        FP6[⚠️ FP-6\nDoc recusado ou\ndigital ilegível]
        C2[Coleta biometria\nfoto + digitais + assinatura]
        D5{Restrição\njudicial STI?}
        FP10[⚠️ FP-10\nImpedimento judicial\nencaminha à DELEMIG]
        C3[Policial Federal\nhomologa atendimento]
        C4[Dados transmitidos\nà Casa da Moeda CMB]
        PROT[Protocolo impresso\nentregue ao cidadão]
    end

    subgraph E5 ["E5 — Consulta status (web)"]
        S1[Consulta portal\nCPF + protocolo]
        D6{Status\nda fabricação?}
        FP9[⚠️ FP-8\nAtraso CMB\nstatus congelado]
        S_OK[Passaporte pronto\ndisponível no posto]
    end

    subgraph E6 ["E6 — Retirada (presencial)"]
        R1[Comparece ao mesmo\nposto com RG + protocolo]
        D7{Dentro de\n90 dias?}
        FP11[⚠️ FP-3 CRÍTICO\nCancelamento + trituração\nPerda integral da GRU]
        R2[Confere dados\nna caderneta]
        D8{Caderneta\ncorreta?}
        FP12[⚠️ FP-10b\nErro de impressão\nnovo ciclo CMB]
        R3[Biometria de entrega\n+ assinatura recebimento]
        FIM([✅ Passaporte entregue])
    end

    START --> F1
    F1 --> D1
    D1 -->|Sim| F1_OK
    D1 -->|Divergência| FP5 --> EXTERNO -.->|Retorna após resolver| F1
    F1_OK --> G1

    G1 --> D2
    D2 -->|Pix imediato| G_OK
    D2 -->|Boleto pendente| FP2 -.->|Aguarda compensação| D2
    D2 -->|Falha definitiva| FP3b -.->|Abre restituição\nnovo pagamento| G1
    G_OK --> A1

    A1 --> D3
    D3 -->|Vaga disponível| A_OK
    D3 -->|SINPA indisponível| FP1 -.->|Tenta mais tarde| A1
    D3 -->|Sem vagas| FP4 -.->|Aguarda dias ou meses| A1
    A_OK --> C1

    C1 --> D4
    D4 -->|Recusado| FP6 -.->|Reagenda| C1
    D4 -->|Aceitos| C2
    C2 --> D5
    D5 -->|Impedimento| FP10
    D5 -->|Livre| C3 --> C4 --> PROT
    PROT --> S1

    S1 --> D6
    D6 -->|Fabricando| FP9 -.->|Consulta posterior| S1
    D6 -->|Disponível| S_OK --> R1

    R1 --> D7
    D7 -->|Prazo vencido| FP11
    D7 -->|Dentro do prazo| R2
    R2 --> D8
    D8 -->|Erro impresso| FP12 -.->|Retificação\nnovo ciclo| S1
    D8 -->|Correta| R3 --> FIM

    classDef failpoint fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef critico fill:#fca5a5,stroke:#b91c1c,color:#7f1d1d,font-weight:bold
    classDef ok fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef gate fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef externo fill:#e0e7ff,stroke:#4338ca,color:#1e1b4b

    class FP2,FP3b,FP4,FP5,FP6,FP9,FP10,FP12 failpoint
    class FP1,FP11 critico
    class F1_OK,G_OK,A_OK,PROT,S_OK,FIM ok
    class D1,D2,D3,D4,D5,D6,D7,D8 gate
    class EXTERNO externo
```

---

## 2. Linha de visibilidade (Shostack)

```
═══════════════════════════════════════════════════════════════════════
  C1 EVIDÊNCIAS FÍSICAS │ telas web · PDF GRU · comprovante agendamento
                        │ senha/guichê/câmera · protocolo · passaporte
═══════════════════════════════════════════════════════════════════════
  C2 AÇÕES DO CIDADÃO   │ preencher · pagar · agendar · comparecer
                        │ consultar · retirar
───────────────────────────────────────────────────────────────────────
  C3 FRONTSTAGE (PF)    │ triagem documental · coleta biométrica
                        │ homologação (PF) · entrega caderneta
═══════════════════════ LINHA DE VISIBILIDADE ═════════════════════════
  C4 BACKSTAGE          │ SINPA ↔ Receita Federal · PagTesouro/STN
                        │ AFIS/ABIS · CMB fabricação · logística segura
                        │ STI [C] · cancelamento + trituração 90 dias
───────────────────────────────────────────────────────────────────────
  C5 SUPORTE            │ IN 173/2020 · Decreto 1.983/1996
                        │ Lei 13.460/2017 · LGPD arts. 7 e 11
                        │ Contrato CMB [B] · Funapol (LCP 89/1997)
═══════════════════════════════════════════════════════════════════════
```

---

## 3. Acoplamento crítico FP-8 → FP-3

```mermaid
flowchart LR
    CMB[⚠️ FP-8\nAtraso CMB\norçamento ou insumos]
    STATUS[Status congelado\npor semanas ou meses\nsem prazo definido]
    PRAZO[90 dias expiram\nenquanto passaporte\nainda está sendo fabricado]
    CANCEL[⚠️ FP-3 CRÍTICO\nCancelamento automático\nTrituração + perda total da GRU]
    REINICIO[Cidadão reinicia\ntodo o processo do zero\nnovo pagamento + nova fila]

    CMB --> STATUS --> PRAZO --> CANCEL --> REINICIO

    classDef critico fill:#fca5a5,stroke:#b91c1c,color:#7f1d1d,font-weight:bold
    classDef alerta fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class CANCEL,REINICIO critico
    class CMB,STATUS,PRAZO alerta
```

> O cidadão é penalizado por um atraso sistêmico upstream que não controla. No TO-BE, o prazo de 90 dias deveria ser contado a partir da disponibilização do passaporte no posto — não do comparecimento.

---

## 4. Trilhas variantes — overlays sobre o happy path

```mermaid
flowchart LR
    subgraph HP ["Happy Path (referência)"]
        H1[E1 Formulário] --> H2[E2 Pagamento] --> H3[E3 Agendamento] --> H4[E4 Posto] --> H5[E5 Status] --> H6[E6 Retirada]
    end

    RV1[Formulário pede\npassaporte anterior]
    RV4[Posto perfura\npassaporte anterior\nIN 173/2020]
    MN1[Formulário\nespecífico menor PF]
    MN4[Posto exige Autorização\nCNJ 131/2011\nou alvará judicial]
    URG2[GRU majorada\nR$ 334,42]
    URG3[Fila urgência +\ncomprovação motivo]
    STI4[Gate STI\nna triagem]
    DELEMIG[DELEMIG\nanalisa restrição]

    H1 -.->|renovação| RV1 -.-> H2
    H4 -.->|renovação| RV4 -.-> H5

    H1 -.->|menor| MN1 -.-> H2
    H4 -.->|menor| MN4 -.-> H5

    H2 -.->|urgência| URG2 -.-> URG3 -.-> H4

    H4 -.->|impedimento STI| STI4 --> DELEMIG
```

---

## 5. Legenda geral

| Símbolo / cor | Significado |
|---|---|
| ⚠️ FP-X vermelho claro | Fail point — ver Blueprint seção 4 |
| ⚠️ FP-X vermelho forte | Fail point crítico (impacto sistêmico máximo) |
| Verde | Artefato ou resultado positivo |
| Amarelo | Gate de decisão |
| Azul | Ator ou sistema externo à PF |
| Seta → sólida | Fluxo normal |
| Seta -.-> tracejada | Retorno, espera ou loop |
| [C] | Mecanismo não publicizado — não afirmar como fato |
