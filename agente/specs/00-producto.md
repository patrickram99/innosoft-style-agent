---
id: 00-producto
titulo: "Especificación general del producto"
tipo: spec de producto (nivel superior)
historia: US-00
estado_spec: Aprobada   # Borrador → En revisión → Aprobada
version_spec: 1.4
fecha: 2026-12-10
fuentes: [catalogo_requisitos_innosoft.md v1.0, priorizacion_rice_sprint1.xlsx v1.0, diagramas/clases_innosoft, diagramas/despliegue_innosoft]
---

# Especificación general del producto

**Agente de sugerencias estilísticas para la revista *Innovación y Software* (Innosoft)**

> **Qué es este documento.** Es la spec de nivel superior del ciclo Spec-Driven Development (Capítulo III). Fija lo que es
> común a todas las historias: objetivo, alcance, actores, arquitectura, estados, contratos, requisitos no funcionales y
> flujos de excepción. Cada `specs/US-nn.md` describe **una** historia y se apoya en este documento; no repite lo que aquí
> se define.
>
> **Precedencia.** Si una spec de historia contradice este documento, prevalece este documento hasta que se publique una
> nueva versión de cualquiera de los dos mediante pull request. Los valores de las reglas editoriales no se definen aquí,
> sino en `rules/innosoft/*.yaml` según [`formato-reglas.md`](formato-reglas.md).

---

## 1. Objetivo

Desarrollar un agente de inteligencia artificial integrado con Open Journal Systems que analice los manuscritos enviados a
Innosoft en formato PDF, identifique incumplimientos respecto de las normas editoriales de la revista y genere sugerencias
estilísticas claras, trazables y revisables por un editor.

**Entrega en dos fases (D-05).** Hasta el 04-dic-2026 (cierre del curso Tesis II) el agente opera en modo *headless*:
recibe el PDF y sus metadatos por la API y devuelve hallazgos y sugerencias por la API, sin conexión con OJS. La
integración con OJS, la revisión del editor y sus pruebas se desarrollan en la Fase 2 (ene–mar 2027). Gemini forma parte
del producto en las dos fases (D-06).

**Problema que resuelve.** En la evaluación editorial inicial, el editor revisa a mano el estilo de cada manuscrito. Los
problemas más frecuentes son figuras con etiquetas incorrectas, demasiado pequeñas o recortadas, y referencias que no siguen
el formato IEEE. El agente automatiza la detección y la redacción; el editor conserva la decisión.

**Criterio de éxito del producto (evaluación preliminar en el Sprint 6; evaluación final en la Fase 2).**

| Métrica | Definición | Meta inicial |
|---|---|---|
| Precisión por regla | Hallazgos correctos / hallazgos emitidos, sobre el dataset sintético de evaluación (D-09) | ≥ 0,85 en reglas D |
| Recall por regla | Hallazgos correctos / incumplimientos presentes en el dataset sintético (D-09) | ≥ 0,75 en reglas D |
| Tasa de aceptación | (aceptadas + editadas) / sugerencias decididas por el editor (se mide en la Fase 2) | ≥ 70 % |
| Tiempo de análisis | Envío recibido → `ready_for_review` para un artículo original de 15 páginas | < 3 min (RNF-03) |

_Las metas son propuestas del equipo y se confirman con el asesor antes del Sprint 6._

## 2. Alcance

**Incluye**

- Manuscritos en español enviados a las secciones *Artículo corto*, *Artículo original* y *Artículo de revisión*.
- Etapa de corrección de estilo en la evaluación editorial inicial, **antes** de la revisión por pares.
- Entrada en PDF (el equipo editorial convierte DOCX y LaTeX a PDF).
- Reglas editoriales RE-01..RE-66 del catálogo, priorizadas por release.
- Revisión humana obligatoria de cada sugerencia y publicación como discusión en OJS.

**Fases de entrega (D-05)**

| Fase | Periodo | Qué entrega | Historias R1 |
|---|---|---|---|
| 1 · Agente *headless* | hasta el 04-dic-2026 (Sprints 2-6) | `POST /manuscripts` → extracción → motor de reglas → sugerencias con Gemini → consulta por API (`/findings`, `/suggestions`, `/runs`). Quien envía el PDF es un cliente de la API (script, `curl`); no hay plugin ni interfaz de editor. | US-00, US-01, US-03..US-13, US-15..US-18, US-20, US-28 |
| 2 · Integración con OJS | 04-ene → 26-mar-2027 (Sprints 7-12) | Plugin de OJS, cola de revisión y decisiones del editor, publicación del comentario, pruebas de integración y evaluación con editores. | US-02, US-19, US-21, US-24 |

