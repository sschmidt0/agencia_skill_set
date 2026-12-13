# Agencia Skill Set

Conjunto de *Agent Skills* para agencias inmobiliarias, pensado para usarse con Claude Code y, mediante una pequeña
app web, también sin él. Hoy incluye un skill: **`generador-descripciones-inmobiliarias`**, que redacta, mejora y
traduce anuncios de pisos, casas y locales comerciales en **español, catalán e inglés**.

El skill no contiene código ejecutable: son instrucciones, plantillas, vocabulario y ejemplos en Markdown que el
modelo carga para trabajar siempre con las mismas reglas. La app (`app/`) reutiliza esos mismos archivos, así que
hay una única fuente de verdad.

## Qué resuelve

Redactar anuncios inmobiliarios consistentes y correctos lleva tiempo, y es fácil cometer errores que importan:
omitir el certificado energético, inventar un dato, mezclar m² útiles y construidos o publicar la calle de una
vivienda. El skill convierte esas reglas en un flujo fijo:

1. Extrae los datos de la propiedad (aunque lleguen desordenados, como notas de una visita o una ficha del CRM).
2. Comprueba que están todos los datos obligatorios. Si falta alguno, **pregunta antes de redactar**.
3. Elige la plantilla según el tipo de propiedad y ajusta el tono según el segmento.
4. Redacta el anuncio (80–150 palabras por defecto) y lo calibra con ejemplos de referencia.
5. Si se pide catalán o inglés, usa terminología inmobiliaria propia de cada idioma, sin traducir literalmente.

## Reglas principales

**Datos obligatorios** (nunca se rellenan ni se suponen):

- Tipo de operación: venta, alquiler o traspaso. No se deduce del importe.
- Precio según la operación: precio total, renta mensual o importe del traspaso.
- Superficie, siempre indicando si son m² construidos o útiles. Si no se especifica, se trata como construidos y se
  avisa fuera del anuncio. Nunca se calcula una a partir de la otra.
- Ubicación: zona o barrio y localidad.
- Certificado de eficiencia energética (letra A–G y, si se tiene, kWh/m² año).
- En locales comerciales, además, el uso permitido o la licencia de actividad.

**Restricciones de redacción:**

- No se inventa ningún dato.
- Precio y certificado energético aparecen siempre de forma explícita en el texto.
- En viviendas no se publica la calle ni el número; en locales puede aparecer la calle, pero no el número.
- No se compara la propiedad con otras de la zona salvo que el usuario aporte esos datos.
- Sin superlativos sin respaldo, sin mayúsculas de énfasis y sin exclamaciones en exceso.
- Cada rasgo se menciona como máximo dos veces, y el cierre es una llamada a la acción sobria, sin urgencia ni
  disponibilidad inventadas.

## Estructura del repositorio

```
.
├── CLAUDE.md                     # Guía del repositorio para Claude Code
├── README.md
├── app/                          # Interfaz web (Streamlit)
│   ├── app.py                    # Interfaz
│   ├── skill_engine.py           # Carga el skill y llama a la API de Claude
│   ├── requirements.txt
│   ├── .env.example              # Plantilla para la clave de la API
│   └── .streamlit/config.toml    # Tema visual
└── .claude/skills/generador-descripciones-inmobiliarias/
    ├── SKILL.md                  # Definición y flujo de trabajo del skill
    ├── templates/
    │   ├── plantilla-piso.md              # Piso, ático, dúplex, estudio
    │   ├── plantilla-casa.md              # Casa independiente, adosada, pareada, chalet
    │   └── plantilla-local-comercial.md   # Venta, alquiler o traspaso de local
    ├── reference/
    │   ├── normativa-anuncios.md          # Campos obligatorios y criterios legales
    │   ├── tono-por-tipo-propiedad.md     # Familiar, lujo, inversión, alquiler para estudiantes
    │   └── vocabulario-inmobiliario-es-ca-en.md  # Terminología en tres idiomas
    ├── examples/
    │   └── descripciones-ejemplo.md       # Ejemplos para calibrar longitud y tono
    └── evals/
        └── evals.json                     # Casos de prueba del skill
```

