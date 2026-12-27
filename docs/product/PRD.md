# Mutigym — PRD v1.0.0
Fecha de línea base: 25/12/2026. Product Owner: Diego Morales. SaaS B2B2C, Alto Valle, Argentina. Pendiente validación piloto.

**Nota de procedencia:** reconstrucción semántica del PRD a partir del contexto disponible; no es una copia textual certificada. Conserva la numeración de requisitos recuperada. No sustituye una revisión contra el chat original.

## Visión y propuesta de valor
Digitalizar gestión deportiva, administrativa, económica y operativa de gimnasios mixtos que usan papel y Excel. Desarrollo local, soporte cercano a propietarios, profesores y alumnos, implementación progresiva, evolución con usuarios reales, identidad visual propia y configuración sin desarrollos particulares. Público inicial: gimnasios independientes del Alto Valle, musculación, funcional, entrenamiento personalizado y clases grupales. Reducir tareas repetitivas, facilitar cambios de rutinas, seguimiento deportivo/corporal, reservas y pagos. Roles de referencia: administrador plataforma, dueño, administrador, recepción, profesor y alumno; permisos flexibles.

## Objetivos
Validar pilotos y disposición a pagar; generar ingresos recurrentes y escalar nacionalmente. Sustituir planillas impresas, reducir tiempo de planificación, facilitar registro y progreso, turnos y reprogramación, ocupación prevista y gestión económica.

## Requisitos MVP

### Organizaciones
- ORG-001: Crear/configurar/administrar organización.
- ORG-002: Aislamiento tenant.
- ORG-003: Nombre/logo/colores. Los cambios de branding se auditan (PD-033).
- ORG-004: Horarios/modalidades/reglas.
- ORG-005: Toda organización se crea suspendida. El administrador SaaS puede configurarla y activarla cuando tiene nombre y al menos una Sede registrada; logo, colores y horarios no son prerrequisitos. Solo el administrador SaaS puede suspenderla; debe registrar un motivo. Suspender bloquea inmediatamente a todos sus usuarios y revoca sus sesiones (PD-030, PD-031).
- ORG-006: Modelo preparado para sucursales, una Sede MVP. Cada Sede se registra como agregado propio relacionado con la organización por organization_id (PD-032).

### Usuarios
- USR-001: Crear/editar/activar/desactivar.
- USR-002: Alumnos/profesores/personal.
- USR-003: Roles y permisos por organización.
- USR-004: Autenticación y recuperación.
- USR-005: Perfiles.
- USR-006: Importación estructurada.
- USR-007: Búsqueda/filtros.
- USR-008: Identidad global con afiliaciones independientes. Toda ficha de alumno, profesor o personal requiere una cuenta registrada en Mutigym; autorregistro crea una solicitud pendiente, no afiliación ni acceso hasta aprobación. Desactivar una afiliación no afecta otras organizaciones. Una persona puede tener perfiles de alumno y personal/profesor independientes dentro de una organización (PD-035–PD-037, PD-044–PD-045).
- USR-009: Alta por personal.
- USR-010: Autorregistro con aprobación.
- USR-011: Invitación enlace/QR. La invitación iniciada por personal de una organización lleva su contexto; al aceptarla, la persona queda afiliada directamente a esa organización (PD-036, PD-038).
- USR-012: Ciclo de vida de invitación.
- USR-013: Modalidades de alta configurables.
- USR-014: Profesor principal y adicionales. La asignación docente es distinta de la afiliación del alumno al gimnasio; si ya existe un profesor principal, una nueva autoasignación del profesor es secundaria. El profesor puede agregar/quitar su propia asignación; el dueño puede gestionar todas. El profesor puede, con permiso, terminar la afiliación del alumno y el dueño también (PD-040, PD-042).
- USR-015: Historial de asignaciones.

