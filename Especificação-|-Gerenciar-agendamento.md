| | CSU 004 - Gerenciar agendamento |  
|:-: |:-:|
| Atores | Administrador da Quadra |
| Sumário | Este caso de uso descreve o processo de um Administrador da Quadra realizando seu gerenciamento nos agendamentos de suas quadras. | 
| Pré-condições |O administrador deve estar logado em sua conta no aplicativo e ter permissão para gerenciar os agendamentos das quadras..|
| Pós-condições| Os agendamentos devem ser gerenciados com sucesso, incluindo a confirmação, cancelamento e reagendamento de reservas. Os clientes devem ser notificados de quaisquer alterações feitas em suas reservas. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |

***

### Fluxo Principal

```
1. O administrador acessa a opção de gerenciar agendamentos no sistema do aplicativo.
2. O sistema apresenta uma lista de todas as reservas atuais, incluindo as informações da quadra, data e horário da reserva, e o nome do cliente que fez a reserva.
3. O administrador seleciona uma reserva para gerenciar.
4. O sistema permite que o administrador confirme, cancele ou reagende a reserva.
5. Se o administrador confirmar a reserva, a quadra ficará indisponível no horário reservado e o cliente receberá uma confirmação por e-mail e/ou notificação no aplicativo.
6. Se o administrador cancelar a reserva, a quadra ficará disponível novamente no horário reservado e o cliente receberá uma notificação por e-mail e/ou no aplicativo informando sobre o cancelamento.
7. Se o administrador reagendar a reserva, o sistema verificará a disponibilidade da quadra para o novo horário escolhido e confirmará a reserva se a quadra estiver disponível.
8. O cliente receberá uma confirmação de reserva por e-mail e/ou notificação no aplicativo com as informações atualizadas.
```

***

### Fluxo Alternativo

```
8.1 - Se a quadra estiver indisponível por algum motivo não relacionado à reserva do cliente (por exemplo, manutenção), o sistema informa o administrador da quadra sobre a indisponibilidade e sugere opções alternativas de quadra ou horário para o cliente.

Solução: O sistema oferece ao administrador da quadra a opção de entrar em contato com o cliente para explicar a situação e sugerir opções alternativas. Além disso, o sistema pode oferecer um desconto na próxima reserva do cliente como forma de compensação.

9.1 - Se o administrador da quadra tentar confirmar uma reserva que já foi cancelada pelo cliente, o sistema informa o administrador sobre o cancelamento e cancela a reserva.

Solução: O sistema exibe uma mensagem de erro para o administrador da quadra, informando-o que a reserva foi cancelada pelo cliente e que não pode mais ser confirmada. O sistema pode sugerir opções alternativas de quadra ou horário para o cliente.
```

***

### Fluxo de Exceção

```
7.1 - Se o administrador tentar excluir uma reserva que já foi utilizada, o sistema exibe uma mensagem de erro informando que a reserva não pode ser excluída pois a data e horário já passaram.
O sistema pode oferecer a opção de cancelar a exclusão ou permitir que o administrador exclua a reserva mesmo assim, informando que não será possível reativar a reserva.

8.1 - Se o administrador tentar excluir uma reserva que está muito próxima da data de uso, o sistema exibe uma mensagem de aviso informando que a reserva será excluída, mas que o cliente será notificado e pode não ficar satisfeito com a situação.
O sistema deve permitir que o administrador decida se deseja prosseguir com a exclusão ou cancelar a ação.

9.1 - Se o sistema detectar alguma inconsistência nos dados da reserva, como uma data/hora inválida ou uma quadra inexistente, o sistema exibe uma mensagem de erro informando que a reserva não pode ser processada.
O sistema pode oferecer a opção de corrigir os dados da reserva ou permitir que o administrador cancele a ação.
```