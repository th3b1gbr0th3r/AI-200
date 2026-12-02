# AI-200: Developing — repositorio de estudio

Repo de documentación y labs del curso AI-200 (Microsoft). El usuario es SysOps/especialista en Kubernetes; necesita apoyo en la parte de desarrollo.

- Idioma: español.
- Agente especializado: `.claude/agents/oscar.md` (se llama **oscar**; Azure + DevOps). Delega en él las dudas de Azure.
- `github.mb` contiene credenciales de GitHub: está en `.gitignore`, **nunca** subirlo, mostrarlo ni copiarlo a la URL del remote. Para push usar cabecera temporal (`git -c http.extraHeader=...`) sin guardar el token en `.git/config`.
- Estructura: `docs/00-plan` (plan y temario), `docs/modulos` (notas por módulo), `labs/` (prácticas con IaC), `notas/` (apuntes sueltos).
- **Todo comando que se da al alumno lleva su comprobación** (comando de verificación + resultado esperado + qué hacer si no coincide); regla vinculante para el agente oscar (ver `.claude/agents/oscar.md`).
- **Cada lab es un único `labs/<lab>/README.md` que se puede seguir de principio a fin** (regla del 11/11/2026, sustituye a los `salidas.md` separados): pasos numerados en el orden en que se hacen, y en cada paso **por qué → comando → salida real saneada → qué mirar → comprobación**. Incidencias en su paso, no al final. Modelo: `labs/lp5-02-pg-vector-search/README.md`. La sesión del día (`sesiones/`) es el hilo conductor: orden de la clase con enlaces a cada lab y a las notas del módulo.
- **Primero `az`, después lo local.** Si una tarea se puede hacer con un comando `az` (incluido `az aks command invoke` para `kubectl`, `az acr build`, `az role assignment`, `az cognitiveservices …`), ofrecerlo **antes** que cualquier comando local (`kubectl`, `docker`, `curl` directo al cluster, scripts del starter que llamen a herramientas locales). Motivo: el PC es de empresa y su proxy bloquea `kubectl` contra el API server de AKS (verificado el 03/11/2026). Dar el comando local solo como alternativa y explicar por qué no es la primera opción. Anticipar el fallo: no esperar a que el comando local falle.
- **Variables de entorno: nunca verlas sin avisar.** Este repo corre en el PC de empresa del alumno y el entorno puede tener variables sensibles. No ejecutar `env`, `printenv`, `export -p`, `set`, `declare -p`, `cat /proc/*/environ` ni `echo $VAR` de una variable que no se haya acordado, sin avisar antes y esperar el OK. Para comprobar una variable concreta, verificar que existe sin mostrar su valor (`[ -n "${VAR:-}" ] && echo definida`). Las variables que el curso pide (p. ej. `REQUESTS_CA_BUNDLE`) sí se pueden mostrar. Nunca copiar valores de entorno a ficheros del repo.
- Los labs crean recursos con coste: confirmar antes de desplegar. **Obligatorio: destruir todo lo creado en el curso al final de cada lab y al cierre del día** (regla vinculante para el agente oscar; ver `.claude/agents/oscar.md`).
- Los scripts de aprovisionamiento de Microsoft de cada lab (`azdeploy.py`, `api/`, `document.txt`, y el zip original) se versionan en `labs/<lab>/`: el repo de origen es MIT (ver `labs/NOTICE.md`). Los `.env` de `labs/` **sí se suben** para tener el lab completo (cuentas temporales ya destruidas, sin claves), salvo los que contengan claves (p. ej. `EMBEDDINGS_API_KEY` en LP2-01 y LP2-02, el token de LP5 y la cadena de conexión de Application Insights + correo en LP9); cualquier `.env` fuera de `labs/` sigue ignorado. Las presentaciones y los knowledge check del curso son públicos y se versionan en `docs/` solo en PDF, sin duplicar formatos y sin metadatos de autor; los zips de `docs/` y `docs/Links*.txt` no.

## Guías oficiales de labs
Índice en `docs/00-plan/labs-oficiales.md` (fuente: https://microsoftlearning.github.io/mslearn-azure-ai/). Al ayudar con un lab, abrir la guía oficial correspondiente con WebFetch para seguir los mismos pasos que el alumno.

## Registro de sesiones
Cada sesión de clase/trabajo se guarda en `sesiones/AAAA-MM-DD-<tema>.md` (decisiones, qué se hizo, dudas, pendientes). Al final de cada sesión: crear/actualizar el fichero y abrir la PR del día. Sin datos personales de terceros ni credenciales (repo público).

## Labs: dos vías
Los labs son un SaaS con credenciales temporales; si el alumno se atasca se puede guiar en la plataforma o reproducir el lab en local (ver `.claude/agents/oscar.md`).

## Flujo de PRs
Una rama y una PR por día de curso (`dia-NN-AAAA-MM-DD` → `main`), con la plantilla de `.github/`. Nunca hacer push directo a `main` desde el día 2. El merge lo hace el usuario. Skills: `/aprender` (cierre de día) y `/quiz-lab` (repaso de labs con menú y evaluación).
