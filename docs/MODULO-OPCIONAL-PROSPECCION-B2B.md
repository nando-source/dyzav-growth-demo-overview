# Módulo opcional — Prospección comercial B2B asistida por IA

> **Estado: idea de ampliación para evaluar, NO incluida en la demostración actual ni en el alcance base comprometido.** Inspiración funcional: video de referencia del usuario sobre «Harvey» (búsqueda local de negocios → correo personalizado → análisis de respuestas → propuesta de cita). No se copia ni reutiliza código externo, y el video no acredita por sí solo los resultados comerciales ni permisos de los datos.

## Qué propone este módulo

Complementar la captación desde **Meta Ads / Google Ads / TikTok Ads** con prospección **B2B autorizada**: identificar organizaciones relevantes para una oferta, investigar su contexto público permitido, preparar correos comerciales pertinentes, administrar respuestas, calificar oportunidades y agendar reuniones.

- **La captación actual de la demo** empieza cuando un prospecto llega desde anuncios, WhatsApp o formularios.
- **La ampliación B2B propuesta** puede comenzar con una lista de empresas obtenida por vías autorizadas y revisada por el operador.

## Proceso de negocio propuesto

```mermaid
flowchart TD
  User["Operador · sector, ciudad, perfil ideal"] --> WF13["WF-13 · Identificación de negocios con fuente autorizada"]
  WF13 --> Research["Ficha / investigación verificable de cada empresa"]
  Research --> WF14["WF-14 · Redacción personalizada con GPT o Claude"]
  WF14 --> Approve{"Revisión y aprobación humana"}
  Approve -->|"Rechazo / editar"| WF14
  Approve -->|"Aprobado y contacto permitido"| WF15["WF-15 · Envío con correo corporativo y controles"]
  WF15 --> Reply["Respuesta, rebote o baja"]
  Reply --> WF16["WF-16 · Clasificación, seguimiento y cita"]
  WF16 -->|"Interés"| CRM["CRM + calendario + equipo comercial"]
  WF16 -->|"No interesado / baja"| STOP["Exclusión permanente de nuevos contactos"]
  CRM --> DASH["Dashboard · respuesta y conversión"]
```

## Workflows conceptuales adicionales de n8n

| Flujo opcional | Disparador | Responsabilidad | Control |
|---|---|---|---|
| **WF-13 · Descubrimiento B2B** | Sector, ubicación y perfil aprobados | Consultar fuentes de datos autorizadas y construir una lista de candidatos para revisión | Procedencia y permiso de uso documentados; sin scraping masivo de Google Maps |
| **WF-14 · Personalización** | Empresa elegible | GPT/Claude prepara un correo basado en hechos **verificados** sobre el negocio y oferta real del cliente | No inventar datos; aprobación humana antes de salir |
| **WF-15 · Envío y entregabilidad** | Contacto aprobado | SMTP/Gmail/otro proveedor autorizado; control de volumen, horarios, rebotes, listas de exclusión | SPF/DKIM/DMARC, identificación del remitente, baja y normativas aplicables |
| **WF-16 · Respuestas a reuniones** | Respuesta entrante | Detectar interés, consulta, baja o duda; sugerir respuesta, pasar a humano y, si procede, consultar disponibilidad | El modelo no confirma citas sin verificación de calendario y autorización |

**Los WF-13 a WF-16 son complementarios a los 12 workflows base ya documentados.** No existen ni están publicados como JSON de n8n, no están instalados y no se han probado.

## Función de cada herramienta

| Herramienta | Uso proyectado |
|---|---|
| Growth Control Center | Panel de búsqueda y filtros, aprobación de contactos/mensajes, bandeja, seguimiento, métricas |
| n8n | Orquestación de los cuatro flujos, webhooks, colas, reintentos, límites, registro de auditoría |
| Fuentes B2B autorizadas | Hallar y validar organizaciones y vías de contacto que se puedan usar para esta finalidad |
| OpenAI GPT / Claude API | Redacción contextual, clasificación de interés y asistencia a respuestas |
| Gmail / correo corporativo / proveedor aprobado | Envío y recepción bajo el dominio y la política del cliente |
| Supabase / PostgreSQL | Estados, consentimiento, procedencia, exclusiones y registro de acciones |
| CRM y calendario | Contacto, oportunidad, cita, responsable y próximos pasos |

## Consideraciones sobre los datos de negocios

- **Google Places API** permite consultar lugares y determinados datos como teléfono y sitio web, pero no proporciona un campo estándar de correo electrónico empresarial. La disponibilidad de campos depende de cada API y puede tener costo.
- Las **condiciones de Google Maps Platform restringen la extracción masiva, reutilización y almacenamiento** del contenido de Places para construir bases comerciales. **No diseñar este módulo como scraper masivo de Google Maps.** La información de Places que pueda mostrarse debe usarse dentro de los términos aplicables; los place IDs tienen reglas particulares de almacenamiento.
- En la implementación real, evaluar fuentes de datos comerciales con licencia adecuada, directorios que permitan reutilización, formularios de opt-in, listados propios del cliente y contactos corporativos obtenidos lícitamente. Verificar condiciones y ley aplicable.
- **No presuponer** que un sitio web o una página pública autoriza recopilar correos o enviar campañas automáticamente.

## Control legal y de reputación

La demostración del reel incluye una advertencia sobre correo enviado a spam y recomienda usar un dominio corporativo. Eso **no basta** para asegurar entregabilidad ni cumplimiento.

Para correo comercial, evaluar normativa según país y destinatarios. En EE. UU., CAN-SPAM exige información veraz del remitente, dirección postal válida y procedimiento claro de baja; los mensajes deben gestionar solicitudes de opt-out. Proveedores como Gmail también exigen autenticación adecuada y aplican políticas de envío. Priorizar pruebas de pequeño volumen aprobadas, no secuencias masivas.

Referencias:
- [Google Places — campos oficiales](https://developers.google.com/maps/documentation/places/web-service/place-details)
- [Google Maps — políticas de almacenamiento/extracción](https://developers.google.com/maps/documentation/places/web-service/policies)
- [FTC — CAN-SPAM Compliance Guide](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
- [Google — requisitos para remitentes de correo](https://support.google.com/mail/answer/81126)
- [n8n — operaciones de mensajes Gmail](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/message-operations/)

## Implementación recomendada

1. **Fase de demo sin envíos:** listado ficticio de organizaciones y filtros; GPT/Claude simulado con propuestas de mensaje; aprobaciones y respuestas simuladas.
2. **Piloto privado:** fuentes autorizadas, dominio y correo configurados, verificación de direcciones y consentimiento/base legal evaluada, aprobaciones humanas, bajos volúmenes.
3. **Automatización controlada:** responder con IA según reglas, clasificar interés, sincronizar CRM y agendar tras confirmar disponibilidad.
4. **Medición:** negocios elegibles, entregabilidad, respuestas, oportunidades, citas y costo por resultado, sin prometer tasas de conversión.

**No incorporar como función activa ni anunciarla al cliente como incluida en el contrato hasta acordar explícitamente alcance, presupuesto, fuentes y controles.**

[Volver al README](../README.md) · [Flujos base de n8n](FLUJOS-N8N-E-INTEGRACIONES.md)
