# Arquitectura de automatización con n8n — flujos propuestos

> **Alcance:** propuesta técnica para una futura implementación de DYZAV Growth Control Center. **Ninguno de estos workflows de n8n está activado en la demo pública**. La demo actual utiliza datos, mensajes, llamadas, citas y métricas simuladas. Las integraciones finales y proveedores requieren revisión y autorización del cliente.

## Papel de cada capa

- **DYZAV Growth Control Center (frontend web / Vercel):** el usuario configura campañas y creatividades, revisa propuestas, aprueba acciones, consulta prospectos, conversaciones, citas y resultados.
- **n8n (motor de automatización):** recibe webhooks, aplica reglas de negocio y permisos, coordina APIs, reintentos, aprobaciones, tareas asíncronas, eventos y alertas.
- **Supabase / PostgreSQL (opción de datos):** almacena campañas, creatividades, prospectos, consentimiento, estados, eventos y auditoría; los archivos se guardarían en almacenamiento adecuado. El sistema de registro final depende de las necesidades del cliente.
- **APIs de terceros:** plataformas de anuncios, **OpenAI API (modelos GPT para contenido, atención y análisis; GPT Image recomendado para artes)**, **Anthropic Claude API (revisión, análisis, resumen y calidad)**, Gemini (alternativa para imágenes), WhatsApp Business Platform, servicios de llamadas/SMS, CRM y calendarios. **No se necesitan ambos modelos para cada operación.**
- **Agentes de voz:** la conversación de audio en tiempo real se ejecutaría en el proveedor de voz elegido; **n8n coordinaría** inicio programado, datos de contexto, callbacks, resultados y actualizaciones, no el transporte de audio en tiempo real.

**[Cómo se combinarían ChatGPT (OpenAI), Claude (Anthropic) y n8n](COMO-USARIAMOS-CHATGPT-Y-CLAUDE.md)**

### Alternativa opcional para WF-05: Meta WhatsApp Business Tools MCP

Antes de implementar la atención por WhatsApp se evaluará el **conector oficial de Meta (MCP)** como ayuda para dar de alta y administrar una cuenta WhatsApp Business Platform. **Es una herramienta de configuración, no el backend ni el agente conversacional en tiempo real.** Para operar realmente se requerirían Cloud API/webhooks, n8n o backend, CRM/calendario y un modelo de IA **solo si se justifica**.

Esta modalidad **no modifica la cantidad de workflows base**, no está instalada ni conectada y queda **pendiente de análisis de costos, elegibilidad, políticas de Meta y aprobación**. Comparar Cloud API directa, opción MCP, BSP, Meta Business Agent si está disponible y atención basada en reglas/humanos. Presupuestar WhatsApp, tokens, hosting/VPS, soporte, implementación y controles de privacidad.

**[Documento de evaluación de WhatsApp Business Tools MCP, precios y aprobación](OPCION-WHATSAPP-BUSINESS-MCP.md)**


## Vista general — integración y orquestación

```mermaid
flowchart TB
    UI["Growth Control Center · Vercel"] <-->|"API segura"| DB[("Supabase / PostgreSQL")]
    UI -->|"Solicitudes de campaña, artes y aprobación"| N8N["n8n · orquestación de workflows"]
    N8N <-->|"Estados, eventos, auditoría"| DB

    subgraph CRE["Creatividades"]
      GPT["OpenAI GPT Image · recomendado"]
      GEM["Gemini / otro · alternativa"]
    end
    N8N -->|"Solicitar propuestas de artes"| GPT
    N8N -.->|"Proveedor alternativo"| GEM
    GPT -->|"Variantes para revisión"| N8N
    N8N -->|"Aprobación humana requerida"| UI

    subgraph ADS["Publicidad y captación"]
      META["Meta Ads · Facebook / Instagram"]
      GOOGLE["Google Ads"]
      TIK["TikTok Ads"]
    end
    N8N -->|"Solo tras aprobación y permisos"| META
    N8N -->|"Solo tras aprobación y permisos"| GOOGLE
    N8N -->|"Solo tras aprobación y permisos"| TIK
    META -->|"Leads y métricas autorizadas"| N8N
    GOOGLE -->|"Leads y métricas autorizadas"| N8N
    TIK -->|"Leads y métricas autorizadas"| N8N

    N8N -->|"Atención y seguimiento"| WA["WhatsApp Business Platform"]
    N8N -->|"SMS opcional"| SMS["Twilio u otro proveedor SMS"]
    N8N -->|"Contexto + inicio + resultados"| VOZ["Agente de voz / telefonía · proveedor a definir"]
    N8N -->|"Crear / consultar citas"| CAL["Google Calendar / Outlook / Cal.com · a definir"]
    N8N -->|"Contactos y actividad"| CRM["HubSpot u otro CRM · a definir"]
    N8N -->|"Alertas, reportes y errores"| DASH["Dashboard / operadores"]
```

