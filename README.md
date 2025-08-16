# Documentación del Proyecto: Transfermarkt API

## 1. Introducción

Este proyecto es una API RESTful, construida con **FastAPI**, diseñada para extraer (hacer *scraping*) y exponer datos del sitio web de fútbol [Transfermarkt](https://www.transfermarkt.com/).

La API proporciona endpoints estructurados para obtener información detallada sobre clubes, jugadores y competiciones, como perfiles, valores de mercado, estadísticas, fichajes y más.

## 2. Estructura del Proyecto

El repositorio está organizado siguiendo una arquitectura limpia y modular que separa las responsabilidades en diferentes componentes.

```
/
├── app/                # Contiene todo el código fuente de la aplicación FastAPI.
│   ├── api/            # Define los endpoints de la API (routers).
│   │   └── endpoints/  # Endpoints específicos para cada recurso (clubes, jugadores...).
│   ├── schemas/        # Define los modelos de datos Pydantic para validación y serialización.
│   ├── services/       # Contiene la lógica de negocio (scraping y procesamiento de datos).
│   ├── utils/          # Funciones de utilidad (regex, parsing de HTML, etc.).
│   ├── main.py         # Punto de entrada de la aplicación FastAPI.
│   └── settings.py     # Configuración de la aplicación.
│
├── tests/              # Contiene los tests unitarios y de integración.
│   ├── clubs/          # Tests para los endpoints y servicios de clubes.
│   ├── competitions/   # Tests para los endpoints y servicios de competiciones.
│   └── players/        # Tests para los endpoints y servicios de jugadores.
│
├── .github/            # Ficheros de configuración para GitHub.
│   └── workflows/      # Workflows de Integración y Despliegue Continuo (CI/CD).
│       ├── check.yml   # Workflow para ejecutar tests y linters.
│       └── fly.yml     # Workflow para desplegar la aplicación en Fly.io.
│
└── venv/               # Directorio del entorno virtual de Python.
```

## 3. Instalación y Configuración

Para poder ejecutar este proyecto localmente, sigue estos pasos:

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/tu-usuario/transfermarkt-api.git
    cd transfermarkt-api
    ```

2.  **Crear y activar un entorno virtual:**
    Se recomienda usar un entorno virtual para aislar las dependencias del proyecto.
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
    *(En Windows, el comando de activación es `venv\Scripts\activate`)*

3.  **Instalar dependencias:**
    El proyecto usa `poetry` para la gestión de dependencias. Si no lo tienes, instálalo. Luego, instala las dependencias del proyecto:
    ```bash
    pip install poetry
    poetry install
    ```
    *Si no se usa Poetry, se debería generar un `requirements.txt` y usar `pip install -r requirements.txt`.*

## 4. Cómo Ejecutar la Aplicación

Una vez instaladas las dependencias, puedes iniciar el servidor de desarrollo con **Uvicorn**:

```bash
uvicorn app.main:app --reload
```

-   `app.main:app`: Le dice a Uvicorn dónde encontrar el objeto de la aplicación FastAPI.
-   `--reload`: Reinicia el servidor automáticamente cada vez que se detecta un cambio en el código.

La API estará disponible en `http://127.0.0.1:8000`.

### Documentación Interactiva de la API

FastAPI genera automáticamente una documentación interactiva. Puedes acceder a ella desde tu navegador en las siguientes URLs:

-   **Swagger UI**: `http://127.0.0.1:8000/docs`
-   **ReDoc**: `http://127.0.0.1:8000/redoc`

## 5. Endpoints de la API

La API está organizada por recursos. A continuación se describen las rutas base:

-   `/api/v1/clubs`: Endpoints relacionados con los clubes.
    -   Búsqueda de clubes.
    -   Obtener perfil de un club.
    -   Listar jugadores de un club.
-   `/api/v1/competitions`: Endpoints relacionados con las competiciones.
    -   Búsqueda de competiciones.
    -   Listar clubes de una competición.
-   `/api/v1/players`: Endpoints relacionados con los jugadores.
    -   Búsqueda de jugadores.
    -   Obtener perfil de un jugador.
    -   Historial de valor de mercado.
    -   Estadísticas, fichajes, lesiones y logros.

Para ver la lista completa de endpoints, sus parámetros y los esquemas de respuesta, consulta la [documentación interactiva](#documentación-interactiva-de-la-api).

## 6. Cómo Ejecutar las Pruebas

El proyecto utiliza **Pytest** para las pruebas. Para ejecutar toda la suite de tests, asegúrate de tener el entorno virtual activado y ejecuta:

```bash
pytest
```

Esto descubrirá y ejecutará automáticamente todos los ficheros de test dentro del directorio `tests/`.

## 7. Integración y Despliegue Continuo (CI/CD)

El proyecto está configurado con GitHub Actions para automatizar tareas de calidad y despliegue.

-   `check.yml`: Este workflow se activa en cada `push` o `pull request`. Ejecuta herramientas de formateo de código (`black`), linting (`ruff`) y la suite completa de `pytest` para asegurar que el código nuevo cumple con los estándares de calidad y no introduce regresiones.
-   `fly.yml`: Este workflow se utiliza para desplegar la aplicación en la plataforma [Fly.io](https://fly.io/). Generalmente se activa al hacer un `merge` a la rama principal (`main` o `master`).