En la Fase 1 las sugerencias **no llegan al autor**: quedan en estado `proposed` y solo se consultan por la API, de modo
que RNF-01 se cumple por construcción. Las secciones 3 a 8 describen el producto completo; lo que depende de OJS o de la
revisión del editor se implementa en la Fase 2.

**No incluye**

- Revisión de contenido científico, originalidad o plagio.
- Corrección ortográfica y gramatical general.
- OCR de PDFs escaneados (se rechazan de forma controlada, ALT-01).
- Manuscritos en inglés (ALT-08) y secciones distintas de las tres anteriores (ALT-07).
- Modificación del PDF del autor: el agente sugiere, no corrige.

## 3. Actores

| Actor | Tipo | Responsabilidad | Interactúa con el agente |
|---|---|---|---|
| Autor | Humano | Envía el manuscrito; recibe el comentario aprobado en OJS. | No, solo a través de OJS |
| Editor / editor de sección | Humano | Revisa, acepta, rechaza o edita sugerencias; publica. | Sí (cola de revisión) |
| Administrador | Humano | Gestiona reglas, credenciales y registros. | Sí (endpoints de administración) |
| Plugin OJS (`innosoft-style-agent`) | Sistema | Detecta el envío, entrega PDF + metadatos, publica el comentario. | Sí (API) |
| Agente | Sistema | Extrae, valida, genera sugerencias, expone la cola. | — |
| Gemini API | Sistema externo | Redacta sugerencias a partir de hallazgos anonimizados. | Sí (saliente) |

## 4. Contexto del sistema

```mermaid
flowchart LR
    autor([Autor]) -- envía manuscrito --> ojs[OJS 3.1.2.1<br/>+ plugin innosoft-style-agent]
    ojs -- "POST /manuscripts (PDF + metadatos)" --> agente[Agente de sugerencias<br/>FastAPI + Celery]
    agente -- "fragmento anonimizado ≤ 600 car." --> gemini[(Gemini API)]
    gemini -- JSON estructurado --> agente
    editor([Editor]) -- "revisa y decide (cola de revisión)" --> agente
    agente -- "comentario aprobado (API REST OJS)" --> ojs
    ojs -- discusión del envío --> autor
    admin([Administrador]) -- reglas YAML, registros --> agente
```

En la Fase 1 (D-05) solo existen las flechas agente ↔ Gemini y la entrada `POST /manuscripts`, que invoca un cliente de la
API en lugar del plugin. Las flechas hacia OJS y la del editor corresponden a la Fase 2.

## 5. Arquitectura

### 5.1 Despliegue (resumen de `diagramas/despliegue_innosoft`)

| Nodo | Componentes | Notas |
|---|---|---|
| Servidor de la revista (Universidad La Salle, Linux) | Apache 2.4 + PHP · OJS 3.1.2.1 · plugin `innosoft-style-agent` · MySQL 5.7 (`ojs_db`) | El plugin escucha el hook de envío completado (US-02) y publica vía API REST (US-24). |
| Servidor del agente (Linux, Docker Engine) | `agent-api` (FastAPI + Uvicorn :8000) · `agent-worker` (Celery: extracción PyMuPDF, motor de reglas, generador de sugerencias, publicador) · Redis 7 (cola de trabajos) · PostgreSQL 16 (`agent_db`) · volumen `/srv/innosoft` (PDFs, `rules/*.yaml`) | Arquitectura objetivo. En la primera etapa `agent-api` ejecuta el análisis con `BackgroundTasks`; `agent-worker` (Celery) y Redis se incorporan después sin cambiar la API (D-04). |
| Google Cloud | Gemini en Vertex AI | Solo recibe fragmentos anonimizados (US-17). Proyecto y credenciales gestionados con la CLI `gcloud` (D-06). |
| Estación de trabajo | Navegador del editor y del autor | Interfaz web de OJS y cola de revisión (sesión OJS o token de editor). |

### 5.2 Módulos lógicos (resumen de `diagramas/clases_innosoft`)

