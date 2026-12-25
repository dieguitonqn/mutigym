# Estados candidatos (pendientes de formalización)
```mermaid
stateDiagram-v2
 [*] --> Confirmed
 Confirmed --> Cancelled
 Confirmed --> Rescheduled
 Confirmed --> Elapsed
```
Elapsed no implica asistencia. Preview no es reserva.

Subscription: pending, active, suspended, expired, cancelled. Charge: pending, partial, settled, void; vencido derivado independiente. Payment: pending, approved, rejected, reversed. Credit: available, exhausted, expired. WorkoutSession: in progress, completed (otros estados pendientes). Revisiones no reabren sesiones finalizadas. Transiciones, guardas y reversión deben especificarse.
