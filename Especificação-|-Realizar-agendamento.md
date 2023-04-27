| | CSU 002 - Realiza Agendamento |  
|:-: |:-:|
| Atores | Cliente |
| Sumário | Este caso de uso descreve o processo de um cliente realizando uma reserva de quadra através do sistema. | 
| Pré-condições | Para que o cliente possa reservar uma quadra através do sistema, é necessário que ele esteja registrado e tenha feito o login. Além disso, o sistema precisa ter informações atualizadas sobre a disponibilidade das quadras.|
| Pós-condições| A reserva da quadra é registrada no sistema e a disponibilidade da quadra é atualizada. Além disso, tanto o cliente quanto o dono da quadra são notificados da reserva. |
| Ponto de Inclusão | Não há nenhum Ponto de Inclusão |
| Ponto de Extensão | Não há nenhum Ponto de Extensão |

***

### Fluxo Principal

```
1. O cliente informa sua localização.
2. O cliente seleciona o tipo de esporte que deseja praticar.
3. O cliente indica se deseja compartilhar a quadra com outros jogadores ou reservar a quadra exclusivamente para ele.
4. O sistema filtra as quadras disponíveis de acordo com as preferências do cliente.
5. O sistema apresenta ao cliente uma lista de dias e horários disponíveis para as quadras selecionadas.
6. O cliente seleciona o dia e horário que deseja reservar.
7. O sistema confirma a disponibilidade da quadra no horário escolhido.
8. Se a quadra estiver disponível, o sistema leva o cliente para a página de pagamento.
9. O cliente efetua o pagamento da reserva.
10. O sistema confirma o pagamento e registra a reserva da quadra para o cliente.
11. O sistema envia uma confirmação da reserva para o cliente e para o proprietário da quadra.
```

***

### Fluxo Alternativo

```
4.1 - Se não houver quadras disponíveis para o tipo de esporte selecionado, o sistema informa o cliente e o leva de volta ao passo 2 
para selecionar um tipo de esporte diferente.

5.1 - Se não houver dias ou horários disponíveis para as quadras selecionadas, o sistema informa o cliente e o leva de volta ao passo 2 
para selecionar um tipo de esporte ou localização diferente.
```

***

### Fluxo de Exceção

```
8.1 - Se houver um problema com o processamento do pagamento, o sistema informa o cliente e o leva de volta ao passo 8 para tentar novamente ou selecionar outro método de pagamento.
```