| Paquete | Clases principales | Responsabilidad | Historias |
|---|---|---|---|
| `api` | `ManuscriptController` | Recibir manuscritos, exponer la cola y registrar decisiones. | US-01, US-19..US-21 |
| `extraction` | `PdfExtractor` (interfaz), `PyMuPdfExtractor`, `SectionDetector`, `FigureExtractor`, `ReferenceParser` | Convertir el PDF en un `Document` estructurado. | US-04..US-08, US-34, US-35 |
| `model.document` | `Manuscript`, `Document`, `Section`, `Figure`, `Citation`, `Reference` | Modelo del manuscrito y su contenido. | Transversal |
| `rules` | `RuleRepository`, `Rule`, `RuleEngine`, `Validator` (abstracta), `FigureValidator`, `CitationValidator`, `ReferenceValidator`, `StructureValidator`, `Finding` | Cargar reglas YAML y producir hallazgos. | US-09..US-14, US-30, US-36 |
| `suggestion` | `SuggestionGenerator`, `Anonymizer`, `PromptBuilder`, `SchemaValidator`, `LlmClient` (interfaz), `GeminiClient`, `Suggestion` | Convertir hallazgos en sugerencias redactadas. | US-15..US-18 |
| `review & publishing` | `ReviewService`, `EditorialDecision`, `CommentComposer`, `OjsGateway` (interfaz), `OjsRestClient`, `Run` | Revisión humana, publicación en OJS y registro. | US-19..US-28 |

Las interfaces `PdfExtractor`, `LlmClient` y `OjsGateway` existen para poder sustituir PyMuPDF, Gemini u OJS por dobles de
prueba en Pytest y, a futuro, por otras implementaciones.

## 6. Flujo principal (happy path)

```mermaid
sequenceDiagram
    autonumber
    actor Autor
    participant OJS as OJS + plugin
    participant API as agent-api
    participant W as agent-worker
    participant G as Gemini
    actor Editor
    Autor->>OJS: Completa el envío
    OJS->>API: POST /manuscripts (PDF + metadatos)
    API-->>OJS: 202 {manuscript_id}
    API->>W: Encola análisis (Redis)
    W->>W: Metadatos, extracción, secciones, figuras, citas, referencias
    W->>W: RuleEngine.validar(doc, reglas) → hallazgos
    loop por hallazgo
        W->>W: Anonymizer.enmascarar(fragmento)
        W->>G: Prompt versionado (temperature ≤ 0,3)
        G-->>W: {rule_id, sugerencia, ejemplo_corregido}
        W->>W: SchemaValidator (reintento o fallback)
    end
    W->>W: Estado ready_for_review
    Editor->>API: GET /queue
    Editor->>API: POST /decisions (aceptar / rechazar / editar)
    Editor->>API: POST /manuscripts/{id}/publish
    API->>W: Encola publicación
    W->>OJS: Crea discusión en etapa Envío
    OJS-->>Autor: Comentario de estilo visible
```

En la Fase 1 el flujo empieza en el paso 2 (un cliente de la API envía el PDF) y termina en `ready_for_review`: las
sugerencias se leen con `GET /manuscripts/{id}/suggestions`. Los pasos del editor y de OJS son de la Fase 2.

## 7. Estados

### 7.1 Manuscrito

```mermaid
stateDiagram-v2
    [*] --> received
    received --> out_of_scope: sección no mapeada o idioma ≠ es
    received --> extracting
    extracting --> unreadable: sin capa de texto o corrupto
    extracting --> validating
    validating --> generating
    generating --> ready_for_review
    ready_for_review --> in_review: el editor abre el manuscrito
    in_review --> publish_pending: el editor pulsa Publicar
    in_review --> no_observations: sin sugerencias aceptadas
    publish_pending --> published
    publish_pending --> publish_failed: reintentos agotados
    extracting --> failed: error no recuperable
    validating --> failed
    published --> [*]
    no_observations --> [*]
```

| Estado | Significado | Visible en la cola |
|---|---|---|
| `received` | PDF y metadatos persistidos (US-01). | No |
| `out_of_scope` | Sección no mapeada o idioma distinto de español (US-03). | Sí, con motivo |
| `extracting`, `validating`, `generating` | Análisis en curso en el worker. | No |
| `unreadable` | PDF escaneado, corrupto o cifrado (US-04). | Sí, con motivo |
| `ready_for_review` | Sugerencias listas. | Sí |
| `in_review` | Al menos una decisión registrada. | Sí |
| `publish_pending` | Publicación encolada o en reintento (US-25). | Sí |
| `published` | Comentario creado en OJS (US-24). | No (historial) |
| `no_observations` | Cerrado sin comentario (US-23). | No (historial) |
| `publish_failed`, `failed` | Error que requiere intervención; el manuscrito se conserva (RNF-06). | Sí, con motivo |

