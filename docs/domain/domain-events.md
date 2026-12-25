# Domain Events candidatos
OrganizationCreated, OrganizationSuspended, UserRegistered, PermissionsChanged, MemberEnrolled, TrainerAssigned, TrainingPlanAssigned, TrainingPlanRevised, ExerciseSubstituted, WorkoutStarted, WorkoutCompleted, BodyAssessmentRecorded, SubscriptionActivated, SubscriptionExpired, CreditsConsumed, CreditsRestored, BookingConfirmed, BookingCancelled, BookingRescheduled, ChargeCreated, PaymentConfirmed, PaymentAllocated, ChargeSettled, FinancialAdjustmentApplied.

TrainingPlanRevised requiere consistencia inmediata en validación del servidor y actualización UI; notificación y auditoría según garantías definidas. Correo y proyecciones pueden ser eventuales. Eventos expresan hechos, no comandos. Esquemas y consumidores pendientes.