### Autorización
- IAM-001: Perfiles predefinidos.
- IAM-002: Perfiles personalizados. Dueño/representante conserva capacidades administrativas protegidas y configura sus permisos operativos desde su panel (PD-048).
- IAM-003: Selección granular mediante checkboxes; capacidades protegidas de dueño/admin SaaS no son delegables ni removibles por configuración operativa (PD-048).
- IAM-004: Asignación de perfiles y permisos al personal. El permiso para suspender/levantar afiliaciones puede asignarse al profesor, dueño, representante u otro personal autorizado (PD-053).
- IAM-005: Alcance de alumnos según permisos. El profesor solo puede suspender o revocar afiliaciones de alumnos asignados como principales o secundarios. El dueño puede suspender o revocar a cualquier alumno de la organización; el encargado, a cualquiera dentro de su alcance de Sede (PD-055, PD-056).
- IAM-006: Separar lectura/creación/edición/anulación/administración.
- IAM-007: Separar permisos deportivos/administrativos/económicos/seguridad.
- IAM-008: Control UI y backend.
- IAM-009: Auditar cambios, incluidos cambios sensibles de datos personales e información de branding (PD-033). No registrar en la auditoría el contenido de datos bancarios ni anotaciones personales; solo el usuario titular puede consultarlos (PD-034).
- IAM-010: Impedir escalamiento.
- IAM-011: Proteger capacidades exclusivas dueño/plataforma.
- IAM-012: Cambios efectivos sin nuevo login.

### Ejercicios
- EXC-001: Catálogo global.
- EXC-002: Grupo muscular/modalidad.
- EXC-003: Descripción/instrucciones.
- EXC-004: Imágenes/videos.
- EXC-005: Ejercicios privados.
- EXC-006: Buscar/filtrar/seleccionar.
- EXC-007: Preservar referencias históricas.
- EXC-008: Alternativas opcionales decididas por profesor.

### Rutinas
- PLN-001: Constructor dinámico.
- PLN-002: Días/sesiones/bloques configurables.
- PLN-003: Series/repeticiones/carga/duración/descanso.
- PLN-004: Notas profesor.
- PLN-005: Plantillas reutilizables.
- PLN-006: Duplicar/editar.
- PLN-007: Asignación individual/múltiple.
- PLN-008: Inicio/fin.
- PLN-009: Historial/versionado.
- PLN-010: Profesor autorizado consulta entrenamientos.
- PLN-011: Visualización móvil.
- PLN-012: Editar rutina vigente.
- PLN-013: Sustituir ejercicios.
- PLN-014: Editar parámetros vigentes.
- PLN-015: Autor/fecha/motivo opcional.
- PLN-016: Preservar versiones e historial.
- PLN-017: Notificar alumno.
- PLN-018: Una rutina vigente por modalidad.
- PLN-019: Revisión inmediata incluso en sesión.
- PLN-020: Preservar ejercicios y series registrados.

### Entrenamiento
- TRN-001: Iniciar desde rutina asignada.
- TRN-002: Ejecutar ejercicios planificados.
- TRN-003: Registrar series/repeticiones/carga/duración reales.
- TRN-004: Completado/omitido/parcial.
- TRN-005: Notas alumno.
- TRN-006: Guardado parcial.
- TRN-007: Finalizar/guardar.
- TRN-008: Historial.
- TRN-009: Comparar previsto/real.
- TRN-010: Trazar revisiones.
- TRN-011: Solo ejercicios autorizados planificados.
- TRN-012: Actualizar sesión en curso.
- TRN-013: Preservar series previas.
- TRN-014: Evitar pérdidas y duplicados concurrentes.

### Progreso
- PRG-001: Historial cargas/repeticiones por ejercicio.
- PRG-002: Gráficos.
- PRG-003: Frecuencia.
- PRG-004: Récords personales.
- PRG-005: Períodos.
- PRG-006: Profesor autorizado.
- PRG-007: Alumno propio.
- PRG-008: Distinguir ejercicios sustituidos.

