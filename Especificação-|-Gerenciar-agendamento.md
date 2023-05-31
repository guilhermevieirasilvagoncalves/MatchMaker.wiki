### João Lucas
### RA: 22.121.004-0

***

| | CSU 004 - Gerenciar agendamento |  
|:-: |:-:|
| Atores | Administrador da Quadra |
| Sumário | Este caso de uso descreve o processo de um Administrador da Quadra realizando seu gerenciamento nos agendamentos de suas quadras. | 
| Pré-condições | O administrador deve estar logado em sua conta no aplicativo e ter permissão para gerenciar os agendamentos das quadras. |
| Pós-condições| Os agendamentos devem ser gerenciados com sucesso, incluindo cancelamento e reagendamento de reservas. Os clientes devem ser notificados de quaisquer alterações feitas em suas reservas. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |

***

### Fluxo Principal

```
1. O administrador acessa a opção de gerenciar agendamentos no sistema do aplicativo.
2. O sistema apresenta uma lista de todas as reservas atuais, incluindo as informações da quadra, data e horário da reserva, e o nome do cliente que fez a reserva.
3. O administrador seleciona uma reserva para gerenciar.
4. O sistema permite que o administrador confirme, cancele ou reagende a reserva.
5. Se o administrador cancelar a reserva, a quadra ficará disponível novamente no horário reservado e o cliente receberá uma notificação por e-mail e/ou no aplicativo informando sobre o cancelamento.
6. Se o administrador reagendar a reserva, o sistema verificará a disponibilidade da quadra para o novo horário escolhido e confirmará a reserva se a quadra estiver disponível.
7. O cliente receberá uma confirmação de reserva por e-mail e/ou notificação no aplicativo com as informações atualizadas.
```

***

### Fluxo Alternativo

***

### Fluxo de Exceção

```
5.1 - Se o administrador tentar excluir uma reserva que já foi utilizada, o sistema exibe uma mensagem de erro informando que a reserva não pode ser excluída pois a data e horário já passaram.
```