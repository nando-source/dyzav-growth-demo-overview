# Arquitectura propuesta — DYZAV Growth Control Center

## Visión general

La solución centraliza el recorrido desde la captación publicitaria hasta la cita y el seguimiento. **n8n es el motor de orquestación propuesto**: recibe eventos, llama a las APIs pertinentes, aplica reglas, deduplica, coordina agentes, actualiza CRM/calendario y gestiona alertas. La interfaz DYZAV está separada de los workflows y de la persistencia. Este diseño es **conceptual y modular**: las integraciones y proveedores se seleccionarán tras conocer las cuentas, políticas, operaciones y volumen del cliente.

```mermaid
flowchart LR
  subgraph PPC["Publicidad"]
    M["Meta Ads / FB / Instagram"]
    G["Google Ads"]
    T["TikTok Ads"]
  end
  subgraph CREAT["Estudio creativo"]
    B["Brief y formatos"] --> AI["API de imagen · OpenAI GPT Image preferida / Gemini alternativa"]
    AI --> R{"Revisión humana"}
  end
  R -->|Aprobado| PPC
  PPC --> IN["Leads · Formularios / API / WhatsApp"]
  IN --> ROUTE["n8n · Webhooks, origen, deduplicación y consentimiento"]
  ROUTE --> A["n8n · Reglas, agentes, citas, CRM y alertas"]
  A --> WA["WhatsApp Business"]
  A --> VOICE["Agente IA de voz"]
  A --> HUM["Intervención humana"]
  WA --> Q["Calificación"]
  VOICE --> Q
  Q --> CAL["Agenda / calendario"]
  Q --> CRM["CRM / historial"]
  CAL --> CRM
  CRM --> BI["Dashboard / seguimiento"]
```

## Componentes y responsabilidades

| Componente | Responsabilidad | Implementación real |
|---|---|---|
| Orquestador n8n | Webhooks, APIs, tareas, reglas, reintentos, eventos y aprobaciones | 12 workflows propuestos y separados por función |
| Panel web DYZAV / Vercel | Interfaz para campañas, aprobación, CRM y seguimiento | UI separada del motor de automatización |
| Supabase / PostgreSQL (opción) | Persistencia y trazabilidad de estados | Modelo de datos, permisos y auditoría por diseñar |
| Orígenes publicitarios | Captación y trazabilidad de campañas | APIs oficiales y permisos de cuentas publicitarias |
| Estudio creativo | Brief, variaciones, copy y revisión | API de imágenes OpenAI GPT Image recomendada; Gemini u otro proveedor como alternativa |
| Aprobación | Autorizar o rechazar un anuncio | Roles, estados auditables, aprobación antes de publicar |
| Captación / router | Recibir, normalizar y deduplicar leads | Webhooks/APIs, almacenamiento, consentimiento |
| Agente WhatsApp | Responder, preguntar y calificar | WhatsApp Business Platform y plantillas/ventanas según políticas |
| Agente de voz | Realizar llamadas y transcribir | Proveedor de telefonía/voz a acordar; permisos, consentimiento y normativa |
| Agenda | Verificar y reservar | API del calendario elegido, control de zonas horarias y duplicados |
| CRM y analítica | Historial y resultados | API del CRM existente o plataforma seleccionada |

**[Detalle de los 12 workflows propuestos de n8n, disparadores y plataformas](FLUJOS-N8N-E-INTEGRACIONES.md)**

## Flujo de creatividades por API (recomendación)

1. Brief comercial: servicio, audiencia, propuesta de valor, identidad y formatos.
2. Solicitud de variantes a la **API de imágenes de OpenAI (GPT Image)**.
3. Alternativa configurable: **Gemini** u otro proveedor si el caso lo requiere.
4. Revisión humana de calidad, propiedad intelectual, marca y cumplimiento publicitario.
5. Aprobación explícita; preparación por canal.
6. Publicación únicamente con credenciales, permisos y aprobación del cliente.
7. Registro del arte aprobado, versión, campaña y resultados.

**Costos:** la demo actual no realiza solicitudes a modelos de imágenes y no genera cargos. En producción los proveedores cobran por uso según modelo, volumen y resolución; el presupuesto se acuerda antes de activar.

## Requisitos previos para integración real

- Identificación de cuentas publicitarias y permisos OAuth/API.
- Definición del CRM, calendario, telefonía y canal WhatsApp.
- Credenciales custodiadas en almacenamiento seguro y separadas por ambiente.
- Datos y consentimiento para contactos comerciales, bajas y retención.
- Criterios de aprobación de anuncios y escalamiento humano.
- Límites de gasto, observabilidad, alertas y registro de actividad.
- Pruebas en sandbox y activación gradual, con rollback.

## Qué NO significa el diagrama

Las conexiones representadas **no son operativas hoy**; son parte de la implementación propuesta. La demostración es aislada y se ejecuta con eventos y datos ficticios.

[Volver al resumen](../README.md)