### 7.2 Sugerencia

`proposed → accepted | edited | rejected`. Una sugerencia `manual` (US-22) nace `accepted`. Toda transición crea un
registro `EditorialDecision` con editor, acción, fecha, texto original y texto final (US-21).

## 8. Contratos

### 8.1 Entradas del sistema

| Entrada | Formato | Restricciones |
|---|---|---|
| Manuscrito | PDF | ≤ 25 MB, con capa de texto. |
| Metadatos del envío | JSON | `submission_id` (obligatorio), `section_id`, `title`, `locale`, `revision`, `submitted_at`. |
| Reglas editoriales | YAML | Según `formato-reglas.md`. |
| Decisiones del editor | JSON | `{suggestion_id, action, text?, reason?, version}`. |

### 8.2 Salidas del sistema

| Salida | Formato | Definida en |
|---|---|---|
| Hallazgo (`Finding`) | `{rule_id, severidad, pagina, ubicacion, evidencia, valor_encontrado, valor_esperado}` | `formato-reglas.md` §9 |
| Sugerencia | `{id, finding_id, rule_id, texto, ejemplo_corregido?, origen: llm/fallback/manual, estado}` | US-15, US-16 |
| Comentario en OJS | Discusión en la etapa *Envío*, agrupada por categoría, con página y directriz; firma "Revisión asistida por IA, validada por el editor" | US-24 |
| Registro de ejecución | Tabla `runs` / `run_stages` | US-28 |

### 8.3 API del agente (nombres canónicos)

| Método y ruta | Rol | Historia |
|---|---|---|
| `POST /manuscripts` | Plugin (token de servicio) | US-01 |
| `GET /manuscripts/{id}` | Editor | US-20 |
| `GET /manuscripts/{id}/findings` | Editor / desarrollo | US-10 |
| `GET /manuscripts/{id}/suggestions` | Editor | US-20 |
| `POST /manuscripts/{id}/suggestions` | Editor (sugerencia manual) | US-22 |
| `POST /manuscripts/{id}/no-observations` | Editor | US-23 |
| `POST /manuscripts/{id}/publish` | Editor | US-24 |
| `GET /queue` | Editor | US-19 |
| `POST /decisions` | Editor | US-21 |
| `GET /rules?section=` | Editor / administrador | US-09 |
| `POST /admin/rules/reload` | Administrador | US-30 |
| `GET /runs?manuscript_id=` | Administrador | US-28 |
| `GET /health` | Monitoreo | US-00 |

La especificación OpenAPI se genera desde FastAPI (`/docs`) y se consolida en el Sprint 3.

### 8.4 Modelo de datos (esbozo)

```mermaid
erDiagram
    MANUSCRIPT ||--o| DOCUMENT : tiene
    MANUSCRIPT ||--o{ RUN : registra
    MANUSCRIPT ||--o{ FINDING : produce
    FINDING ||--o| SUGGESTION : origina
    SUGGESTION ||--o{ EDITORIAL_DECISION : recibe
    MANUSCRIPT ||--o| PUBLICATION : publica
    MANUSCRIPT |o--o| MANUSCRIPT : "revisión de"
    RUN ||--o{ LLM_CALL : incluye
```

| Tabla | Campos clave |
|---|---|
| `manuscripts` | `id`, `submission_id`, `revision`, `parent_id`, `article_type`, `language`, `title`, `sha256`, `status`, `status_reason`, `created_at` |
| `documents` | `manuscript_id`, `pages` (JSONB), `sections`, `figures`, `citations`, `references` (JSONB) |
| `findings` | `id`, `manuscript_id`, `run_id`, `rule_id`, `severidad`, `pagina`, `ubicacion`, `evidencia`, `valor_encontrado`, `valor_esperado`, `requires_llm` |
| `suggestions` | `id`, `finding_id`, `rule_id`, `texto`, `ejemplo_corregido`, `origen`, `estado`, `prompt_version`, `model`, `version` |
| `decisions` | `id`, `suggestion_id`, `accion`, `texto_original`, `texto_final`, `motivo`, `editor_id`, `fecha` |
| `publications` | `manuscript_id`, `revision`, `ojs_query_id`, `body_sha256`, `published_by`, `published_at` |
| `runs`, `run_stages`, `llm_calls`, `llm_payloads` | Observabilidad (US-28, US-29, US-17) |

## 9. Principios transversales

