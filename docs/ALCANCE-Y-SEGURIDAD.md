# Alcance, seguridad y límites de la demostración

## Estado actual

**DYZAV Growth Control Center** es una demostración funcional diseñada para revisión comercial, no una plataforma que opera hoy con cuentas reales del cliente.

En modo Demo:

- Los anuncios y la publicación son simulados.
- Los prospectos son ficticios.
- Los mensajes WhatsApp/SMS y las llamadas son simulados.
- Los horarios, citas, métricas y presupuestos son de ejemplo.
- La voz del agente Sofía y la conversación con Camila son audios sintéticos de prueba.
- No se realizan llamadas, envíos, reservas externas ni inversiones publicitarias reales.
- La creación de artes por API GPT Image o Gemini es **una integración propuesta**, no una conexión habilitada en esta demostración.

## Protecciones necesarias para la implementación

1. Autenticación, autorización y segregación de cuentas por organización.
2. Aprobación humana de anuncios, creatividades y presupuestos.
3. Consentimiento, opt-out y reglas de contacto comercial.
4. Gestión segura de credenciales API, logs y auditoría.
5. Roles y autorización para acciones de IA y derivación humana.
6. Deduplicación, validación de disponibilidad, reintentos y tratamiento de errores.
7. Revisión de políticas de plataformas y normativa aplicable.
8. Presupuestos y límites de uso de APIs, publicidad, telefonía y generación de imágenes.

## Implementación por fases

**Descubrimiento:** identificación de canales, cuentas, CRM, métricas, volúmenes y reglas.

**Integraciones:** acceso a APIs autorizadas, generación de artes con GPT Image (recomendado) u alternativa, comunicación, agenda y registro.

**Validación:** casos de prueba reales, pruebas de seguridad, supervisión humana y control de gastos.

**Despliegue gradual:** habilitación progresiva por canales y seguimiento de resultados.

## Propiedad intelectual

Este repositorio comparte exclusivamente material de evaluación comercial. No incluye el código fuente privado de DYZAV ni credenciales.

[Volver al resumen](../README.md)