### Mediciones corporales
- BOD-001: Mediciones periódicas.
- BOD-002: Tipos configurables.
- BOD-003: Peso/altura/IMC/grasa corporal/masa muscular/grasa visceral/agua/perímetros.
- BOD-004: Fecha/responsable/método cuando corresponda.
- BOD-005: Unidades/escalas.
- BOD-006: Notas opcionales.
- BOD-007: Tabla histórica.
- BOD-008: Gráficos.
- BOD-009: Comparaciones compatibles.
- BOD-010: Calcular IMC con peso y altura válidos.
- BOD-011: Permisos específicos lectura/escritura.
- BOD-012: Alumno consulta propias.
- BOD-013: Auditar correcciones/anulaciones.
- BOD-014: Consentimiento/privacidad.
- BOD-015: Mediciones parciales.
- BOD-016: Solo personal autorizado registra.

### Horarios
- SCH-001: Días/horarios apertura.
- SCH-002: Actividades/clases.
- SCH-003: Duración/cupo.
- SCH-004: Acceso libre/reserva obligatoria/opcional.
- SCH-005: Excepciones/feriados/cierres.
- SCH-006: Asignar profesores.
- SCH-007: Reglas por actividad.

### Reservas
- BKG-001: Disponibilidad.
- BKG-002: Reservar alumno.
- BKG-003: Cancelar.
- BKG-004: Reprogramar.
- BKG-005: Personal crea/cancela/edita.
- BKG-006: Cupos.
- BKG-007: Anticipación mínima/máxima.
- BKG-008: Restricciones cancelación/reprogramación.
- BKG-009: Historial.
- BKG-010: Evitar duplicados/solapamientos incompatibles.
- BKG-011: Confirmación.
- BKG-012: Recurrencia configurable.
- BKG-013: Recurrencia semanal con horizonte configurable.
- BKG-014: Editar/cancelar ocurrencia.
- BKG-015: Editar/cancelar futuras.
- BKG-016: Validar membresía.
- BKG-017: Política vencimiento.
- BKG-018: Informar conflictos.
- BKG-019: Previsualizar.
- BKG-020: Alumno elige ocurrencias antes de confirmar.
- BKG-021: Revalidar.
- BKG-022: Consumir crédito al confirmar.
- BKG-023: Restituir al cancelar a tiempo.
- BKG-024: Transferencia consistente al reprogramar.

### Ocupación prevista
- OCC-001: Mapa interactivo día/hora.
- OCC-002: Reservas y disponibilidad.
- OCC-003: Porcentaje.
- OCC-004: Filtros actividad/modalidad/período.
- OCC-005: Personal autorizado ve alumnos reservados.
- OCC-006: Alumno ve agregado.
- OCC-007: Demanda alta/baja prevista.
- OCC-008: Distinguir ausencia de datos.

### Membresías
- MEM-001: Planes por gimnasio.
- MEM-002: Acceso general periódico.
- MEM-003: Por actividad.
- MEM-004: Sesiones/reservas limitadas.
- MEM-005: Combinaciones.
- MEM-006: Precio/vigencia.
- MEM-007: Asignar/renovar/finalizar.
- MEM-008: Derechos acceso.
- MEM-009: Aplicar límites.
- MEM-010: Historial.
- MEM-011: Política vencidos.
- MEM-012: Período gracia.
- MEM-013: Créditos restantes.
- MEM-014: Múltiples membresías compatibles.
- MEM-015: Compatibilidad configurable.
- MEM-016: Vencimiento configurable plan/gimnasio.
- MEM-017: Movimientos créditos trazables.
- MEM-018: Identificar membresía usada.