1. **Humano en el ciclo.** Ninguna sugerencia llega al autor sin la acción explícita de un editor (RNF-01).
2. **El motor decide, el LLM redacta.** Qué es un incumplimiento lo determina el motor de reglas; Gemini solo redacta el hallazgo. El LLM no crea ni elimina hallazgos.
3. **Trazabilidad por IDs.** `RE-nn → Finding → Suggestion → EditorialDecision → Publication` (RNF-04). Ningún objeto pierde el `rule_id`.
4. **Política fuera del código.** Umbrales, mensajes y reglas activas viven en YAML (RNF-05).
5. **Fallar por partes.** Un error en una regla, una llamada a Gemini o la publicación no pierde el manuscrito ni bloquea el envío del autor (RNF-06).
6. **Mínima exposición de datos.** A Gemini solo sale el fragmento necesario, anonimizado (RNF-02, Ley N.º 29733).
7. **Todo versionado.** Código, specs, reglas y prompts en GitHub (RNF-07).
8. **Español.** La interfaz, las sugerencias y los mensajes se redactan en español; los identificadores de código, en inglés.

## 10. Requisitos no funcionales

| ID | Requisito | Cómo se cumple | Verificación | Historias |
|---|---|---|---|---|
| RNF-01 | Ninguna sugerencia llega al autor sin aprobación humana | Publicación solo mediante `POST /manuscripts/{id}/publish` con rol editor | Prueba E2E: sin acción del editor no existe comentario en OJS | US-21, US-24 |
| RNF-02 | Datos personales no salen a Gemini (Ley 29733) | `Anonymizer` + fragmento ≤ 600 caracteres + registro de payloads | Prueba de US-17 + inspección de `llm_payloads` | US-17 |
| RNF-03 | Análisis de un artículo original (15 pág.) < 3 min | Worker asíncrono; presupuesto de tokens | Medición en `runs` | US-28 |
| RNF-04 | Trazabilidad regla → hallazgo → sugerencia → decisión → comentario | IDs propagados; validación de `rule_id` | Matriz de trazabilidad | US-16, US-33 |
| RNF-05 | Reglas editables sin cambiar código | YAML + JSON Schema + recarga | Cambio de umbral sin commit de código | US-09, US-30 |
| RNF-06 | Un fallo de etapa no pierde el manuscrito ni bloquea el envío | Estados de error, reintentos, outbox | ALT-01, ALT-05, ALT-10 | US-02, US-18, US-25 |
| RNF-07 | Todo versionado en GitHub | Repositorio único con `specs/`, `rules/`, `prompts/` | Revisión del repositorio | US-00 |

## 11. Flujos alternativos y de excepción

| ID | Situación | Comportamiento del sistema | Historia |
|---|---|---|---|
| ALT-01 | PDF sin capa de texto o corrupto | Estado `unreadable` con motivo; aviso al editor en la cola | US-04 |
| ALT-02 | No se detectan secciones estándar | Se reporta como incumplimiento (RE-09), no como error | US-05, US-14 |
| ALT-03 | Manuscrito sin figuras | Reglas de figura omitidas, no fallan | US-06 |
| ALT-04 | Referencias sin numerar o formato mixto APA + IEEE | Se extraen ambos estilos; RE-43 y RE-47 lo reportan | US-12, US-13 |
| ALT-05 | Gemini no responde, excede cuota o devuelve JSON inválido | Un reintento de formato, backoff de red y fallback determinístico | US-16, US-18 |
| ALT-06 | El editor rechaza todas las sugerencias | No se publica comentario; estado `no_observations` | US-23 |
| ALT-07 | Sección de OJS no mapeada | `out_of_scope/unmapped_section`; se registra | US-03 |
| ALT-08 | Manuscrito en inglés | `out_of_scope/language`; aviso al editor | US-03 |
| ALT-09 | El autor reenvía una versión corregida | Nuevo análisis vinculado; comentario "Revisión n" | US-31, US-26 |
| ALT-10 | API de OJS caída al publicar | `publish_pending` y reintentos con outbox | US-25 |
| ALT-11 | El PDF contiene datos personales | Solo sale a Gemini el fragmento anonimizado | US-17 |
| ALT-12 | Dos editores revisan el mismo manuscrito | Bloqueo optimista; 409 al segundo; todo queda registrado | US-21 |