## Uso con Claude Code

Abre el repositorio con Claude Code. Los skills de `.claude/skills/` se cargan automáticamente. Después basta con
pedir algo como:

> Redacta un anuncio de venta para este piso: 85 m² construidos en Gràcia, 3 habitaciones, 245.000 €, certificado E.

Si falta un dato obligatorio, el skill lo pregunta antes de redactar. También se puede pedir mejorar o traducir un
anuncio existente.

## Uso con la app web

La app permite que los agentes usen el skill sin Claude Code.

**Requisitos:** Python 3.10 o superior y una clave de la API de Anthropic.

```bash
cd app
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env        # y escribe la clave en ANTHROPIC_API_KEY=
.venv/bin/streamlit run app.py
```

La clave se lee de `app/.env` (ignorado por git) o de la variable de entorno `ANTHROPIC_API_KEY`, que tiene
prioridad. Si no hay ninguna, se puede introducir en la barra lateral.

**Qué ofrece:**

- **Desde notas:** se pegan las notas de la visita o la ficha del CRM tal cual. La app extrae los datos
  obligatorios, los muestra como lista de comprobación y, si falta alguno, ofrece un formulario solo con esos campos.
- **Mejorar o traducir:** se pega un anuncio existente y se mejora o se traduce al idioma elegido.
- **Ajustes por chat:** tras el resultado se pueden pedir cambios ("más corto", "otro titular").
- **Traducción a los otros idiomas** con un botón, guardando cada versión para no repetir llamadas.
- **Opciones en la barra lateral:** idioma, segmento o tono y longitud.

Más detalles en [`app/README.md`](app/README.md).

### Cómo funciona por dentro

`skill_engine.py` lee todos los `.md` del skill y los incluye en el prompt de sistema. Después llama a la API de
Claude pidiendo una respuesta JSON estructurada con cinco campos: `status` (`listing` o `needs_info`), `listing`,
`questions`, `notes` y `datos` (la lista de comprobación de datos obligatorios). El prompt de sistema se cachea para
abaratar las peticiones repetidas.

La lista `CAMPOS_DATOS` de `skill_engine.py` es lo único que se repite fuera del skill y debe mantenerse en
sincronía con `reference/normativa-anuncios.md`.

## Pruebas del skill

`evals/evals.json` contiene 12 casos de prueba en formato skill-creator que cubren, entre otros:

- Piso completo con tono estándar.
- Falta de certificado energético, de precio o de tipo de operación.
- Local sin uso permitido y traspaso sin renta.
- Superficie sin especificar.
- Tono de lujo sin superlativos.
- Salida en inglés (ático) y en catalán (casa).
- Alquiler para estudiantes.
- Vivienda con calle en los datos de entrada.

Si cambias reglas, plantillas o ejemplos, revisa que los casos de prueba sigan siendo coherentes con ellos.

## Cómo ampliar el repositorio

- **Nueva plantilla o segmento:** añade el archivo en `templates/` o `reference/` y enlázalo desde `SKILL.md`. La app
  lo recoge sola, porque carga todos los `.md` del skill.
- **Cambio en los datos obligatorios:** actualiza `reference/normativa-anuncios.md`, `SKILL.md`, `CAMPOS_DATOS` en
  `app/skill_engine.py` y los casos de `evals.json`.
- **Nuevo skill:** crea `.claude/skills/<nombre>/` con su `SKILL.md`.

## Aviso

Las reglas de `normativa-anuncios.md` resumen criterios habituales en España, como el certificado energético
regulado por el RD 390/2021, y los criterios propios del skill. No son asesoramiento jurídico. Cada agencia debe
verificar los requisitos que le apliquen antes de publicar.

## Estado

Proyecto en desarrollo. El skill de descripciones y la app están operativos; el repositorio está pensado para
incorporar más skills para agencias inmobiliarias.