### Pagos
- PAY-001: Planes/cuotas/precios.
- PAY-002: Obligaciones.
- PAY-003: Pago manual.
- PAY-004: Vencimientos/períodos pagados.
- PAY-005: Cuenta individual.
- PAY-006: Deuda.
- PAY-007: Historial.
- PAY-008: Ingresos por período/medio.
- PAY-009: Mercado Pago.
- PAY-010: Confirmación automática verificada.
- PAY-011: Deduplicación.
- PAY-012: Estados pagos.
- PAY-013: Auditar cambios/anulaciones.
- PAY-014: Permisos económicos.
- PAY-015: Imputar pagos a obligaciones.
- PAY-016: Actualizar membresía según reglas.
- PAY-017: Pagos parciales.
- PAY-018: Descuentos porcentuales/fijos.
- PAY-019: Bonificaciones parciales/totales.
- PAY-020: Saldo.
- PAY-021: Trazabilidad ajustes.
- PAY-022: Preservar importe original.
- PAY-023: Reembolsos/reversiones.

### Notificaciones
- NTF-001: Centro interno.
- NTF-002: Correo.
- NTF-003: Asignación/edición rutina.
- NTF-004: Confirmar/cancelar/reprogramar reserva.
- NTF-005: Vencimiento/confirmación pago.
- NTF-006: Invitación/aprobación.
- NTF-007: Estado lectura.
- NTF-008: Preferencias no esenciales.
- NTF-009: Deduplicar.
- NTF-010: Resultado entrega correo.
- NTF-011: Alertas de actualización sesión activa.

### Portal alumno
- APP-001: Rutina vigente.
- APP-002: Anteriores.
- APP-003: Ejercicios/instrucciones.
- APP-004: Registrar entrenamiento planificado.
- APP-005: Progreso.
- APP-006: Reservar/cancelar/reprogramar.
- APP-007: Ocupación prevista.
- APP-008: Cuotas/membresías.
- APP-009: Pago MP.
- APP-010: Perfil permitido.
- APP-011: Identidad visual.
- APP-012: PWA instalable.
- APP-013: Historial corporal.
- APP-014: Notificaciones.
- APP-015: Créditos restantes.
- APP-016: Múltiples membresías.
- APP-017: Actualizaciones en sesión.
- APP-018: Saldos/pagos parciales/ajustes.

### Indicadores
- DSH-001: Alumnos activos/inactivos.
- DSH-002: Cuotas vigentes/vencidas/pendientes.
- DSH-003: Ingresos registrados.
- DSH-004: Ocupación prevista.
- DSH-005: Utilización turnos.
- DSH-006: Actividad profesores.
- DSH-007: Rutinas asignadas/por vencer.
- DSH-008: Filtros período.
- DSH-009: Uso plataforma.
- DSH-010: Indicadores según permisos.
- DSH-011: Saldos/descuentos/bonificaciones.