## 12. Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje | Python 3.11 o superior |
| API | FastAPI + Uvicorn, Pydantic |
| Trabajo asíncrono | `BackgroundTasks` de FastAPI en la primera etapa; Celery + Redis 7 después (D-04) |
| Persistencia | PostgreSQL 16 (JSONB para el `Document`), Alembic para migraciones |
| Extracción PDF | PyMuPDF |
| Reglas | YAML + JSON Schema (`jsonschema`) |
| LLM | Gemini en Vertex AI (modelo configurable, `temperature ≤ 0,3`, salida JSON con esquema); presupuesto de 10 USD al mes (D-06) |
| Pruebas | Pytest; GitHub Actions |
| Contenedores | Docker Compose (`agent-api`, `db`; luego `agent-worker`, `redis`) |
| Integración (Fase 2) | Plugin genérico PHP para OJS 3.1.2.1 (Apache 2.4, MySQL 5.7) |
| Revisión de specs | Sistema multiagente con Google ADK sobre Gemini (`tools/spec_review/`, D-07) |

## 13. Estructura del repositorio

```text
innosoft-style-agent/
├── app/
│   ├── api/            # ManuscriptController y endpoints
│   ├── extraction/     # PyMuPdfExtractor, SectionDetector, FigureExtractor, ReferenceParser
│   ├── models/         # Manuscript, Document, Finding, Suggestion, Decision, Run
│   ├── rules/          # RuleRepository, RuleEngine, evaluators/
│   ├── suggestion/     # Anonymizer, PromptBuilder, SchemaValidator, GeminiClient
│   ├── review/         # ReviewService, decisiones, cola
│   ├── ojs/            # CommentComposer, OjsRestClient, outbox
│   └── workers/        # tareas Celery
├── ojs-plugin/innosoftStyleAgent/   # plugin PHP para OJS 3.1.2.1
├── rules/
│   ├── innosoft/       # estructura.yaml, figuras.yaml, citas.yaml, referencias.yaml, formato.yaml
│   └── schema/rule.schema.json
├── prompts/sugerencia/ # v1.md, v2.md, … (versionados)
├── specs/              # 00-producto.md, formato-reglas.md, _template.md, US-nn.md
├── tests/              # test_usNN_*.py, rules/test_RE-nn.py, fixtures/pdfs/
├── tools/              # herramientas del proceso: spec_review/ (D-07), eval_dataset/ (D-09)
├── evaluacion/         # manifest.json y resultados/ versionados; dataset/ (PDFs) se regenera con la semilla
├── docs/               # plantillas oficiales, innosoft.cls, diagramas
├── alembic/
├── docker-compose.yml
└── .github/workflows/ci.yml
```

## 14. Proceso de desarrollo

- **Scrum:** sprints de 2 semanas. Fase 1: del 14-sep al 04-dic-2026 (Sprints 1-6). Fase 2: del 04-ene al 26-mar-2027
  (Sprints 7-12). Product Owner y Scrum Master asumidos por los dos developers.
- **Priorización:** RICE (`priorizacion_rice_sprint1.xlsx`); release R1 = MVP (Fases 1 y 2), R2 = mejoras, R3 = futuro.
  El plan vigente está en la hoja *Replan 10-nov*.
- **Ciclo SDD por historia:** Especificar → Revisar → Planificar → Implementar → Verificar → Cerrar (ver `README.md`).
  La fase *Revisar* la ejecuta primero el sistema multiagente de D-07; la aprobación humana la ratifica después.
- **Definition of Done:**
  1. La spec existe, pasó la revisión multiagente (D-07), fue ratificada por el equipo y coincide con lo implementado.
  2. Pruebas Pytest en verde en GitHub Actions (mientras el flujo esté desactivado rige D-08).
  3. Código en `main` mediante pull request revisado.
  4. Cada hallazgo devuelto tiene `rule_id` trazable a `rules/*.yaml`.
  5. Demo reproducible con `scripts/demo.ps1` (o `docker compose up`) + `curl` en la Sprint Review.

## 15. Glosario

| Término | Definición |
|---|---|
| Hallazgo (`Finding`) | Incumplimiento de una regla detectado por el motor, con ubicación y evidencia. |
| Sugerencia | Redacción del hallazgo dirigida al autor (LLM, fallback o manual). |
| Fallback determinístico | Sugerencia construida con el `mensaje` de la regla cuando el LLM no está disponible o responde mal. |
| Walking skeleton | Versión mínima del flujo de punta a punta (historias ★ del User Story Map). |
| Discusión (OJS) | Hilo de mensajes (*query*) asociado a una etapa del envío en OJS. |
| Tipo de artículo | `corto`, `original` o `revision`, derivado de la sección de OJS. |

