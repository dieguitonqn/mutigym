# Agregados candidatos
- Organization: Settings, Branding; Branch separado; una sede MVP.
- User, Session, OrganizationMembership, Role, Invitation; RolePermission y RoleAssignment.
- Member, Trainer; TrainerAssignment histórico.
- Exercise; WorkoutTemplate; TrainingPlan con TrainingPlanRevision, TrainingDay, TrainingBlock, ExercisePrescription.
- WorkoutSession con ExerciseExecution y SetExecution; referencia a múltiples revisiones y elemento lógico estable.
- BodyAssessment con MeasurementValue, MeasurementMethod; MeasurementType configurable.
- MembershipPlan con PlanRevision; Subscription con SubscriptionPeriod y Entitlement; CreditAccount con CreditTransaction.
- ScheduleRule, ScheduleException, TimeSlot, Booking, RecurringBooking; BookingPreview proyección sin garantía de cupo.
- Charge con FinancialAdjustment; Payment y PaymentAllocation; Notification.

Value objects candidatos: Money (moneda y precisión, no float64), DateRange, MeasurementUnit, Capacity, BookingPolicy, CompatibilityPolicy, RenewalPolicy. Límites exactos pendientes.
