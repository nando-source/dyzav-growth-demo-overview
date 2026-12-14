# DYZAV Growth Control Center

**De la publicidad a la conversión. Todo conectado.**

Demostración comercial de una plataforma que reúne campañas, creatividades, atención automatizada, agentes de IA, calificación de prospectos, citas y seguimiento.

**[Abrir demo interactiva](https://dyzav-growth-control-center.vercel.app/app)** · **[Video en español (Google Drive)](https://drive.google.com/file/d/1yGTq3P1oy7NMmbp10_i9dtbdS7ltRmAQ/view?usp=drivesdk)**

> **Importante:** se trata de una demostración aislada con datos ficticios. Las campañas, llamadas, mensajes y citas son simulaciones; no se están ejecutando integraciones ni acciones reales con cuentas publicitarias. El material de Drive está compartido como **lector** mediante enlace; no se concede acceso de edición.

## Cómo probarla

1. Abre la **[aplicación](https://dyzav-growth-control-center.vercel.app/app)**.
2. Entra en **Modo Demo → Creatividades**: prepara propuestas, importa un PNG opcionalmente, aprueba un arte y simula la publicación.
3. En **Presentación**, sigue el escenario **WhatsApp → llamada IA → cita**.
4. Activa la reproducción de la conversación simulada entre **Sofía** (agente IA) y **Camila Ruiz** (prospecto ficticio).
5. En **Prospectos**, revisa el historial, la cita y la próxima acción. Puedes reiniciar para repetir el recorrido.

[Guía de prueba paso a paso](docs/GUIA-DE-PRUEBA.md)

## Material visual

El video y las capturas de esta demostración se encuentran en la **[carpeta de presentación DYZAV de hbriceo28@gmail.com (Google Drive)](https://drive.google.com/drive/folders/1a9-pIAXuHhd05VHWt4yCn4v9KPufjtx9)**. La carpeta está configurada para **cualquier persona con el enlace → lector**, sin permisos de edición.

- [Video demostrativo en español (92,6 segundos)](https://drive.google.com/file/d/1yGTq3P1oy7NMmbp10_i9dtbdS7ltRmAQ/view?usp=drivesdk)
- [Estudio de creatividades](https://drive.google.com/file/d/1z94l4Bjld92eNy8rs6A1STtSYDJ3AtnC/view?usp=drivesdk)
- [Recorrido guiado de prospecto a cita](https://drive.google.com/file/d/1hxxrw2UyCFkqqHK6oCu9ZjV9vDi8KK1Q/view?usp=drivesdk)
- [Simulación de llamada Sofía–Camila](https://drive.google.com/file/d/1yPWdEtCA03q8w1n_SWWITvSWwbwcgO8q/view?usp=drivesdk)

## Cómo se automatizaría con n8n

**n8n sería el motor de orquestación** entre el panel DYZAV, las APIs publicitarias, la generación de artes mediante **OpenAI GPT Image (recomendada)** o Gemini, los canales de comunicación, el agente de llamadas, el calendario y el CRM. **No significa que n8n esté conectado hoy:** la demo funciona de forma aislada.

Hemos definido **12 flujos propuestos de automatización**, con sus disparadores, controles, entradas y resultados: creación de campañas, generación y aprobación de creatividades, publicación autorizada, captación y deduplicación, WhatsApp, SMS opcional, llamadas IA, agenda, sincronización CRM, métricas, alertas y gestión de consentimiento.

**[Ver detalle de los 12 workflows de n8n y todas las plataformas previstas](docs/FLUJOS-N8N-E-INTEGRACIONES.md)**

El agente de voz en tiempo real funcionaría en el proveedor de telefonía/IA elegido; **n8n coordinaría** su activación, contexto y callbacks, no transmitiría el audio en vivo.

## Cómo se utilizarían ChatGPT y Claude

**Los dos pueden participar en el sistema, sin necesidad de utilizarlos en todas las tareas.**

- **OpenAI API (modelos GPT):** propuestas de copy, asistentes conversacionales, calificación y resúmenes; **GPT Image** es la opción recomendada para **generar artes publicitarios**.
- **Anthropic API (Claude):** revisión de textos comerciales, análisis de conversaciones, clasificación, resúmenes y control de calidad. Podría actuar como una segunda revisión cuando el proceso lo justifique.
- **n8n:** seleccionaría el modelo según la función, enviaría el contexto necesario, validaría la salida y ejecutaría solo las acciones autorizadas de WhatsApp, telefonía, agenda, CRM o anuncios.
- **Aprobación humana:** obligatoria para anuncios y presupuesto; los modelos no publican campañas autónomamente.

**ChatGPT y Claude como aplicaciones no son lo mismo que OpenAI y Anthropic como APIs.** Suscripciones personales y consumo de API son partidas independientes. Ninguna de estas conexiones está activa en la demo actual.

**[Ver el documento específico: cómo usaríamos ChatGPT, Claude y n8n](docs/COMO-USARIAMOS-CHATGPT-Y-CLAUDE.md)**

## Qué resolvería la implementación real

| Etapa | Objetivo |
|---|---|
| Publicidad | Centralizar Meta Ads, Google Ads y TikTok Ads según las cuentas autorizadas. |
| Artes publicitarios | Generar propuestas de imágenes y copy con IA, revisar y aprobar antes de publicar. |
| Captación | Recibir prospectos, identificar campaña/origen, evitar duplicados y registrar consentimiento. |
| Atención | Responder por WhatsApp, derivar a una llamada IA o a un humano según reglas acordadas. |
| Conversión | Calificar interesados, consultar disponibilidad y agendar citas. |
| Seguimiento | Actualizar CRM, registrar eventos y presentar resultados comerciales. |

### Generación de artes mediante IA

**Recomendamos la API de imágenes de OpenAI (modelos GPT Image)** como primera opción para producir propuestas visuales a partir de objetivos, público, marca y formatos publicitarios. También podría utilizarse **Gemini** u otro proveedor de generación de imágenes mediante una capa de integración intercambiable.

**Flujo propuesto:** brief comercial → generación de 2–3 artes + copies → revisión humana → aprobación → preparación/publicación en la plataforma autorizada.

La demo actual **no llama a esas APIs**; usa plantillas/importación de archivos. La integración real requiere credenciales y presupuesto de uso de la API, sujeto al proveedor, al volumen de imágenes y a la configuración aprobada. Ningún anuncio se publicaría sin aprobación.

[Detalle de generación de creatividades y proveedores](docs/GENERACION-DE-ARTES-IA.md)

## Arquitectura propuesta

![Diagrama visual de la arquitectura propuesta](assets/architecture-overview.svg)

```mermaid
flowchart TB
    subgraph Ads["Canales publicitarios"]
      Meta["Meta Ads · Facebook · Instagram"]
      Google["Google Ads"]
      TikTok["TikTok Ads"]
    end
    subgraph Studio["Creatividades y control"]
      Brief["Brief: oferta, audiencia, marca, formatos"]
      Img["Generación de imagen por API"]
      Approve{"Aprobación humana"}
      Pub["Publicación autorizada"]
      Brief --> Img --> Approve -->|Aprobada| Pub
    end
    GPT["OpenAI GPT Image · recomendado"] -.-> Img
    Gemini["Gemini / otras APIs · alternativas"] -.-> Img
    Pub --> Meta
    Pub --> Google
    Pub --> TikTok
    Meta --> Capture["Captación por formularios, anuncios o WhatsApp"]
    Google --> Capture
    TikTok --> Capture
    Capture --> Router["Growth Control Center: origen, deduplicación y consentimiento"]
    Router --> WA["Agente IA · WhatsApp"]
    Router --> Voice["Agente IA · llamadas"]
    Router --> Human["Escalamiento humano"]
    WA --> Qual["Calificación de prospecto"]
    Voice --> Qual
    Qual --> Book["Disponibilidad y citas"]
    Qual --> CRM["CRM e historial"]
    Book --> CRM
    CRM --> Dash["Dashboard y seguimiento"]
```

**Las flechas representan integraciones propuestas, no conexiones actualmente activas.** La arquitectura y los proveedores definitivos se ajustarían al entorno, permisos y objetivos del cliente.

[Arquitectura técnica ampliada](docs/ARQUITECTURA.md) · [OpenAI y Claude: funciones](docs/COMO-USARIAMOS-CHATGPT-Y-CLAUDE.md) · [Flujos de n8n e integraciones](docs/FLUJOS-N8N-E-INTEGRACIONES.md) · [Alcance y seguridad](docs/ALCANCE-Y-SEGURIDAD.md)

## Qué se puede evaluar hoy

- Recorridos: **WhatsApp → cita**, **llamada IA → cita**, y **WhatsApp → llamada IA → cita**.
- Creación/importación y aprobación de creatividades, publicación simulada y CRM de demostración.
- Conversación telefónica **simulada** de Sofía y Camila con audio y transcripción.
- Detección de duplicados, horarios ocupados, reinicio y registro de decisiones.
- Sin enviar mensajes, ejecutar llamadas, publicar anuncios ni reservar citas externas.

## Ampliación opcional: prospección B2B asistida por IA

Como posible **segunda fase**, se podría añadir un módulo que permita **investigar negocios mediante fuentes autorizadas, redactar correos personalizados con GPT o Claude, revisar y aprobar contactos y mensajes, gestionar respuestas y llevar a los interesados al CRM y calendario**. Sería una nueva forma de conseguir oportunidades, complementaria a la captación mediante anuncios.

**[Consultar propuesta del módulo opcional de prospección B2B y 4 workflows adicionales](docs/MODULO-OPCIONAL-PROSPECCION-B2B.md)**

Este módulo **no forma parte de la demo ni del alcance base**, no está conectado a servicios de datos o email reales y solo se consideraría con autorización del cliente, fuentes lícitas, controles de envío y presupuesto acordado.

## Opción sujeta a evaluación: WhatsApp Business Tools MCP + atención IA

Se contempla como **modalidad opcional de la integración WhatsApp (WF-05)** el uso del conector oficial **Meta WhatsApp Business Tools MCP** para ayudar con la **configuración y administración** de WhatsApp Business Platform. La atención a clientes requeriría además Cloud API/webhooks, reglas, n8n o backend, calendario/CRM y, si se aprueba, IA (GPT, Claude u otra alternativa).

**No se ha contratado, configurado ni activado esta opción.** No sustituye por sí misma la atención automatizada ni garantiza mensajes gratuitos. Antes de decidir se compararán: **Cloud API directa, MCP como ayuda de configuración, BSP intermediarios, Meta Business Agent cuando sea elegible, y reglas/atención humana**. Se evaluarán tarifas por país/categoría y volumen, uso de modelos, VPS/mantenimiento, límites y términos de Meta.

**[Ver evaluación técnica, escenarios de costo y lista GO/NO-GO](docs/OPCION-WHATSAPP-BUSINESS-MCP.md)**

## Próximos pasos de un proyecto contratado

Definir cuentas y permisos, seleccionar CRM y calendario, acordar fuentes de datos, reglas comerciales y consentimiento; elegir proveedor de imágenes (GPT Image recomendado); construir integraciones reales; validar en entorno seguro; desplegar por fases con métricas y supervisión humana.

**DYZAV — Ingeniería de sistemas digitales.** Documentación de concepto y demostración, no repositorio del código fuente de producción.