## 16. Consistencia entre artefactos (pendiente de corregir)

Se revisaron los diagramas contra el catálogo y el Excel. Se adoptan los nombres de la columna **Canónico**; el artefacto
de la columna **Corregir** debe actualizarse.

| Tema | Canónico | Corregir |
|---|---|---|
| Carpeta de reglas | `rules/innosoft/*.yaml` (catálogo, Excel, DoD) | ✅ Corregido en el diagrama de clases |
| Plantilla de prompt | `prompts/sugerencia/vN.md` | ✅ Corregido en el diagrama de clases |
| Endpoints de revisión | `GET /queue`, `POST /decisions` (diagrama de despliegue) | — (specs US-19 y US-21 alineadas) |
| Estados de sugerencia | Código: `proposed / accepted / edited / rejected`; diagrama: *propuesta / aceptada / editada / rechazada* | Equivalentes; no requiere cambio |

## 17. Decisiones de la revisión

| ID | Decisión | Specs afectadas |
|---|---|---|
| D-01 | Un reenvío idéntico (mismo `submission_id` y `sha256`) devuelve el manuscrito existente con `200 OK`; no se duplica ni se re-analiza. | US-01, US-31 |
| D-02 | RE-22 (figura dentro de márgenes) sale de US-10 y se evalúa en US-35. | US-10, US-35, formato-reglas |
| D-03 | Supuesto aprobado para RE-20: mínimo 531 × 1328 px (alto × ancho) para toda figura raster; la variante panorámica 200 × 500 se añadirá al YAML si la revista la precisa. | US-10, formato-reglas |
| D-04 | Procesamiento asíncrono con `BackgroundTasks` de FastAPI en la primera etapa; Celery + Redis se incorporan después sin cambiar los contratos. | US-00, US-01, 00-producto |
| D-05 | **Entrega en dos fases.** Fase 1 (hasta el 04-dic-2026): agente *headless*, sin conexión con OJS; entra un PDF por la API y salen hallazgos y sugerencias por la API. Fase 2 (04-ene → 26-mar-2027): plugin de OJS, revisión del editor, publicación, pruebas de integración y evaluación con editores. Motivo: no hay acceso al servidor de OJS y el curso Tesis II cierra en diciembre. | 00-producto, US-02, US-19, US-21, US-24 (pasan a la Fase 2); US-03 (metadatos por la API) |
| D-06 | **Gemini es parte del producto en las dos fases.** Se accede por Vertex AI; el proyecto, las API y las credenciales se gestionan con la CLI `gcloud`. Presupuesto: 10 USD al mes, con alerta de presupuesto y tope de tokens por ejecución. | US-15..US-18, US-29 |
| D-07 | **Revisión de specs asistida por un sistema multiagente** (Google ADK, `tools/spec_review/`). Una spec con veredicto favorable pasa a `Revisada (IA)` y **puede implementarse**; el equipo la ratifica después (`Aprobada`). Si el equipo la observa, se corrigen la spec y el código. El sistema solo lee specs, catálogo y reglas; nunca `muestras/`. | Todas las specs en `Borrador`; `specs/README.md`; `CLAUDE.md` |
| D-08 | **Integración continua desactivada temporalmente.** GitHub no inicia los trabajos de Actions porque la cuenta tiene un bloqueo de facturación sin causa visible (plan gratuito, sin consumo ni pagos); el flujo `CI` se desactivó el 10-nov-2026. Mientras dure, el punto 2 de la Definition of Done **no bloquea**: una historia se cierra con el `pytest` del ciclo SDD en verde y se asume que el flujo pasaría en GitHub Actions. Ninguna corrida de Actions respalda ese supuesto: al reactivar el flujo (`gh workflow enable ci.yml`) se relanza sobre `main` y se corrige lo que falle. | DoD (§14), todas las historias |

