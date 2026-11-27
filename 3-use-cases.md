# 3. Use cases

## 3.1. Use case diagram

![Use case diagram](diagrams/diagramaCasosDeUso.drawio.png)

## 3.2. Specification: Book a court

| Field | Content |
|-------|---------|
| **ID and name** | A1 Reservar una pista |
| **Actors** | Miembro |
| **Preconditions** | El usuario está registrado y ya ha comprado el bono de 10 reservas|
| **Main flow** | 1.El miembro inicia sesión 2. El miembro ve la disponibilidad de pistas 3. El miembro seleciona el deporte.  4. El miembro reserva la pista. |
| **Alternative flows** | 5a. El miembro ya tiene 2 reservas activas y le salta un aviso de que no puede reservar otra en ese moento. |
| **Postconditions** | La reserva sigue activa hasta el momento de terminar la reserva y la pista saldrá bloqueada en ese horario para el resto de usuarios. |

## 3.3. Specification: Comprar un bono

| Field | Content |
|-------|---------|
| **ID and name** | A2 Comprar un bono |
| **Actors** | Miembro |
| **Preconditions** | El usuario se ha registrado y ha iniciado sesión |
| **Main flow** | 1. El usuario selecciona comprar un bono de 10. 2. El usuario paga el bono. |
| **Alternative flows** | 2.a No tiene saldo disponible en la cuenta, el sistema le manda una aletra de pago no realizado. |
| **Postconditions** | Podrá reservar hasta 10 veces antes de tener que volver a repetir el proceso de compra. |
