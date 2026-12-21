# Automação de CRM na Milvus | Pipedrive e RD Station Marketing

![Fluxo do Pipedrive ao RD Station via webhook, com exemplos de confirmação, reagendamento e reprospecção](fluxo.png)

Quando o time comercial agendava uma reunião no Pipedrive, como o Marketing poderia confirmar o encontro sem precisar consultar o CRM a cada agendamento?

Desenhei e implementei um fluxo para que o RD Station Marketing recebesse as atualizações do time comercial. Comecei pelo agendamento de reuniões e depois ampliei a integração para acompanhar outros momentos da negociação.

**Minha atuação** — Mapeei as etapas comerciais, defini quais mudanças deveriam chegar ao Marketing, configurei os webhooks no Pipedrive e criei réguas de comunicação para reuniões agendadas, reuniões reagendadas e reprospecção de oportunidades perdidas no RD Station Marketing.

## Como funcionava a confirmação de reunião

```mermaid
flowchart TD
    A["Comercial registra a reunião agendada no Pipedrive"] --> B["Webhook comunica o agendamento"]
    B --> C["RD Station Marketing registra o evento"]
    C --> D["Evento aciona a automação de confirmação"]
    D --> E["Envio da confirmação ao lead · fluxo testado"]
```

Escolhi o agendamento como primeiro caso porque havia uma ação de marketing clara associada à mudança no CRM. Criei e testei o envio automático da confirmação a partir desse evento.

## Reagendamento e reprospecção

Quando acompanhei a operação, as réguas de reagendamento já estavam ativas havia alguns dias. Como os leads também recebiam outros e-mails, defini um intervalo maior entre os envios dessas réguas para evitar o excesso de mensagens.

### Como o motivo da perda orientava a reprospecção

Ao configurar o fluxo de venda perdida, incluí o motivo da perda registrado no Pipedrive entre as informações enviadas ao RD Station Marketing. No RD Station, cada lead era direcionado automaticamente a um dos cinco segmentos conforme o motivo informado.

```mermaid
flowchart TD
    A["Venda perdida no Pipedrive"] --> B["Webhook envia o motivo da perda"]
    B --> C{"Qual motivo foi registrado?"}
    C --> D["Não tem fit"]
    C --> E["Optou pelo concorrente"]
    C --> F["Não tem verba"]
    C --> G["Adiou a decisão"]
    C --> H["Sem contato com o decisor"]
```

Essa distinção permitia separar, por exemplo, uma oportunidade sem aderência à solução de outra em que o cliente apenas adiou a decisão. Também evitava interpretar a falta de contato com o decisor como uma recusa.

Criei uma régua de reprospecção com base nessa segmentação. O diagrama representa o direcionamento dos leads no RD Station. A entrada em um segmento, por si só, não indica que uma mensagem foi enviada.

## Eventos comerciais integrados

Depois do primeiro teste, configurei outras notificações para que o Marketing pudesse identificar mudanças na negociação. A tabela descreve os eventos de negócio e o que cada um informava. Eles não representam uma sequência obrigatória nem um disparo de mensagem por etapa.

| Evento comercial | Informação comunicada ao Marketing |
| --- | --- |
| Reunião agendada | O comercial marcou um encontro com o lead. Esse evento acionava a confirmação no fluxo testado. |
| Reunião reagendada | A mudança de agendamento servia de referência para as réguas de reagendamento. |
| Proposta enviada | O comercial registrou o envio da proposta. |
| Em teste — 7 dias de uso da Milvus | O cliente iniciou o período de sete dias para avaliar a ferramenta da Milvus. |
| Proposta recebida | O comercial registrou o recebimento da proposta, separadamente do envio. |
| Venda concluída | O comercial registrou a conclusão da venda. |
| Venda perdida | O motivo registrado no Pipedrive direcionava o lead ao segmento correspondente no RD Station. |

## O que mudou para o Marketing

O RD Station passou a receber informações sobre o avanço das negociações sem que o time precisasse repetir manualmente cada atualização. Com esses registros, o Marketing ganhou uma base para segmentar os contatos conforme o momento comercial.

O evento **Em teste** permitia identificar quem estava avaliando a Milvus. A régua de comunicação para os sete dias de avaliação estava prevista no projeto e não chegou a ser implementada por mim.

Uma decisão importante foi separar o envio da proposta do registro de recebimento. O primeiro indica uma ação do vendedor. Sozinho, ele não confirma que a proposta chegou ao destinatário ou que foi lida.

## Como eu avaliaria o fluxo hoje

- **Reprospecção** — Para cada motivo de perda, mediria quantos contatos abordados responderam, agendaram uma nova reunião e voltaram ao funil comercial.

- **Confiabilidade da integração** — Compararia as mudanças registradas no Pipedrive com os eventos recebidos no RD Station, verificando ausências e duplicidades.
- **Reagendamentos** — Testaria uma alteração de horário antes do disparo para verificar se o lead recebe apenas a confirmação atualizada.
- **Resultado comercial** — Compararia a taxa de comparecimento entre reuniões com e sem confirmação automática, considerando separadamente cancelamentos e reagendamentos.

## Escopo e evidências

Este relato reconstrói o projeto a partir da minha experiência na implementação. Os diagramas são ilustrativos. Como já não tenho acesso ao ambiente original, não apresento configurações internas, dados de clientes ou métricas de produção. O envio da confirmação foi testado. As réguas de reagendamento estavam ativas, e a régua de reprospecção foi criada. Não tenho dados para confirmar o volume de disparos ou quantas oportunidades foram recuperadas.
