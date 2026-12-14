# Opción sujeta a evaluación — WhatsApp Business Tools MCP y atención con IA

> **Estado: OPCIONAL · EN EVALUACIÓN · NO IMPLEMENTADO · SIN GASTOS AUTORIZADOS**
>
> Incorporación documental a **DYZAV Growth Control Center**. No modifica la demo, no activa servicios, no crea números/cuentas, no envía mensajes, no adquiere licencias y **no forma parte del alcance contratado o presupuesto base**. Se decidirá únicamente tras comprobar requisitos, costos, restricciones y viabilidad de cada cliente.

## Objetivo comercial

Permitir que DYZAV configure y opere, **solo con las cuentas y permisos autorizados del cliente**, una solución de atención por WhatsApp vinculada a consultas frecuentes, calificación comercial, seguimiento, calendario y CRM. Las respuestas pueden ser humanas, automatizadas por reglas o asistidas por un modelo de IA, y deben permitir derivación a una persona.

Este módulo sería una **modalidad opcional de WF-05 · Atención por WhatsApp**, no un workflow activo ni un producto independiente listo para vender.

## Diferencia entre el conector MCP y el agente de atención

- **Meta WhatsApp Business Tools MCP:** opción para **instalación y administración** de componentes de WhatsApp Business Platform desde asistentes compatibles (p. ej. Claude, ChatGPT, Codex): cuentas, números, plantillas, suscripción a webhooks y pruebas, dependiendo de los permisos y funciones soportadas. **No es en sí un agente que atienda 24/7 sin backend.**
- **Meta Social Technologies MCP:** herramienta complementaria para gestionar recursos de Meta Developer y diagnosticar configuraciones.
- **WhatsApp Business Platform / Cloud API:** vía de mensajería, webhooks y plantillas necesaria para comunicaciones reales, sujeta a permisos, condiciones y tarifas.
- **DYZAV Growth Control Center + n8n / servicio backend:** gestión de contexto autorizado, estado, deduplicación, flujo de trabajo, calendario, CRM, auditoría, controles, respuestas y traspaso a humano.
- **IA opcional:** OpenAI API, Claude API u opción compatible/elegible (incluido Meta Business Agent cuando corresponda). **La suscripción personal a ChatGPT o Claude no financia automáticamente el uso de sus APIs.**

## Casos de uso opcionales

1. **Configuración asistida:** diagnosticar la cuenta del cliente, permisos de administrador, número elegible, webhooks, plantillas y envío de prueba mediante herramienta oficial, con intervención de un administrador.
2. **Atención de consultas:** responder preguntas sobre servicios, horarios, productos o disponibilidad basadas en información del cliente; transferir a una persona en situaciones ambiguas o sensibles.
3. **Calificación de prospectos:** recopilar datos pertinentes con consentimiento y sin inventar información; actualizar estados en el CRM.
4. **Reservas:** consultar disponibilidad real, confirmar una cita mediante la API del calendario y enviar la comunicación permitida.
5. **Control y supervisión:** registrar tiempos, tasa de derivación, contactos que solicitan baja, incidencias, costos y calidad de respuestas.

Estas funciones **no se consideran listas hasta tener pruebas reales end-to-end y conformidad con políticas de WhatsApp aplicables**.

## Alternativas que deben compararse

| Alternativa | Qué resuelve | Qué no incluye necesariamente | Costo a evaluar |
|---|---|---|---|
| **A. Cloud API directa + n8n + IA seleccionada** | Control propio de flujos, CRM y agente de atención | Configuración, soporte y gestión de infraestructura | Meta por mensaje + API del modelo + alojamiento/operación |
| **B. Meta Business Tools MCP para onboarding + A** | Acelera configuración y mantenimiento técnico | No sustituye n8n/backend ni cancela cargos de WhatsApp | Costo de A + trabajo de configuración/soporte, según proveedor |
| **C. BSP/proveedor intermediario** | Infraestructura y herramientas administradas | Menor control directo, posible dependencia del proveedor | Tarifas Meta + cargos de BSP/licencia/asientos |
| **D. Meta Business Agent si existe elegibilidad** | Agente y mensajería bajo tarifas y funciones Meta | Capacidades, disponibilidad, integraciones y cumplimiento sujetos a verificación | Precio por tokens/mensajes de la opción Meta; comparar con A |
| **E. Atención humana o reglas sin LLM** | Respuestas deterministas o escalamiento, menos uso de IA | Menor flexibilidad para preguntas abiertas | Mensajería + operación, sin tokens LLM |

**La existencia de MCP no constituye una promesa de costo cero.** Para elegir habrá que revisar disponibilidad efectiva por país, cuenta, número, elegibilidad, permisos de negocio y términos vigentes.

## Presupuesto: partidas que se deben cuantificar

