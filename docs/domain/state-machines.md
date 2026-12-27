# Estados candidatos (pendientes de formalización)
## Organization
```mermaid
stateDiagram-v2
 [*] --> Suspended: organización creada
 Suspended --> Active: admin SaaS / nombre y Sede registrados
 Active --> Suspended: admin SaaS / motivo requerido
 Suspended --> Suspended: admin SaaS configura
```
Logo, colores y horarios no bloquean la activación. La suspensión bloquea inmediatamente el uso para todos los usuarios de la organización y revoca sus sesiones (PD-030, PD-031).

## Booking
```mermaid
stateDiagram-v2
 [*] --> Confirmed
 Confirmed --> Cancelled
 Confirmed --> Rescheduled
 Confirmed --> Elapsed
```
Elapsed no implica asistencia. Preview no es reserva.

## Invitation and OrganizationMembership
```mermaid
stateDiagram-v2
 [*] --> PendingInvitation
 PendingInvitation --> Accepted: registro y afiliación directa
 PendingInvitation --> Revoked
 PendingInvitation --> Expired
 [*] --> PendingAffiliationRequest: autorregistro elige organización
 PendingAffiliationRequest --> ActiveMembership: personal aprueba
 PendingAffiliationRequest --> Rejected: personal rechaza
 [*] --> ActiveMembership: alta por personal
 Accepted --> ActiveMembership
 ActiveMembership --> SuspendedMembership: suspensión / cancela reservas
 SuspendedMembership --> ActiveMembership: actor con permiso / reanuda conteo restante
 ActiveMembership --> RevokedMembership: revocación / cerrar acceso
 RevokedMembership --> ActiveMembership: sin cargos impagos / misma afiliación
```
La solicitud de autorregistro no otorga acceso ni crea afiliación hasta su aprobación (PD-045). Si se rechaza o vence y corresponde a una cuenta nueva sin otras afiliaciones, la cuenta se elimina; si la identidad tiene otras afiliaciones, solo se elimina la solicitud de la organización destinataria (PD-050). La suspensión temporal es local a una afiliación, de solo lectura, cancela reservas futuras y pausa membresía/créditos; el crédito no se consume ni vence durante la suspensión. El profesor puede suspender/levantar o revocar solo a sus alumnos asignados como principal o secundario; el dueño puede hacerlo con cualquier alumno de la organización; el encargado dentro de su alcance de Sede (PD-049, PD-051, PD-053–PD-056). Al levantarla, el conteo de membresía continúa desde el tiempo restante (PD-054). La revocación cancela reservas futuras, termina suscripciones/créditos activos y desactiva rutinas; los cargos impagos bloquean reactivación (PD-046). Revocar y luego reactivar reutiliza la misma afiliación, conserva el intervalo inactivo y no reactiva automáticamente los derechos terminados (PD-041, PD-046). La trazabilidad financiera se conserva (PD-052).

Subscription: pending, active, paused, expired, cancelled. Suspender afiliación pausa conteo; revocar termina suscripción activa (PD-046, PD-049). Charge: pending, partial, settled, void; vencido derivado independiente. Payment: pending, approved, rejected, reversed. Credit: available, paused, exhausted, expired; los créditos no se consumen ni vencen durante suspensión y terminan al revocar (PD-046, PD-051). WorkoutSession: in progress, completed (otros estados pendientes). Revisiones no reabren sesiones finalizadas. Transiciones, guardas y reversión deben especificarse.

TrainingPlanAssignment: active, inactive. La inactivación de afiliación desactiva rutinas vigentes; si la afiliación se reactiva, la reactivación de esas rutinas aún requiere decisión (PD-046).