| D-09 | **La evaluación de la Fase 1 usa un dataset sintético en lugar de un corpus anotado.** Los manuscritos se generan con las plantillas oficiales de la revista (LaTeX y Word) y con defectos inyectados a partir de una semilla, de modo que la verdad de referencia se conoce por construcción y no hay datos personales. La verdad se fija sobre el PDF que recibe el agente y se comprueba con una librería distinta de la que usa el agente (pypdf frente a PyMuPDF); lo que el autor incrustó se guarda aparte para medir el efecto de la conversión a PDF. Gemini (D-06) solo redacta los textos de relleno. La herramienta vive en `tools/eval_dataset/` y no forma parte del producto. Límite declarado: mide la corrección frente a defectos controlados, no el desempeño con manuscritos reales; la evaluación con editores y manuscritos reales sigue en la Fase 2 (D-05). | 00-producto §1; métricas de todas las reglas D; Capítulos III y IV de la tesis |
| D-10 | **Cierre de la Fase 1 con alcance reducido (10-dic-2026).** La Fase 1 se cierra con lo implementado: US-00, US-01, US-04, US-06, US-09 y US-10, las reglas RE-20 y RE-21 y la evaluación con el dataset sintético del corte del 18-nov-2026 (D-09). Pasan a la Fase 2 (2027): las historias de los Sprints 5 y 6 (US-03, US-05, US-07, US-08, US-11, US-12, US-13, US-15 a US-18, US-20 y US-28), la corrección de los tres defectos de US-06 que encontró la evaluación, la integración con OJS y la revisión del editor (D-05), y la evaluación contra una verdad de referencia de manuscritos reales con editores (tasa de aceptación y tiempo de revisión). Gemini sigue siendo parte del producto (D-06); solo se aplaza su entrada al flujo. Los objetivos y el título de la tesis no cambian. El calendario de la Fase 2 se replanifica en enero de 2027. Motivo: los Sprints 5 y 6 cerraron sin historias nuevas. Decisión del usuario; pendiente de ratificar por Dev B y de validar con el asesor. | 00-producto §1; historias de los Sprints 5 y 6; US-06; Capítulos II, III y IV y conclusiones de la tesis |

## 18. Preguntas abiertas

- [ ] ¿Quién hará las veces de *stakeholder* editorial en las Sprint Reviews (editor jefe de Innosoft)?
- [x] Corpus para medir precisión y recall en la Fase 1: dataset sintético (D-09). El uso de manuscritos históricos, con su autorización, se decide para la Fase 2.
- [ ] Hosting del servidor del agente: ¿infraestructura de la universidad o nube?
- [x] Cuenta y presupuesto de Gemini: Vertex AI con la CLI `gcloud`, 10 USD al mes (D-06).
- [ ] Acceso al servidor de OJS de Innosoft (o instancia de prueba) antes del 04-ene-2027, inicio de la Fase 2.
- [ ] Validar con el asesor el plan en dos fases, el cierre de la Fase 1 con alcance reducido (D-10) y el calendario de 2027, que se replanifica en enero.
- [ ] Decisión de la revista sobre RE-21 en manuscritos de Word (la conversión a PDF baja las figuras a unos 200 ppp); se presenta al inicio de la Fase 2.
- [ ] Bloqueo de facturación de la cuenta de GitHub: pedir a GitHub Support que lo retire y reactivar el flujo `CI` (D-08).

## 19. Aprobación

| Rol | Estado | Fecha | Firma / PR |
|---|---|---|---|
| Developer A (PO / SM) | Aprobada | 2026-09-29 | |
| Developer B | Aprobada | 2026-09-29 | |

## Historial de cambios

| Versión | Fecha | Autor | Cambio |
|---|---|---|---|
| 0.1 | 2026-09-29 | Equipo | Borrador inicial a partir del catálogo v1.0, la priorización RICE y los diagramas de clases y despliegue. |
| 1.0 | 2026-09-29 | Dev A, Dev B | Aprobada. Incorpora las decisiones D-01 a D-04 y la corrección de rutas del diagrama de clases. |
| 1.1 | 2026-11-10 | Dev A | Decisiones D-05 (entrega en dos fases: *headless* hasta dic-2026, OJS en 2027), D-06 (Gemini en Vertex AI, 10 USD/mes) y D-07 (revisión multiagente de specs). Pendiente de ratificar por Dev B. |
| 1.2 | 2026-11-10 | Dev A | Decisión D-08: integración continua desactivada temporalmente por el bloqueo de la cuenta de GitHub; el punto 2 de la DoD no bloquea mientras dure. |
| 1.3 | 2026-11-18 | Dev A | Decisión D-09: la evaluación de la Fase 1 se hace con un dataset sintético (`tools/eval_dataset/`) en lugar de un corpus anotado. Pendiente de ratificar por Dev B y de validar con el asesor. |
| 1.4 | 2026-12-10 | Dev A | Decisión D-10: la Fase 1 se cierra con lo implementado y la evaluación sintética; las historias de los Sprints 5 y 6, las sugerencias con Gemini y la evaluación con manuscritos reales y editores pasan a la Fase 2. Pendiente de ratificar por Dev B y de validar con el asesor. |
