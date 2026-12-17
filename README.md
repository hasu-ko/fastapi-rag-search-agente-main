# fastapi-rag-search-agent

API en FastAPI que busca en la web, extrae el contenido de las páginas relevantes y usa Gemini para armar una respuesta con fuentes citadas.

La idea es similar a un buscador tipo Tavily pero liviano y self-hosted: en vez de devolver solo enlaces, el modelo decide cuándo buscar (`buscar_web` sobre DuckDuckGo y varias instancias de SearXNG en paralelo), qué páginas descargar y limpiar a Markdown (`leer_pagina`), y con eso redacta la respuesta citando las URLs usadas. Si no encuentra respaldo suficiente en las fuentes, lo indica en lugar de inventar datos.

## Archivos principales

- [engine.py](engine.py): búsqueda en paralelo (DuckDuckGo + SearXNG) y scraping/limpieza de HTML a Markdown.
- [agent.py](agent.py): bucle del agente con Gemini usando *function calling*.
- [main.py](main.py): servidor FastAPI y endpoint de consulta.

## Requisitos e instalación

Necesitas Python 3.10+ y una API key de Gemini (puedes crear una en [Google AI Studio](https://aistudio.google.com/apikey)).

```bash
git clone https://github.com/hasu-ko/fastapi-rag-search-agent.git
cd fastapi-rag-search-agent
pip install -r requirements.txt
```

Copia la plantilla de entorno y agrega tu clave en `.env`:

```bash
cp .env.example .env
# En PowerShell: copy .env.example .env
```

Levanta el servidor local:

```bash
uvicorn main:app --reload
```

La documentación interactiva queda disponible en `http://localhost:8000/docs`.

## Uso

### `POST /api/search`

Recibe un JSON con la consulta y el modo de búsqueda:

```json
{
  "query": "¿Quién ganó el Balón de Oro 2024 y de qué equipo era?",
  "modo": "completo"
}
```

- `query` (`string`, obligatorio): pregunta o tema a buscar.
- `modo` (`"completo"` | `"rapido"`, opcional, por defecto `"completo"`):
  - `completo`: busca resultados y descarga las páginas para leerlas antes de responder.
  - `rapido`: trabaja solo con los snippets que devuelve el buscador.

Ejemplo de respuesta:

```json
{
  "query": "¿Quién ganó el Balón de Oro 2024 y de qué equipo era?",
  "respuesta": "Rodri Hernández ganó el Balón de Oro 2024 y jugaba en el Manchester City [Fuente 5].",
  "fuentes": [
    {
      "fuente": 5,
      "title": "Rodri gana el Balón de Oro",
      "url": "https://es.uefa.com/..."
    }
  ],
  "modo": "completo",
  "iteraciones": 2,
  "modelo": "gemini-2.5-flash"
}
```

Ejemplo con `curl`:

```bash
curl -X POST http://localhost:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query": "que es Wuthering Waves y quien lo desarrolla", "modo": "rapido"}'
```

## Variables de entorno

Se definen en `.env` (excluido en `.gitignore`):

| Variable | Por defecto | Descripción |
|---|---|---|
| `GEMINI_API_KEY` | — | Clave de la API de Gemini (obligatoria). |
| `MODEL` | `gemini-2.5-flash` | Modelo de Gemini a usar (ej. `gemini-2.5-pro`). |

## Consideraciones

- Cada consulta consume cuota de tu propia `GEMINI_API_KEY`.
- El modo `completo` demora más porque descarga y limpia páginas enteras; para respuestas más rápidas usa `rapido`.
- La calidad de las citas depende de lo que devuelvan DuckDuckGo y las instancias de SearXNG en ese momento.

## Licencia

MIT.
