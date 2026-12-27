# Bounded Contexts — propuesta
Core: Training Planning, Workout Tracking, Scheduling & Booking, Membership Management. Supporting: Member Management, Exercise Catalog, Body Assessment, Billing & Payments, Organization Management, Reporting. Generic: IAM, Notifications, Audit, Platform Billing. Cada contexto posee sus reglas y datos; Activity requiere definición de propietario antes de especificar dependencias. Platform Billing separado de pagos de alumnos.

## Organization Management — decisiones aprobadas iniciales
Administra identidad, configuración, branding, ciclo de vida y ubicaciones de la organización. La organización se crea suspendida; el administrador SaaS la activa cuando tiene nombre y al menos una Sede registrada; logo, colores y horarios no bloquean activación. Solo el administrador SaaS puede suspender o activar; la suspensión requiere motivo, bloquea de inmediato a todos los usuarios de la organización y revoca sus sesiones. Organization contiene identidad, estado y branding; cada Sede es un agregado propio vinculado por organization_id. Horarios, actividades y reservas pertenecen a sus contextos, no a Organization Management. El admin SaaS tiene acceso amplio a datos y auditoría, excepto contenido de datos bancarios y anotaciones personales, visible solo por el usuario titular; la auditoría no duplica ese contenido. Ver PD-030–PD-034 y ORG-003, ORG-005–006, IAM-009.

## IAM / Identidad y Accesos — propuesta de frontera
IAM administra la cuenta global de Mutigym, autenticación/sesiones, afiliaciones por organización, invitaciones y autorización. Member Management administra la ficha de alumno/profesor/personal y asignaciones deportivas/laborales; esas fichas requieren una cuenta global (PD-035). El autorregistro crea solo la cuenta global; personal del gimnasio afilia después. Una invitación lleva el contexto de la organización que la emitió y, al aceptarse, crea directamente la afiliación (PD-036, PD-038). Desactivar una afiliación es local a esa organización y no modifica la cuenta global ni otras afiliaciones (PD-037). El estado de Organization Management sigue siendo autoridad para bloquear acceso al tenant. Roles y permisos permanecen en diseño; la idea funcional del Product Owner se conserva abajo como propuesta, no como decisión aprobada.

### Idea de roles y permisos — propuesta del Product Owner, pendiente de validación
- Admin SaaS es el único actor con CRUD de organizaciones y Sedes; otorga acceso al dueño/representante. El dueño configura ajustes del gimnasio, incluidos branding y Mercado Pago, sin administrar el CRUD de organizaciones/Sedes (PD-039).
- Dueño/representante da de alta personal con permisos configurables, sin poder otorgar a terceros las capacidades exclusivas del dueño.
- Profesor tiene capacidades deportivas y podría recibir permisos adicionales para pagos, Sedes, alumnos u otras áreas según decisión del dueño.
- Profesor puede dar de alta alumnos, terminar la afiliación al gimnasio si tiene permiso, y agregar/quitar su propia asignación docente a alumnos elegibles. La afiliación y la asignación son operaciones distintas (PD-040).
- Una autoasignación a un alumno con profesor principal vigente es secundaria; el profesor gestiona sus propias asignaciones y el dueño puede gestionar todas (PD-042).
- Una persona puede mantener perfiles de alumno y profesor/personal independientes en la organización (PD-044).
- El autorregistro produce una solicitud pendiente por organización; personal debe aprobar antes de crear afiliación activa. Una invitación aceptada crea afiliación directamente (PD-038, PD-045).
- Revocar afiliación cancela reservas futuras, termina suscripciones/créditos activos y desactiva rutinas sin borrarlas; cargos impagos bloquean reactivación (PD-046). La afiliación y sus datos se conservan (PD-041).
- El representante administra alumnos, horarios, pagos, personal y asignaciones dentro de su Sede; el dueño puede hacerlo en varias o todas. El CRUD de los registros de Organization/Sede sigue reservado al admin SaaS (PD-047).
- Pendientes: reactivación de rutinas tras suspensión/revocación; quién/cuándo puede suspender y reactivar; permisos para consultar todos los alumnos; representantes múltiples; catálogo/composición de permisos.

### Permisos protegidos de dueño — aprobado
Dueño/representante conserva capacidades administrativas protegidas, puede configurar sus permisos operativos y no puede delegar capacidades exclusivas de dueño/admin SaaS (PD-048). La asignación y el alcance de permisos ordinarios siguen en diseño. La garantía de que no se pueda bloquear al último dueño queda como regla técnica a formalizar.

### Suspensión temporal y baja — estados distintos
La suspensión temporal de una afiliación permite iniciar sesión solo en modo lectura, pausa el conteo de membresía, congela créditos y cancela reservas futuras; no afecta otras organizaciones (PD-049, PD-051). La revocación termina suscripciones/créditos activos y desactiva rutinas sin borrarlas (PD-046); los movimientos financieros se conservan (PD-052). Quedan pendientes condiciones y actores para suspender/reanudar.
