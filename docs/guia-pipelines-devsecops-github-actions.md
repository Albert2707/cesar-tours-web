# Guía práctica: pipelines DevSecOps con GitHub Actions

> **De "¿qué es un YAML?" a un pipeline que bloquea los Pull Requests inseguros** con escaneo de secretos, SAST, SCA y DAST.
>
> Las versiones de herramientas, actions e imágenes de esta guía se verificaron el **30 de noviembre de 2026**. Con el tiempo saldrán versiones nuevas: en la [Parte 5](#53-regla-2-fija-las-actions-por-sha-y-las-imágenes-por-digest) aprenderás cómo actualizarlas de forma segura.

---

## Índice

- [Cómo usar esta guía](#cómo-usar-esta-guía)
- [Parte 1 — Conceptos: CI/CD, pipelines y DevSecOps](#parte-1--conceptos-cicd-pipelines-y-devsecops)
- [Parte 2 — YAML desde cero](#parte-2--yaml-desde-cero)
- [Parte 3 — Tu primer workflow](#parte-3--tu-primer-workflow)
- [Parte 4 — Triggers: cuándo se ejecuta un pipeline](#parte-4--triggers-cuándo-se-ejecuta-un-pipeline)
- [Parte 5 — Seguridad del propio pipeline](#parte-5--seguridad-del-propio-pipeline)
- [Parte 6 — Laboratorios de escaneo de seguridad](#parte-6--laboratorios-de-escaneo-de-seguridad)
- [Parte 7 — Unir todo: orquestador y Security Gate](#parte-7--unir-todo-orquestador-y-security-gate-avanzado)
- [Parte 8 — Reportes y visibilidad](#parte-8--reportes-y-visibilidad)
- [Parte 9 — Ejercicio de auditoría: ¿qué está mal en este workflow?](#parte-9--ejercicio-de-auditoría-qué-está-mal-en-este-workflow)
- [Parte 10 — Adaptar los pipelines a tu proyecto](#parte-10--adaptar-los-pipelines-a-tu-proyecto)
- [Parte 11 — Solución de problemas](#parte-11--solución-de-problemas)
- [Parte 12 — Entregables sugeridos](#parte-12--entregables-sugeridos)
- [Anexo A — Nota para el docente: conectar con las políticas de PR](#anexo-a--nota-para-el-docente-conectar-con-las-políticas-de-pr)
- [Anexo B — Glosario](#anexo-b--glosario)
- [Anexo C — Referencias](#anexo-c--referencias)

---

## Cómo usar esta guía

### Al terminar podrás

1. Explicar qué es un pipeline de CI/CD y por qué la seguridad debe estar *dentro* de él (DevSecOps).
2. Leer y escribir YAML sin miedo a la indentación.
3. Crear workflows de GitHub Actions y entender cada línea: `on`, `jobs`, `steps`, `uses`, `run`, `permissions`, etc.
4. Elegir el **trigger** correcto y predecir cuándo se ejecuta un workflow (y con qué código).
5. Proteger el propio pipeline: permisos mínimos, actions fijadas por SHA, manejo de secretos y prevención de inyecciones.
6. Construir pipelines de **escaneo de secretos, SAST, SCA y DAST** que **fallen** cuando encuentran algo grave, para que un PR no se pueda completar hasta que se corrija.

### Requisitos previos

- Cuenta de GitHub y un repositorio propio para practicar. **Recomendado: repositorio público**, porque varias funciones de seguridad de GitHub son gratuitas solo en repos públicos (lo indicamos donde aplica).
- Git básico: `clone`, `branch`, `add`, `commit`, `push` y abrir un Pull Request.
- Un editor. En VS Code, instala las extensiones **GitHub Actions** (de GitHub) y **YAML** (de Red Hat): marcan errores mientras escribes.

### Convenciones

| Marca | Significado |
|---|---|
| `# [CAMBIAR]` | Valor de ejemplo que **debes adaptar a tu proyecto**. Los ejemplos usan la API de demostración **Swagger Petstore** y un proyecto Node.js. Para encontrarlos todos: `grep -rn "\[CAMBIAR\]" .github/` |
| ✅ / ❌ | Práctica correcta / práctica incorrecta (¡no copies las ❌!). |
| ⚠️ | Advertencia de seguridad importante. |
| 🧪 | Experimento o ejercicio para hacer en tu repo. |

### Mapa de laboratorios

| Lab | Qué construyes | Archivo |
|---|---|---|
| 1 | Hola Mundo | `.github/workflows/hola-mundo.yml` |
| 2 | Explorador de eventos (triggers) | `.github/workflows/explorador-eventos.yml` |
| 3 | Un pipeline que revisa pipelines | `.github/workflows/lint-workflows.yml` |
| 4 | Escaneo de secretos (Gitleaks) | `.github/workflows/secretos.yml` |
| 5 | SAST (Semgrep) | `.github/workflows/sast.yml` |
| 6 | SCA (OSV-Scanner + Dependency Review) | `.github/workflows/sca.yml` |
| 7 | DAST (OWASP ZAP contra Petstore) | `.github/workflows/dast.yml` |
| 8 | Orquestador + Security Gate (avanzado) | `.github/workflows/devsecops.yml` |

---

## Parte 1 — Conceptos: CI/CD, pipelines y DevSecOps

### 1.1 ¿Qué es CI/CD?

- **CI (Integración Continua):** cada vez que alguien sube código, un sistema automático lo descarga, lo compila, lo prueba y lo analiza. El objetivo es detectar problemas **minutos** después de introducirlos, no semanas después.
- **CD (Entrega/Despliegue Continuo):** si todo pasó, el sistema puede empaquetar y desplegar la aplicación automáticamente.

### 1.2 ¿Qué es un pipeline?

Un **pipeline** es la secuencia automatizada de etapas por las que pasa el código. Piensa en una **línea de ensamblaje con puestos de control de calidad**: si un puesto detecta un defecto, la pieza no avanza.

```mermaid
flowchart LR
    A[👩‍💻 Commit] --> B[Pull Request]
    B --> C{Controles automáticos}
    C --> C1[Secretos]
    C --> C2[SAST]
    C --> C3[SCA]
    C --> C4[DAST]
    C1 & C2 & C3 & C4 --> D{¿Todo en verde?}
    D -- Sí --> E[✅ Se permite el merge]
    D -- No --> F[⛔ PR bloqueado hasta corregir]
```

### 1.3 DevSecOps y "shift left"

**DevSecOps** significa integrar la seguridad en el flujo de desarrollo, en lugar de dejarla para una auditoría al final. **Shift left** ("mover a la izquierda") significa detectar los problemas lo más temprano posible en la línea de tiempo del desarrollo, porque mientras antes se encuentra una vulnerabilidad, más barato es corregirla.

El pipeline es el lugar ideal para esto: **se ejecuta siempre, para todos, de la misma forma**, y no depende de que alguien se acuerde de revisar.

### 1.4 Vocabulario de GitHub Actions

| Término | Qué es | Ejemplo |
|---|---|---|
| **Workflow** | Un proceso automatizado definido en un archivo YAML dentro de `.github/workflows/`. | `sast.yml` |
| **Evento / trigger** | Lo que hace que el workflow arranque. | `push`, `pull_request` |
| **Job** | Un grupo de pasos que se ejecuta en **una misma máquina**. Los jobs de un workflow corren **en paralelo** salvo que digas lo contrario. | `semgrep` |
| **Step (paso)** | Una tarea dentro de un job. Puede ser un comando (`run`) o una action (`uses`). | `run: npm test` |
| **Action** | Un bloque reutilizable que alguien publicó (o tú mismo). | `actions/checkout` |
| **Runner** | La máquina (virtual) que ejecuta un job. GitHub presta runners Linux, Windows y macOS. | `ubuntu-latest` |
| **Artifact** | Un archivo que un job guarda para descargarlo después (por ejemplo, un reporte). | `semgrep.sarif` |
| **Secret** | Un valor sensible guardado cifrado en GitHub (tokens, contraseñas). | `secrets.DEFECTDOJO_TOKEN` |
| **Variable** | Un valor de configuración **no** sensible. | `vars.ENTORNO` |
| **Check** | El resultado (✅/❌) que cada job publica en el commit o PR. **Las políticas de PR se basan en los checks.** | `SAST (Semgrep)` |

```mermaid
flowchart TB
    E([Evento: pull_request]) --> W[Workflow: sast.yml]
    W --> J1[Job: semgrep<br/>runner ubuntu-latest]
    W --> J2[Job: otro-job<br/>en paralelo]
    J1 --> S1[Step 1: checkout]
    S1 --> S2[Step 2: ejecutar Semgrep]
    S2 --> S3[Step 3: guardar reporte]
```

---

## Parte 2 — YAML desde cero

### 2.1 ¿Qué es YAML?

**YAML** ("YAML Ain't Markup Language") es un formato de texto para escribir **datos estructurados** de forma legible para humanos. Es lo mismo que JSON, pero sin llaves ni comillas obligatorias: la estructura se expresa con **indentación**. GitHub Actions, Kubernetes, Docker Compose y muchas otras herramientas lo usan para su configuración.

### 2.2 El mismo dato en JSON y en YAML

```json
{
  "curso": "DevSecOps",
  "activo": true,
  "creditos": 4,
  "herramientas": ["Semgrep", "ZAP"],
  "profesor": { "nombre": "Ana", "correo": "ana@ejemplo.edu" }
}
```

```yaml
curso: DevSecOps
activo: true
creditos: 4
herramientas:
  - Semgrep
  - ZAP
profesor:
  nombre: Ana
  correo: ana@ejemplo.edu
```

### 2.3 Las seis reglas que necesitas

**1. Indentación con espacios, nunca tabulaciones.** Usa 2 espacios por nivel. Un tabulador rompe el archivo.

**2. `clave: valor` con un espacio después de los dos puntos.**

```yaml
nombre: Semgrep     # ✅
nombre:Semgrep      # ❌ falta el espacio: YAML lo lee como un texto, no como clave-valor
```

**3. Las listas usan guion y espacio (`- `).**

```yaml
ramas:
  - main
  - develop
# Forma corta equivalente (estilo JSON):
ramas: [main, develop]
```

**4. Los mapas (objetos) se anidan con indentación.**

```yaml
servidor:
  host: localhost
  puerto: 8080
```

**5. Listas de mapas: el patrón más importante de GitHub Actions.** Cada `- ` abre un **elemento nuevo** de la lista; las claves alineadas debajo pertenecen a ese mismo elemento.

```yaml
steps:
  - name: Paso 1          # ← empieza el elemento 1
    run: echo "uno"       #   (sigue el elemento 1: alineado con "name")
  - name: Paso 2          # ← empieza el elemento 2
    uses: actions/checkout@...
    with:                 #   mapa dentro del elemento 2
      fetch-depth: 0
```

**6. Los comentarios empiezan con `#`.** Todo lo que sigue al `#` en esa línea se ignora.

### 2.4 Tipos de datos y cuándo usar comillas

YAML adivina el tipo de cada valor, y a veces adivina mal:

| Escribes | YAML entiende | Problema |
|---|---|---|
| `version: 3.10` | el número `3.1` | ¡Se pierde el cero! Usa `version: '3.10'` |
| `activo: yes` | según el parser, el booleano `true` | Usa `true`/`false` explícitos |
| `codigo: 0755` | puede leerse como número octal | Usa comillas: `'0755'` |
| `mensaje: Error: falló` | error de sintaxis | Un `: ` dentro del valor confunde a YAML |
| `patron: *.js` | error (`*` tiene significado especial) | Usa `'*.js'` |

> **Regla práctica:** si un valor contiene `: `, ` #`, empieza con `*`, `&`, `!`, `{`, `[`, `@`, `%` o una comilla invertida, o es una versión con decimales, **ponlo entre comillas**.

### 2.5 Texto de varias líneas: `|` y `>`

```yaml
# | (literal): respeta los saltos de línea. Es el que usarás para scripts.
script: |
  echo "línea 1"
  echo "línea 2"

# > (plegado): une las líneas con espacios. Útil para textos largos u opciones.
descripcion: >
  Este texto largo
  queda en una sola línea.

# >- : igual que >, pero sin salto de línea al final.
```

### 2.6 Errores típicos de YAML

| Síntoma | Causa probable |
|---|---|
| `found character that cannot start any token` | Hay una **tabulación** en la indentación. |
| `mapping values are not allowed in this context` | Un valor sin comillas contiene `: `. **Caso real:** `run: echo "Motivo: $M"` falla porque el valor empieza sin comillas y contiene `: `. Solución: usa un bloque `run: \|` o pon todo el valor entre comillas simples. |
| `did not find expected key` / `bad indentation` | Indentación inconsistente: un elemento está más o menos indentado que sus hermanos. |
| La clave existe, pero GitHub la ignora | Error de escritura (`job:` en lugar de `jobs:`, `step:` en lugar de `steps:`). |
| Dos claves iguales en el mismo nivel | YAML se queda con la última sin avisar. |

> 💡 Herramientas que te ayudan: la extensión YAML de VS Code, `yamllint` y, para workflows, **actionlint** (lo automatizamos en el [Lab 3](#511-lab-3-un-pipeline-que-revisa-pipelines)).

### 2.7 🧪 Ejercicio

Convierte este JSON a YAML y valídalo en tu editor:

```json
{ "app": "petstore", "puertos": [8080, 8443], "db": { "motor": "postgres", "version": "16.4" } }
```

<details>
<summary>Ver solución</summary>

```yaml
app: petstore
puertos:
  - 8080
  - 8443
db:
  motor: postgres
  version: '16.4'   # entre comillas para que siga siendo texto
```

</details>

---

## Parte 3 — Tu primer workflow

### 3.1 Dónde viven los workflows

GitHub busca workflows **únicamente** en la carpeta `.github/workflows/` de tu repositorio, con extensión `.yml` o `.yaml`:

```text
mi-repo/
├── .github/
│   └── workflows/
│       ├── hola-mundo.yml
│       └── sast.yml
├── src/
└── package.json
```

### 3.2 Lab 1: Hola Mundo

Crea el archivo `.github/workflows/hola-mundo.yml`:

```yaml
# .github/workflows/hola-mundo.yml
name: Hola Mundo                       # Nombre que verás en la pestaña "Actions"

on:                                    # ¿CUÁNDO se ejecuta? (triggers / eventos)
  push:
    branches: [main]                   # cuando alguien hace push a main...
  workflow_dispatch:                   # ...o cuando lo lanzas a mano desde la web

permissions:
  contents: read                       # el token de este workflow solo puede LEER el repo

jobs:                                  # ¿QUÉ se ejecuta?
  saludar:                             # id del job (sin espacios ni acentos)
    name: Saludar                      # nombre visible del job (= nombre del "check")
    runs-on: ubuntu-latest             # ¿DÓNDE? máquina virtual Linux que presta GitHub
    timeout-minutes: 5                 # nunca dejes un job sin límite de tiempo
    steps:                             # pasos: se ejecutan en orden, uno tras otro
      - name: Decir hola
        run: echo "¡Hola, DevSecOps!"

      - name: Mostrar información del entorno
        run: |
          echo "Sistema operativo: $RUNNER_OS"
          echo "Repositorio:       $GITHUB_REPOSITORY"
          echo "Commit:            $GITHUB_SHA"
          echo "Lo disparó:        $GITHUB_ACTOR con el evento $GITHUB_EVENT_NAME"

      - name: Descargar el código del repositorio
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Listar los archivos descargados
        run: ls -la
```

**Pasos:**

1. Crea el archivo (desde tu editor, o en GitHub: **Add file → Create new file** y escribe la ruta completa `.github/workflows/hola-mundo.yml`).
2. Haz commit y push a `main`.
3. Ve a la pestaña **Actions** del repositorio. Verás el run "Hola Mundo". Entra, abre el job **Saludar** y expande cada paso para leer su salida.
4. Ejecútalo a mano: **Actions → Hola Mundo → Run workflow**. Eso funciona gracias a `workflow_dispatch`.

> 🔎 ¿Por qué `actions/checkout` tiene un código tan largo (`@3d3c42e…`) en lugar de `@v7`? Es una medida de seguridad que explicamos en la [Parte 5](#53-regla-2-fija-las-actions-por-sha-y-las-imágenes-por-digest). Por ahora, cópialo tal cual.

> 🔎 Fíjate en algo importante: **el runner empieza vacío**. Sin el paso `checkout`, el job no tiene tu código. Cada job arranca en una máquina nueva y limpia, que se destruye al terminar.

### 3.3 Anatomía de un workflow

| Clave | Nivel | Para qué sirve |
|---|---|---|
| `name` | workflow / job / step | Nombre visible. El `name` del **job** es el nombre del **check** que verás en el PR. |
| `on` | workflow | Los **eventos** que disparan el workflow ([Parte 4](#parte-4--triggers-cuándo-se-ejecuta-un-pipeline)). |
| `permissions` | workflow / job | Qué puede hacer el token automático `GITHUB_TOKEN` ([Parte 5](#52-regla-1-mínimo-privilegio-con-permissions)). |
| `env` | workflow / job / step | Variables de entorno disponibles para los pasos. |
| `defaults.run.shell` | workflow / job | Shell por defecto para los `run`. |
| `concurrency` | workflow / job | Evita ejecuciones duplicadas en paralelo. |
| `jobs.<id>` | workflow | Cada job. El `<id>` se usa para referenciarlo (por ejemplo, en `needs`). |
| `runs-on` | job | Tipo de runner: `ubuntu-latest`, `windows-latest`, `macos-latest`. |
| `timeout-minutes` | job / step | Tiempo máximo. Por defecto son **360 minutos**; ponle siempre un límite razonable. |
| `needs` | job | Este job espera a que terminen otros jobs. |
| `if` | job / step | Condición para ejecutar el job o el paso. |
| `services` | job | Contenedores auxiliares (bases de datos, la app a probar...). |
| `strategy.matrix` | job | Ejecuta el mismo job con distintas combinaciones de valores. |
| `steps` | job | Lista ordenada de pasos. |
| `uses` | step | Ejecuta una **action**. |
| `run` | step | Ejecuta **comandos** de shell. |
| `with` | step | Parámetros (inputs) para una action. |
| `id` | step | Identificador para leer los outputs del paso desde otros pasos. |
| `continue-on-error` | job / step | Si es `true`, un fallo no detiene el job. ⚠️ Úsalo con cuidado: puede ocultar fallos de seguridad. |

### 3.4 `uses` frente a `run`

```yaml
steps:
  # uses: reutiliza código publicado como action (con sus parámetros en "with")
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    with:
      fetch-depth: 0

  # run: ejecuta comandos en la shell del runner
  - run: |
      npm ci
      npm test
```

> ⚠️ Una action es **código de un tercero que se ejecuta con acceso a tu repositorio y tus secretos**. Elegirla es una decisión de seguridad ([Parte 5](#58-regla-7-elige-actions-de-terceros-con-criterio)).

### 3.5 Contextos y expresiones `${{ }}`

Todo lo que está entre `${{` y `}}` es una **expresión** que GitHub evalúa **antes** de ejecutar el paso. Los **contextos** son objetos con información del run:

| Contexto | Contiene | Ejemplo |
|---|---|---|
| `github` | Datos del evento y del repositorio | `github.event_name`, `github.ref`, `github.sha` |
| `env` | Variables definidas con `env:` | `env.OPENAPI_URL` |
| `vars` | Variables de configuración del repo u organización | `vars.ENTORNO` |
| `secrets` | Secretos | `secrets.DEFECTDOJO_TOKEN` |
| `inputs` | Parámetros de `workflow_dispatch` o `workflow_call` | `inputs.motivo` |
| `steps` | Outputs de pasos anteriores (con `id`) | `steps.zap.outputs.codigo` |
| `needs` | Resultado y outputs de los jobs de los que dependes | `needs.sast.result` |
| `matrix` | Valores de la combinación actual de la matriz | `matrix.node` |
| `runner` | Datos del runner | `runner.os` |

**Funciones útiles:** `contains()`, `startsWith()`, `endsWith()`, `format()`, `join()`, `toJSON()`, `fromJSON()`, `hashFiles()`.

> ⚠️ **Muy importante:** `${{ }}` se reemplaza como **texto** dentro del script *antes* de que se ejecute. Si metes datos controlados por otra persona (como el título de un PR) directamente en un `run:`, esa persona puede inyectar comandos. Verás cómo evitarlo en la [Regla 4](#55-regla-4-nunca-interpoles-datos-no-confiables-en-run).

### 3.6 Pasar datos entre pasos y jobs

GitHub expone "archivos especiales" en variables de entorno:

| Archivo | Para qué |
|---|---|
| `$GITHUB_OUTPUT` | Definir **outputs** de un paso: `echo "codigo=0" >> "$GITHUB_OUTPUT"` |
| `$GITHUB_ENV` | Crear variables de entorno para los **pasos siguientes** del mismo job |
| `$GITHUB_STEP_SUMMARY` | Escribir Markdown que aparece en la página **Summary** del run |
| `$GITHUB_PATH` | Añadir carpetas al `PATH` de los pasos siguientes |

```yaml
jobs:
  preparar:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.calc.outputs.version }}   # expone el output del paso como output del job
    steps:
      - id: calc
        run: echo "version=1.2.3" >> "$GITHUB_OUTPUT"

  usar:
    needs: preparar                                  # espera a "preparar" y accede a sus outputs
    runs-on: ubuntu-latest
    steps:
      - env:
          VERSION: ${{ needs.preparar.outputs.version }}
        run: |
          echo "Versión calculada: $VERSION"
```

### 3.7 Condiciones y funciones de estado

| Expresión | El paso o job se ejecuta... |
|---|---|
| *(sin `if`)* o `success()` | ...solo si todo lo anterior salió bien. |
| `failure()` | ...solo si algo anterior falló. |
| `always()` | ...siempre, falle lo que falle (incluso si se canceló). |
| `!cancelled()` | ...siempre, excepto si el run se canceló. |
| `github.event_name == 'pull_request'` | ...solo en pull requests. |

> En `if:` puedes omitir `${{ }}`: `if: github.event_name == 'pull_request'`.

Usaremos mucho `if: always()` para **guardar los reportes aunque el escaneo haya fallado**, porque justo cuando falla es cuando más necesitas el reporte.

### 3.8 Jobs en paralelo, en secuencia y matrices

```yaml
jobs:
  sast:            # sast y sca corren EN PARALELO
    runs-on: ubuntu-latest
    steps: [ ... ]
  sca:
    runs-on: ubuntu-latest
    steps: [ ... ]
  desplegar:
    needs: [sast, sca]   # corre DESPUÉS, y solo si ambos pasaron
    runs-on: ubuntu-latest
    steps: [ ... ]
```

Una **matriz** repite un job con distintos valores (por ejemplo, probar con varias versiones de Node):

```yaml
  pruebas:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [20, 22, 24]
    steps:
      - run: echo "Probando con Node ${{ matrix.node }}"
```

### 3.9 Comandos de workflow

Si imprimes ciertas líneas especiales, GitHub las interpreta:

```bash
echo "::notice::Mensaje informativo"
echo "::warning::Algo merece revisión"
echo "::error::Algo falló"              # aparece como anotación roja en el run y en el PR
echo "::group::Detalles"; echo "..."; echo "::endgroup::"   # sección plegable en el log
echo "::add-mask::$VALOR_SENSIBLE"      # oculta ese valor en el resto del log
```

**Lo más importante de esta sección:** un paso **falla** cuando su último comando termina con un **código de salida distinto de 0**. Un job falla si falla alguno de sus pasos. Y el check del PR se pone en rojo si el job falla. **Todo el sistema de "bloquear el PR" depende de que tus herramientas de seguridad devuelvan un código de salida distinto de cero cuando encuentran algo grave.**

---

## Parte 4 — Triggers: cuándo se ejecuta un pipeline

### 4.1 Eventos principales

| Evento | Se dispara cuando... | Uso típico en seguridad |
|---|---|---|
| `push` | Se suben commits a una rama o se crea un tag. | Escanear `main` después de cada merge. |
| `pull_request` | Se abre, actualiza o reabre un PR. | **El evento clave para bloquear PRs.** |
| `workflow_dispatch` | Alguien pulsa "Run workflow" (con parámetros opcionales). | Re-ejecutar un escaneo a demanda. |
| `schedule` | Llega la hora indicada en formato cron. | Escaneo nocturno o semanal (salen CVEs nuevos todos los días). |
| `workflow_call` | Otro workflow lo invoca (workflow **reutilizable**). | Centralizar los escaneos ([Parte 7](#parte-7--unir-todo-orquestador-y-security-gate-avanzado)). |
| `merge_group` | Un PR entra en la **merge queue**. | Necesario si tu repo usa merge queue con checks obligatorios. |
| `release` | Se publica una release. | Escaneo final antes de distribuir. |
| `pull_request_target` / `workflow_run` | Variantes con privilegios elevados. | ⚠️ **Peligrosos**: [sección 4.8](#48-triggers-peligrosos-pull_request_target-y-workflow_run). |

### 4.2 Filtros

```yaml
on:
  push:
    branches: [main, 'release/**']   # solo estas ramas ('**' incluye subcarpetas)
    tags: ['v*']                     # o tags que empiecen con v
    paths-ignore: ['docs/**', '**.md']   # no correr si SOLO cambió documentación
  pull_request:
    branches: [main]                 # ⚠️ en pull_request, "branches" es la rama DESTINO del PR
    types: [opened, synchronize, reopened]   # (estos tres son los valores por defecto)
    paths: ['src/**', 'package.json']        # correr solo si cambió algo de esto
```

> ⚠️ **Cuidado al combinar filtros `paths` con checks obligatorios:** si un workflow no se ejecuta por un filtro de rutas, su check **nunca se reporta** y el PR queda **bloqueado esperando** un check que no llegará. Por eso, en esta guía los workflows de seguridad **no usan filtros `paths`**.

### 4.3 Cómo funciona `pull_request` por dentro

Entender esto te evitará muchas confusiones:

1. **No se prueba tu commit tal cual, sino el resultado del merge.** GitHub crea un commit de merge temporal (tu rama + la rama destino) en `refs/pull/<número>/merge`. `github.sha` apunta a ese commit, no al último commit de tu rama.
2. **El workflow que corre es el de tu rama.** Si un PR modifica un archivo de `.github/workflows/`, se ejecuta la versión modificada. (Por eso los workflows deben estar protegidos: [Regla 8](#59-regla-8-protege-la-carpeta-githubworkflows).)
3. **Si el PR tiene conflictos de merge, los workflows de `pull_request` no se ejecutan.** Resuelve los conflictos primero.
4. **PRs desde forks:** el workflow **no recibe tus secretos** (salvo `GITHUB_TOKEN`, que llega en **solo lectura**). Así un desconocido no puede robarlos abriendo un PR. Tu pipeline debe funcionar sin secretos o degradar con elegancia.
5. Cada `push` a la rama del PR (`synchronize`) vuelve a ejecutar los workflows.

```mermaid
sequenceDiagram
    actor Dev as Estudiante
    participant GH as GitHub
    participant R as Runner
    Dev->>GH: git push (rama feature/login)
    Dev->>GH: Abre PR feature/login → main
    GH->>GH: Crea commit de merge temporal (refs/pull/7/merge)
    GH->>R: Evento pull_request → ejecuta workflows
    R-->>GH: Checks: Secretos ✅ SAST ❌ SCA ✅ DAST ✅
    GH-->>Dev: PR bloqueado: "SAST (Semgrep)" falló
    Dev->>GH: Corrige el código y hace push
    GH->>R: Evento pull_request (synchronize)
    R-->>GH: Todos los checks ✅
    GH-->>Dev: Merge permitido
```

### 4.4 `push`

- Corre sobre el commit que se subió (`github.sha`) en la rama indicada (`github.ref`, por ejemplo `refs/heads/main`).
- Combina bien con `pull_request`: el PR valida **antes** del merge y el `push` a `main` valida **después** (por si algo entró por otra vía).
- Un commit cuyo mensaje contiene `[skip ci]` no dispara workflows de `push` ni de `pull_request`.

### 4.5 `workflow_dispatch`: ejecución manual con parámetros

```yaml
on:
  workflow_dispatch:
    inputs:
      nivel:
        description: 'Nivel de escaneo'
        type: choice
        options: [rapido, completo]
        default: rapido
```

El botón **Run workflow** solo aparece si el archivo del workflow existe en la **rama por defecto** del repositorio.

### 4.6 `schedule`: ejecución programada (cron)

```yaml
on:
  schedule:
    - cron: '30 6 * * 1-5'   # 06:30 UTC de lunes a viernes
```

```text
┌──────── minuto (0-59)
│ ┌────── hora (0-23, en UTC)
│ │ ┌──── día del mes (1-31)
│ │ │ ┌── mes (1-12)
│ │ │ │ ┌ día de la semana (0-6, 0 = domingo)
│ │ │ │ │
30 6 * * 1-5
```

Detalles a recordar: la hora es **UTC**; solo corre en la **rama por defecto**; puede retrasarse en horas de mucha carga; el intervalo mínimo es de 5 minutos; y en repos públicos se **desactiva** tras 60 días sin actividad.

> 💡 ¿Por qué programar escaneos si ya escaneas en cada PR? Porque **todos los días se publican vulnerabilidades nuevas**. Una dependencia que ayer estaba limpia hoy puede tener un CVE crítico, aunque nadie haya tocado el código.

### 4.7 `workflow_call`: workflows reutilizables

Permite que un workflow "llame" a otro como si fuera una función. Lo usaremos en la [Parte 7](#parte-7--unir-todo-orquestador-y-security-gate-avanzado) para tener un único pipeline que orquesta todos los escaneos.

### 4.8 Triggers peligrosos: `pull_request_target` y `workflow_run`

- `pull_request_target` se ejecuta **en el contexto de la rama destino**, **con acceso a los secretos** y con un `GITHUB_TOKEN` que puede tener **permisos de escritura**, incluso para PRs desde forks.
- Si además haces checkout del código del PR y lo ejecutas (instalar dependencias, compilar, correr tests), **un atacante puede ejecutar su código con tus secretos**. Este patrón se conoce como *"pwn request"*.

```yaml
# ❌ NO HAGAS ESTO: código no confiable + secretos + permisos de escritura
on: pull_request_target
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@...
        with:
          ref: ${{ github.event.pull_request.head.sha }}   # el código del atacante
      - run: npm install && npm test                       # ...ejecutado con tus secretos
```

**Regla para esta materia:** para escanear PRs usa **siempre `pull_request`**. Desde la versión 7, `actions/checkout` incluso **bloquea por defecto** el checkout de PRs de forks en `pull_request_target` y `workflow_run`, justamente por este riesgo.

### 4.9 Lab 2: Explorador de eventos

Este workflow imprime qué evento lo disparó y con qué datos. Úsalo para **ver** las diferencias entre triggers.

````yaml
# .github/workflows/explorador-eventos.yml
name: Explorador de eventos

on:
  push:
    branches: [main, 'feature/**']     # main y cualquier rama que empiece con feature/
  pull_request:
    branches: [main]                   # PRs cuyo DESTINO es main
    types: [opened, synchronize, reopened]
  workflow_dispatch:
    inputs:
      motivo:
        description: '¿Por qué lo ejecutas manualmente?'
        required: true
        default: 'Prueba de clase'
        type: string
      detalle:
        description: 'Nivel de detalle'
        type: choice
        options: [basico, completo]
        default: basico
  schedule:
    - cron: '0 12 * * 1'               # Lunes a las 12:00 UTC

permissions:
  contents: read

jobs:
  explorar:
    name: Explorar evento
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Datos que tienen TODOS los eventos
        env:
          EVENTO: ${{ github.event_name }}
          REF: ${{ github.ref }}
          SHA: ${{ github.sha }}
          ACTOR: ${{ github.actor }}
        run: |
          echo "Evento: $EVENTO"
          echo "Ref:    $REF"
          echo "SHA:    $SHA"
          echo "Actor:  $ACTOR"

      - name: Solo si es un pull request
        if: github.event_name == 'pull_request'
        env:
          PR_NUMERO: ${{ github.event.pull_request.number }}
          PR_TITULO: ${{ github.event.pull_request.title }}   # dato NO confiable: siempre vía env
          RAMA_ORIGEN: ${{ github.head_ref }}
          RAMA_DESTINO: ${{ github.base_ref }}
        run: |
          echo "PR #$PR_NUMERO: $PR_TITULO"
          echo "Desde '$RAMA_ORIGEN' hacia '$RAMA_DESTINO'"

      - name: Solo si fue manual
        if: github.event_name == 'workflow_dispatch'
        env:
          MOTIVO: ${{ inputs.motivo }}
          DETALLE: ${{ inputs.detalle }}
        run: |
          echo "Ejecución manual. Motivo: $MOTIVO (detalle: $DETALLE)"

      - name: Guardar el evento completo en el resumen
        if: github.event_name != 'workflow_dispatch' || inputs.detalle == 'completo'
        run: |
          {
            echo "## Payload del evento \`$GITHUB_EVENT_NAME\`"
            echo '```json'
            jq . "$GITHUB_EVENT_PATH"
            echo '```'
          } >> "$GITHUB_STEP_SUMMARY"
````

> 🔎 El paso "Solo si fue manual" usa `run: |` aunque sea una sola línea. ¿Por qué? Porque el texto contiene `Motivo: ` y, sin el bloque `|`, YAML fallaría con *mapping values are not allowed* (lo viste en la [sección 2.6](#26-errores-típicos-de-yaml)).

**🧪 Experimentos** (anota qué ves en cada caso: evento, `ref` y `SHA`):

1. Haz push a `main`. → Evento `push`, `ref` = `refs/heads/main`.
2. Crea la rama `feature/prueba` y haz push. → También corre: coincide con `feature/**`.
3. Abre un PR de `feature/prueba` hacia `main`. → Evento `pull_request`, `ref` = `refs/pull/N/merge`. Compara el `SHA` con el de tu último commit: **son distintos** (es el commit de merge temporal).
4. Cambia el **título** del PR. → No pasa nada, porque `types` no incluye `edited`. Añade `edited` a la lista, haz push y vuelve a cambiar el título.
5. Ejecútalo manualmente con detalle `completo` y revisa la pestaña **Summary** del run.
6. Haz un commit con `[skip ci]` en el mensaje. → No se dispara nada.

---

## Parte 5 — Seguridad del propio pipeline

### 5.1 ¿Por qué alguien atacaría un pipeline?

Porque el pipeline tiene **todo lo que un atacante quiere**: acceso de escritura al código, secretos (llaves de la nube, tokens de despliegue) y la capacidad de publicar software que otros instalan. Dos casos reales:

- **tj-actions/changed-files (marzo de 2025, CVE-2025-30066).** Atacantes movieron los **tags** de versión de una action usada por unos 23 000 repositorios hacia un commit malicioso que imprimía los secretos del runner en los logs. Quien usaba `@v35` o `@v44` ejecutó el código malicioso **sin cambiar nada en su repo**.
- **aquasecurity/trivy-action (marzo de 2026, CVE-2026-33634).** Con credenciales robadas, los atacantes reescribieron 75 de los 76 tags de la action del escáner de seguridad Trivy y publicaron un binario malicioso con un *infostealer*. Ironía: era **una herramienta de seguridad** dentro de pipelines de seguridad. Quienes la tenían fijada por **SHA de commit** no se vieron afectados.

La lección: **tu pipeline de seguridad también necesita seguridad.** Estas son las reglas.

### 5.2 Regla 1: mínimo privilegio con `permissions`

Cada workflow recibe automáticamente un token, `GITHUB_TOKEN`. Según la configuración del repositorio u organización, ese token puede tener **permisos de escritura** sobre el código, los PRs, las releases... Si una action comprometida lo roba, puede usarlos.

```yaml
# ✅ Patrón de esta guía: nada por defecto, y cada job pide solo lo que necesita
permissions: {}

jobs:
  semgrep:
    permissions:
      contents: read          # leer el código: suficiente para escanear
```

| Permiso | Cuándo lo necesitas |
|---|---|
| `contents: read` | Hacer checkout del código (casi todos los jobs). |
| `security-events: write` | Subir resultados SARIF a la pestaña **Security** ([Parte 8](#82-pestaña-security-code-scanning)). |
| `pull-requests: write` | Comentar en un PR. |
| `issues: write` | Crear issues automáticamente. |
| `id-token: write` | Autenticarse en la nube con OIDC (sin secretos de larga duración). |

### 5.3 Regla 2: fija las actions por SHA y las imágenes por digest

Un tag como `@v7` es **una etiqueta móvil**: el dueño del repositorio (o un atacante con sus credenciales) puede moverla a otro código cuando quiera. Un **SHA de commit** es inmutable: identifica exactamente un contenido.

```yaml
- uses: actions/checkout@v7                                          # ❌ tag móvil
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1   ✅ SHA + comentario legible
```

**Cómo obtener el SHA de una versión:**

```bash
# Con GitHub CLI (devuelve el SHA del commit al que apunta el tag)
gh api repos/actions/checkout/commits/v7.0.1 --jq .sha

# Sin CLI: en GitHub, ve a Releases → elige la versión → haz clic en el commit → copia el SHA completo (40 caracteres)
```

Lo mismo aplica a las **imágenes de contenedores**: un tag como `:1.187.0` también se puede reemplazar. El **digest** (`@sha256:...`) es inmutable:

```bash
docker pull semgrep/semgrep:1.187.0
docker inspect --format '{{index .RepoDigests 0}}' semgrep/semgrep:1.187.0
# → semgrep/semgrep@sha256:0c8dfa7a...
```

En esta guía usamos el formato `imagen:tag@sha256:digest`: Docker usa el digest y el tag queda como referencia legible.

**¿Y cómo me entero de las versiones nuevas?** Con **Dependabot**, que abre PRs para actualizar las actions (actualiza el SHA *y* el comentario). Crea `.github/dependabot.yml`:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    cooldown:
      default-days: 7          # espera 7 días antes de proponer una versión recién publicada
    groups:
      actions:
        patterns: ['*']        # un solo PR semanal con todas las actualizaciones de actions

  - package-ecosystem: npm     # [CAMBIAR] pip, maven, gradle, nuget, gomod, composer, docker...
    directory: /
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
```

> 💡 El `cooldown` es una defensa contra la cadena de suministro: muchas versiones maliciosas se detectan y retiran en pocos días. Esperar antes de adoptar una versión nueva reduce el riesgo.
>
> ⚠️ Dependabot **no** actualiza las imágenes que usamos dentro de `docker run` en los scripts. Esas las actualizas a mano: revisa la release, obtén el nuevo digest y abre un PR.

### 5.4 Regla 3: maneja bien los secretos

- **Nunca** escribas un secreto en el código ni en el YAML. Guárdalo en **Settings → Secrets and variables → Actions**.
- Usa **Variables** (`vars.*`) para lo que no es sensible (URLs, IDs) y **Secrets** (`secrets.*`) para lo sensible.
- Pásalos a los scripts mediante `env:` **en el paso que los necesita**, no a nivel de todo el workflow (así no llegan a pasos o actions que no los necesitan).
- GitHub oculta (`***`) los secretos en los logs, pero **no** sus transformaciones: si imprimes un secreto en base64, aparecerá completo. Nunca hagas `echo` de un secreto.
- En PRs desde forks los secretos llegan **vacíos**: valida que existan antes de usarlos.
- Para la nube (AWS, Azure, GCP), prefiere **OIDC** (`id-token: write`) en lugar de llaves de larga duración.
- Para despliegues, usa **Environments** con revisores obligatorios: el job espera la aprobación de una persona antes de recibir los secretos de ese entorno.

```yaml
# ✅ Secreto solo en el paso que lo usa, y validado
- name: Enviar reporte
  env:
    API_TOKEN: ${{ secrets.API_TOKEN }}
  run: |
    if [ -z "$API_TOKEN" ]; then
      echo "::warning::No hay token (¿PR desde un fork?). Se omite el envío."
      exit 0
    fi
    curl --fail-with-body -H "Authorization: Token $API_TOKEN" ...
```

### 5.5 Regla 4: nunca interpoles datos no confiables en `run`

Recuerda que `${{ }}` se sustituye como **texto** dentro del script. Mira este workflow:

```yaml
# ❌ VULNERABLE a inyección de comandos
- name: Saludar al PR
  run: |
    echo "Revisando el PR: ${{ github.event.pull_request.title }}"
```

Si alguien abre un PR con este título:

```text
hola"; echo "INYECTADO: $(whoami)"; echo "
```

el script que realmente se ejecuta es:

```bash
echo "Revisando el PR: hola"; echo "INYECTADO: $(whoami)"; echo ""
```

…y el atacante ejecutó su propio comando en tu runner. En lugar de `whoami` podría robar el token o modificar artefactos.

```yaml
# ✅ SEGURO: el dato llega como variable de entorno; la shell nunca lo interpreta como código
- name: Saludar al PR
  env:
    TITULO: ${{ github.event.pull_request.title }}
  run: |
    echo "Revisando el PR: $TITULO"
```

**Datos que debes tratar como no confiables:** título y cuerpo de PRs e issues, comentarios, mensajes de commit, nombres de ramas (`github.head_ref`), datos del autor y, en general, cualquier cosa bajo `github.event.*` que un usuario pueda escribir.

### 5.6 Regla 5: `persist-credentials: false`

Por defecto, `actions/checkout` deja el token guardado en la configuración de git del runner para que los pasos siguientes puedan hacer `git push`. Un escáner no necesita hacer push, y cualquier herramienta que ejecutes después podría leer ese token.

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  with:
    persist-credentials: false   # ✅ en todos los workflows de esta guía
```

### 5.7 Regla 6: pon límites de tiempo y concurrencia

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}   # en PRs, cancela el run anterior si llega un push nuevo

jobs:
  escaneo:
    timeout-minutes: 15          # por defecto serían 360 minutos
```

### 5.8 Regla 7: elige actions de terceros con criterio

Antes de usar una action pregúntate:

- ¿Es **oficial** (`actions/*`, `github/*`) o de un **creador verificado**?
- ¿Tiene mantenimiento reciente, releases claras y una política de seguridad?
- ¿Puedo **leer su código**? ¿Qué permisos y secretos necesita?
- ¿Puedo lograr lo mismo con un comando `run` y una herramienta oficial fijada por versión? (En esta guía, la mayoría de los escáneres se ejecutan con `docker run` de su **imagen oficial fijada por digest**, en lugar de una action de terceros.)

Los administradores pueden restringir qué actions se permiten en **Settings → Actions → General → Allow select actions**.

### 5.9 Regla 8: protege la carpeta `.github/workflows`

Como viste en la [sección 4.3](#43-cómo-funciona-pull_request-por-dentro), un PR puede modificar los workflows y **su versión modificada es la que se ejecuta**. Alguien podría "apagar" un escaneo en su propio PR. Para evitarlo, el archivo `CODEOWNERS` exige que las personas responsables revisen cualquier cambio en los workflows:

```text
# .github/CODEOWNERS
/.github/   @usuario-del-docente      # [CAMBIAR] usuario o equipo responsable
```

(Este archivo funciona junto con las políticas de la rama; tu docente se encarga de esa parte.)

### 5.10 Checklist de hardening

- [ ] `permissions: {}` en el workflow y permisos mínimos por job.
- [ ] Todas las actions fijadas por **SHA completo** con comentario de versión.
- [ ] Imágenes de contenedor fijadas por **digest**.
- [ ] `persist-credentials: false` en cada checkout.
- [ ] Ningún `${{ github.event.* }}` (ni otros datos no confiables) dentro de un `run:`.
- [ ] Secretos solo vía `env:` en el paso que los usa; nunca impresos.
- [ ] Sin `pull_request_target` ni `workflow_run` con código del PR.
- [ ] `timeout-minutes` en cada job.
- [ ] Dependabot configurado para `github-actions`.
- [ ] `CODEOWNERS` cubriendo `.github/`.

### 5.11 Lab 3: un pipeline que revisa pipelines

Vamos a automatizar el checklist con dos herramientas:

- **actionlint:** detecta errores de sintaxis, expresiones inválidas y problemas en los scripts (incluye ShellCheck).
- **zizmor:** auditor de seguridad de GitHub Actions. Detecta inyecciones, permisos excesivos, actions sin fijar, imágenes sin digest, triggers peligrosos y más.

```yaml
# .github/workflows/lint-workflows.yml
name: Lint de workflows

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}                        # por defecto: ningún permiso (cada job pide lo suyo)

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

defaults:
  run:
    shell: bash                        # bash con "set -eo pipefail"

jobs:
  actionlint:
    name: Workflows (actionlint)
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      contents: read
    steps:
      - name: Descargar el código
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Revisar sintaxis y errores comunes
        run: |
          docker run --rm -v "$PWD:/repo" --workdir /repo \
            rhysd/actionlint:1.7.12@sha256:b1934ee5f1c509618f2508e6eb47ee0d3520686341fec936f3b79331f9315667 -color

  zizmor:
    name: Workflows (zizmor)
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      contents: read
    steps:
      - name: Descargar el código
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Auditar la seguridad de los workflows
        uses: zizmorcore/zizmor-action@1b4550e929643b8b26a62303c6bd64814271a4f1 # v0.9.2
        with:
          version: '1.33.1'
          advanced-security: false     # muestra los hallazgos en el log y falla si los hay
          min-severity: medium
```

**Qué observar:**

- Dos jobs **en paralelo**, cada uno con su propio check: `Workflows (actionlint)` y `Workflows (zizmor)`.
- `defaults.run.shell: bash` activa `pipefail`: si falla cualquier comando de una tubería (`cmd1 | cmd2`), el paso falla. Sin esa línea, GitHub usa `bash -e` sin `pipefail` y un error en `cmd1` podría pasar desapercibido.
- `min-severity: medium` es el **umbral**: los hallazgos informativos o de severidad baja se ignoran, y los de severidad media o mayor hacen fallar el job.

**🧪 Pruébalo:** en una rama, añade a los `steps` de `hola-mundo.yml` el paso vulnerable ❌ de la [Regla 4](#55-regla-4-nunca-interpoles-datos-no-confiables-en-run) y abre un PR. Ambos checks fallan: **zizmor** reporta `template-injection` (severidad alta) y **actionlint** advierte que `github.event.pull_request.title` *"is potentially untrusted"*. Después corrígelo con la versión ✅ (usando `env:`) y verifica que los checks vuelven a verde.

---

## Parte 6 — Laboratorios de escaneo de seguridad

### 6.1 Mapa de escaneos

| Tipo | Pregunta que responde | ¿Necesita la app corriendo? | Herramienta en esta guía | Falla cuando... |
|---|---|---|---|---|
| **Secretos** | ¿Subimos contraseñas, tokens o llaves al repositorio? | No | Gitleaks | Encuentra cualquier secreto en los commits. |
| **SAST** (*Static Application Security Testing*) | ¿Nuestro **código** tiene patrones vulnerables (inyección, XSS...)? | No | Semgrep | Hay hallazgos de severidad `ERROR`. |
| **SCA** (*Software Composition Analysis*) | ¿Nuestras **dependencias** de terceros tienen vulnerabilidades conocidas (CVE)? | No | OSV-Scanner + Dependency Review | Hay dependencias con vulnerabilidades conocidas. |
| **DAST** (*Dynamic Application Security Testing*) | ¿La aplicación **en ejecución** responde de forma insegura a ataques? | **Sí** | OWASP ZAP | Hay alertas que superan el umbral de riesgo y confianza. |

```mermaid
flowchart LR
    PR([pull_request]) --> L[Lint de workflows]
    PR --> S[Secretos<br/>Gitleaks]
    PR --> SA[SAST<br/>Semgrep]
    PR --> SC[SCA<br/>OSV-Scanner + Dependency Review]
    PR --> D[DAST<br/>ZAP vs. app en contenedor]
    L & S & SA & SC & D --> G{Security Gate}
    G -- todos ✅ --> M[Merge permitido]
    G -- alguno ❌ --> B[PR bloqueado]
```

### 6.2 El patrón común de todos los labs

Todos los workflows de seguridad siguen la misma estructura. Cuando la entiendas en uno, entenderás todos:

1. **Triggers:** `pull_request` hacia `main` (para bloquear), `push` a `main` (para vigilar lo que ya entró) y `workflow_dispatch` (para lanzarlo a mano).
2. **Hardening:** `permissions: {}`, `concurrency`, `timeout-minutes`, `persist-credentials: false`, actions por SHA.
3. **Herramienta empaquetada en una imagen Docker oficial, fijada por versión y digest**, ejecutada con `docker run`. Ventajas: no instalas nada en el runner, el resultado es reproducible y el mismo comando funciona en tu computadora.
4. **El código de salida es el contrato:** la herramienta devuelve `0` si todo está bien y un valor distinto de `0` si encontró algo que supera el **umbral**. Eso pone el check en rojo y, con las políticas de la rama, bloquea el PR.
5. **El reporte se guarda siempre** (`if: always()`) como artifact, para poder analizarlo aunque el escaneo haya fallado.

> 💡 Puedes reproducir cualquier escaneo en tu máquina con Docker. Por ejemplo, Semgrep: `docker run --rm -v "$PWD:/src" semgrep/semgrep:1.187.0 semgrep scan --config p/default --metrics=off`.

---

### 6.3 Lab 4: escaneo de secretos con Gitleaks

**¿Qué detecta?** Patrones de credenciales (llaves de AWS, tokens de GitHub, Slack, Stripe, llaves privadas, JWT, contraseñas en cadenas de conexión...) usando expresiones regulares y medidas de entropía. **Revisa el historial de commits, no solo los archivos actuales**: un secreto borrado en un commit posterior **sigue en el historial** y sigue comprometido.

```yaml
# .github/workflows/secretos.yml
name: Secret Scanning

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

defaults:
  run:
    shell: bash

jobs:
  gitleaks:
    name: Secretos (Gitleaks)
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
    env:
      GITLEAKS_IMAGE: ghcr.io/gitleaks/gitleaks:v8.30.1@sha256:c00b6bd0aeb3071cbcb79009cb16a60dd9e0a7c60e2be9ab65d25e6bc8abbb7f
    steps:
      - name: Descargar el código (con historial completo)
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0               # 0 = todo el historial: Gitleaks revisa commits, no solo archivos
          persist-credentials: false

      - name: Buscar secretos
        env:
          EVENTO: ${{ github.event_name }}
          BASE_SHA: ${{ github.event.pull_request.base.sha }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          ARGS=(git . --redact --verbose --exit-code 1
                --report-format sarif --report-path gitleaks.sarif)

          if [ "$EVENTO" = "pull_request" ]; then
            echo "Revisando solo los commits del PR: ${BASE_SHA}..${HEAD_SHA}"
            ARGS+=("--log-opts=${BASE_SHA}..${HEAD_SHA}")
          else
            echo "Revisando TODO el historial del repositorio"
          fi

          docker run --rm -v "$PWD:/repo" -w /repo "$GITLEAKS_IMAGE" "${ARGS[@]}"

      - name: Guardar el reporte
        if: always()                   # también cuando el paso anterior falló
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: reporte-gitleaks
          path: gitleaks.sarif
          retention-days: 14
          if-no-files-found: ignore
```

**Explicación línea por línea de lo importante:**

| Elemento | Por qué |
|---|---|
| `fetch-depth: 0` | Por defecto, checkout descarga **solo el último commit**. Gitleaks necesita el historial. |
| `--log-opts=BASE..HEAD` | En un PR revisamos **solo los commits nuevos del PR**: es rápido y no culpa al estudiante por secretos antiguos. En `push` y manual, revisamos todo el historial. |
| `BASE_SHA` y `HEAD_SHA` vía `env` | Aplicamos la [Regla 4](#55-regla-4-nunca-interpoles-datos-no-confiables-en-run) por costumbre, aunque un SHA sea seguro. |
| `--redact` | El secreto **no** se imprime en el log (el log de un repo público es público). |
| `--exit-code 1` | Si encuentra algo, el paso termina con código `1` → el check falla → el PR se bloquea. |
| `ARGS=(...)` | Un *array* de bash: forma segura de construir una lista de argumentos sin problemas de espacios ni comillas. |
| `if: always()` en el reporte | Queremos el reporte **justamente** cuando el escaneo falla. |

**🧪 Pruébalo (con un secreto falso):**

1. Crea una rama: `git checkout -b feature/prueba-secretos`.
2. Genera un token **falso** con forma de token de GitHub (es aleatorio, no funciona en ningún sitio):

   ```bash
   # Linux, macOS o Git Bash
   echo "GITHUB_TOKEN=ghp_$(LC_ALL=C tr -dc 'A-Za-z0-9' </dev/urandom | head -c 36)" > config.env
   ```

   ```powershell
   # PowerShell
   $c = [char[]]'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789'
   "GITHUB_TOKEN=ghp_" + (-join (1..36 | ForEach-Object { $c | Get-Random })) | Set-Content config.env
   ```

3. Haz commit, push y abre un PR hacia `main`. El check **Secretos (Gitleaks)** falla con `RuleID: github-pat`.
4. Ahora **borra el archivo** en un commit nuevo y haz push. **¡Sigue fallando!** El secreto continúa en el historial del PR. Esa es la lección más importante de este lab.
5. Para limpiar *esta práctica*, reescribe la rama sin ese commit (`git reset --hard origin/main`, vuelve a hacer tus cambios legítimos y `git push --force-with-lease`), o cierra el PR y borra la rama.

> ⚠️ **Si alguna vez filtras un secreto real:** considéralo **comprometido**. Lo primero es **revocarlo y generar uno nuevo** (rotarlo). Borrarlo del historial es secundario: alguien pudo copiarlo en el minuto en que estuvo público.

**Falsos positivos:** si Gitleaks marca algo que no es un secreto (por ejemplo, un valor de prueba documentado), tienes dos opciones con trazabilidad:

- Comentario en la misma línea: `api_key = "valor-de-prueba"  # gitleaks:allow`
- Archivo `.gitleaksignore` en la raíz con el **fingerprint** que aparece en el reporte:

  ```text
  # Clave de ejemplo de la documentación, no es real. Revisado por: <nombre>, <fecha>
  a1b2c3d4e5f6...:docs/ejemplo.md:generic-api-key:12
  ```

---

### 6.4 Lab 5: SAST con Semgrep

**¿Qué detecta?** Patrones peligrosos en **tu código fuente**: inyección de comandos y de SQL, XSS, deserialización insegura, criptografía débil, rutas construidas con entrada del usuario, etc. Semgrep entiende la sintaxis de más de 30 lenguajes, así que encuentra patrones aunque el código tenga distinto formato o nombres de variables.

```yaml
# .github/workflows/sast.yml
name: SAST

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

defaults:
  run:
    shell: bash

jobs:
  semgrep:
    name: SAST (Semgrep)
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
    env:
      SEMGREP_IMAGE: semgrep/semgrep:1.187.0@sha256:0c8dfa7aa1ca8c50233ec9110e8cd88d139dedd603d56507493f74c6f4b3e062
      SEMGREP_REGLAS: p/default        # [CAMBIAR] reglas según tu lenguaje/framework
      SEMGREP_SEVERIDAD: ERROR         # [CAMBIAR] umbral: qué severidad bloquea el PR
    steps:
      - name: Descargar el código
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Analizar el código con Semgrep
        run: |
          docker run --rm -v "$PWD:/src" "$SEMGREP_IMAGE" \
            semgrep scan \
              --config "$SEMGREP_REGLAS" \
              --severity "$SEMGREP_SEVERIDAD" \
              --metrics=off \
              --error \
              --sarif-output=semgrep.sarif

      - name: Guardar el reporte
        if: always()
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: reporte-semgrep
          path: semgrep.sarif
          retention-days: 14
          if-no-files-found: ignore
```

**Explicación:**

| Opción | Por qué |
|---|---|
| `--config p/default` | Conjunto de reglas del registro público de Semgrep. Ver la tabla siguiente para elegir las de tu lenguaje. |
| `--severity ERROR` | **El umbral.** Solo se ejecutan, y por tanto solo bloquean, las reglas de severidad `ERROR`. Si quieres ser más estricto, añade `--severity WARNING`. |
| `--error` | **Sin esta opción, Semgrep devuelve `0` aunque encuentre vulnerabilidades** y el check queda en verde. Es el error más común: un pipeline de seguridad que *nunca* falla no protege nada. |
| `--metrics=off` | No envía métricas de uso a Semgrep (privacidad). |
| `--sarif-output` | Genera un reporte en SARIF, el formato estándar de resultados de análisis estático. |
| `-v "$PWD:/src"` | Monta el código del runner dentro del contenedor, en `/src`, que es la carpeta de trabajo de la imagen. |

**Elige las reglas para tu proyecto** `[CAMBIAR]`:

| Proyecto | Reglas sugeridas |
|---|---|
| General / no sabes | `p/default` |
| OWASP Top 10 | `p/owasp-top-ten` |
| JavaScript / Node.js | `p/javascript`, `p/nodejs` |
| TypeScript / React | `p/typescript`, `p/react` |
| Python (Django / Flask) | `p/python`, `p/django`, `p/flask` |
| Java | `p/java` |
| C# / .NET | `p/csharp` |
| Go | `p/golang` |
| PHP | `p/php` |

Para usar varios conjuntos a la vez, repite la opción en el comando: `--config p/javascript --config p/owasp-top-ten`.

**🧪 Pruébalo:**

1. En una rama nueva, crea `demo/server.js` con este código vulnerable a **inyección de comandos**:

   ```javascript
   const express = require('express');
   const { exec } = require('child_process');
   const app = express();

   app.get('/ping', (req, res) => {
     exec('ping -c 1 ' + req.query.host, (err, out) => res.send(out));
   });

   app.listen(3000);
   ```

   Un atacante podría pedir `/ping?host=8.8.8.8;cat /etc/passwd`.

2. Haz commit, push y abre un PR. El check **SAST (Semgrep)** falla con la regla `javascript.lang.security.detect-child-process.detect-child-process`, marcada como **Blocking**.
3. Corrígelo: valida la entrada y usa `execFile`, que **no** pasa por una shell:

   ```javascript
   const express = require('express');
   const { execFile } = require('child_process');
   const app = express();

   const HOST_VALIDO = /^[a-zA-Z0-9.-]{1,253}$/;

   app.get('/ping', (req, res) => {
     const host = String(req.query.host || '');
     if (!HOST_VALIDO.test(host)) {
       return res.status(400).send('Host inválido');
     }
     execFile('ping', ['-c', '1', host], (err, out) => res.send(out));
   });

   app.listen(3000);
   ```

4. Haz push: el check vuelve a verde.
5. **Extra (umbrales):** añade esta ruta al archivo y vuelve a escanear, primero con el umbral `ERROR` y luego cambiando `SEMGREP_SEVERIDAD` a `WARNING`:

   ```javascript
   app.get('/hola', (req, res) => {
     res.send('<h1>Hola ' + req.query.nombre + '</h1>');   // XSS reflejado
   });
   ```

   Con `ERROR` el check pasa; con `WARNING`, Semgrep reporta el XSS (`raw-html-format`, `direct-response-write`). El umbral decide qué ves y qué bloquea: ¿cuál elegirías para tu equipo y por qué?

**Falsos positivos:** si después de analizarlo confirmas que un hallazgo no es explotable, puedes suprimirlo **en esa línea y con justificación**:

```javascript
exec(comandoFijo); // nosemgrep: javascript.lang.security.detect-child-process.detect-child-process -- comandoFijo es una constante, no viene del usuario
```

> 💡 **Alternativa nativa de GitHub: CodeQL.** Es gratuito en repositorios públicos y se configura desde **Security → Code scanning → Configure**. Analiza el flujo de datos con más profundidad, pero es más lento y soporta menos lenguajes que Semgrep.

---

### 6.5 Lab 6: SCA con OSV-Scanner y Dependency Review

**¿Qué detecta?** Vulnerabilidades **conocidas y publicadas** (CVE, GHSA) en las librerías de terceros que usa tu proyecto. Más del 80 % del código de una aplicación moderna suele venir de dependencias: aunque tu código sea perfecto, una librería vulnerable te deja expuesto.

Usamos dos herramientas que se complementan:

- **OSV-Scanner** (de Google): lee tus archivos de bloqueo (*lockfiles*: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `requirements.txt`, `poetry.lock`, `pom.xml`, `go.sum`, `Cargo.lock`, `composer.lock`, `packages.lock.json`...) y los compara con la base de datos abierta [OSV.dev](https://osv.dev). **Funciona igual en cualquier lenguaje.** Revisa *todas* las dependencias.
- **Dependency Review** (de GitHub): solo en PRs, compara las dependencias de la rama destino con las del PR y falla si el PR **agrega** una dependencia vulnerable. Responde a la pregunta "¿este cambio empeora las cosas?".

```yaml
# .github/workflows/sca.yml
name: SCA

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

defaults:
  run:
    shell: bash

jobs:
  osv-scanner:
    name: SCA (OSV-Scanner)
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
    env:
      OSV_IMAGE: ghcr.io/google/osv-scanner:v2.7.1@sha256:a70ffffc2bfd33482953e5d6b64c6fcdb30239717a07b0f0d3ab2859ce3e4cde
    steps:
      - name: Descargar el código
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Buscar dependencias con vulnerabilidades conocidas
        run: |
          RESULTADO=0
          docker run --rm -v "$PWD:/src" "$OSV_IMAGE" \
            scan source --recursive \
            --format markdown --output-file /src/osv-reporte.md \
            /src || RESULTADO=$?

          # Publicamos el reporte en la página del run (sección "Summary")
          if [ -f osv-reporte.md ]; then
            cat osv-reporte.md >> "$GITHUB_STEP_SUMMARY"
          fi

          case "$RESULTADO" in
            0)   echo "Sin vulnerabilidades conocidas." ;;
            1)   echo "::error::Hay dependencias vulnerables. Revisa el Summary del run." ;;
            128) echo "::error::No se encontró ningún archivo de dependencias (lockfile)." ;;
            *)   echo "::error::OSV-Scanner terminó con un error inesperado (código $RESULTADO)." ;;
          esac
          exit "$RESULTADO"

      - name: Guardar el reporte
        if: always()
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: reporte-osv-scanner
          path: osv-reporte.md
          retention-days: 14
          if-no-files-found: ignore

  dependency-review:
    name: SCA (Dependency Review)
    if: github.event_name == 'pull_request'   # compara el PR contra su rama destino
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
    steps:
      - name: Revisar las dependencias que agrega este PR
        uses: actions/dependency-review-action@bbc44d14a204704ccc493733616cd1e93a0321ec # v5.0.1
        with:
          fail-on-severity: high       # [CAMBIAR] low | moderate | high | critical
```

**Explicación:**

| Elemento | Por qué |
|---|---|
| `\|\| RESULTADO=$?` | Con `set -e` activo, un comando que falla detiene el script de inmediato. Este patrón **captura** el código de salida para poder publicar el reporte antes de decidir. Al final, `exit "$RESULTADO"` devuelve ese código y el paso falla si había vulnerabilidades. |
| `--format markdown` + `$GITHUB_STEP_SUMMARY` | La tabla de vulnerabilidades aparece directamente en la página del run. |
| `case` con códigos de salida | Mensajes claros según el resultado: `0` limpio, `1` vulnerabilidades, `128` no encontró lockfiles. |
| `if: github.event_name == 'pull_request'` | Dependency Review solo tiene sentido en un PR. En un `push`, el job aparece como **omitido** (*skipped*). |
| `fail-on-severity: high` | Umbral: bloquea si el PR introduce una vulnerabilidad **alta o crítica**. |

> ⚠️ **Requisitos de Dependency Review:** funciona en repositorios **públicos**. En privados, la organización necesita GitHub Code Security. Si tu repo es privado y no la tiene, elimina ese job y quédate con OSV-Scanner.
>
> ⚠️ **¡Necesitas un lockfile commiteado!** Sin `package-lock.json`, `pnpm-lock.yaml`, etc., OSV-Scanner no sabe qué versiones exactas usas y termina con el código `128`.

**🧪 Pruébalo (proyecto Node.js):** en una rama, instala una versión antigua y vulnerable de lodash y abre un PR:

```bash
npm install lodash@4.17.20      # o: pnpm add lodash@4.17.20
```

Ambos jobs deberían fallar: OSV-Scanner lista la vulnerabilidad con su versión corregida (*Fixed Version*), y Dependency Review señala que el PR la **introduce**. Actualiza a la versión corregida y verifica que el check vuelve a verde.

> 💡 **Caso real:** es muy común que en un proyecto existente OSV-Scanner encuentre **decenas** de vulnerabilidades en la primera ejecución. No es un error del pipeline: es **deuda técnica** que ya existía y que nadie estaba viendo. El trabajo es **priorizar**: primero las críticas y altas con versión corregida disponible.

**Excepciones documentadas:** si una vulnerabilidad no te afecta (por ejemplo, la función vulnerable no se usa), puedes ignorarla **con motivo y fecha de vencimiento** en un archivo `osv-scanner.toml` junto al lockfile:

```toml
# osv-scanner.toml
[[IgnoredVulns]]
id = "GHSA-xxxx-xxxx-xxxx"                    # [CAMBIAR] ID de la vulnerabilidad
ignoreUntil = 2027-01-31                      # la excepción vence: obliga a revisarla de nuevo
reason = "No explotable: la función afectada no se usa. Revisado por <nombre> en <fecha>."
```

**Alternativas nativas por ecosistema** (útiles para comparar resultados o si prefieres no usar Docker):

| Ecosistema | Comando |
|---|---|
| npm | `npm audit --audit-level=high` |
| pnpm | `pnpm audit --audit-level high` |
| Python | `pip-audit -r requirements.txt` |
| .NET | `dotnet list package --vulnerable --include-transitive` |
| Go | `govulncheck ./...` |
| Rust | `cargo audit` |

> 💡 OSV-Scanner también genera un **SBOM** (*Software Bill of Materials*, el inventario de componentes de tu software) con `--format cyclonedx-1-6` o `--format spdx-2-3`. Ese archivo es el que se envía a plataformas como **Dependency-Track**.

---

### 6.6 Lab 7: DAST con OWASP ZAP contra Petstore

**¿Qué detecta?** Problemas que solo aparecen con la **aplicación en ejecución**: respuestas a inyecciones (SQL, comandos), errores del servidor que filtran información, cabeceras de seguridad ausentes, configuraciones CORS peligrosas, etc. ZAP actúa como un atacante automatizado: envía peticiones maliciosas y analiza las respuestas.

**¿Por qué OpenAPI?** Una API no tiene páginas ni enlaces que un *spider* pueda recorrer. La especificación **OpenAPI** (antes Swagger) describe todos los endpoints, parámetros y formatos, y ZAP la usa como mapa para atacar **cada endpoint**.

**¿Por qué Petstore?** La **Swagger Petstore** es la API de ejemplo oficial de OpenAPI: tiene endpoints para mascotas, pedidos y usuarios, y su especificación está en `/api/v3/openapi.json`. Es perfecta para practicar; después la reemplazarás por **tu propia API** `[CAMBIAR]`.

> ⚠️ **Ética y legalidad:** un escaneo DAST activo envía **ataques reales**. **Solo escanea sistemas que te pertenecen o para los que tienes autorización por escrito.** Por eso **no** escaneamos la Petstore pública de Internet (`petstore3.swagger.io`): es infraestructura de otra organización. En su lugar, levantamos **nuestra propia copia** dentro del runner, que se destruye al terminar el job.

```yaml
# .github/workflows/dast.yml
name: DAST

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

defaults:
  run:
    shell: bash

jobs:
  zap-api-scan:
    name: DAST (ZAP API Scan)
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: read

    # La aplicación bajo prueba corre DENTRO del runner como "service container".
    # Nunca escaneamos sistemas ajenos: solo lo que levantamos nosotros mismos.
    services:
      app:
        # [CAMBIAR] la imagen de TU API (fijada por versión y digest)
        image: swaggerapi/petstore3:1.0.29@sha256:97e5aa178dd4d160af9e31a900a685a943cd715cab7ba6ca6377fe976e95d1cf
        ports:
          - 8080:8080                  # [CAMBIAR] puerto_en_el_runner:puerto_del_contenedor
        options: >-
          --health-cmd "curl -fsS http://localhost:8080/api/v3/openapi.json || exit 1"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 12

    env:
      ZAP_IMAGE: ghcr.io/zaproxy/zaproxy:2.17.1@sha256:d0fa70b1d435b883ed66ab97f8b50a5406dc75e9fbaeef80a8884293c8f9437c
      OPENAPI_URL: http://localhost:8080/api/v3/openapi.json   # [CAMBIAR] URL de TU especificación OpenAPI
      RIESGO_MINIMO: 3                 # [CAMBIAR] 3=Alto, 2=Medio, 1=Bajo
      CONFIANZA_MINIMA: 2              # [CAMBIAR] 3=Alta, 2=Media, 1=Baja

    steps:
      - name: Descargar el código
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Verificar que la API responde
        run: |
          curl -fsS --retry 10 --retry-delay 3 --retry-all-errors "$OPENAPI_URL" \
            | jq -r '"API lista: \(.info.title) (versión \(.info.version))"'

      - name: Ejecutar ZAP API Scan
        id: zap
        run: |
          mkdir -p zap-out
          chmod 777 zap-out            # ZAP corre con otro usuario dentro del contenedor y necesita escribir aquí

          CODIGO=0
          docker run --rm --network host \
            -v "$PWD/zap-out:/zap/wrk:rw" \
            "$ZAP_IMAGE" zap-api-scan.py \
              -t "$OPENAPI_URL" \
              -f openapi \
              -r zap-reporte.html \
              -J zap-reporte.json \
              -w zap-reporte.md || CODIGO=$?

          echo "codigo=$CODIGO" >> "$GITHUB_OUTPUT"
          echo "ZAP terminó con código $CODIGO"

      - name: Evaluar resultados contra el umbral
        env:
          CODIGO_ZAP: ${{ steps.zap.outputs.codigo }}
        run: |
          # Códigos de ZAP: 0 = sin alertas, 1 = alguna regla en FAIL, 2 = solo advertencias, 3 = error
          if [ "$CODIGO_ZAP" -ge 3 ]; then
            echo "::error::ZAP no pudo completar el escaneo. ¿La URL de OpenAPI es correcta?"
            exit 1
          fi

          REPORTE=zap-out/zap-reporte.json
          {
            echo "## Resultado DAST (ZAP)"
            echo "Umbral: riesgo >= $RIESGO_MINIMO y confianza >= $CONFIANZA_MINIMA"
            echo ""
            echo "| Riesgo (confianza) | Alerta | Instancias |"
            echo "|---|---|---|"
            jq -r '.site[].alerts[] | "| \(.riskdesc) | \(.alert) | \(.count) |"' "$REPORTE"
          } >> "$GITHUB_STEP_SUMMARY"

          BLOQUEANTES=$(jq --argjson r "$RIESGO_MINIMO" --argjson c "$CONFIANZA_MINIMA" \
            '[.site[].alerts[] | select((.riskcode|tonumber) >= $r and (.confidence|tonumber) >= $c)] | length' \
            "$REPORTE")

          if [ "$CODIGO_ZAP" -eq 1 ] || [ "$BLOQUEANTES" -gt 0 ]; then
            echo "::error::DAST encontró $BLOQUEANTES alerta(s) que superan el umbral."
            exit 1
          fi
          echo "Ninguna alerta supera el umbral."

      - name: Guardar los reportes
        if: always()
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: reporte-zap
          path: zap-out/
          retention-days: 14
          if-no-files-found: ignore
```

**Explicación paso a paso:**

1. **`services.app`**: antes del primer paso, GitHub descarga la imagen de Petstore, la arranca y publica su puerto `8080` en el runner. Con `--health-cmd`, GitHub **espera a que la API esté sana** antes de continuar.
2. **Verificar que la API responde**: una comprobación explícita (con reintentos) que además muestra el nombre de la API. Si tu app no arranca, el error aparece aquí con un mensaje claro y no después, dentro de ZAP.
3. **Ejecutar ZAP**:
   - `--network host` permite que el contenedor de ZAP alcance `localhost:8080`, donde está la app.
   - `zap-api-scan.py` importa la especificación OpenAPI y ejecuta un **escaneo activo** contra cada endpoint.
   - Genera tres reportes: HTML (para personas), JSON (para automatizar) y Markdown.
   - `|| CODIGO=$?` captura el código de salida sin detener el script, igual que en el Lab 6.
4. **Evaluar resultados**: aquí está la **decisión de seguridad**. Cada alerta de ZAP tiene dos dimensiones:

   | Valor | `riskcode` (impacto si es real) | `confidence` (probabilidad de que sea real) |
   |---|---|---|
   | 0 | Informativo | Falso positivo |
   | 1 | Bajo | Baja |
   | 2 | Medio | Media |
   | 3 | Alto | Alta |
   | 4 | — | Confirmada por una persona |

   La política de esta guía: **bloquear las alertas de riesgo Alto con confianza Media o superior**. Las demás aparecen en el resumen para revisarlas, pero no bloquean.

5. **Guardar los reportes**: descarga el artifact `reporte-zap` y abre `zap-reporte.html` en tu navegador. Cada alerta explica qué es, la evidencia encontrada y cómo corregirla.

**🧪 Experimento: falsos positivos y umbrales.** Contra Petstore, ZAP reporta (entre otras) esta alerta:

| Riesgo (confianza) | Alerta |
|---|---|
| High (Low) | SQL Injection |

(Los resultados de un DAST pueden variar un poco entre ejecuciones: el escaneo depende de tiempos de respuesta y del estado de la aplicación.)

Con el umbral por defecto (confianza ≥ 2) el pipeline **pasa**. Cambia `CONFIANZA_MINIMA: 1` y vuelve a ejecutarlo: ahora **falla**. Abre el reporte HTML y analiza la evidencia: ZAP añadió caracteres especiales a los parámetros (por ejemplo, `status=available'` con una comilla al final, o `"` y `;` en los campos de usuario) y el servidor respondió con **errores 500**. Ese patrón suele indicar una consulta SQL rota... pero Petstore guarda los datos en memoria, **sin base de datos SQL**. Probablemente es un **falso positivo**... pero ¿cómo lo confirmarías? Discute con tu equipo:

- ¿Quién decide el umbral? ¿Debería ser igual para todos los proyectos?
- ¿Qué es peor para un equipo: bloquear por falsos positivos o dejar pasar verdaderos positivos?
- ¿Por qué un error 500 ante una entrada maliciosa es, aunque no haya SQLi, un problema que conviene corregir?

**Extensión opcional: archivo de reglas de ZAP.** Para ajustar reglas concretas, crea `.zap/rules.tsv` (columnas separadas por **tabulador**; ¡en este archivo sí van tabs!):

```text
10036	IGNORE	(Cabecera Server revela la versión: ruido aceptado en la demo)
10021	FAIL	(Falta X-Content-Type-Options: lo exigimos en todas las respuestas)
```

- `IGNORE`: la alerta se marca como ignorada y no cuenta para el resultado de ZAP. Si es una regla **activa**, ni siquiera se ejecuta (el escaneo es más rápido).
- `WARN`: se reporta como advertencia (valor por defecto de todas las reglas).
- `FAIL`: si aparece, ZAP devuelve el código `1` y nuestro paso de evaluación **bloquea**.

Para usarlo, copia el archivo a la carpeta de trabajo de ZAP y añade `-c rules.tsv` al comando:

```bash
mkdir -p zap-out && chmod 777 zap-out
cp .zap/rules.tsv zap-out/rules.tsv
# ... y en el docker run, junto a las demás opciones de zap-api-scan.py:
#     -c rules.tsv
```

> ⚠️ **Detalle importante:** `IGNORE` cambia el **resultado de ZAP** (su código de salida), pero la alerta **sigue apareciendo** en `zap-reporte.json`. Nuestro paso de umbral lee ese JSON, así que la seguiría contando. Si tu equipo acepta formalmente una alerta (por ejemplo, tras confirmar que es un falso positivo), exclúyela también del umbral. En el paso "Evaluar resultados contra el umbral", reemplaza el cálculo de `BLOQUEANTES` por:
>
> ```bash
> IGNORADAS=$(awk -F'\t' '$2 == "IGNORE" {print $1}' .zap/rules.tsv | jq -R . | jq -sc .)
> BLOQUEANTES=$(jq --argjson r "$RIESGO_MINIMO" --argjson c "$CONFIANZA_MINIMA" --argjson ign "$IGNORADAS" \
>   '[.site[].alerts[]
>     | select((.riskcode|tonumber) >= $r and (.confidence|tonumber) >= $c)
>     | select(.pluginid | IN($ign[]) | not)] | length' \
>   "$REPORTE")
> ```
>
> Cada línea `IGNORE` debe explicar **por qué** se acepta y quién lo revisó. Una excepción sin justificación es una vulnerabilidad escondida.

Para generar un archivo con **todas** las reglas y su valor por defecto, ejecuta ZAP una vez con `-g reglas-generadas.tsv`.

**Adaptar el DAST a tu aplicación** `[CAMBIAR]`:

- **Si tu API ya tiene imagen publicada:** cambia `services.app.image`, el puerto, el `--health-cmd` y `OPENAPI_URL`.
- **Si tu API se construye desde un `Dockerfile` del repo:** elimina el bloque `services` y, después del checkout, construye y arranca tu app:

  ```yaml
        - name: Construir y levantar mi API
          run: |
            docker build -t mi-api:ci .
            docker run -d --name mi-api -p 8080:8080 mi-api:ci
  ```

  El paso "Verificar que la API responde" ya incluye reintentos, así que esperará a que tu API arranque.
- **Si tu API necesita autenticación:** ZAP puede añadir una cabecera a todas las peticiones con variables de entorno. Usa un **usuario de prueba**, nunca credenciales reales:

  ```yaml
        - name: Ejecutar ZAP API Scan
          id: zap
          env:
            ZAP_AUTH_HEADER: Authorization
            ZAP_AUTH_HEADER_VALUE: ${{ secrets.TOKEN_USUARIO_PRUEBA }}
          run: |
            # ... igual que antes, pero añade al docker run:  -e ZAP_AUTH_HEADER -e ZAP_AUTH_HEADER_VALUE
  ```

- **Si tu API es GraphQL o SOAP:** cambia `-f openapi` por `-f graphql` o `-f soap`.
- **Si es una aplicación web (no una API):** usa `zap-baseline.py -t http://localhost:PUERTO` (escaneo pasivo, rápido y seguro para cada PR) o `zap-full-scan.py` (activo y más lento, ideal en un `schedule` nocturno).

---

## Parte 7 — Unir todo: orquestador y Security Gate (avanzado)

Con los labs 3 a 7 tienes cinco workflows independientes. Cada job publica su propio check. Hay dos formas de conectarlos con las políticas del PR:

| Opción | Cómo funciona | Ventaja | Desventaja |
|---|---|---|---|
| **A. Checks independientes** | Cada job (`SAST (Semgrep)`, `SCA (OSV-Scanner)`, ...) se marca como obligatorio. | Simple; no requiere más YAML. | Hay que mantener una lista de checks; si renombras un job, la política queda esperando un check que ya no existe. |
| **B. Orquestador + Security Gate** | Un workflow central llama a los demás y un job final, `Security Gate`, resume el resultado. Solo ese check es obligatorio. | Un único check; añadir o quitar escaneos no toca las políticas. | Requiere entender los workflows reutilizables. |

### 7.1 Paso 1: convertir los workflows en reutilizables

En `lint-workflows.yml`, `secretos.yml`, `sast.yml`, `sca.yml` y `dast.yml` haz **dos cambios**:

**a) Reemplaza el bloque `on:`** para que solo se ejecuten cuando los llame el orquestador (o a mano):

```yaml
on:
  workflow_call:                       # ahora lo ejecuta el orquestador
  workflow_dispatch:                   # y se puede seguir lanzando a mano
```

**b) Elimina el bloque `concurrency:`** de esos cinco archivos. Dentro de un workflow llamado, `github.workflow` tiene el mismo valor que en el orquestador, así que ambos usarían el **mismo grupo de concurrencia**: GitHub detecta un *deadlock* y cancela la ejecución. El orquestador se encarga de la concurrencia.

> Si no quitas los triggers `pull_request` y `push`, cada escaneo se ejecutará **dos veces**: una por su cuenta y otra llamado por el orquestador.

### 7.2 Paso 2: crear el orquestador

```yaml
# .github/workflows/devsecops.yml
name: DevSecOps

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  # 1) Los escaneos corren EN PARALELO (ninguno depende de otro)
  lint:
    name: Lint
    uses: ./.github/workflows/lint-workflows.yml
    permissions:
      contents: read

  secretos:
    name: Secretos
    uses: ./.github/workflows/secretos.yml
    permissions:
      contents: read

  sast:
    name: SAST
    uses: ./.github/workflows/sast.yml
    permissions:
      contents: read

  sca:
    name: SCA
    uses: ./.github/workflows/sca.yml
    permissions:
      contents: read

  dast:
    name: DAST
    uses: ./.github/workflows/dast.yml
    permissions:
      contents: read

  # 2) La "puerta": un único check que resume todo
  security-gate:
    name: Security Gate
    if: always()                       # ¡clave! debe correr aunque algo haya fallado
    needs: [lint, secretos, sast, sca, dast]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions: {}
    steps:
      - name: Evaluar el resultado de todos los escaneos
        shell: bash
        env:
          RESULTADOS: ${{ toJSON(needs) }}
        run: |
          echo "$RESULTADOS" | jq -r 'to_entries[] | "\(.key): \(.value.result)"'

          FALLIDOS=$(echo "$RESULTADOS" | jq '[.[] | select(.result != "success")] | length')
          if [ "$FALLIDOS" -ne 0 ]; then
            echo "::error::$FALLIDOS escaneo(s) no pasaron. Este cambio NO debe fusionarse."
            exit 1
          fi
          echo "Todos los escaneos pasaron."
```

**Conceptos nuevos:**

- **`uses:` a nivel de job** (no de step) llama a un workflow reutilizable. La ruta `./` apunta a tu propio repositorio.
- **`permissions` en el job que llama:** el workflow llamado **nunca** puede tener más permisos que los que le concede quien lo llama.
- **`needs` + `if: always()`:** este es el detalle más importante de la Parte 7. Sin `if: always()`, si un escaneo falla, `security-gate` se **omite** (*skipped*)... y **un job omitido cuenta como "exitoso" para las políticas de PR**. ¡El PR quedaría desbloqueado justo cuando falló un escaneo! Con `always()`, la puerta siempre se ejecuta y evalúa los resultados.
- **`toJSON(needs)`** convierte el resultado de todos los jobs anteriores en JSON, por ejemplo `{"sast": {"result": "failure"}, "sca": {"result": "success"}, ...}`. `jq` cuenta cuántos no terminaron en `success` (eso incluye `failure`, `cancelled` y `skipped`).

**Cómo se ven los checks en el PR:**

```text
✅ DevSecOps / Lint / Workflows (actionlint)
✅ DevSecOps / Lint / Workflows (zizmor)
✅ DevSecOps / Secretos / Secretos (Gitleaks)
❌ DevSecOps / SAST / SAST (Semgrep)
✅ DevSecOps / SCA / SCA (OSV-Scanner)
✅ DevSecOps / SCA / SCA (Dependency Review)
✅ DevSecOps / DAST / DAST (ZAP API Scan)
❌ DevSecOps / Security Gate          ← el único check obligatorio
```

---

## Parte 8 — Reportes y visibilidad

### 8.1 Artifacts y resumen del run

- **Artifacts:** en la página del run, sección **Artifacts**, descarga los reportes (`reporte-semgrep`, `reporte-zap`, ...). Usamos `retention-days: 14` para no acumular datos (el valor por defecto es 90 días).
- **Summary:** OSV-Scanner y ZAP escriben tablas en `$GITHUB_STEP_SUMMARY`, visibles sin descargar nada.

> ⚠️ En un repositorio **público**, los artifacts y los logs los puede ver **cualquiera**. Por eso Gitleaks usa `--redact`. Nunca subas como artifact archivos con secretos o datos personales.

### 8.2 Pestaña Security (code scanning)

Los reportes **SARIF** (Gitleaks y Semgrep los generan) se pueden publicar en **Security → Code scanning**, donde cada hallazgo aparece con su ubicación en el código, su historial y opciones para descartarlo con justificación. Disponible gratis en repos **públicos**; en privados requiere GitHub Code Security.

Para activarlo en el Lab 5, amplía los permisos del job y añade un paso al final:

```yaml
    permissions:
      contents: read
      security-events: write           # necesario para subir SARIF
      actions: read                    # necesario solo en repositorios privados
    steps:
      # ... pasos anteriores ...
      - name: Publicar los hallazgos en la pestaña Security
        if: always() && hashFiles('semgrep.sarif') != ''
        uses: github/codeql-action/upload-sarif@915412ff23e8b7659517e607487dbeae018f2934 # v4.39.5
        with:
          sarif_file: semgrep.sarif
          category: semgrep
```

(Si usas la Parte 7, recuerda conceder también `security-events: write` en el job `sast` del orquestador.)

### 8.3 Enviar resultados a una plataforma (por ejemplo, DefectDojo)

En equipos reales, los hallazgos se centralizan en un gestor de vulnerabilidades como **DefectDojo** (o los SBOM en **Dependency-Track**). Fíjate en las prácticas de seguridad del paso:

```yaml
      - name: Enviar resultados a DefectDojo
        if: always()                   # enviamos el reporte aunque el escaneo haya fallado
        env:
          DD_URL: ${{ vars.DEFECTDOJO_URL }}               # no es sensible: variable
          DD_ENGAGEMENT: ${{ vars.DEFECTDOJO_ENGAGEMENT_ID }}
          DD_TOKEN: ${{ secrets.DEFECTDOJO_TOKEN }}        # sensible: secreto
        run: |
          if [ -z "$DD_TOKEN" ]; then
            echo "::warning::DEFECTDOJO_TOKEN no disponible (¿PR desde un fork?). Se omite el envío."
            exit 0
          fi
          curl --fail-with-body --silent --show-error \
            -X POST "$DD_URL/api/v2/import-scan/" \
            -H "Authorization: Token $DD_TOKEN" \
            --form-string "scan_type=SARIF" \
            --form-string "engagement=$DD_ENGAGEMENT" \
            --form-string "active=true" \
            --form-string "verified=false" \
            --form-string "close_old_findings=true" \
            -F "file=@semgrep.sarif"
```

| Práctica | Por qué |
|---|---|
| Secretos en `env:` del paso | No quedan escritos en el script ni llegan a otros pasos. |
| Validar que el token existe | En PRs desde forks llega vacío; el paso avisa en lugar de fallar de forma confusa. |
| `--fail-with-body` | **Sin esta opción, `curl` devuelve `0` aunque el servidor responda 401 o 500**: el envío fallaría en silencio. |
| `--form-string` para valores | `-F` interpreta los valores que empiezan con `@` o `<` como archivos; `--form-string` los trata siempre como texto. Solo el campo `file` usa `-F` a propósito. |

---

## Parte 9 — Ejercicio de auditoría: ¿qué está mal en este workflow?

Este workflow **funciona**: se ejecuta en cada PR y sube los resultados a DefectDojo. Aun así, tiene al menos **ocho problemas** de seguridad o de efectividad. Encuéntralos antes de abrir la solución.

```yaml
name: SAST - Semgrep

on:
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  sast:
    name: Semgrep SAST Scan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v6

      - name: Run Semgrep
        run: |
          pip install semgrep
          semgrep --config=auto \
                  --json \
                  --output=semgrep-results.json \
                  .

      - name: Upload to DefectDojo
        run: |
          curl -X POST "${{ secrets.DEFECTDOJO_URL }}/api/v2/import-scan/" \
            -H "Authorization: Token ${{ secrets.DEFECTDOJO_TOKEN }}" \
            -F "scan_type=Semgrep JSON Report" \
            -F "engagement=${{ secrets.DEFECTDOJO_ENGAGEMENT_ID }}" \
            -F "file=@semgrep-results.json"
```

<details>
<summary>Ver solución</summary>

1. **Nunca bloquea un PR (el más grave).** Sin `--error`, Semgrep devuelve `0` aunque encuentre vulnerabilidades: el check siempre está en verde y la política del PR no protege nada.
2. **Sin `permissions`.** El `GITHUB_TOKEN` recibe los permisos por defecto del repositorio, que pueden incluir escritura.
3. **Action fijada por tag móvil** (`@v6`) en lugar de SHA.
4. **`pip install semgrep` sin versión:** cada ejecución puede instalar una versión distinta (resultados no reproducibles) y, si el paquete se ve comprometido, lo instalas automáticamente.
5. **`persist-credentials` no está en `false`:** el token queda disponible para todo lo que se ejecute después del checkout, incluido el `pip install`.
6. **`curl` sin `--fail-with-body`:** si DefectDojo responde 401 o 500, el paso queda en verde y nadie se entera de que los resultados no llegaron.
7. **Secretos interpolados con `${{ }}` dentro del script:** quedan escritos en el script temporal del runner. Además, en un PR desde un fork llegan vacíos y `curl` falla con un error confuso. Mejor pasarlos por `env:` y validar que existan.
8. **`--config=auto`** requiere enviar métricas a Semgrep. Con reglas explícitas (`p/default`) se puede usar `--metrics=off`.
9. **Sin `timeout-minutes`** (por defecto 360 minutos) **ni `concurrency`**.
10. **El reporte no se guarda como artifact con `if: always()`**: si un paso falla, no queda evidencia.
11. **`-F` en lugar de `--form-string`** para valores que no son archivos.

</details>

**🧪 Bonus:** un workflow de SCA hace `npm install` en un proyecto que usa **pnpm** antes de generar el SBOM, y después solo lo sube a una plataforma. Encuentra dos problemas.

<details>
<summary>Ver solución</summary>

1. `npm install` **ignora** `pnpm-lock.yaml` y resuelve versiones nuevas: el SBOM no describe lo que realmente se despliega. Además, ejecuta los *scripts de instalación* de todas las dependencias (un vector clásico de ataque a la cadena de suministro). Lo correcto es analizar el lockfile directamente (como hace OSV-Scanner) o usar `pnpm install --frozen-lockfile --ignore-scripts`.
2. Subir el SBOM a una plataforma **no hace fallar el pipeline**: el PR nunca se bloquea por dependencias vulnerables. Hace falta un paso con un umbral que devuelva un código de salida distinto de cero.

</details>

---

## Parte 10 — Adaptar los pipelines a tu proyecto

Busca todas las marcas pendientes con:

```bash
grep -rn "\[CAMBIAR\]" .github/
```

| Dónde | Qué cambiar | Ejemplo |
|---|---|---|
| Todos los workflows | La rama principal, si no es `main`. | `branches: [master]` o `[develop]` |
| `sast.yml` | `SEMGREP_REGLAS` según tu lenguaje. | `p/python` |
| `sast.yml` | `SEMGREP_SEVERIDAD` (umbral). | `ERROR` o más estricto con `WARNING` |
| `sca.yml` | Asegúrate de **tener un lockfile commiteado**. | `package-lock.json`, `poetry.lock`... |
| `sca.yml` | `fail-on-severity` de Dependency Review. | `moderate` |
| `dast.yml` | `services.app.image` (o construir desde tu `Dockerfile`). | `ghcr.io/mi-org/mi-api:1.0.0@sha256:...` |
| `dast.yml` | Puerto y `--health-cmd`. | `3000:3000` |
| `dast.yml` | `OPENAPI_URL`: dónde publica tu API su especificación. | `http://localhost:3000/v3/api-docs` (Spring), `/openapi.json` (FastAPI), `/swagger/v1/swagger.json` (ASP.NET) |
| `dast.yml` | `RIESGO_MINIMO` y `CONFIANZA_MINIMA`. | Acuérdalo con tu equipo y justifícalo. |
| `dependabot.yml` | `package-ecosystem` de tu lenguaje. | `pip`, `maven`, `nuget`, `gomod` |
| `CODEOWNERS` | Usuario o equipo responsable. | `@mi-org/seguridad` |

> 💡 Si tu API no publica una especificación OpenAPI, **ese es tu primer hallazgo**: documentar la API también es seguridad (no puedes proteger lo que no conoces). La mayoría de frameworks la generan con una librería: `springdoc-openapi` (Spring), FastAPI (incluida), `Swashbuckle` (ASP.NET), `swagger-jsdoc` (Express)...

---

## Parte 11 — Solución de problemas

| Síntoma | Causa probable y solución |
|---|---|
| El workflow no aparece en la pestaña Actions | El archivo no está en `.github/workflows/`, tiene un error de YAML (GitHub lo muestra en rojo en la lista) o no tiene extensión `.yml`/`.yaml`. |
| No aparece el botón "Run workflow" | `workflow_dispatch` solo funciona si el workflow existe en la **rama por defecto**. |
| El workflow no se dispara en mi PR | Revisa `branches` (es la rama **destino**), `types` y `paths`. ¿El PR tiene conflictos de merge? Entonces `pull_request` no se dispara. |
| `Resource not accessible by integration` | Al `GITHUB_TOKEN` le falta un permiso. Añádelo al bloque `permissions` del job. |
| Un secreto llega vacío | El PR viene de un fork, el nombre está mal escrito o el secreto se creó en otro repositorio o entorno. |
| El PR sigue esperando un check que nunca llega | Un filtro `paths`/`branches` impidió que el workflow corriera, o se renombró el job (el check obligatorio tiene el nombre viejo). |
| `mapping values are not allowed in this context` | Un valor sin comillas contiene `: `. Usa `run: \|` o comillas ([sección 2.6](#26-errores-típicos-de-yaml)). |
| Gitleaks: `unknown revision` o no encuentra commits | Falta `fetch-depth: 0` en el checkout. |
| OSV-Scanner termina con código `128` | No encontró ningún lockfile. Commitea el tuyo. |
| Semgrep siempre pasa aunque haya hallazgos | Falta `--error`, o el umbral `--severity` es demasiado alto para los hallazgos. |
| ZAP termina con código `3` | La URL de OpenAPI no es accesible o no es válida. Revisa el paso "Verificar que la API responde". |
| ZAP: `Permission denied` al escribir reportes | Falta `chmod 777 zap-out`: el contenedor de ZAP usa otro usuario. |
| El servicio de la app nunca queda "healthy" | El `--health-cmd` usa una herramienta que no existe en tu imagen (`curl`, `wget`) o un puerto o ruta incorrectos. |
| `Canceling since a deadlock for concurrency group...` | Dejaste `concurrency` dentro de un workflow reutilizable ([sección 7.1](#71-paso-1-convertir-los-workflows-en-reutilizables)). |
| zizmor marca `unpinned-uses` o `unpinned-images` | Fija la action por SHA o la imagen por digest ([Regla 2](#53-regla-2-fija-las-actions-por-sha-y-las-imágenes-por-digest)). |

---

## Parte 12 — Entregables sugeridos

| # | Entregable | Evidencia |
|---|---|---|
| 1 | Lab 1 y Lab 2 funcionando. | Enlace a runs de `push`, `pull_request` y `workflow_dispatch`, y respuestas a los experimentos de la sección 4.9. |
| 2 | Lab 3: lint de workflows en verde. | Enlace al run. Captura de zizmor detectando una inyección y del PR que la corrige. |
| 3 | Labs 4 a 7 adaptados a **su propio proyecto**. | Todas las marcas `[CAMBIAR]` resueltas; enlace a un run completo. |
| 4 | Un PR que **falla** por cada tipo de escaneo y su corrección. | Para cada escaneo: PR en rojo → commit de corrección → PR en verde. |
| 5 | Triage de hallazgos reales. | Para 3 hallazgos de su proyecto: ¿verdadero o falso positivo?, evidencia, severidad y acción tomada (corregir, aceptar con excepción documentada y fecha, etc.). |
| 6 | Justificación de umbrales. | Un párrafo por escaneo: qué umbral eligieron y por qué. |
| 7 | (Avanzado) Parte 7. | Orquestador con `Security Gate`, y una prueba de que el gate falla si falla cualquier escaneo. |

**Checklist final del pipeline:**

- [ ] Cada escaneo se ejecuta en `pull_request` hacia la rama principal.
- [ ] Cada escaneo **falla** (código de salida distinto de 0) cuando encuentra algo que supera su umbral, y está probado con un caso real.
- [ ] Los reportes se guardan siempre (`if: always()`).
- [ ] Se cumple el checklist de hardening de la [sección 5.10](#510-checklist-de-hardening).
- [ ] No queda ninguna marca `[CAMBIAR]` sin resolver.

---

## Anexo A — Nota para el docente: conectar con las políticas de PR

Los nombres de check que generan los workflows de esta guía son:

| Opción | Checks a marcar como obligatorios |
|---|---|
| **A. Workflows independientes** | `Workflows (actionlint)`, `Workflows (zizmor)`, `Secretos (Gitleaks)`, `SAST (Semgrep)`, `SCA (OSV-Scanner)`, `SCA (Dependency Review)`, `DAST (ZAP API Scan)` |
| **B. Orquestador** | `Security Gate` |

Detalles de comportamiento que conviene tener presentes al definir las políticas:

1. **Un job omitido (*skipped*) cuenta como exitoso** para un check obligatorio. Por eso el `Security Gate` usa `if: always()`. `SCA (Dependency Review)` aparece como omitido en `push`, lo cual es correcto.
2. **Filtros `paths`:** si un workflow obligatorio no se ejecuta por un filtro de rutas, el PR queda bloqueado esperándolo. Los workflows de la guía no los usan.
3. **Renombrar un job** cambia el nombre de su check: la política seguirá esperando el nombre anterior.
4. **Un PR puede modificar los workflows** y se ejecuta su versión modificada (un estudiante podría "apagar" un escaneo en su PR). Mitigaciones: `CODEOWNERS` sobre `.github/` con revisión obligatoria de code owners, o *rulesets* de organización que exijan workflows alojados en **otro** repositorio.
5. **Merge queue:** si se activa, los workflows obligatorios también deben escuchar el evento `merge_group`.
6. Que el check exista no garantiza que proteja: **verifica con un PR de prueba que cada escaneo realmente falla** (por ejemplo, con los ejemplos de los labs 4 a 7).

---

## Anexo B — Glosario

| Término | Definición |
|---|---|
| **Action** | Componente reutilizable de GitHub Actions que se invoca con `uses`. |
| **Artifact** | Archivo generado por un job que se conserva para descargarlo después. |
| **CVE / GHSA** | Identificadores públicos de vulnerabilidades (Common Vulnerabilities and Exposures / GitHub Security Advisory). |
| **DAST** | Pruebas de seguridad dinámicas: atacan la aplicación en ejecución. |
| **Digest** | Hash `sha256` que identifica de forma inmutable el contenido de una imagen de contenedor. |
| **Falso positivo** | Alerta que señala un problema que en realidad no existe. |
| **Falso negativo** | Problema real que la herramienta no detecta. Ningún escáner es perfecto: por eso se combinan varios. |
| **Gate (puerta)** | Control que impide avanzar si no se cumple una condición. |
| **Lockfile** | Archivo que fija las versiones exactas de todas las dependencias (`package-lock.json`, `poetry.lock`...). |
| **OIDC** | Mecanismo para que el pipeline obtenga credenciales temporales en la nube sin guardar secretos. |
| **OpenAPI** | Especificación estándar para describir APIs REST (antes llamada Swagger). |
| **Runner** | Máquina que ejecuta los jobs. |
| **SARIF** | Formato JSON estándar para resultados de herramientas de análisis. |
| **SAST** | Pruebas de seguridad estáticas: analizan el código sin ejecutarlo. |
| **SBOM** | Inventario de los componentes de un software (*Software Bill of Materials*). |
| **SCA** | Análisis de la composición del software: vulnerabilidades en dependencias. |
| **SHA (de commit)** | Identificador único e inmutable de un commit de Git (40 caracteres hexadecimales). |
| **Shift left** | Mover los controles de seguridad hacia las etapas tempranas del desarrollo. |
| **Supply chain (cadena de suministro)** | Todo lo que tu software usa sin haberlo escrito tú: librerías, actions, imágenes, herramientas. |
| **Triage** | Clasificar los hallazgos: ¿es real?, ¿qué tan grave es?, ¿qué hacemos con él? |
| **Umbral** | Criterio que define qué hallazgos bloquean el pipeline. |

---

## Anexo C — Referencias

**GitHub Actions**

- Documentación oficial: <https://docs.github.com/actions>
- Sintaxis de workflows: <https://docs.github.com/actions/reference/workflows-and-actions/workflow-syntax>
- Eventos que disparan workflows: <https://docs.github.com/actions/reference/workflows-and-actions/events-that-trigger-workflows>
- Guía de seguridad (*security hardening*): <https://docs.github.com/actions/reference/security/secure-use>
- Workflows reutilizables: <https://docs.github.com/actions/how-tos/reuse-automations/reuse-workflows>
- Opciones de Dependabot: <https://docs.github.com/code-security/reference/supply-chain-security/dependabot-options-reference>

**Seguridad de pipelines**

- OWASP Top 10 CI/CD Security Risks: <https://owasp.org/www-project-top-10-ci-cd-security-risks/>
- actionlint: <https://github.com/rhysd/actionlint>
- zizmor: <https://docs.zizmor.sh>
- Aviso de CISA sobre tj-actions/changed-files: <https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-github-action-cve-2025-30066>
- Aviso de seguridad de Trivy (GHSA-69fq-xp46-6x23): <https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23>

**Herramientas de escaneo**

- Gitleaks: <https://github.com/gitleaks/gitleaks>
- Semgrep: <https://semgrep.dev/docs> · Registro de reglas: <https://semgrep.dev/explore>
- OSV-Scanner: <https://google.github.io/osv-scanner/> · Base de datos: <https://osv.dev>
- Dependency Review: <https://github.com/actions/dependency-review-action>
- OWASP ZAP (Docker y scripts de escaneo): <https://www.zaproxy.org/docs/docker/>
- Swagger Petstore: <https://github.com/swagger-api/swagger-petstore>
- Especificación OpenAPI: <https://spec.openapis.org/oas/latest.html>
