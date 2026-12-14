# Evaluación de referencia comercial: asistente operativo IA y CRM (14-12-2026)

## Origen y alcance

Referencia: video compartido por el propietario de DYZAV (69,9 segundos; vertical 720×1280). Se observan pantallas de CRM/ventas, interacción por WhatsApp, un tablero y un asistente comercial denominado por su creador «Jarvis/ARM». **El video es una pieza promocional externa:** no proporciona acceso al código, APIs, pruebas de extremo a extremo ni evidencia independiente de prestaciones reales. No copiar marca, personajes, creatividades ni interfaz.

Esta evaluación describe oportunidades para **DYZAV Growth Control Center**, no funciones implementadas ni un plan de despliegue aprobado.

## Matriz de encaje

| Referencia observada | Estado en el concepto DYZAV | Tratamiento propuesto |
| --- | --- | --- |
| Panel de ventas/CRM | Prospectos, métricas y seguimiento simulados | Mejorar navegación y relato comercial antes de añadir módulos |
| WhatsApp y respuestas automáticas | Flujos conceptuales y demo aislada | Preservar simulaciones, definir integración real únicamente con aprobación |
| Asistente conversacional para el negocio | No verificado en la demo actual | Explorar asistente operativo de solo lectura como fase opcional |
| Ventas, clientes e inventario | CRM contemplado; inventario no forma parte del alcance base | Inventario únicamente como extensión por vertical/clientes |
| Ejecución de acciones por IA | n8n y aprobaciones ya contemplados | Separar consultas READ-ONLY de acciones con aprobación explícita |

## Módulo opcional: DYZAV Operations Assistant

**Objetivo:** permitir preguntas en lenguaje natural sobre datos autorizados y facilitar operaciones comerciales con control humano.

### Casos de uso propuestos

1. «¿Cuántos prospectos llegaron hoy y por qué canal?» — consulta READ-ONLY y respuesta con periodo/fuente.
2. «Muéstrame los interesados pendientes de seguimiento» — lectura de CRM con controles de acceso por cliente.
3. «¿Qué citas hay mañana?» — lectura de calendario autorizado y presentación de zona horaria.
4. «Prepara un mensaje para estos prospectos» — generación de borrador; no envío automático.
5. «Agenda una llamada con este cliente» — comprobación de disponibilidad y consentimiento; confirmación antes de crear la cita.
6. «Resume la actividad comercial de esta semana» — informe con origen de métricas, límites y advertencias.

### Arquitectura propuesta, NO implementada

Usuario autenticado → interfaz DYZAV → autorización/RBAC → API de asistente → n8n o backend de orquestación → herramientas restringidas para CRM/calendario/WhatsApp → respuesta con trazabilidad.

- Consultas: permisos de solo lectura por defecto, filtrado por tenant y limitación de campos personales.
- Acciones: lista permitida, vista previa, consentimiento y confirmación humana para mensajes, citas, campañas y cambios de datos.
- Seguridad: credenciales en servidor, separación por cliente, registros de auditoría, límites de tasa, idempotencia, políticas de retención y protección contra inyección de instrucciones.
- Calidad: manejo de incertidumbre, respuestas fundamentadas en herramientas, pruebas de regresión, fallos simulados y revisión antes de producción.
- Coste: mantener la demo sin APIs pagas; habilitar proveedores y consumo solo tras presupuestar.

## Prioridad recomendada

**P1: narrativa y UX de la demo actual.** Agregar un recorrido que explique consultas y autorizaciones, sin afirmar que existe un chatbot operativo conectado.

**P2: prototipo aislado READ-ONLY.** Si se aprueba, crear un asistente con datos ficticios, sin credenciales reales ni acciones externas.

**P3: conectores reales bajo contrato.** CRM, calendario, WhatsApp Cloud API y automatizaciones con controles por cliente y pruebas en entorno seguro.

**Fuera de alcance por ahora:** inventario vertical, copias de funcionalidades de terceros, publicación de campañas, mensajes o llamadas reales sin autorización.

## Criterios para declarar una función lista para producción

- Contrato funcional, ámbito de acceso y consentimiento definidos.
- Pruebas reales de conectores autorizados y segregación por cliente.
- Confirmaciones y auditoría para toda acción de escritura.
- Tratamiento de errores, deduplicación y rollback comprobados.
- Presupuesto de API y privacidad aprobados.
- Evidencia de pruebas y aprobación explícita de despliegue.

> Estado actual: **evaluación documental**. Este documento no altera la aplicación ni prueba nuevas integraciones.