**Flechas = integración futura propuesta, no conectividad en vivo.** Todas las cuentas y conectores quedan sujetos a permisos, disponibilidad de las APIs, costos y requisitos legales.

## Workflows propuestos para n8n

Los siguientes identificadores son **nombres conceptuales**, no IDs de workflows existentes.

| Flujo | Disparador | Qué hace n8n | Resultado esperado |
|---|---|---|---|
| **WF-01 · Brief y campaña** | Formulario del panel / webhook autorizado | Valida objetivo, canal, público, presupuesto y formato; registra borrador | Campaña en estado **borrador** |
| **WF-02 · Artes con IA** | Solicitud de generación | Llama a **OpenAI GPT Image** (recomendado); admite **Gemini** u otro proveedor; guarda variantes, límites de gasto y errores | 2–3 artes y copies para revisión |
| **WF-03 · Aprobación y publicación** | Aprobación explícita de una persona autorizada | Verifica permisos, límites, estado y versión; llama a la API oficial de Meta/Google/TikTok seleccionada y registra la respuesta | Publicación autorizada o error registrable |
| **WF-04 · Captación y deduplicación** | Lead Ads, formulario, landing, webhook o WhatsApp | Verifica origen/firma, normaliza datos, registra consentimiento, deduplica y asigna responsable | Prospecto único con origen trazable |
| **WF-05 · Atención por WhatsApp** | Mensaje entrante autorizado | Recupera contexto, aplica reglas de conversación y IA, respeta plantillas/ventanas, gestiona bajas y derivación humana | Conversación e interés registrados |
| **WF-06 · Seguimiento SMS (opcional)** | Regla de seguimiento y consentimiento válido | Envía SMS con proveedor como **Twilio**, comprueba restricciones horarias, opt-out y estado | Mensaje y entrega auditables |
| **WF-07 · Llamada IA** | Prospecto apto y autorizado / cita solicitada | Envía contexto a telefonía/agente de voz (p. ej., **Twilio + ElevenLabs**, sujeto a evaluación), recibe callback/transcripción/resumen | Resultado de calificación y próximo paso |
| **WF-08 · Agendamiento** | Interés confirmado o solicitud de reserva | Consulta calendario elegido, valida huso y disponibilidad; crea cita sin duplicados; dispara confirmación | Cita confirmada y registrada |
| **WF-09 · Sincronización CRM** | Alta/cambio de estado/cita | Crea o actualiza contacto, actividad y oportunidad en **HubSpot u otro CRM** aprobado; reintentos idempotentes | Historial actualizado |
| **WF-10 · Métricas y rendimiento** | Programación y webhooks disponibles | Consulta gasto, leads y estados autorizados por canal, normaliza métricas y actualiza vistas; no inventa resultados | Dashboard y reportes |
| **WF-11 · Supervisión y alertas** | Fallo de ejecución / anomalía / tarea programada | Reintentos limitados, registro de errores, alertas y cola de revisión manual | Operación observable |
| **WF-12 · Consentimiento y retención** | Baja, solicitud de datos o política programada | Aplica supresión de contactos, políticas de retención y registros de cumplimiento | Datos y contactos gestionados |

### Detalle de los recorridos comerciales

**Escenario A — WhatsApp → cita**

Lead registrado → WF-04 deduplicación/consentimiento → WF-05 conversación/calificación → WF-08 disponibilidad/cita → WF-09 CRM → WF-10 dashboard.

**Escenario B — llamada IA → cita**

Lead autorizado → WF-04 → WF-07 inicio/contexto, agente telefónico y callback → WF-08 cita → WF-09 CRM → WF-10 métricas.

**Escenario C — WhatsApp → llamada IA → cita**

