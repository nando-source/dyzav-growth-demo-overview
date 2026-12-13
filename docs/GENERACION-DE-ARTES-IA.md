# Generación de artes publicitarios con IA — propuesta de integración

## Recomendación principal: GPT Image (OpenAI API)

Para una implementación real proponemos que el **Estudio de Creatividades** pueda solicitar imágenes mediante la **API de generación de imágenes de OpenAI (familia GPT Image)**. La recomendación es una preferencia de diseño por su adecuación a un flujo creativo dirigido mediante instrucciones, no una afirmación de rendimiento garantizado.

El usuario introduciría:

- Producto o servicio y oferta.
- Audiencia, canal y objetivo.
- Estilo visual y guía de marca.
- Tamaños/formato (por ejemplo, anuncio cuadrado o vertical).
- Restricciones de copy, idioma y contenido.

El motor produciría variantes para **revisión y aprobación humanas**. Los artes aprobados pasarían a la campaña junto con su copy y la referencia de versión.

## Proveedores alternativos

La arquitectura debe usar un **adaptador intercambiable** que permita seleccionar **Gemini** u otros servicios compatibles, comparando sus costos, resultados y requisitos de uso. No conviene acoplar todo el producto a un único modelo.

## Proceso propuesto

```mermaid
flowchart LR
  A["Brief comercial"] --> B{"Proveedor elegido"}
  B --> C["OpenAI GPT Image · recomendado"]
  B --> D["Gemini / otro · alternativa"]
  C --> E["2–3 propuestas de artes"]
  D --> E
  E --> F["Vista previa y copy"]
  F --> G{"Revisión y aprobación humana"}
  G -->|Rechazo| A
  G -->|Aprobación| H["Campaña autorizada"]
  H --> I["Registro y análisis"]
```

## Importante sobre la demo y los costos

- **Hoy:** la demo utiliza plantillas editables e importación de imágenes, sin llamadas a APIs de imagen.
- **En producción:** el cliente podrá decidir si activa generación directa mediante GPT Image, Gemini u otra plataforma.
- **Costos:** los servicios de generación de imágenes pueden cobrar por consumo, independientemente del alojamiento y del desarrollo. Se cotizarán antes de activar.
- **Seguridad:** claves de API en backend, límites de uso, controles de contenido y revisión humana. No exponer claves en el navegador.
- **Publicidad:** publicación de anuncios solo con permisos de cuentas, políticas de plataformas y aprobación explícita.

[Volver al resumen](../README.md)
