# Sprint 0 — Odoo Smart Data Importer (`par-0`)

> **Proyecto Integrador 2** · Entrega Sprint 0 · Definición del producto
> **Equipo:** <!-- TODO: nombre del equipo -->
> **Repositorio:** <!-- TODO: https://github.com/ORG/smart_data_importer -->
> **Tablero (GitHub Projects):** <!-- TODO: link -->
> **Fecha de entrega:** <!-- TODO: dd/mm/aaaa -->

---

## Índice

1. [Repositorios, Wiki, Acuerdos y Ceremonias](#1-repositorios-wiki-acuerdos-y-ceremonias)
2. [Definición del Producto](#2-definición-del-producto)
   - [2.1 Generalidades del Proyecto](#21-generalidades-del-proyecto)
   - [2.2 Determinación de necesidades](#22-determinación-de-necesidades)
   - [2.3 User Story Mapping y Backlog](#23-user-story-mapping-y-backlog-del-producto)
3. [Diseño de la Arquitectura](#3-diseño-de-la-arquitectura)
4. [Diseño de Interfaces (Mockups)](#4-diseño-de-interfaces-mockups)
5. [Sustentación](#5-sustentación)
6. [Checklist de la entrega](#6-checklist-de-la-entrega)

---

# 1. Repositorios, Wiki, Acuerdos y Ceremonias

## 1.1 Repositorios

| Recurso | URL | Descripción |
|---|---|---|
| Repositorio de código | <!-- TODO --> | Módulo Odoo 19 `smart_data_importer` |
| Wiki | <!-- TODO --> | Documentación del proyecto (esta wiki) |
| Tablero de gestión | <!-- TODO --> | GitHub Projects: backlog, sprints y tareas |
| Carpeta de evidencias | <!-- TODO --> | Actas, grabaciones y fotos de ceremonias |
| Prototipo (Figma) | <!-- TODO --> | Mockup interactivo |
| Story Mapping (Miro/Canva) | <!-- TODO --> | Mapa de historias de usuario |

### Estructura de ramas (Git Flow simplificado)

| Rama | Propósito |
|---|---|
| `main` | Código estable y desplegable. Protegida, solo vía Pull Request. |
| `develop` | Integración continua de features del sprint. |
| `feature/<issue>-<slug>` | Una rama por historia de usuario. |
| `fix/<issue>-<slug>` | Corrección de defectos. |
| `docs/<slug>` | Cambios de documentación y wiki. |

### Convención de commits (Conventional Commits)

```text
<tipo>(<alcance>): <descripción corta en imperativo>

tipos: feat | fix | docs | refactor | test | chore
ejemplo: feat(mapper): agregar fuzzy matching con Levenshtein
```

### Definition of Done (DoD)

Una historia se considera terminada cuando:

1. El código está en `develop` mediante Pull Request aprobado por al menos 1 revisor.
2. Cumple todos los criterios de aceptación de la historia.
3. Tiene pruebas unitarias que pasan en CI (GitHub Actions).
4. No introduce advertencias del linter (`pylint-odoo` / `ruff`).
5. La documentación asociada está actualizada en la wiki.
6. Fue demostrada y aceptada en la Sprint Review.

### Definition of Ready (DoR)

Una historia entra al sprint cuando: tiene descripción en formato "Como… quiero… para…", criterios de aceptación, estimación en puntos, responsable asignado y dependencias identificadas.

## 1.2 Acuerdos con el cliente / Product Owner

**Cliente / Product Owner:** <!-- TODO: nombre, empresa, cargo, correo -->

### Acta de acuerdos

| # | Acuerdo | Responsable | Estado |
|---|---|---|---|
| A1 | El alcance del MVP se limita a la importación de **contactos** (`res.partner`). Otros modelos quedan fuera del Sprint 0–4. | Equipo + PO | Aceptado |
| A2 | El cliente entrega al menos **3 archivos reales anonimizados** (Excel/CSV) como base de pruebas. | PO | <!-- TODO --> |
| A3 | Reuniones de seguimiento con el PO cada <!-- TODO: p. ej. 2 semanas --> los <!-- TODO: día y hora -->. | Equipo | Aceptado |
| A4 | El sistema **nunca** escribe en producción sin confirmación humana explícita (human-in-the-loop). | Equipo | Aceptado |
| A5 | Los datos de clientes usados en pruebas serán anonimizados; no se envían datos personales reales al proveedor LLM. | Equipo | Aceptado |
| A6 | Canal de comunicación oficial: <!-- TODO: Teams / Slack / correo -->. Tiempo de respuesta esperado: 24 h hábiles. | Ambos | Aceptado |
| A7 | La aceptación de cada entregable se registra por escrito en esta wiki con fecha y firma digital del PO. | PO | Aceptado |

> **Evidencia:** <!-- TODO: link al acta firmada / grabación de la reunión de acuerdos -->

## 1.3 Evidencias de las ceremonias

| Ceremonia | Fecha | Duración | Participantes | Evidencia |
|---|---|---|---|---|
| Kickoff / Reunión con el cliente | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: link --> |
| Sprint 0 Planning | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: link --> |
| Daily Scrum (registro consolidado) | <!-- TODO --> | 15 min | Equipo | <!-- TODO: link --> |
| Taller de elicitación de requisitos | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: link --> |
| Sesión de Story Mapping | <!-- TODO --> | <!-- TODO --> | Equipo | <!-- TODO: link --> |
| Sprint 0 Review (con el cliente) | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: link --> |
| Sprint 0 Retrospective | <!-- TODO --> | <!-- TODO --> | Equipo | <!-- TODO: link --> |

### Retrospectiva del Sprint 0

| Qué funcionó bien | Qué mejorar | Acciones para el Sprint 1 |
|---|---|---|
| <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

---

# 2. Definición del Producto

## 2.1 Generalidades del Proyecto

### Descripción del problema

La **homologación de datos de clientes** es hoy un trabajo manual. Cuando una empresa migra a Odoo o recibe bases de datos de terceros (distribuidores, ferias, cámaras de comercio, sistemas heredados), cada archivo llega con encabezados distintos: `NIT`, `Nit Cliente`, `Identificación`, `Doc.` o `RUT` significan lo mismo, pero Odoo espera el campo `vat`. Un analista debe abrir el archivo, interpretar columna por columna, renombrarlas a mano y ejecutar el importador nativo, que falla ante la primera inconsistencia y obliga a repetir el ciclo.

El problema tiene tres consecuencias medibles:

| Síntoma | Impacto |
|---|---|
| Tiempo de homologación manual por archivo | <!-- TODO: medir con el cliente, p. ej. 3–8 h --> |
| Tasa de registros rechazados por el importador nativo | <!-- TODO: medir --> |
| Duplicados generados por falta de normalización | <!-- TODO: medir --> |

> **Obligatorio para la sustentación:** reemplazar los TODO anteriores con cifras reales tomadas del cliente y complementarlas con estadísticas de industria sobre costo de la mala calidad de datos. Cite la fuente.

### Solución de software propuesta

**Odoo Smart Data Importer** es un módulo nativo de Odoo 19 que convierte un archivo crudo (Excel/CSV) en registros limpios de Odoo mediante un pipeline ETL asistido por IA, con el humano siempre en el ciclo de decisión.

El motor de mapeo trabaja en cascada de tres niveles, de más barato y determinista a más costoso e inteligente:

1. **Mapeo Hash (determinista):** diccionario de sinónimos conocidos, resolución en tiempo constante. `"NIT" → vat`.
2. **Fuzzy Matching:** distancia de Levenshtein sobre los encabezados para absorber errores de sintaxis, tildes y mayúsculas. `"direcion" → street`.
3. **Agente LLM (análisis semántico):** solo para las columnas que sobrevivieron a los dos filtros anteriores. Se le envía el nombre de la columna y una muestra de valores reales, junto con los campos de Odoo **aún no asignados**, para que infiera la correspondencia y devuelva una justificación.

Nada de esto es una caja negra: la interfaz muestra el dato original frente al dato mapeado, el nivel que tomó la decisión y su nivel de confianza, y permite corregir antes de persistir. Para volúmenes grandes, el procesamiento se fragmenta en *chunks* encolados y el usuario sigue el avance en un panel de monitoreo en tiempo real.

### Personas y roles del proyecto

<!-- TODO: completar la tabla. Las fotos se suben a la carpeta de evidencias del repo y se enlazan aquí. -->

| Foto | Nombre completo | Correo institucional | Rol | Responsabilidades |
|---|---|---|---|---|
| <img src="URL" width="70"/> | Samuel Echeverri | <!-- TODO --> | Scrum Master | Facilita las ceremonias, remueve impedimentos, custodia las evidencias y es el interlocutor con el cliente |
| <img src="URL" width="70"/> | Victor Infante | <!-- TODO --> | Arquitectura | Diseño de la arquitectura, decisiones técnicas, modelado del dominio y definición de componentes |
| <img src="URL" width="70"/> | Adyuer de Jesús Ojeda | <!-- TODO --> | Desarrollo Backend | Pipeline ETL, modelos de Odoo, motor de mapeo, colas y persistencia |
| <img src="URL" width="70"/> | Sara Vásquez | <!-- TODO --> | Desarrollo Frontend | Componentes OWL: dashboard human-in-the-loop y Control Tower |
| <img src="URL" width="70"/> | Tomás Gañán | <!-- TODO --> | UX / Diseño de interfaces | Investigación con usuarios, prototipo interactivo, guía de estilo y pruebas de usabilidad |
| <img src="URL" width="70"/> | Samuel Serpa | <!-- TODO --> | Testing / QA | Estrategia de pruebas, casos de prueba, datasets de validación y control de calidad |

**Cliente / Product Owner externo:** <!-- TODO: nombre, empresa, cargo, correo -->

### Público objetivo y contexto

#### Tipos de usuario

| Usuario | Perfil | Necesidad principal | Frecuencia de uso |
|---|---|---|---|
| **Analista de datos / Auxiliar administrativo** | Usuario funcional, domina Excel, no programa. Es quien hoy hace la homologación a mano. | Cargar un archivo y validar el mapeo sin depender de TI. | Diaria / semanal |
| **Consultor de implementación Odoo** | Perfil técnico-funcional, migra clientes hacia Odoo. | Reutilizar plantillas de mapeo entre clientes y cargar volúmenes altos. | Por proyecto |
| **Administrador de Odoo / TI** | Perfil técnico. | Configurar credenciales del LLM, permisos, colas y monitorear cargas. | Ocasional |
| **Gerente comercial / Dueño del dato** | No opera el sistema, consume el resultado. | Confiar en que la base de clientes quedó limpia y sin duplicados. | Consulta |

#### Sistemas que interactúan

| Sistema | Tipo | Rol en la solución |
|---|---|---|
| Odoo 19 (ORM + `res.partner`) | Software | Sistema anfitrión y destino de los datos |
| PostgreSQL | Software | Persistencia, `savepoints` por lote |
| `queue_job` (OCA) | Software | Motor de colas para procesamiento asíncrono |
| Odoo Bus / WebSockets | Software | Notificación de progreso en tiempo real |
| Proveedor LLM (API) | Servicio externo | Inferencia semántica de columnas ambiguas |
| Archivos Excel / CSV | Fuente de datos | Entrada del pipeline |
| Navegador del usuario | Hardware/Software | Cliente de la interfaz OWL |
| Servidor de aplicación (workers) | Hardware | Ejecuta los jobs de procesamiento |

#### Diagrama de contexto

```mermaid
graph LR
    A[" Analista de datos"] -->|Sube archivo y valida mapeo| S
    B[" Consultor Odoo"] -->|Gestiona plantillas| S
    C[" Administrador TI"] -->|Configura y monitorea| S
    S["Odoo Smart Data Importer<br/>(módulo Odoo 19)"]
    S -->|Crea/actualiza registros| D[("Odoo ERP<br/>res.partner / PostgreSQL")]
    S -->|Encola chunks| Q["queue_job Workers"]
    Q --> S
    S -->|Columnas ambiguas + muestra| L[" API LLM externa"]
    L -->|Campo sugerido + confianza| S
    S -->|Progreso en tiempo real| W(["Odoo Bus / WebSockets"])
    W --> A
    F[" Excel / CSV"] --> A
    S -->|Reporte de errores| A
```

### Descripción del proceso de interacción

#### Analista de datos — flujo principal

```mermaid
flowchart TD
    I([Inicio]) --> U[Sube archivo Excel/CSV]
    U --> P[Sistema detecta encabezados y crea import.session]
    P --> M{Motor de mapeo en cascada}
    M -->|Coincidencia exacta| H[Nivel 1: Hash determinista]
    M -->|Coincidencia aproximada| FZ[Nivel 2: Fuzzy / Levenshtein]
    M -->|Sin coincidencia| LL[Nivel 3: Agente LLM]
    H --> R[Propuesta de mapeo con confianza]
    FZ --> R
    LL --> R
    R --> V[/Dashboard Human-in-the-loop:<br/>original vs. mapeado/]
    V --> D{¿El mapeo es correcto?}
    D -->|No| E[Corrige la asignación manualmente]
    E --> V
    D -->|Sí| G[Confirma y ejecuta la carga]
    G --> CH[Fragmentación en chunks y encolado]
    CH --> MO[Control Tower: progreso, ETA, tasa]
    MO --> RES{¿Hubo filas fallidas?}
    RES -->|Sí| FIX[Descarga reporte de errores y corrige]
    FIX --> U
    RES -->|No| OK([Datos cargados en Odoo])
```

#### Otros usuarios

| Usuario | Interacción |
|---|---|
| **Consultor Odoo** | Ejecuta el flujo principal y además guarda el mapeo validado como `import.template` reutilizable; en la siguiente carga del mismo origen el sistema aplica la plantilla y el mapeo es inmediato. |
| **Administrador TI** | Entra a *Ajustes → Smart Importer*: registra la API key del LLM, define el tamaño de chunk y los reintentos, asigna grupos de seguridad y revisa el histórico de sesiones. No sube archivos. |
| **Gerente comercial** | No opera el módulo. Consume el resultado en la vista estándar de Contactos de Odoo y recibe el reporte de calidad de la carga. |

### Glosario de términos

| Término | Definición |
|---|---|
| **Homologación de datos** | Proceso de hacer corresponder los campos de una fuente externa con los campos del sistema destino. |
| **Mapeo (mapping)** | Asociación explícita entre una columna del archivo de origen y un campo técnico de Odoo. |
| **`res.partner`** | Modelo de Odoo que almacena contactos: clientes, proveedores y personas de contacto. |
| **`vat`** | Campo de Odoo para el número de identificación fiscal (NIT/RUT/CIF según el país). |
| **ETL** | *Extract, Transform, Load*: extraer datos del origen, transformarlos y cargarlos en el destino. |
| **Distancia de Levenshtein** | Número mínimo de ediciones de un carácter (inserción, borrado, sustitución) para convertir una cadena en otra. Base del *fuzzy matching*. |
| **Fuzzy Matching** | Emparejamiento aproximado de textos que tolera erratas, tildes y variaciones de formato. |
| **LLM** | *Large Language Model*. Modelo de lenguaje usado aquí para inferir el significado semántico de una columna. |
| **Human-in-the-loop (HITL)** | Patrón en el que la IA propone y una persona valida antes de que la decisión tenga efecto. |
| **Chunk** | Bloque de N registros en el que se fragmenta un archivo grande para procesarlo en paralelo. |
| **Job / Worker** | Tarea en segundo plano y el proceso que la ejecuta, fuera del hilo HTTP. |
| **`queue_job`** | Módulo OCA que provee el motor de colas de trabajos asíncronos en Odoo. |
| **Odoo Bus** | Canal de notificaciones en tiempo real de Odoo, sobre WebSockets. |
| **OWL** | *Odoo Web Library*, el framework de componentes JavaScript del frontend de Odoo. |
| **Savepoint** | Punto de restauración parcial dentro de una transacción de PostgreSQL; permite descartar un registro fallido sin perder el lote. |
| **Payload** | Estructura de datos ya limpia y normalizada, lista para ser escrita en Odoo. |
| **Deduplicación** | Detección y unificación de registros que representan a la misma entidad real. |
| **ETA** | *Estimated Time of Arrival*: tiempo estimado restante para terminar la carga. |
| **Confianza (score)** | Valor 0–1 que indica qué tan seguro está el motor de una asignación propuesta. |
| **Plantilla de importación** | Mapeo validado y guardado, reutilizable en cargas futuras del mismo origen. |
| **MVP** | *Minimum Viable Product*: versión mínima que entrega valor y permite validar la hipótesis. |

## 2.2 Determinación de necesidades

### Requisitos funcionales

#### Proceso de elicitación

| Técnica | Fecha | Participantes | Duración | Evidencia |
|---|---|---|---|---|
| **Entrevista semiestructurada** con el analista que hoy hace la homologación | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: grabación + transcripción --> |
| **Observación directa** del proceso manual actual (*job shadowing*) | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: notas + video --> |
| **Análisis de documentos**: 3 archivos reales de clientes y el log de errores del importador nativo | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: archivos anonimizados --> |
| **Taller de Story Mapping** con el PO | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: tablero Miro + fotos --> |
| **Benchmarking** de soluciones existentes en el mercado | <!-- TODO --> | Equipo | <!-- TODO --> | Ver [análisis de la competencia](#análisis-de-la-competencia) |

> Guion de la entrevista, transcripciones y actas: <!-- TODO: link a la carpeta de evidencias -->

#### Catálogo de requisitos funcionales

| ID | Requisito | Prioridad (MoSCoW) | Épica |
|---|---|---|---|
| RF-01 | El sistema debe permitir cargar archivos `.xlsx`, `.xls` y `.csv` desde la interfaz de Odoo. | Must | Ingesta |
| RF-02 | El sistema debe detectar automáticamente la fila de encabezados, el delimitador y la codificación del archivo. | Must | Ingesta |
| RF-03 | El sistema debe previsualizar las primeras N filas antes de procesar. | Should | Ingesta |
| RF-04 | El sistema debe mapear las columnas mediante diccionario determinista de sinónimos. | Must | Motor de mapeo |
| RF-05 | El sistema debe aplicar *fuzzy matching* (Levenshtein) a los encabezados que no tuvieron coincidencia exacta. | Must | Motor de mapeo |
| RF-06 | El sistema debe consultar un agente LLM para las columnas ambiguas, enviando el nombre de la columna y una muestra de valores, restringido a los campos de Odoo aún no asignados. | Must | Motor de mapeo |
| RF-07 | El sistema debe mostrar, por cada columna, el nivel que resolvió el mapeo y su nivel de confianza. | Must | Transparencia |
| RF-08 | El usuario debe poder corregir manualmente cualquier asignación antes de confirmar. | Must | Human-in-the-loop |
| RF-09 | El usuario debe poder marcar una columna como "ignorar". | Must | Human-in-the-loop |
| RF-10 | El sistema debe mostrar lado a lado el dato original y el dato transformado. | Must | Human-in-the-loop |
| RF-11 | El sistema debe normalizar y validar formatos: correo, teléfono, NIT/documento, país y mayúsculas/minúsculas. | Must | Limpieza |
| RF-12 | El sistema debe detectar registros duplicados dentro del archivo y contra los datos ya existentes en Odoo. | Must | Limpieza |
| RF-13 | El usuario debe poder elegir la política ante duplicados: omitir, actualizar o crear de todos modos. | Should | Limpieza |
| RF-14 | El sistema debe fragmentar archivos grandes en *chunks* y procesarlos como *jobs* asíncronos. | Must | Escalabilidad |
| RF-15 | El sistema debe publicar el progreso en tiempo real vía Odoo Bus, sin *polling*. | Must | Monitoreo |
| RF-16 | El *Control Tower* debe mostrar sesiones activas, encoladas y finalizadas, con barra de progreso, tasa de registros/segundo y ETA. | Must | Monitoreo |
| RF-17 | El usuario debe poder pausar, reanudar o cancelar una carga en curso. | Should | Monitoreo |
| RF-18 | El sistema debe aislar los errores por registro: las filas válidas de un chunk se guardan aunque otras fallen. | Must | Robustez |
| RF-19 | El sistema debe reintentar automáticamente los jobs que fallen por causas transitorias (red, bloqueo de BD, límite del LLM). | Should | Robustez |
| RF-20 | El sistema debe generar un reporte descargable de filas fallidas con el motivo del error. | Must | Robustez |
| RF-21 | El usuario debe poder guardar un mapeo validado como plantilla reutilizable. | Should | Plantillas |
| RF-22 | El sistema debe aplicar automáticamente una plantilla existente cuando reconozca la misma estructura de encabezados. | Should | Plantillas |
| RF-23 | El sistema debe registrar la trazabilidad de cada sesión: quién, cuándo, qué archivo, qué mapeo y qué resultado. | Must | Auditoría |
| RF-24 | El administrador debe poder configurar el proveedor LLM, la API key y el tamaño de chunk. | Must | Configuración |
| RF-25 | El sistema debe restringir el acceso mediante grupos de seguridad de Odoo y reglas `ir.model.access`. | Must | Seguridad |
| RF-26 | El sistema debe permitir simular la carga (*dry run*) sin escribir en la base de datos. | Could | Human-in-the-loop |

### Análisis de la competencia

| Solución | Empresa | Costo aproximado | Descripción | Nuestro factor diferencial |
|---|---|---|---|---|
| **Importador nativo de Odoo** (`base_import`) | Odoo S.A. | Incluido en la licencia de Odoo | Permite subir CSV/Excel y mapear columnas manualmente contra campos de Odoo. Recuerda mapeos previos por nombre exacto de columna. | No infiere nada: el usuario asigna cada columna a mano. No limpia ni normaliza datos, no deduplica y es síncrono (bloquea la interfaz y falla en volúmenes altos). Nosotros automatizamos el mapeo con IA en cascada, limpiamos los datos y procesamos en colas. |
| **Flatfile** | Flatfile, Inc. | SaaS por suscripción, con plan de entrada y precios por volumen <!-- TODO: verificar cifra actual en flatfile.com/pricing --> | Plataforma de onboarding de datos que se embebe en aplicaciones; ofrece mapeo asistido, validación y limpieza. | Es un producto externo y genérico que hay que integrar y pagar aparte; los datos salen del ERP hacia un tercero. Nuestra solución vive **dentro** de Odoo, conoce el esquema real de `res.partner` y no exige salir del ERP ni pagar una suscripción adicional. |
| **OneSchema** | OneSchema, Inc. | SaaS por suscripción <!-- TODO: verificar cifra actual --> | Importador de CSV embebible con validaciones configurables y mapeo automático de columnas. | Igual que el anterior: orientado a desarrolladores de producto, requiere integración vía API y no es consciente del modelo de datos de Odoo. Nosotros ofrecemos human-in-the-loop nativo, plantillas por cliente y monitoreo de colas en la misma UI de Odoo. |
| **Talend Data Preparation / Alteryx Designer** | Qlik (Talend) / Alteryx, Inc. | Licencia empresarial de alto costo <!-- TODO: verificar --> | Suites ETL profesionales con capacidades muy amplias de perfilado, limpieza y transformación de datos. | Potentes pero pesadas: exigen perfil especialista, licencia costosa e infraestructura propia, y siguen requiriendo construir el flujo hacia Odoo. Nuestra propuesta es de un solo clic para un usuario funcional, acotada a un caso de uso concreto. |

> **Antes de sustentar:** verificar los precios en las páginas oficiales y citar la fuente con fecha de consulta. Los precios de SaaS cambian con frecuencia.

**Síntesis de la ventaja competitiva:** somos el único de los cuatro que combina *(a)* residencia nativa dentro de Odoo, *(b)* mapeo automático en cascada determinista → fuzzy → LLM con explicación visible, *(c)* validación humana obligatoria antes de escribir y *(d)* procesamiento asíncrono con monitoreo en tiempo real, sin costo de suscripción adicional.

## 2.3 User Story Mapping y Backlog del Producto

### Story Mapping

**Tablero:** <!-- TODO: link a Miro/Canva (con permiso de lectura público) -->

```mermaid
graph LR
    subgraph Actividades[" Columna vertebral (actividades del usuario)"]
        A1[1. Preparar<br/>la carga] --> A2[2. Revisar<br/>el mapeo] --> A3[3. Limpiar y<br/>validar datos] --> A4[4. Ejecutar<br/>la carga] --> A5[5. Auditar y<br/>reutilizar]
    end
```

| Actividad | Release 1 — MVP | Release 2 | Release 3 |
|---|---|---|---|
| **1. Preparar la carga** | Subir XLSX/CSV · Detectar encabezados · Previsualizar | Validar tamaño y formato · Multi-hoja | Conexión directa a fuentes externas |
| **2. Revisar el mapeo** | Mapeo hash · Fuzzy · LLM · Ver confianza y origen · Editar/ignorar columna | Sugerencias múltiples por columna | Aprendizaje a partir de correcciones previas |
| **3. Limpiar y validar** | Normalizar correo/teléfono/documento · Detectar duplicados en archivo | Deduplicar contra Odoo · Política de duplicados | Reglas de limpieza personalizables por usuario |
| **4. Ejecutar la carga** | Chunking + colas · Progreso en tiempo real · Aislamiento de errores · Reporte de fallos | Pausar/reanudar/cancelar · Reintentos automáticos | Rollback completo de sesión |
| **5. Auditar y reutilizar** | Historial de sesiones | Guardar y aplicar plantillas | Métricas de calidad de datos e informes |

### Backlog del Producto

**Link al backlog en la herramienta de gestión:** <!-- TODO: link a GitHub Projects -->

**Escala de estimación:** puntos de historia, secuencia de Fibonacci (1, 2, 3, 5, 8, 13).

| ID | Épica | Historia de usuario | Prioridad | Estimación |
|---|---|---|---|---|
| HU-01 | E1. Ingesta | Como analista, quiero subir un archivo Excel o CSV desde Odoo para iniciar una importación sin salir del ERP. | Must | 3 |
| HU-02 | E1. Ingesta | Como analista, quiero que el sistema detecte automáticamente los encabezados, el delimitador y la codificación para no configurarlos a mano. | Must | 5 |
| HU-03 | E1. Ingesta | Como analista, quiero previsualizar las primeras filas del archivo para confirmar que subí el archivo correcto. | Should | 2 |
| HU-04 | E2. Motor de mapeo | Como analista, quiero que las columnas obvias se mapeen solas mediante un diccionario de sinónimos para ahorrar trabajo repetitivo. | Must | 5 |
| HU-05 | E2. Motor de mapeo | Como analista, quiero que el sistema tolere erratas y tildes en los encabezados mediante coincidencia aproximada para no fallar por un typo. | Must | 5 |
| HU-06 | E2. Motor de mapeo | Como analista, quiero que un agente de IA proponga el campo correcto para las columnas ambiguas, analizando una muestra de datos reales. | Must | 13 |
| HU-07 | E2. Motor de mapeo | Como administrador, quiero configurar el proveedor y la API key del LLM para controlar el costo y la privacidad. | Must | 3 |
| HU-08 | E3. Human-in-the-loop | Como analista, quiero ver el dato original junto al dato mapeado para verificar la transformación antes de aceptarla. | Must | 8 |
| HU-09 | E3. Human-in-the-loop | Como analista, quiero corregir manualmente cualquier asignación propuesta para conservar el control de la decisión. | Must | 5 |
| HU-10 | E3. Human-in-the-loop | Como analista, quiero ver el nivel de confianza y qué motor decidió cada mapeo para saber dónde poner mi atención. | Must | 3 |
| HU-11 | E3. Human-in-the-loop | Como analista, quiero marcar columnas como "ignorar" para descartar información que no me interesa cargar. | Must | 2 |
| HU-12 | E3. Human-in-the-loop | Como analista, quiero ejecutar una simulación sin escribir en la base de datos para comprobar el resultado sin riesgo. | Could | 5 |
| HU-13 | E4. Limpieza | Como analista, quiero que correos, teléfonos y documentos se normalicen automáticamente para cumplir el estándar de la empresa. | Must | 8 |
| HU-14 | E4. Limpieza | Como analista, quiero que el sistema detecte duplicados dentro del archivo para no crear registros repetidos. | Must | 5 |
| HU-15 | E4. Limpieza | Como analista, quiero que el sistema detecte coincidencias con contactos ya existentes en Odoo para decidir si actualizo o creo. | Must | 8 |
| HU-16 | E4. Limpieza | Como analista, quiero elegir la política ante duplicados (omitir, actualizar, crear) para adaptarme a cada caso. | Should | 3 |
| HU-17 | E5. Escalabilidad | Como analista, quiero que los archivos grandes se procesen en segundo plano para seguir usando Odoo mientras tanto. | Must | 13 |
| HU-18 | E5. Escalabilidad | Como sistema, quiero fragmentar el archivo en chunks y encolarlos para paralelizar el procesamiento. | Must | 8 |
| HU-19 | E6. Monitoreo | Como analista, quiero ver el progreso de mi carga en tiempo real, sin refrescar la página, para saber cuánto falta. | Must | 8 |
| HU-20 | E6. Monitoreo | Como analista, quiero ver la tasa de procesamiento y el tiempo estimado de finalización para planear mi trabajo. | Should | 5 |
| HU-21 | E6. Monitoreo | Como administrador, quiero pausar, reanudar o cancelar una carga en curso para liberar recursos del servidor. | Should | 8 |
| HU-22 | E7. Robustez | Como analista, quiero que las filas válidas se guarden aunque otras fallen para no perder todo el trabajo por un error. | Must | 8 |
| HU-23 | E7. Robustez | Como analista, quiero descargar un reporte de las filas fallidas con el motivo del error para corregirlas y reintentar. | Must | 5 |
| HU-24 | E7. Robustez | Como sistema, quiero reintentar automáticamente los jobs que fallan por causas transitorias para no obligar al usuario a repetir la carga. | Should | 5 |
| HU-25 | E8. Plantillas | Como consultor, quiero guardar un mapeo validado como plantilla para reutilizarlo en cargas futuras del mismo origen. | Should | 5 |
| HU-26 | E8. Plantillas | Como consultor, quiero que el sistema reconozca la estructura de un archivo y aplique la plantilla adecuada automáticamente. | Should | 8 |
| HU-27 | E9. Auditoría y seguridad | Como administrador, quiero consultar el historial de sesiones de importación para auditar quién cargó qué y cuándo. | Must | 5 |
| HU-28 | E9. Auditoría y seguridad | Como administrador, quiero restringir el acceso al módulo por grupos de seguridad para proteger los datos de clientes. | Must | 3 |

**Resumen:** 28 historias de usuario agrupadas en 9 épicas.

### Sprint 1 Planning

**Objetivo del Sprint 1:** *"Un usuario puede subir un archivo, ver los encabezados detectados y obtener un pre-mapeo determinista y aproximado sobre `res.partner`, dentro de Odoo."*

**Capacidad del equipo:** <!-- TODO: 6 personas × N h/semana × 2 semanas --> · **Compromiso:** 21 puntos.

| # | Historia | Estimación | Responsable |
|---|---|---|---|
| HU-01 | Subir archivo Excel/CSV desde Odoo | 3 | Adyuer Ojeda |
| HU-02 | Detección automática de encabezados, delimitador y codificación | 5 | Adyuer Ojeda |
| HU-03 | Previsualización de las primeras filas | 2 | Sara Vásquez |
| HU-04 | Mapeo determinista por diccionario de sinónimos | 5 | Victor Infante |
| HU-05 | Fuzzy matching con distancia de Levenshtein | 5 | Victor Infante |
| HU-28 | Grupos de seguridad y `ir.model.access` | 3 | Samuel Echeverri |
| | **Total** | **23** | |

---

#### HU-01 — Subir archivo Excel/CSV desde Odoo

> **Como** analista de datos, **quiero** subir un archivo `.xlsx`, `.xls` o `.csv` desde una vista de Odoo, **para** iniciar una importación sin salir del ERP.

**Tareas**

- [ ] Crear el esqueleto del módulo `smart_data_importer` (`__manifest__.py`, `__init__.py`).
- [ ] Definir el modelo `import.session` con los campos `file`, `filename`, `state`, `user_id`, `create_date`.
- [ ] Crear la vista formulario y la acción de menú *Importador Inteligente*.
- [ ] Validar la extensión y el tamaño máximo del archivo.
- [ ] Almacenar el binario y registrar el `ir.attachment`.
- [ ] Pruebas unitarias del modelo (apoyo de QA: Samuel Serpa).

**Criterios de aceptación**

- **Dado** que estoy autenticado con permiso de importación, **cuando** entro al menú *Importador Inteligente* y selecciono un archivo `.xlsx`, **entonces** el sistema crea una `import.session` en estado `borrador` y muestra el nombre del archivo.
- **Dado** que subo un archivo con extensión no soportada (p. ej. `.pdf`), **cuando** guardo, **entonces** el sistema muestra un mensaje de error claro y no crea la sesión.
- **Dado** que subo un archivo que supera el tamaño máximo configurado, **cuando** guardo, **entonces** el sistema lo rechaza indicando el límite.

**Estimación:** 3 puntos · **Responsable:** Adyuer Ojeda

---

#### HU-02 — Detección automática de encabezados, delimitador y codificación

> **Como** analista de datos, **quiero** que el sistema detecte solo la fila de encabezados, el separador y la codificación, **para** no tener que configurarlos manualmente.

**Tareas**

- [ ] Implementar el lector de archivos con `pandas` (`read_excel` / `read_csv`).
- [ ] Detectar codificación con `chardet` y delimitador con `csv.Sniffer`.
- [ ] Heurística para ubicar la fila de encabezados (primera fila con mayoría de celdas de texto no vacías y únicas).
- [ ] Normalizar los nombres de columna (trim, minúsculas, sin tildes) conservando el original.
- [ ] Persistir la lista de columnas detectadas en la sesión.
- [ ] Pruebas con al menos 3 archivos reales anonimizados del cliente.

**Criterios de aceptación**

- **Dado** un CSV separado por punto y coma y codificado en `latin-1`, **cuando** lo subo, **entonces** el sistema lo lee sin caracteres corruptos y lista correctamente sus columnas.
- **Dado** un Excel cuyo encabezado está en la fila 3 porque las dos primeras son un título, **cuando** lo proceso, **entonces** el sistema identifica la fila 3 como encabezado.
- **Dado** un archivo vacío o sin encabezados reconocibles, **cuando** lo proceso, **entonces** el sistema informa el problema sin lanzar una excepción no controlada.

**Estimación:** 5 puntos · **Responsable:** Adyuer Ojeda

---

#### HU-03 — Previsualización de las primeras filas

> **Como** analista de datos, **quiero** ver las primeras filas del archivo cargado, **para** confirmar que subí el archivo correcto antes de procesarlo.

**Tareas**

- [ ] Crear el componente OWL de tabla de previsualización.
- [ ] Exponer un método del modelo que devuelva las primeras 10 filas.
- [ ] Manejar la visualización de valores nulos y celdas muy largas.
- [ ] Pruebas de la vista.

**Criterios de aceptación**

- **Dado** un archivo cargado correctamente, **cuando** abro la sesión, **entonces** veo una tabla con los encabezados detectados y las primeras 10 filas.
- **Dado** un archivo con menos de 10 filas, **cuando** lo previsualizo, **entonces** veo todas las filas disponibles sin error.

**Estimación:** 2 puntos · **Responsable:** Sara Vásquez

---

#### HU-04 — Mapeo determinista por diccionario de sinónimos

> **Como** analista de datos, **quiero** que las columnas obvias se mapeen automáticamente, **para** no repetir asignaciones evidentes en cada carga.

**Tareas**

- [ ] Definir el modelo `mapping.registry` (sinónimo → campo Odoo → modelo).
- [ ] Cargar los datos semilla de sinónimos en español e inglés para `res.partner`.
- [ ] Implementar `HashMapper` con normalización de claves y resolución O(1).
- [ ] Marcar cada resultado con `source = 'hash'` y `confidence = 1.0`.
- [ ] Pruebas unitarias con al menos 20 sinónimos.

**Criterios de aceptación**

- **Dado** un archivo con una columna llamada `NIT`, **cuando** ejecuto el pre-mapeo, **entonces** se asigna al campo `vat` con confianza 1.0 y origen `hash`.
- **Dado** una columna `Correo electrónico`, **cuando** ejecuto el pre-mapeo, **entonces** se asigna a `email`.
- **Dado** que un campo de Odoo ya fue asignado, **cuando** otra columna intenta mapearse al mismo campo, **entonces** el sistema marca el conflicto en lugar de sobrescribir silenciosamente.

**Estimación:** 5 puntos · **Responsable:** Victor Infante

---

#### HU-05 — Fuzzy matching con distancia de Levenshtein

> **Como** analista de datos, **quiero** que el sistema reconozca encabezados con erratas o variaciones de escritura, **para** que un typo no me obligue a mapear a mano.

**Tareas**

- [ ] Integrar `rapidfuzz` (o `python-Levenshtein`) en las dependencias del módulo.
- [ ] Implementar `FuzzyMapper` sobre las columnas no resueltas por `HashMapper`.
- [ ] Definir el umbral de aceptación (p. ej. ratio ≥ 85) y hacerlo configurable.
- [ ] Registrar `source = 'fuzzy'` y la confianza normalizada 0–1.
- [ ] Pruebas con un dataset de erratas: `direcion`, `Teléfno`, `e-mail`, `Razon Social`.

**Criterios de aceptación**

- **Dado** una columna `direcion`, **cuando** ejecuto el pre-mapeo, **entonces** se propone `street` con origen `fuzzy` y confianza visible.
- **Dado** una columna con similitud por debajo del umbral, **cuando** ejecuto el pre-mapeo, **entonces** queda como *no resuelta* y no se propone ningún campo.
- **Dado** que el administrador cambia el umbral en la configuración, **cuando** vuelvo a ejecutar el pre-mapeo, **entonces** el resultado refleja el nuevo umbral.

**Estimación:** 5 puntos · **Responsable:** Victor Infante

---

#### HU-28 — Grupos de seguridad y control de acceso

> **Como** administrador de Odoo, **quiero** restringir quién puede usar el módulo, **para** proteger los datos personales de los clientes.

**Tareas**

- [ ] Definir los grupos `Smart Importer / Usuario` y `Smart Importer / Administrador`.
- [ ] Crear `security/ir.model.access.csv` para todos los modelos del módulo.
- [ ] Añadir una regla de registro para que un usuario solo vea sus propias sesiones.
- [ ] Ocultar el menú de configuración a los usuarios no administradores.
- [ ] Pruebas de acceso con usuarios de cada grupo.

**Criterios de aceptación**

- **Dado** un usuario sin ninguno de los grupos, **cuando** intenta abrir el módulo, **entonces** no ve el menú y recibe un error de acceso si fuerza la URL.
- **Dado** un usuario del grupo *Usuario*, **cuando** abre la lista de sesiones, **entonces** solo ve las suyas.
- **Dado** un usuario del grupo *Administrador*, **cuando** abre la lista, **entonces** ve todas las sesiones y accede a la configuración.

**Estimación:** 3 puntos · **Responsable:** Samuel Echeverri

---

# 3. Diseño de la Arquitectura

## 3.1 Alcance del MVP

La solución completa contempla un motor ETL universal capaz de homologar cualquier modelo de Odoo desde cualquier fuente, con aprendizaje continuo a partir de las correcciones del usuario. El MVP recorta ese alcance a lo mínimo que demuestra la hipótesis de valor.

### Dentro del alcance del MVP

| # | Capacidad |
|---|---|
| 1 | Un único modelo destino: **`res.partner`** (contactos/clientes). |
| 2 | Fuentes: archivos `.xlsx`, `.xls` y `.csv` subidos manualmente. |
| 3 | Motor de mapeo en cascada completo: hash determinista → fuzzy (Levenshtein) → agente LLM. |
| 4 | Dashboard human-in-the-loop: original vs. mapeado, confianza, origen de la decisión, edición manual e ignorar columna. |
| 5 | Limpieza y normalización de correo, teléfono, documento y país; detección de duplicados dentro del archivo y contra Odoo. |
| 6 | Procesamiento asíncrono por chunks con `queue_job`. |
| 7 | Control Tower con progreso en tiempo real vía Odoo Bus (progreso, tasa, ETA). |
| 8 | Aislamiento de errores por registro con `savepoints` y reporte descargable de filas fallidas. |
| 9 | Trazabilidad de sesiones y control de acceso por grupos. |

### Fuera del alcance del MVP

| # | Excluido | Razón |
|---|---|---|
| 1 | Otros modelos de Odoo (productos, facturas, órdenes). | El valor se demuestra con un modelo; la arquitectura ya queda preparada para extender vía `mapping.registry`. |
| 2 | Conectores directos a fuentes externas (Google Sheets, API REST, bases de datos). | Aumenta la superficie de integración sin validar la hipótesis central. |
| 3 | Reentrenamiento o *fine-tuning* del modelo de IA con las correcciones del usuario. | Requiere volumen de datos histórico que aún no existe. |
| 4 | Rollback completo de una sesión ya confirmada. | Complejidad transaccional alta; se mitiga con el modo simulación. |
| 5 | Aplicación móvil o interfaz fuera de Odoo. | El usuario objetivo trabaja dentro del ERP. |
| 6 | Multi-compañía y multi-idioma completos. | Se soporta español e inglés en el diccionario de sinónimos. |

## 3.2 Dimensiones del sistema y escenarios de uso

> Estas cifras son los objetivos de diseño acordados con el cliente. Ajústelas con los datos reales que él entregue.

### Volumetría

| Dimensión | Valor objetivo |
|---|---|
| Registros por archivo (caso típico) | 1.000 – 20.000 |
| Registros por archivo (caso extremo soportado) | 100.000 |
| Tamaño máximo de archivo | 50 MB |
| Columnas por archivo | Hasta 60 |
| Tamaño de chunk | 5.000 registros (configurable) |
| Cargas concurrentes | Hasta 5 sesiones simultáneas |
| Usuarios concurrentes en el módulo | 10 – 20 |
| Usuarios registrados totales | <!-- TODO: según el cliente --> |

### Rendimiento esperado

| Operación | Objetivo |
|---|---|
| Lectura y detección de encabezados (archivo de 20.000 filas) | < 5 s |
| Pre-mapeo determinista + fuzzy (60 columnas) | < 2 s |
| Consulta al LLM por columna ambigua | < 8 s (con timeout y reintento) |
| Escritura de un chunk de 5.000 registros | < 30 s |
| Carga completa de 100.000 registros | < 20 min con 4 workers |
| Latencia de actualización del Control Tower | < 1 s desde el evento |
| Respuesta de la interfaz al confirmar la carga | < 500 ms (no bloquea) |
| Peticiones por segundo en el canal de bus | ~ 1 evento/s por sesión activa |

### Escenarios de uso

| Escenario | Descripción | Frecuencia |
|---|---|---|
| **Carga incremental** | El analista sube un archivo pequeño (100–2.000 registros) con clientes nuevos de la semana. | Semanal |
| **Migración inicial** | El consultor carga la base histórica completa de un cliente que estrena Odoo (50.000–100.000 registros). | Una vez por proyecto |
| **Carga recurrente con plantilla** | El mismo origen envía un archivo con la misma estructura cada mes; el mapeo se aplica automáticamente. | Mensual |
| **Corrección tras fallo** | El analista descarga el reporte de errores, corrige las filas y reintenta solo esas. | Según necesidad |

## 3.3 Requisitos no funcionales

| ID | Categoría | Requisito | Métrica de verificación |
|---|---|---|---|
| RNF-01 | Rendimiento | El sistema debe procesar al menos 5.000 registros por minuto por worker. | Prueba de carga con dataset de 100.000 filas. |
| RNF-02 | Rendimiento | Ninguna operación de la interfaz debe bloquear el hilo HTTP más de 2 s. | Medición en DevTools sobre las 5 acciones principales. |
| RNF-03 | Escalabilidad | La arquitectura debe permitir escalar horizontalmente añadiendo workers sin cambios de código. | Prueba con 2 y 4 workers; el tiempo total debe reducirse de forma cercana a lineal. |
| RNF-04 | Disponibilidad | Una caída del proveedor LLM no debe impedir la importación: el sistema degrada al mapeo determinista y fuzzy. | Prueba de caos deshabilitando la API del LLM. |
| RNF-05 | Confiabilidad | Un registro erróneo no puede provocar el rollback de su chunk. | Chunk con 3 filas inválidas de 5.000: deben persistir 4.997. |
| RNF-06 | Confiabilidad | Los jobs fallidos por causas transitorias se reintentan hasta 3 veces con backoff. | Log de reintentos en `queue.job`. |
| RNF-07 | Seguridad | Ningún dato personal identificable sale hacia el LLM sin anonimización/muestreo controlado y consentimiento configurado. | Revisión del payload enviado en el log de auditoría. |
| RNF-08 | Seguridad | Las credenciales del LLM se almacenan cifradas en `ir.config_parameter`, nunca en el código ni en el repositorio. | Revisión de código y del repositorio (secret scanning en CI). |
| RNF-09 | Seguridad | El acceso se controla mediante grupos de Odoo y reglas de registro; un usuario solo ve sus sesiones. | Pruebas de acceso por rol. |
| RNF-10 | Auditoría | Toda sesión registra usuario, fecha, archivo, mapeo aplicado y resultado, y es inmutable una vez cerrada. | Consulta al historial y verificación de no editabilidad. |
| RNF-11 | Usabilidad | Un analista sin formación técnica completa una importación guiada en menos de 10 minutos. | Prueba de usabilidad con 3 usuarios reales; tasa de éxito ≥ 80 %. |
| RNF-12 | Usabilidad | Todo mapeo automático debe mostrar su origen y confianza: el sistema no es una caja negra. | Inspección visual de la pantalla de mapeo. |
| RNF-13 | Accesibilidad | La interfaz cumple WCAG 2.1 nivel AA en contraste, navegación por teclado y etiquetas de formulario. | Auditoría con Lighthouse / axe: sin errores críticos. |
| RNF-14 | Compatibilidad | Funciona en Odoo 19 (Community y Enterprise), PostgreSQL 15+, en Chrome, Firefox y Edge actuales. | Matriz de pruebas de compatibilidad. |
| RNF-15 | Mantenibilidad | El código sigue las guías de Odoo (OCA), pasa `pylint-odoo`/`ruff` sin errores y tiene ≥ 70 % de cobertura en la capa de servicios. | Reporte de CI. |
| RNF-16 | Portabilidad | El módulo se instala como un addon estándar sin modificar el core de Odoo. | Instalación limpia en una base de datos nueva. |
| RNF-17 | Costo | El consumo del LLM se limita a las columnas no resueltas y a una muestra acotada de filas; se registra el costo por sesión. | Contador de tokens por sesión en el historial. |
| RNF-18 | Internacionalización | Los textos de la interfaz son traducibles (español e inglés) mediante los archivos `.po` de Odoo. | Cambio de idioma en Odoo. |
| RNF-19 | Privacidad | El sistema cumple la Ley 1581 de 2012 (Colombia) sobre protección de datos personales: finalidad, minimización y trazabilidad del tratamiento. | Revisión de la política de tratamiento documentada. |

## 3.4 Modelado del dominio

### Entidades principales

| Entidad | Descripción | Atributos clave |
|---|---|---|
| **`import.session`** | Representa una importación completa: el archivo subido y todo su ciclo de vida. Es el agregado raíz. | `name`, `file`, `filename`, `state` (borrador/mapeando/en cola/procesando/finalizado/error), `user_id`, `total_rows`, `processed_rows`, `failed_rows`, `start_time`, `end_time`, `template_id` |
| **`import.column.mapping`** | Asociación entre una columna del archivo y un campo de Odoo, con la traza de cómo se decidió. | `session_id`, `source_header`, `sample_values`, `target_field`, `source` (hash/fuzzy/llm/manual), `confidence`, `is_ignored`, `llm_reasoning` |
| **`import.job`** | Trazabilidad de un chunk encolado: su rango de filas y su estado individual. | `session_id`, `chunk_index`, `row_from`, `row_to`, `state`, `attempts`, `queue_job_uuid`, `error_message` |
| **`import.row.error`** | Fila que no pudo persistirse, con su motivo. Alimenta el reporte descargable. | `job_id`, `row_number`, `raw_data`, `error_type`, `error_message` |
| **`import.template`** | Mapeo validado y guardado para reutilizarse ante archivos con la misma estructura. | `name`, `model_id`, `header_signature`, `mapping_ids`, `usage_count` |
| **`mapping.registry`** | Diccionario de sinónimos que alimenta el mapeador determinista. | `synonym`, `model_id`, `field_id`, `language`, `priority` |
| **`res.partner`** | Modelo destino nativo de Odoo. El sistema lo consume, no lo modifica estructuralmente. | `name`, `vat`, `email`, `phone`, `street`, `city`, `country_id`, … |
| **`res.users` / `res.groups`** | Actor que ejecuta la importación y su nivel de permiso. | Nativos de Odoo |
| **`ir.config_parameter`** | Configuración del módulo: proveedor LLM, API key, tamaño de chunk, umbral fuzzy. | `key`, `value` |

### Diagrama entidad-relación

```mermaid
erDiagram
    RES_USERS ||--o{ IMPORT_SESSION : "ejecuta"
    IMPORT_SESSION ||--|{ IMPORT_COLUMN_MAPPING : "define"
    IMPORT_SESSION ||--|{ IMPORT_JOB : "fragmenta en"
    IMPORT_JOB ||--o{ IMPORT_ROW_ERROR : "registra"
    IMPORT_TEMPLATE ||--o{ IMPORT_SESSION : "aplica a"
    IMPORT_TEMPLATE ||--|{ IMPORT_COLUMN_MAPPING : "almacena"
    MAPPING_REGISTRY ||--o{ IMPORT_COLUMN_MAPPING : "sugiere"
    IMPORT_JOB ||--o{ RES_PARTNER : "crea o actualiza"
    IR_MODEL_FIELDS ||--o{ MAPPING_REGISTRY : "referencia"
    IR_MODEL_FIELDS ||--o{ IMPORT_COLUMN_MAPPING : "destino"

    IMPORT_SESSION {
        int id PK
        string name
        binary file
        string state
        int user_id FK
        int total_rows
        int processed_rows
        int failed_rows
        datetime start_time
    }
    IMPORT_COLUMN_MAPPING {
        int id PK
        int session_id FK
        string source_header
        string target_field
        string source
        float confidence
        bool is_ignored
    }
    IMPORT_JOB {
        int id PK
        int session_id FK
        int chunk_index
        int row_from
        int row_to
        string state
        int attempts
    }
    IMPORT_ROW_ERROR {
        int id PK
        int job_id FK
        int row_number
        json raw_data
        string error_message
    }
    IMPORT_TEMPLATE {
        int id PK
        string name
        string header_signature
        int usage_count
    }
    MAPPING_REGISTRY {
        int id PK
        string synonym
        int field_id FK
        string language
        int priority
    }
    RES_PARTNER {
        int id PK
        string name
        string vat
        string email
        string phone
    }
```

### Ciclo de vida de una sesión de importación

```mermaid
stateDiagram-v2
    [*] --> Borrador: archivo subido
    Borrador --> Analizando: detectar encabezados
    Analizando --> Mapeado: pipeline hash + fuzzy + LLM
    Mapeado --> Mapeado: el usuario corrige asignaciones
    Mapeado --> EnCola: usuario confirma
    EnCola --> Procesando: worker toma el primer chunk
    Procesando --> Pausado: usuario pausa
    Pausado --> Procesando: usuario reanuda
    Procesando --> Finalizado: todos los chunks OK
    Procesando --> FinalizadoConErrores: hay filas fallidas
    Procesando --> Error: fallo irrecuperable
    EnCola --> Cancelado: usuario cancela
    Procesando --> Cancelado: usuario cancela
    Finalizado --> [*]
    FinalizadoConErrores --> [*]
    Error --> [*]
    Cancelado --> [*]
```

## 3.5 Descripción de los componentes

| # | Componente | Subsistema | Responsabilidad | Tecnología | Interfaz que expone |
|---|---|---|---|---|---|
| C1 | **Import Dashboard (UI)** | Presentación | Pantalla human-in-the-loop: previsualización, tabla de mapeo original vs. destino, confianza, edición manual e ignorar columna. | OWL 2, XML (QWeb), SCSS, JavaScript ES6 | Componentes OWL registrados en el `registry` de Odoo; consume RPC del backend. |
| C2 | **Control Tower (UI)** | Presentación | Panel de monitoreo: sesiones activas/encoladas/finalizadas, barra de progreso, registros/segundo, ETA y botones pausar/reanudar/cancelar. | OWL 2, SCSS, Chart-less SVG animado | Vista cliente de Odoo (`tag` de acción). |
| C3 | **WebSocket Listener** | Presentación | Suscripción al canal del Odoo Bus y actualización reactiva del estado de la UI sin *polling*. | JavaScript, servicio `bus_service` de Odoo | `subscribe(channel, callback)`. |
| C4 | **Controllers / RPC Layer** | Aplicación | Punto de entrada HTTP: subida del archivo, disparo del pre-mapeo, confirmación de la carga. Valida permisos y tamaño. | Python, `odoo.http`, decoradores `@route` y `@api.model` | Endpoints JSON-RPC. |
| C5 | **Pipeline Orchestrator** | Aplicación (servicios) | Coordina el flujo: lectura → detección de encabezados → cascada de mapeo → construcción de la propuesta. No contiene lógica de mapeo, la delega. | Python 3.11 | `run_premapping(session_id)`. |
| C6 | **File Reader / Sniffer** | Servicios | Lee XLSX/CSV, detecta codificación, delimitador y fila de encabezados; devuelve un DataFrame. | `pandas`, `openpyxl`, `chardet`, `csv.Sniffer` | `read(file) -> DataFrame, headers`. |
| C7 | **Hash Mapper** | Servicios · Motor de mapeo | Nivel 1: emparejamiento determinista contra `mapping.registry` en tiempo constante. | Python (`dict`), normalización con `unicodedata` | `map(headers) -> {header: field, confidence}`. |
| C8 | **Fuzzy Mapper** | Servicios · Motor de mapeo | Nivel 2: coincidencia aproximada por distancia de Levenshtein sobre los encabezados no resueltos, con umbral configurable. | `rapidfuzz` (o `python-Levenshtein`) | Misma interfaz que C7 (patrón *Strategy*). |
| C9 | **LLM Agent** | Servicios · Motor de mapeo | Nivel 3: envía nombre de columna + muestra de valores + campos aún disponibles a un LLM y obtiene el campo inferido con justificación. Incluye timeout, reintento y degradación. | Python, `requests`/SDK del proveedor, prompts versionados | Misma interfaz que C7; provider intercambiable (`llm_providers/`). |
| C10 | **Rules Engine / Cleaner** | Servicios | Normalización y validación vectorizada: correo, teléfono (E.164), documento, país, capitalización; detección de duplicados. | `pandas`, `re`, `email-validator`, `phonenumbers` | `clean(DataFrame, mapping) -> DataFrame, errors`. |
| C11 | **Job Manager** | Core · Asincronía | Fragmenta la sesión en chunks, crea los `import.job` y despacha los trabajos a la cola. | Python, `queue_job` (OCA) | `dispatch(session_id, chunk_size)`. |
| C12 | **Worker / Chunk Processor** | Core · Asincronía | Ejecuta un chunk: limpia, transforma y persiste en lotes; publica progreso; aísla errores por fila. | Python, `queue_job`, ORM de Odoo (`create_multi`) | Método decorado con `@job`. |
| C13 | **Persistence Layer** | Datos | Escritura por lotes en `res.partner` con `savepoints` de PostgreSQL para aislar fallos y política de duplicados. | ORM de Odoo, PostgreSQL 15+, `SAVEPOINT` | `write_batch(records, policy)`. |
| C14 | **Bus Publisher** | Infraestructura | Publica eventos de progreso, estado y finalización en el canal del Odoo Bus. | `bus.bus` de Odoo, WebSockets | `_sendone(channel, type, payload)`. |
| C15 | **Template Manager** | Servicios | Calcula la firma de encabezados, guarda mapeos validados y sugiere la plantilla aplicable. | Python, hashing SHA-256 de la firma | `match(headers) -> template`. |
| C16 | **Security & Config** | Transversal | Grupos, `ir.model.access.csv`, reglas de registro y parámetros del sistema (API key, chunk size, umbral). | Odoo Security Framework, `ir.config_parameter` | Declarativo (CSV/XML). |
| C17 | **Audit & Reporting** | Transversal | Historial de sesiones, contador de tokens/costo y generación del reporte descargable de filas fallidas. | Python, `xlsxwriter`, vistas de lista de Odoo | Acción de descarga. |
| C18 | **CI/CD** | DevOps | Ejecuta linters y pruebas en cada Pull Request; valida que el módulo instale en una base limpia. | GitHub Actions, `pytest`/`odoo-test`, `ruff`, `pylint-odoo` | Workflow en `.github/workflows/`. |

### Resumen de tecnologías

| Capa | Tecnologías |
|---|---|
| Frontend | OWL 2, XML/QWeb, SCSS, JavaScript ES6, WebSockets (Odoo Bus) |
| Backend | Python 3.11, Odoo 19 ORM, `pandas`, `rapidfuzz`, `chardet`, `phonenumbers`, `openpyxl` |
| Asincronía | `queue_job` (OCA), workers de Odoo |
| IA | API de un proveedor LLM (intercambiable mediante el patrón *Strategy*) |
| Datos | PostgreSQL 15+, SQL, `savepoints`, índices sobre `vat` y `email` |
| Calidad | `pytest`, `ruff`, `pylint-odoo`, GitHub Actions |
| Gestión | GitHub (repo, wiki, Projects), Figma, Miro |

## 3.6 Diagrama de componentes del sistema

```mermaid
graph TB
    subgraph P[" Capa de Presentación — OWL / Navegador"]
        C1["C1 Import Dashboard<br/>(Human-in-the-loop)"]
        C2["C2 Control Tower<br/>(Monitoreo)"]
        C3["C3 WebSocket Listener"]
    end

    subgraph A[" Capa de Aplicación — Odoo Backend"]
        C4["C4 Controllers / RPC"]
        C5["C5 Pipeline Orchestrator"]
        C6["C6 File Reader / Sniffer"]
        C15["C15 Template Manager"]
        subgraph M[" Motor de Mapeo en Cascada"]
            C7["C7 Hash Mapper<br/>determinista O(1)"]
            C8["C8 Fuzzy Mapper<br/>Levenshtein"]
            C9["C9 LLM Agent<br/>semántico"]
        end
        C10["C10 Rules Engine / Cleaner"]
    end

    subgraph Q[" Capa de Asincronía"]
        C11["C11 Job Manager<br/>chunking + dispatch"]
        C12["C12 Workers<br/>Chunk Processors"]
        C14["C14 Bus Publisher"]
    end

    subgraph D[" Capa de Datos"]
        C13["C13 Persistence Layer<br/>create_multi + savepoints"]
        DB[("PostgreSQL<br/>res.partner · import.*")]
    end

    subgraph T[" Transversales"]
        C16["C16 Security & Config"]
        C17["C17 Audit & Reporting"]
        C18["C18 CI/CD"]
    end

    EXT[" API LLM externa"]

    C1 -->|JSON-RPC| C4
    C2 -->|JSON-RPC| C4
    C3 <-->|WebSocket| C14
    C3 --> C2
    C4 --> C5
    C5 --> C6
    C5 --> C15
    C6 --> C7
    C7 -->|no resueltas| C8
    C8 -->|aún ambiguas| C9
    C9 <-->|prompt / respuesta| EXT
    C7 & C8 & C9 --> C1
    C4 -->|confirmación del usuario| C11
    C11 --> C12
    C12 --> C10
    C10 --> C13
    C13 --> DB
    C12 --> C14
    C12 --> C17
    C16 -.-> C4
    C16 -.-> C9
    C17 --> DB
    C18 -.-> A

    classDef ui fill:#3498db,stroke:#2980b9,color:#fff;
    classDef app fill:#2ecc71,stroke:#27ae60,color:#fff;
    classDef ia fill:#e74c3c,stroke:#c0392b,color:#fff;
    classDef queue fill:#e67e22,stroke:#d35400,color:#fff;
    classDef data fill:#34495e,stroke:#2c3e50,color:#fff;
    classDef cross fill:#9b59b6,stroke:#8e44ad,color:#fff;

    class C1,C2,C3 ui;
    class C4,C5,C6,C10,C15 app;
    class C7,C8,C9,EXT ia;
    class C11,C12,C14 queue;
    class C13,DB data;
    class C16,C17,C18 cross;
```

### Justificación del diseño

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| **Módulo nativo de Odoo** en lugar de aplicación externa | Servicio independiente (FastAPI + React) que consuma la API XML-RPC de Odoo | El usuario objetivo ya vive en Odoo. Un módulo nativo hereda autenticación, permisos, traducciones y el ORM; evita mantener una segunda infraestructura y elimina la latencia de red en cada escritura. Cubre RNF-11, RNF-14 y RNF-16. |
| **Arquitectura tri-capa** (presentación / aplicación / datos) | Lógica embebida en los modelos de Odoo | Separar los servicios (`services/`) de los modelos permite probar el motor de mapeo de forma aislada, sin levantar una base de datos, y mantener el código legible. Cubre RNF-15. |
| **Cascada hash → fuzzy → LLM** | Enviar todas las columnas directamente al LLM | El 70–80 % de las columnas se resuelven de forma determinista en microsegundos y con costo cero. Reservar el LLM para lo verdaderamente ambiguo reduce latencia, costo y exposición de datos. Cubre RNF-01 y RNF-17. |
| **Patrón *Strategy* en los mappers y en los proveedores LLM** | Llamada directa a un proveedor concreto | Permite cambiar de proveedor de IA o añadir un cuarto nivel de mapeo sin tocar el orquestador, y degradar a los niveles deterministas si el LLM cae. Cubre RNF-04. |
| **Human-in-the-loop obligatorio** | Carga automática sin validación | El costo de un mapeo equivocado en datos de clientes es alto y difícil de revertir. Mostrar origen y confianza convierte la IA en un asistente auditable, no en una caja negra. Cubre RNF-12 y el acuerdo A4. |
| **Procesamiento asíncrono con `queue_job`** | Procesamiento síncrono en la petición HTTP | Una carga de 100.000 registros excede cualquier timeout HTTP razonable y bloquea un worker de Odoo. Las colas devuelven el control al usuario de inmediato y permiten escalar añadiendo workers. Cubre RNF-01, RNF-02 y RNF-03. |
| **Chunking de 5.000 registros** | Un único job monolítico | Limita el uso de memoria por worker, permite paralelizar, hace el progreso medible y acota el impacto de un fallo. Cubre RNF-03 y RNF-05. |
| **Odoo Bus / WebSockets** | *Polling* AJAX cada 5 s | Con 20 usuarios y 5 sesiones activas, el polling genera carga constante e inútil y da una sensación de retraso. El bus empuja el evento cuando ocurre. Cubre RNF-02 y la latencia < 1 s. |
| **`savepoints` de PostgreSQL por registro** | Transacción única por chunk | Sin savepoints, una sola fila inválida invalida 5.000 registros correctos. Con ellos, el error se aísla y se reporta. Cubre RNF-05. |
| **`pandas` vectorizado para la limpieza** | Bucle `for` sobre las filas en Python puro | Las operaciones vectorizadas son órdenes de magnitud más rápidas sobre decenas de miles de filas. Cubre RNF-01. |
| **Escritura con `create_multi` en lotes** | `create()` registro por registro | Reduce drásticamente el número de round-trips al ORM y a la base de datos. Cubre RNF-01. |
| **Credenciales en `ir.config_parameter` cifrado** | API key en el código o en variables del repositorio | Evita la filtración de secretos y permite rotarlos sin desplegar. Cubre RNF-08. |

---

# 4. Diseño de Interfaces (Mockups)

## 4.1 Prototipo interactivo

**Herramienta:** Figma
**Link al prototipo (modo presentación):** <!-- TODO: pegar link público de Figma -->
**Link al archivo de diseño:** <!-- TODO -->

> Inserte aquí las capturas de cada pantalla:
> `![Pantalla de carga](ruta/o/url-de-la-imagen.png)`

### Pantallas del prototipo

| # | Pantalla | Propósito | Elementos principales |
|---|---|---|---|
| P1 | **Lista de sesiones de importación** | Punto de entrada del módulo. | Tabla de sesiones con estado, fecha, usuario, filas totales/procesadas/fallidas · Botón *Nueva importación* · Filtros por estado |
| P2 | **Carga de archivo** | Subir el archivo e iniciar la sesión. | Zona de *drag & drop* · Formatos y tamaño admitidos · Selector de modelo destino (`Contactos`) · Selector de plantilla (opcional) · Botón *Analizar* |
| P3 | **Previsualización** | Confirmar que el archivo se leyó bien. | Tabla con las primeras 10 filas · Encabezados detectados · Codificación y delimitador detectados · Botones *Volver* / *Continuar* |
| P4 | **Mapeo human-in-the-loop** | Pantalla central del producto: validar la propuesta de la IA. | Por cada columna: nombre original, 3 valores de muestra, campo Odoo propuesto (desplegable editable), *badge* de origen (Determinista / Aproximado / IA / Manual), barra de confianza, botón *ignorar* · Panel lateral con resumen: N mapeadas, N ambiguas, N ignoradas · Al pasar el cursor sobre un badge de IA se muestra la justificación del modelo · Botones *Simular*, *Guardar como plantilla* y *Confirmar e importar* |
| P5 | **Confirmación de carga** | Última barrera antes de escribir. | Resumen del mapeo · Registros a crear vs. a actualizar · Duplicados detectados y política elegida · Advertencia de acción irreversible · Botón *Iniciar importación* |
| P6 | **Control Tower** | Monitorear el avance sin bloquear el ERP. | Tarjeta por sesión activa con barra de progreso animada, % , registros procesados/total, registros/segundo y ETA · Lista de chunks con su estado (en cola / procesando / OK / error) · Botones *Pausar*, *Reanudar*, *Cancelar* · Secciones "En cola" y "Finalizadas" |
| P7 | **Resultado y reporte de errores** | Cerrar el ciclo y permitir la corrección. | Resumen: creados, actualizados, omitidos, fallidos · Tabla de filas fallidas con número de fila, dato crudo y motivo · Botón *Descargar reporte XLSX* · Botón *Reintentar solo las fallidas* |
| P8 | **Configuración (administrador)** | Parametrizar el módulo. | Proveedor LLM y API key · Umbral de fuzzy matching · Tamaño de chunk · Número de reintentos · Consumo de tokens y costo acumulado |

### Guía de estilo

| Elemento | Definición |
|---|---|
| Sistema de diseño base | Odoo 19 Web Design System (para integrarse visualmente con el ERP) |
| Color primario | Púrpura Odoo `#714B67` |
| Color de éxito / determinista | `#28A745` |
| Color de advertencia / aproximado | `#FFC107` |
| Color de IA / semántico | `#9B59B6` |
| Color de error | `#DC3545` |
| Tipografía | Inter / Odoo default, 14 px base |
| Retícula | 12 columnas, responsive desde 1280 px |
| Accesibilidad | Contraste mínimo 4.5:1, foco visible, navegación completa por teclado, etiquetas ARIA en la tabla de mapeo |

## 4.2 Prueba del prototipo

### Sesión de pruebas de aceptación

| Dato | Valor |
|---|---|
| Fecha | <!-- TODO --> |
| Modalidad | <!-- TODO: presencial / virtual --> |
| Facilitador | <!-- TODO --> |
| Participantes | <!-- TODO: nombre y rol de cada usuario evaluado --> |
| Evidencia | <!-- TODO: link a grabación y notas --> |

### Casos de prueba iniciales

| ID | Caso de prueba | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-01 | Iniciar una nueva importación | Abrir el módulo → *Nueva importación* → arrastrar un XLSX | Se crea la sesión y avanza a la previsualización | <!-- TODO --> | <!-- OK / Observacion / Falla --> |
| CP-02 | Rechazo de formato inválido | Subir un archivo `.pdf` | Mensaje de error claro; no se crea la sesión | <!-- TODO --> | |
| CP-03 | Interpretar la previsualización | Revisar la tabla de las 10 primeras filas | El usuario reconoce sus datos y confirma que el archivo es el correcto | <!-- TODO --> | |
| CP-04 | Comprender el badge de origen | Preguntar al usuario qué significa el badge "IA" en una columna | El usuario explica correctamente que la asignación la propuso el modelo y que puede cambiarla | <!-- TODO --> | |
| CP-05 | Corregir un mapeo erróneo | Cambiar `Ciudad` de `street` a `city` en el desplegable | El cambio se refleja, el badge pasa a "Manual" y la confianza a 100 % | <!-- TODO --> | |
| CP-06 | Ignorar una columna irrelevante | Marcar *ignorar* en la columna `Observaciones internas` | La columna queda tachada y no se incluye en el resumen de campos a cargar | <!-- TODO --> | |
| CP-07 | Localizar las columnas dudosas | Pedir al usuario que encuentre las columnas de baja confianza | El usuario las localiza en menos de 30 s usando el panel de resumen | <!-- TODO --> | |
| CP-08 | Confirmar la carga | Pulsar *Confirmar e importar* y leer la pantalla de confirmación | El usuario entiende cuántos registros se crean, cuántos se actualizan y que la acción es irreversible | <!-- TODO --> | |
| CP-09 | Interpretar el Control Tower | Observar la pantalla de progreso | El usuario identifica el % de avance, el ETA y sabe que puede cerrar la pestaña sin perder la carga | <!-- TODO --> | |
| CP-10 | Cancelar una carga en curso | Pulsar *Cancelar* en una sesión activa | Aparece confirmación; al aceptar, la sesión pasa a *Cancelado* | <!-- TODO --> | |
| CP-11 | Entender el reporte de errores | Revisar la pantalla de resultado con 3 filas fallidas | El usuario identifica qué filas fallaron y por qué, y sabe cómo descargar el reporte | <!-- TODO --> | |
| CP-12 | Reutilizar una plantilla | Guardar el mapeo como plantilla y simular una segunda carga del mismo origen | El sistema aplica la plantilla y el mapeo aparece resuelto | <!-- TODO --> | |
| CP-13 | Tiempo total de la tarea | Cronometrar el flujo completo P2 → P7 | Menos de 10 minutos sin ayuda (RNF-11) | <!-- TODO --> | |

### Hallazgos y ajustes

| # | Hallazgo | Severidad | Acción / pantalla ajustada |
|---|---|---|---|
| 1 | <!-- TODO --> | <!-- Alta/Media/Baja --> | <!-- TODO --> |
| 2 | <!-- TODO --> | | |

### Acta de aceptación del diseño

> **¿El usuario/cliente aceptó el diseño?** <!-- TODO: Sí / Sí con observaciones / No -->
>
> **Observaciones del cliente:** <!-- TODO -->
>
> **Aprobado por:** <!-- TODO: nombre, cargo --> · **Fecha:** <!-- TODO -->
>
> **Evidencia de aprobación:** <!-- TODO: link al correo, acta firmada o grabación -->

---