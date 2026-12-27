# Domain Design v0.1.0 — preliminar
DDD pragmático, monolito modular propuesto. Contextos delimitan propiedad de datos y reglas; no equivalen a microservicios. Agregados pequeños relacionados por IDs; organización no contiene todos los datos. Transacciones locales compartidas para invariantes críticas, interfaces internas explícitas. Eventos para notificaciones y proyecciones; evaluar outbox. No event sourcing global.

## Límites transaccionales
Confirmar reserva y consumir crédito; cancelar y restituir; reprogramar conservando original si falla; confirmar pago e imputar; publicar revisión de rutina y asegurar validación inmediata de sesión. Correo y reporting eventual.

Suspender OrganizationMembership tiene efectos coordinados en IAM, Scheduling & Booking y Membership Management: modo lectura, cancelar reservas futuras/liberar cupos, pausar el conteo de membresía y congelar créditos. Revocar una afiliación cancela reservas futuras/libera cupos, termina suscripciones/créditos activos y desactiva rutinas vigentes. La política de consistencia y recuperación ante fallo parcial entre contextos queda pendiente; no se asume una transacción técnica distribuida.

## Commands y Queries preliminares
EnrollMember, RequestOrganizationAffiliation, ApproveAffiliationRequest, AcceptOrganizationInvitation, DeactivateOrganizationMembership, ReactivateOrganizationMembership, AssignTrainer, PublishTrainingPlan, ReviseTrainingPlan, StartWorkout, RecordSet, CompleteWorkout, RecordBodyAssessment, ActivateSubscription, ConfirmBooking, CancelBooking, RescheduleBooking, PreviewRecurringBooking, ConfirmRecurringBooking, CreateCharge, RecordPayment, AllocatePayment, ApplyAdjustment. Consultas: GetCurrentPlan, GetWorkoutHistory, GetProgress, GetBodyHistory, GetAvailability, GetOccupancy, GetCreditBalance, GetAccountStatement. Contratos, autorización y fallos parciales pendientes.

Ver documentos específicos del directorio. Stack candidato Go/Gin/GORM/PostgreSQL, Next.js BFF, sesiones opacas, RLS defensa adicional, Docker Compose; no aprobado como arquitectura definitiva. Spec Kit posterior a diseño y ADR.
