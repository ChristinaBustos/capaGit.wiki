Criterios de validación (Gherkin):
Scenario: Ver estado de un pedido
  Given que el usuario está autenticado en la plataforma BOMDI CAKE
  And ha realizado al menos un pedido
  When accede a la sección "Mis pedidos"
  Then podrá visualizar la lista de pedidos realizados con su estado actual

Scenario: Pedido en preparación
  Given que el usuario tiene un pedido con estado "Pendiente"
  When el personal de la pastelería actualiza el pedido a "En preparación"
  Then el usuario debe ver reflejado el nuevo estado en la plataforma
  And recibir una notificación de actualización

Scenario: Pedido entregado
  Given que el usuario tiene un pedido en estado "En camino"
  When el repartidor marca la entrega como completada
  Then el usuario debe ver el estado actualizado a "Entregado"
  And no deben mostrarse más cambios posteriores