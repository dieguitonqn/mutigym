# Agregados candidatos
- Organization: agregado que contiene identidad, estado y branding. Se crea suspendido y se activa por el administrador SaaS cuando tiene nombre y al menos una Sede registrada; logo, colores y horarios no son prerrequisitos. Solo el administrador SaaS puede activar/suspender; suspender requiere motivo y revoca sesiones de todos los usuarios de la organización.
- Sede: agregado propio, con identidad de ubicación y organization_id; se registra una Sede operativa en MVP. El término ubicuo aprobado es “Sede” (PD-030–PD-032).
- User, Session, OrganizationMembership, Role, Invitation; RolePermission y RoleAssignment. OrganizationMembership puede reactivarse conservando su período inactivo; perfiles de una afiliación pueden incluir fichas distintas de Member y Trainer.
- Member, Trainer; TrainerAssignment histórico y separado de OrganizationMembership. Autoasignación a alumno con profesor principal existente crea asignación secundaria.
- Exercise; WorkoutTemplate; TrainingPlan con TrainingPlanRevision, TrainingDay, TrainingBlock, ExercisePrescription.
- WorkoutSession con ExerciseExecution y SetExecution; referencia a múltiples revisiones y elemento lógico estable.
- BodyAssessment con MeasurementValue, MeasurementMethod; MeasurementType configurable.
- MembershipPlan con PlanRevision; Subscription con SubscriptionPeriod y Entitlement; CreditAccount con CreditTransaction.
- ScheduleRule, ScheduleException, TimeSlot, Booking, RecurringBooking; BookingPreview proyección sin garantía de cupo.
- Charge con FinancialAdjustment; Payment y PaymentAllocation; Notification.

Value objects candidatos: Money (moneda y precisión, no float64), DateRange, MeasurementUnit, Capacity, BookingPolicy, CompatibilityPolicy, RenewalPolicy. Límites exactos pendientes.
