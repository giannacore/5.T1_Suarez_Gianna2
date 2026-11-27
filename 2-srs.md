# 2. Software Requirements Specification

<!-- Priority: Must, Should, Could or Won't (MoSCoW). -->
<!-- Every requirement must be verifiable and have an acceptance criterion. -->

## 2.1. Functional requirements

| ID | Requirement | Priority | Acceptance criterion |
|----|-------------|----------|----------------------|
| FR-01 | El usuario puede registrarse / inicia sesión y edita la información personal. | Must | Con unas credenciales váldas e identificativas(un nombre diferente para cada usuario) |
| FR-02 | Un usuario puede ver las pistas disponibles y reservar. | Must | Reservar una pista conlleva o que el bono disminuya en 1 reserva o el abono de ese dinero en el momento. |
| FR-03 | Un usuario puede comprar un bono de 10 reservas a través de la app o pagar la reserva de forma individual.(Residentes 35€, no residentes 70€) | Must | Tras el pago se añaden 10 reservas al saldo actual, el bono caduca a los 6 meses. |
| FR-04 | Un usuario puede tener hasta 2 reservas activas a la vez | Must | Mientras estén estas 2 activas no debe dejar hacer ninguna más. |
| FR-05 | El personal puede cancelar una reserva (el usuario no) | Must | Tras cancelar se suma una reserva al usuario. 
| FR-6 | El personal de recepción puede reservar pistas manualmente(para los que pagan en efectivo) | Must | Debe poder registrar al usuario, reservar pista y anotar el cobro.

## 2.2. Non-functional requirements

| ID | Requirement | Priority | Acceptance criterion |
|----|-------------|----------|----------------------|
| NFR-01 | Los pagos virtuales deben ser seguros (a través de un tpv virtual) | Must | Deben estar cifrados para mayor seguridad. |
| NFR-02 | La aplicación debe poder adaptarse al dispositivo que el usuario use | Must | Debe tener una estructura para ordenadores y que se ordene de manera diferente para móvil.

## 2.3. System requirements

| ID | Requirement | Priority | Acceptance criterion |
|----|-------------|----------|----------------------|
| SR-01 | El usuario debe tener un ordenador o móvil para acceder a la aplicación | Must | Debe poder acceder a playstore o google play dicho dispositivo. |
| SR-02 | El usuario debe tener conexión a internet. | Must | Con el que acceder a google chrome o cualquier otro buscador.
