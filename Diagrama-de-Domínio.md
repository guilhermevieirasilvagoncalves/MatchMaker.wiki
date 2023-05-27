# Diagrama de Domínio

![Diagrama](https://github.com/guilhermevieirasilvagoncalves/MatchMaker/assets/79611160/66561d4f-5c56-4542-a0b9-dc9b10f75c2b)

# Dicionário de Domínio

***

## Agendamento

A classe de Agendamento representa a reserva de uma quadra esportiva para aluguel.

| Atributos | Descrição |
| --- | --- |
| Data | A data que a reserva irá acontecer |
| Duração | O tempo determinado que o cliente poderá usar a Quadra |
| Horário | O Horário para o início da reserva |
| ID | Identificador único para a comprovação do Agendamento |
| Status | Estado do Agendamento. Podendo ser Pendente, Confirmado ou Cancelado |

***

## Cliente

A classe Cliente representa um usuário ou pessoa que realiza o agendamento de uma quadra esportiva para aluguel.

| Atributos | Descrição |
| --- | --- |
| CPF | Identificador único do Cliente, sendo seu própria CPF |
| Nome | Nome do Cliente |

***

## Horário

A classe Horário representa um intervalo de tempo disponível para agendamento de uma quadra esportiva.

| Atributos | Descrição |
| --- | --- |
| Data | A data que o Horário está disponível |
| Disponibilidade | Disponibilidade do Horário. Se aquele Horário está disponível para ser reservado |
| Duração | Duração da reserva da Quadra |

***

## Pagamento

A classe Pagamento representa o pagamento relacionado a um agendamento da reserva de quadra esportiva.

| Atributos | Descrição |
| --- | --- |
| Data | A data que o Pagamento foi realizado |
| Hora | A Hora que o Pagamento foi realizado |
| ID | Identificador único do Pagamento |
| Método de Pagamento | Método do Pagamento. Podendo ser Crédito, Débito ou outro |
| Status | Estado do Pagamento. Podendo estar Confirmado, Pendente ou Cancelado |
| Valor pago | Valor cobrado no Agendamento da reserva da Quadra |

***

## Proprietário

A classe Proprietário representa o proprietário ou administrador do estabelecimento que disponibiliza as quadras esportivas para aluguel.

| Atributos | Descrição |
| --- | --- |
| CNPJ | Identificador único do Proprietário. É utilizado o CNPJ de sua propriedade |
| Nome | O Nome do Proprietário |

***

## Quadra

A classe Quadra representa uma quadra esportiva disponível para aluguel.

| Atributos | Descrição |
| --- | --- |
| Disponibilidade | Identifica se a Quadra está disponível para o Agendamento ou não |
| Endereço | Endereço da Quadra |
| Esporte | Modalidade esportiva da Quadra |
| Nome | Nome da Quadra |

