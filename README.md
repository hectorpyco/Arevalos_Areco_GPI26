# Estadísticas Repositorio FCyT UNCA

Aplicación web para consultar y analizar la producción académica disponible en el repositorio institucional DSpace de la Facultad de Ciencias y Tecnologías (FCyT), Universidad Nacional de Caaguazú (UNCA).

## Propósito

El sistema transforma los metadatos bibliográficos del repositorio en herramientas para explorar la producción institucional. Permite consultar publicaciones y observar su distribución por año, carrera, autoría, colección y tipo de documento; explorar líneas de investigación y Objetivos de Desarrollo Sostenible (ODS); y revisar la completitud de los metadatos.

La fuente institucional es el [Repositorio DSpace de la FCyT](https://publicaciones.fctunca.edu.py/). La aplicación obtiene los registros mediante el protocolo OAI-PMH, normaliza sus metadatos y conserva una copia local para responder consultas y generar análisis.

## Origen académico y créditos

Este sistema fue desarrollado como proyecto final de la materia **Gestión de Proyectos Informáticos (GPI)**, en 2026, por estudiantes del quinto año de Ingeniería Informática de la FCyT–UNCA:

- **Wilson Javier Arévalos Peralta**
- **Jorge Ronaldo Areco Falcón**

El proyecto se mantiene mediante un fork académico por el docente de la materia, **Prof. Ing. Héctor Estigarribia**.

## Funcionalidades

- Panel general con indicadores y evolución temporal de publicaciones.
- Filtros por carrera, colección, tipo de documento, línea de investigación, ODS, autor, idioma y año.
- Análisis de autoría, temas, carreras y unidades académicas.
- Auditoría de calidad y campos faltantes en los metadatos.
- Catálogo con búsqueda y fichas de documentos, enlaces al repositorio y archivos disponibles.
- Sincronización manual del catálogo a través de OAI-PMH, con registro de resultados.
- Exportación de registros filtrados a Excel, CSV y JSON.

## Tecnologías

- Next.js 16 con React 19 y TypeScript.
- Tailwind CSS para estilos.
- Recharts para gráficos y Lucide para iconos.
- `fast-xml-parser` para procesar respuestas XML de OAI-PMH.
- `xlsx` para generar exportaciones de hojas de cálculo.

## Requisitos e instalación

Este es un proyecto JavaScript/TypeScript. Las dependencias y sus versiones se declaran en `package.json`, y `package-lock.json` mantiene el árbol resuelto para instalaciones reproducibles. Por ese motivo, no corresponde agregar un `requirements.txt`, que se usa habitualmente para dependencias de Python.

Instala una versión compatible de Node.js y npm, y luego ejecuta desde la carpeta del proyecto:

```bash
npm ci
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en el navegador.

## Comandos disponibles

```bash
npm run dev    # Inicia el servidor de desarrollo
npm run build  # Genera la compilación de producción
npm run start  # Inicia la compilación de producción
npm run lint   # Ejecuta ESLint
```

## Datos y sincronización

La base local inicial se encuentra en `src/data/repository-db.json`; el historial de sincronizaciones se guarda en `src/data/sync-logs.json`. También hay archivos de datos de apoyo en `src/data/`.

La sincronización consulta el endpoint OAI-PMH institucional definido en `src/services/oaiHarvester.ts`. Los registros cosechados se fusionan con la base local por identificador OAI y se guardan en esos archivos JSON. En el estado incluido en este repositorio, la copia contiene **247 registros** y su última sincronización registrada es del **27 de octubre de 2026**; el catálogo puede cambiar al volver a sincronizar.

La persistencia usa el sistema de archivos local del servidor. En despliegues donde el disco sea temporal o de solo lectura, los cambios de sincronización pueden no persistir; se requiere almacenamiento persistente o adaptar la capa de almacenamiento.

## API de la aplicación

Las rutas principales están implementadas en `src/app/api/`:

| Ruta | Uso |
| --- | --- |
| `GET /api/analytics` | Genera indicadores y análisis con filtros opcionales. |
| `GET /api/records` | Busca y pagina registros; acepta `id` para consultar un documento. |
| `POST /api/export` | Exporta los registros filtrados a Excel, CSV o JSON. |
| `GET /api/oai/sync` | Devuelve el estado y el historial reciente de sincronización. |
| `POST /api/oai/sync` | Ejecuta una cosecha OAI-PMH y actualiza la copia local. |
| `GET /api/dspace/search` | Busca en el servicio DSpace y usa el catálogo local de apoyo si la consulta remota falla. |
| `GET /api/dspace/stats` | Devuelve estadísticas del catálogo DSpace de apoyo. |

## Organización del código

- `src/app/`: páginas, metadatos globales y rutas API.
- `src/components/`: paneles, filtros, catálogo, fichas y modales.
- `src/services/`: cosecha OAI-PMH, almacenamiento local y cálculo analítico.
- `src/types/`: modelos TypeScript para registros OAI-PMH y objetos DSpace.
- `src/data/`: copia local, datos de apoyo e historial de sincronización.
- `public/`: logotipo institucional y recursos estáticos.