| Partida | Datos necesarios | Modelo de costo |
|---|---|---|
| **WhatsApp / Meta** | País del destinatario, categoría de mensaje, plantillas, mensajes entregados, ventanas de servicio y beneficios aplicables | **Mensajes entregados sujetos a cobro × tarifa vigente por mercado y categoría**; aplicar exenciones cuando correspondan |
| **OpenAI / Claude API** | Modelo elegido, tokens de entrada y salida, frecuencia de respuesta, caché/medios si aplica | Suma de tokens facturables × tarifas vigentes |
| **Meta Business Agent, si se usa** | Elegibilidad, uso real de tokens y plan del proveedor | Facturación Meta específica, **no duplicar** como si fuera simultáneamente API de OpenAI/Claude |
| **Proveedor BSP (si se utiliza)** | Suscripción, cargos por mensaje, números, asientos y límites | Según contrato del BSP |
| **Infraestructura** | VPS/n8n autohospedado, base de datos, backups, observabilidad | Costo incremental de servidor, mantenimiento y retención |
| **Implementación y soporte** | Alta en Meta, verificación, plantillas, integración CRM, QA, incidencias | Horas iniciales y costo mensual de soporte |
| **Seguridad y cumplimiento** | Revisión de políticas, consentimiento, datos y derechos de acceso | Trabajo de cumplimiento y supervisión |

**Regla de evaluación:** cotizar al menos tres escenarios (100, 1.000 y 10.000 mensajes de empresa entregados al mes), desglosados por categoría y país, más volumen estimado de consultas/tokens, antes de afirmar un precio o margen. Distinguir **costo fijo**, **costo variable**, y **costo inicial de activación**.

La documentación oficial de Meta indica que desde el 1 de octubre de 2026 sus tarifas se diferencian por mercado, categoría y modalidad; ciertos mensajes de servicio cuentan con exenciones y existe una ventana de atención de 24 horas para respuestas no basadas en plantilla. **No presupuestar todos los mensajes como gratuitos**.

## Cumplimiento y restricciones

- Verificar las **WhatsApp Business Solution Terms**, la política de mensajería, consentimiento y derecho de baja antes del piloto.
- La restricción de Meta sobre proveedores cuyo **producto principal** sea ofrecer un asistente de IA de propósito general mediante WhatsApp **no debe confundirse** con atención empresarial específica y accesoria. Se debe revisar caso por caso, sin asumir aprobación automática.
- Mantener el agente limitado a las operaciones y conocimientos autorizados de cada negocio, con **derivación humana**, restricciones horarias y mecanismos de supresión.
- Validar la ventana de servicio y el uso de plantillas para mensajes proactivos; no suponer que se pueden enviar mensajes arbitrarios en cualquier momento.
- Minimizar datos personales, definir retención y acceso, segregar clientes, almacenar secretos fuera de repositorios públicos.
- Controlar alucinaciones, confirmación de citas, duplicados, mensajes fallidos y registro de auditoría.
- Tener circuit breaker, límites de gasto, alertas y posibilidad de desactivar el bot sin interrumpir atención humana.

## Decisión de adopción (GO / NO-GO)

No instalar, registrar ni conectar a producción hasta completar **todos** estos puntos:

- [ ] Cliente y caso de uso definidos; consentimiento, datos y finalidad aprobados.
- [ ] Meta Business Manager, WABA, número y permisos comprobados.
- [ ] Elegibilidad y términos de MCP, Cloud API y agentes de terceros comprobados.
- [ ] Comparativa A/B/C/D/E con tarifas actuales, 3 escenarios de volumen y costo por prospecto/reserva.
- [ ] Selección de proveedor (o decisión de operar sin LLM).
- [ ] Aprobación escrita del presupuesto y límites mensuales.
- [ ] Seguridad, opt-out, escalamiento humano y retención definidos.
- [ ] Piloto controlado con pruebas reales y resultados medibles.
- [ ] Autorización expresa de activación y monitorización en producción.

**Resultado esperado:** informe de costo total y recomendación técnica; solo después se crea una tarea de desarrollo, se configura la cuenta y se integra el módulo.

## Fuentes para revisar al decidir

- [Documentación de precios oficial de WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- [Términos de WhatsApp Business Solution](https://www.whatsapp.com/legal/business-solution-terms/)
- [Meta, WhatsApp Business Tools MCP / documentación para desarrolladores](https://developers.facebook.com/documentation/mcp)
- [Integración de WhatsApp en las herramientas de agentes oficiales de Meta](https://github.com/meta/agentic-tools/tree/main/skills/whatsapp-business-integration)
- [OpenAI API — precios](https://openai.com/api/pricing/)
- [Anthropic API — precios](https://www.anthropic.com/pricing)

[Volver al README](../README.md) · [Arquitectura de flujos](FLUJOS-N8N-E-INTEGRACIONES.md) · [Alcance y seguridad](ALCANCE-Y-SEGURIDAD.md)
