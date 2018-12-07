Nessa sprint, o código desenvolvido nas sprints anteriores foi refatorado. Pequenos ajustes, como a mudança do termo "aluguel" para "reserva", e correção de bugs também foram feitos.
Os resultados dos testes de cobertura (rspec) e de métricas (saikuro e flog) foram documentados na wiki. A documentação do rdoc foi gerada.

Foram definidos também as seguintes funções para cada membro da equipe:
* Lucas Ribas - Scrum Master
* Felipe Rodrigues - Product Owner
* Diogo Pontes - Desenvolvedor
* Gabriel Rodrigues - Desenvolvedor
* André Luis Souto - Desenvolvedor

## Metrics:

 * ABC Score: ![ABC Score](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_flog1.png)


 * Complexidade Ciclomática: ![CC1](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro1.png)
![CC2](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro2.png)
![CC3](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro3.png)
![CC4](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro4.png)
![CC5](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro5.png)
![CC6](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro6.png)
![CC7](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro7.png)
![CC8](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/metric_saikuro8.png)

 * SimpleCov: ![SimpleCov](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/testes_rspec.png)



***

 Diogo:
O código do appointments_controller foi refatorado e documentado.

O ABC score e a complexidade ciclomática ainda continuam um pouco altos, porém diminuíram bastante em relação ao valor que estavam antes da refatoração.

Método modificado: create

Métodos criados: appointment_do, set_appointment e is_reserved?

Seguem as métricas após o refatoramento:
1. Cobertura dos métodos sob minha responsabilidade:
![Cobertura_Diogo](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/cobertura_diogo.png)

2. ABC score:

![ABC_Diogo](https://github.com/EngSwCIC/Reserva-de-Salas/blob/develop2/prints/ABCscore_diogo.png)