## Reglas transversales
Aislamiento por organización, autorización por recurso y alcance, denegación por defecto, no escalamiento. Alta de identidad no activa membresía comercial ni concede administración. Plantillas no modifican automáticamente rutinas asignadas. Revisiones inmediatas preservan registros anteriores y sesiones finalizadas. No entrenamiento libre. Comparar métricas compatibles. Mediciones independientes de rutinas, no diagnóstico. Reprogramación atómica conserva reserva original si falla; evitar sobrecupos y doble consumo. Reservas no equivalen a asistencia. Pagos verificados, idempotentes y auditables, no borrar registros financieros; descuentos/bonificaciones no son ingresos. No datos corporales sensibles en correo. Cada gimnasio recibiría fondos en su propia cuenta MP (propuesta pendiente de validación).
Aclaración de privacidad aprobada: el admin SaaS tiene acceso amplio a los datos y registros de las organizaciones, excepto datos bancarios y anotaciones personales, cuyo contenido solo consulta el usuario titular. Los registros de auditoría no duplican ese contenido (PD-034).
Aclaración de ownership: el admin SaaS es responsable del CRUD de organizaciones y Sedes; el dueño configura ajustes del gimnasio, incluido branding y configuración de pagos/Mercado Pago (PD-039). La afiliación de un alumno al gimnasio y su asignación a profesores son operaciones distintas (PD-040).
Aclaración de ciclo de vida: revocar una afiliación la inactiva sin borrar el registro ni sus datos; reactivarla reutiliza la afiliación y conserva el período inactivo (PD-041).
Aclaración de revocación de afiliación: se cancelan y liberan reservas futuras; las suscripciones y créditos activos terminan; las rutinas vigentes se desactivan sin borrarse. Los cargos impagos bloquean la reactivación y se muestran como morosidad (PD-046).
Aclaración de alcance por sede: representante administra alumnos, horarios, pagos, personal y asignaciones dentro de la Sede que tiene asignada; dueño puede administrar esas áreas en varias o todas las Sedes. El CRUD del registro Organization/Sede es exclusivo del admin SaaS (PD-039, PD-047).
Aclaración de permisos del dueño: dueño/representante conserva capacidades administrativas protegidas, puede configurar sus permisos operativos y no puede delegar capacidades exclusivas de dueño/admin SaaS (PD-048).
Aclaración de suspensión temporal: aplica a una afiliación por gimnasio, permite iniciar sesión solo en modo lectura, pausa el conteo de membresía, congela créditos, cancela/libera reservas futuras e impide completar rutinas o modificar datos; otras afiliaciones no se afectan (PD-049, PD-051).
Aclaración de autoridad y reanudación: el profesor puede suspender/levantar la suspensión o revocar afiliaciones solo de alumnos asignados como principales o secundarios; dueño puede suspender/revocar a cualquier alumno de la organización y encargado dentro de su alcance de Sede. Al levantar una suspensión, se reanuda automáticamente el conteo desde el tiempo restante (PD-053–PD-056).
Aclaración de solicitudes rechazadas/vencidas: eliminar de la base la cuenta nueva asociada si no tiene otras afiliaciones (PD-050).
Aclaración financiera: terminar suscripciones/créditos vigentes no elimina cargos, pagos ni movimientos históricos; se conserva la trazabilidad financiera (PD-052).
## Requisitos no funcionales
Seguridad multi-tenant, sesiones revocables, mínimo privilegio, auditoría, protección de credenciales, cifrado en tránsito, backups y restauración probada, pruebas cross-tenant, privacidad y retención. UX responsive mobile-first alumno, escritorio/tablet personal, PWA, accesibilidad, pocas interacciones, cambios concurrentes claros. Integridad transaccional, validación de unidades, errores y fallas externas, idempotencia. Modularidad, configuración, actualizaciones centralizadas, observabilidad y automatización. Importación/exportación según permisos y portabilidad.
## Fuera de alcance MVP
Multisucursal operativa, asistencia QR, presencia real, lista de espera, entrenamientos libres, apps nativas, sincronización offline completa, molinetes/biometría, ARCA, cobro recurrente automático, contabilidad, inventario/POS, nutrición, balanzas/wearables automáticos, IA, WhatsApp/SMS/Web Push, CRM.
## Comercialización y métricas
SaaS recurrente pagado por gimnasio; evaluar límites alumnos activos/sedes/add-ons, incluir personal y alumnos. Precio, prueba y SLA pendientes. Metas piloto propuestas: 2–3 gimnasios, 80% profesores activos semanalmente, 90% nuevas rutinas digitales, reducción 50% tiempo planificación, 70% alumnos activos mensualmente, 60 días. Validar línea base y adopción pagos, reservas, entrenamientos y mediciones.
## Riesgos
Resistencia al cambio, baja adopción, complejidad de modalidades, personalización excesiva, escalamiento de permisos, privacidad corporal, historial y concurrencia, consistencia créditos, duplicación pagos, aislamiento tenant, dependencia MP y desarrollador. Mitigar con capacitación, diseño participativo, configuración común, pruebas, auditoría, transacciones, desacoplamiento, documentación y automatización.
## Pendientes
Ver docs/domain/open-decisions.md. Roadmap en roadmap.md. Historial en CHANGELOG.md.
