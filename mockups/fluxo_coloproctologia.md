# Fluxo de encaminhamento para Coloproctologia

## Estudo de caso

Rodolfo usou um caso hipotético de perda de peso, alteração do hábito intestinal e sangramento anorretal para mostrar como um encaminhamento pode omitir informações importantes para quem recebe o pedido. A fala está no bloco iniciado em **19:31**, antes da intervenção de André às **23:01**, na reunião do GT 08 de 9 de novembro de 2026. A reunião não atribuiu prioridade ao caso.

No protótipo, o caso fictício **DEMO-001** já começa com os três elementos no motivo do encaminhamento. História clínica, antecedentes, medicamentos e exames ficam editáveis. O cenário permite testar o que acontece quando o RT considera os dados insuficientes e pede complementação.

## Fluxo apresentado no slide 6

O slide “Processo de trabalho”, do workshop CAGIHs–HUB de 25/04/2025, mostra o encaminhamento em papel e identifica quem faz cada etapa. O recorte abaixo mantém os caminhos de P3 e de paciente sem critérios, ambos encaminhados para a atenção básica, e a divisão de vagas entre P1 e P2.

```mermaid
flowchart TD
    A[Equipe assistencial faz o encaminhamento] --> B[Paciente entrega o papel à Central de Marcação de Consultas]
    B --> C[Central tira cópia, registra o recebimento na planilha do Teams e arquiva por especialidade]
    C --> D[Na primeira semana do mês, o NIR separa os encaminhamentos e os leva ao RT]
    D --> E[RT da especialidade faz a triagem e classifica]
    E --> F[NIR organiza o agendamento conforme a triagem e as vagas]
    F -->|P1| G[NIR prioriza atendimento e agenda consulta]
    F -->|P2| H[NIR agenda nas vagas remanescentes]
    F -->|P3| I[Central Telefônica encaminha à atenção básica]
    F -->|Paciente sem critérios| J[Central Telefônica encaminha à atenção básica]
    G --> K[Central Telefônica confirma a consulta com o paciente]
    H --> K
    K --> L[Paciente comparece à consulta]
```

## Proposta digital para Coloproctologia

```mermaid
flowchart TD
    A[Equipe solicitante registra motivo e contexto clínico] --> B[Envia o pedido digital]
    B --> C[Central de Marcação acompanha o recebimento digital por especialidade]
    C --> D[NIR organiza a fila de Coloproctologia e encaminha ao RT]
    D --> E[RT de Coloproctologia avalia o pedido]
    E --> F{Há informação suficiente para classificar?}
    F -->|Não| G[RT registra o que falta e devolve]
    G --> H[Solicitante complementa o mesmo pedido]
    H --> B
    F -->|Sim| I[RT registra P1, P2, P3 ou ausência de critérios]
    I -->|P1| J[NIR prioriza e agenda]
    I -->|P2| K[NIR agenda nas vagas remanescentes]
    I -->|P3| L[Central Telefônica orienta retorno à APS ou UBS]
    I -->|Sem critérios| L
    J --> M[Central Telefônica confirma a consulta]
    K --> M
    M --> N[Paciente comparece à consulta]
```

O formulário digital substitui a entrega física pelo paciente e reúne o registro de recebimento e o encaminhamento à fila. A devolução para complemento acontece antes da classificação, com indicação do que falta e reenvio do mesmo pedido. Ela foi mencionada por Rodolfo na reunião e não aparece no slide 6. “Sem critérios” é um resultado da avaliação; “faltam informações” é um pedido de complemento.

A proposta usa os destinos do slide como referência inicial. O ritmo de triagem, a aplicação desse fluxo à Coloproctologia, os critérios clínicos, o mínimo de informação exigida e os responsáveis pelas notificações digitais ainda precisam de confirmação com o RT de Coloproctologia e o NIR.

[Ver os dois fluxos lado a lado](fluxos_encaminhamento_coloproctologia.png)

| Etapa | Evidência na reunião |
|---|---|
| Preenchimento pelo profissional solicitante | André, **18:53**, exemplificou a APS. Rodolfo, **32:16**, exemplificou um encaminhamento entre especialidades. |
| Distribuição e avaliação pelo RT | Rodolfo, **17:38–17:58**, descreveu a distribuição de pareceres internos pela regulação e a avaliação pelos RTs. André pediu que o fluxo e os perfis fossem desenhados em **29:24–30:34** e **35:31**. |
| História clínica, antecedentes e medicamentos | Rodolfo, **19:31–23:19** e **38:58–39:32**, apontou a perda de contexto clínico no encaminhamento. |
| Devolução para complementar informações | Rodolfo, **33:36–34:01**, descreveu a devolução quando a informação é insuficiente para classificar. |
| Destino e prioridade | André, **30:34**, mencionou especialidade ou APS. Rodolfo deu um exemplo de retorno à UBS para P3 em **31:09** e relatou buscar casos P3 para outro ambulatório em **19:31**. O protótipo deixa prioridade e destino como escolhas separadas do RT. |

## O que a versão inicial do protótipo simula

1. **Solicitante** preenche e envia o caso fictício. O identificador de demonstração fica fixo enquanto a regra de identificação real permanece em aberto.
2. **RT** revê o pedido e pode devolvê-lo com uma indicação do que falta ou registrar prioridade, destino e orientação. A distribuição pela regulação aparece no fluxo e é resumida no protótipo como envio para avaliação.
3. **Solicitante** recebe o motivo da devolução, complementa e reenvia o mesmo pedido. Após avaliação conclusiva, a simulação mostra o desfecho e a orientação.

Como proposta de interação, o protótipo pede uma descrição para enviar e exige que o RT explique a devolução ou informe prioridade, destino e orientação para concluir. A obrigatoriedade dos campos clínicos, os critérios P1/P2/P3 e a identificação por CPF ou Cartão SUS seguem pendentes. A integração com prontuário ficou como trabalho futuro na reunião (**Rodolfo, 24:06 e 27:46–27:54; André, 35:31**).

A versão inicial do protótipo ainda deixa prioridade e destino selecionáveis e não representa separadamente a ausência de critérios, o agendamento pelo NIR ou a confirmação pela Central Telefônica. O fluxo acima documenta a proposta para a próxima iteração.

[Abrir o protótipo interativo](prototipo_coloproctologia.html)
