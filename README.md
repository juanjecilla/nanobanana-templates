# nanobanana-templates

Plantillas de generación de imágenes para [Nano Banana Studio](../README.md).
Cada archivo `.yaml` dentro de `templates/` define una opción que aparece en
la galería de la web.

## Cómo lo usa la app

El servidor Go lee este repositorio en cada arranque (y cuando se pulsa
«Actualizar plantillas» o se llama a `POST /api/templates/refresh`), usando la
API de GitHub para listar `templates/*.yaml` y descargar cada archivo. No hace
falta compilar ni desplegar nada aquí: basta con hacer push a la rama
configurada (`main` por defecto) y refrescar la caché.

Configura en el servidor:

```
TEMPLATES_REPO_OWNER=tu-usuario-o-org
TEMPLATES_REPO_NAME=nanobanana-templates
TEMPLATES_REPO_BRANCH=main       # opcional, por defecto "main"
TEMPLATES_REPO_PATH=templates    # opcional, por defecto "templates"
GITHUB_TOKEN=...                 # opcional, solo si el repo es privado o para evitar rate limits
```

## Esquema de una plantilla

```yaml
id: watercolor-portrait        # obligatorio, único, sin espacios
name: Retrato en acuarela      # obligatorio, se muestra en la tarjeta
description: ...               # texto corto para la tarjeta
category: Retratos              # opcional, agrupa las plantillas en pestañas
model: googleai/gemini-2.5-flash-image   # opcional, por defecto gemini-2.5-flash-image
aspectRatio: "1:1"              # opcional: 1:1, 16:9, 9:16, 4:3, 3:4, 4:5, 5:4, 2:3, 3:2, 21:9...
imageSize: "1K"                 # opcional: 512, 1K, 2K, 4K (según el modelo)
preview: https://.../thumb.png  # opcional, imagen de portada en la tarjeta
prompt: |                       # obligatorio, plantilla Go text/template
  A watercolor portrait of {{.subject}}, {{.mood}} mood, fine art illustration.
variables:                      # inputs que rellenará el usuario en la web
  - name: subject                # debe coincidir con {{.subject}} en el prompt
    label: Sujeto
    type: textarea                # text | textarea | select | number
    required: true
    placeholder: "una mujer joven con el pelo rizado"
    help: Texto de ayuda opcional bajo el campo.
  - name: mood
    label: Estado de ánimo
    type: select
    default: sereno
    options: ["alegre", "melancólico", "misterioso", "sereno"]
```

Reglas:

- `id` y `prompt` son obligatorios; si falta alguno, la carga de plantillas
  falla explícitamente (se ve en el log del servidor) para detectar errores
  pronto.
- Las variables no definidas en `variables` pero usadas en `prompt` quedarán
  vacías (no rompen el render).
- `prompt` se ejecuta con `text/template` de Go: solo se soporta
  `{{.nombreVariable}}`, sin lógica adicional por ahora.

## Añadir una plantilla nueva

1. Crea `templates/mi-plantilla.yaml` siguiendo el esquema de arriba.
2. Si quieres una miniatura, súbela a `previews/mi-plantilla.png` y referencia
   la URL raw de GitHub en `preview`.
3. Haz commit y push a `main`.
4. En la web, pulsa «Actualizar plantillas» (o espera al TTL de caché de 5
   minutos).

## Plantillas incluidas de ejemplo

- `watercolor-portrait.yaml` — retrato estilo acuarela.
- `cyberpunk-city.yaml` — paisaje urbano cyberpunk.
- `product-mockup.yaml` — fotografía de producto de estudio.

Sustituye `OWNER/REPO` en el campo `preview` de cada archivo por tu propio
usuario/repo una vez lo publiques, o bórralo si no vas a subir miniaturas.