WF-04 → WF-05 → registro de interés → WF-07 con contexto ya recopilado para evitar preguntas repetidas → WF-08 cita → WF-09 CRM → WF-10 dashboard.

**Creatividades y anuncios**

WF-01 brief → WF-02 GPT Image (o Gemini) → **revisión y aprobación humana** → WF-03 publicación por API autorizada → WF-10 informes.

## Plataformas y responsabilidades

| Plataforma o componente | Función prevista | Estado en la demo |
|---|---|---|
| **n8n** | Orquestación de webhooks, reglas, APIs, alertas y procesos | **No conectado; propuesto** |
| **Next.js / aplicación web en Vercel** | Panel, control y demostración | Aplicación demostrativa publicada; implementación real según alcance |
| **Supabase / PostgreSQL** | Persistencia, trazabilidad y estados (opción) | Arquitectura propuesta; no asumir conexión a datos del cliente |
| **Meta Ads (Facebook, Instagram)** | Campañas, anuncios, formularios y métricas según permisos | Simulado |
| **Google Ads** | Campañas, leads/métricas compatibles con sus APIs | Simulado |
| **TikTok Ads** | Campañas y captación según APIs y permisos | Simulado |
| **OpenAI API · GPT Image** | Generación de artes publicitarios — **recomendación principal** | Propuesta: no se consume API en demo |
| **Gemini / otros modelos de imágenes** | Proveedor alternativo configurable | Propuesta: no se consume API en demo |
| **WhatsApp Business Platform** | Mensajería, plantillas, recepción y seguimiento; MCP de Meta como herramienta de configuración opcional y pendiente de costos | Simulado, MCP no conectado |
| **Twilio / proveedor SMS y telefonía** | SMS, llamadas y eventos | Opcional; no seleccionado ni conectado |
| **ElevenLabs / otro agente de voz** | Conversación de voz y resumen | Opción por evaluar; la voz de Sofía en demo es sintética/pregrabada |
| **HubSpot / CRM existente** | Contactos, oportunidades, actividad e historial | Propuesto; CRM de demo simulado |
| **Google Calendar / Outlook / Cal.com** | Disponibilidad, citas y confirmaciones | Alternativas por definir; calendario demo simulado |
| **Dashboard / reporting** | Control de campañas, prospectos, costes y citas | Simulado en la demo |

## Arquitectura de control y decisiones

- **Autenticación y permisos:** solo operadores autorizados pueden aprobar anuncios, asignar presupuestos, iniciar llamadas o consultar datos personales.
- **Aprobación humana obligatoria:** ninguna creatividad, anuncio, presupuesto o publicación externa se activa por decisión unilateral de IA.
- **Seguridad de APIs:** credenciales en backend/gestor seguro; verificación de firma en webhooks; alcance mínimo de permisos; datos privados separados.
- **Idempotencia y deduplicación:** usar ID del evento, contacto y campaña para evitar prospectos o citas duplicados.
- **Cumplimiento:** consentimiento, ventanas horarias, opt-out, restricciones de WhatsApp/SMS/telefonía y normativa del país donde se contacte.
- **Costo:** desarrollo, hosting, gasto publicitario, telefonía, mensajería y generación de imágenes son partidas distintas; el uso de GPT Image/Gemini y proveedores externos debe presupuestarse antes de activar.
- **Operación:** registros, reintentos limitados, alarmas, supervisión humana y rollback.

## Qué se requeriría del cliente

1. Cuentas y permisos de Meta Ads, Google Ads y TikTok Ads pertinentes.
2. Definir CRM, servicio de calendario, número/cuenta WhatsApp y telefonía.
3. Branding, ofertas, públicos y reglas de aprobación de creatividades.
4. Definir si se usará **GPT Image** (recomendado), Gemini u otro proveedor para generación de imágenes.
5. Volumen estimado de leads/mensajes/llamadas y límites de presupuesto.
6. Política de contacto, privacidad, consentimiento, responsables y horarios.
7. Validar un piloto seguro antes de conectar producción.

**Importante:** estos son flujos de arquitectura propuestos, **no JSON exportables de n8n construidos o validados**. El desarrollo concreto queda sujeto a contrato y especificación.

[Volver al resumen](../README.md) · [Arquitectura principal](ARQUITECTURA.md) · [Generación de artes IA](GENERACION-DE-ARTES-IA.md)
