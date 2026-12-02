# LP8 · Gestionar secretos y configuración de aplicaciones de IA

Notas preparadas el 01/12/2026 a partir de la presentación del instructor (`docs/AI-200T00A-08_Manage application secrets and configuration for AI solutions.pdf`, 25 págs.) y de las guías oficiales de los dos labs. **Preparado, aún no practicado.** El PDF no incluye knowledge check propio con respuestas: las 4 preguntas de los módulos están razonadas aquí y son **a confirmar con el docente**.

Idea del bloque: una app de IA depende de **credenciales** (API keys, cadenas de conexión) y de **ajustes** (endpoint, batch size, feature flags). Mezclarlos en el código o en variables de entorno es frágil e inseguro. Regla de la presentación: **si el valor concede acceso a un recurso, va a Key Vault; si controla comportamiento, va a App Configuration**, y App Configuration apunta a Key Vault con referencias para tener un único punto de lectura.

## Agenda (2 módulos, 1 lab cada uno)
| Módulo | Tema | Notas | Lab | Duración guía |
|---|---|---|---|---|
| 1 | Secretos con Azure Key Vault | [08-1-keyvault.md](08-1-keyvault.md) | [LP8-01 · Key Vault](../../labs/lp8-01-keyvault/README.md) | 20 min |
| 2 | Ajustes con Azure App Configuration | [08-2-appconfiguration.md](08-2-appconfiguration.md) | [LP8-02 · App Configuration](../../labs/lp8-02-appconfig/README.md) | 30 min |

Ojo con el nombre: el fichero de la guía del lab 1 se llama `01-aks-retrieve-secrets.md`, pero **no usa AKS**: despliega solo un Key Vault y una app Flask local. No hace falta `kubectl` ni `az aks command invoke` en ninguno de los dos labs.

## Mapa de conceptos
```
                      App Configuration (ajustes, labels, feature flags)
 App (Flask) ──load()──►  OpenAI:Endpoint, Pipeline:BatchSize ...        [comportamiento]
      │                   OpenAI:ApiKey ──(referencia: solo un URI)──┐
      │                                                              ▼
      └──────────get_secret()───────────────────────────────►  Key Vault   [acceso]
 Identidad: DefaultAzureCredential (az login en local / managed identity o workload identity en Azure)
 RBAC: App Config Data Reader + Key Vault Secrets User (app) | Data Owner + Secrets Officer (operador)
```

## Analogías con Kubernetes
| Concepto Azure | Analogía K8s | Dónde se rompe la analogía |
|---|---|---|
| Key Vault (secretos) | `Secret` (y un External Secrets/Vault detrás) | El `Secret` es base64 en etcd; Key Vault cifra, versiona, audita y expira |
| Versión de un secreto (`set_secret`) | Nuevo `Secret` + rollout | La app puede releer sin reiniciar el pod |
| App Configuration (clave/valor) | `ConfigMap` | Tiene labels, historial, feature flags y refresh dinámico |
| Label (`Production`) | Overlay de Kustomize / values por entorno de Helm | Se resuelve **en lectura**: el último selector gana |
| Clave `Sentinel` | Anotación con checksum del ConfigMap que fuerza el rollout (o Reloader) | Aquí no se reinicia nada: `refresh()` recarga en caliente |
| Referencia a Key Vault | `valueFrom.secretKeyRef` | La referencia es un URI; la resuelve el proveedor con la identidad de la app |
| `DefaultAzureCredential` | ServiceAccount + Workload Identity | En local cae a `az login`; en AKS usa el token federado del pod |
| Roles `Secrets User` / `Secrets Officer` | `Role` de solo `get` frente a `Role` con `create/update/delete` | RBAC de **plano de datos**, aparte del de gestión (Contributor no lee secretos) |
| CSI Secrets Store driver (Azure Key Vault provider) | Monta secretos como volumen/`Secret` sincronizado | **No sale en la presentación**: es la alternativa «de plataforma» al SDK; el curso enseña el SDK. Verificar en Microsoft Learn antes de usarlo en el examen |
| Caché con TTL | Cache local del cliente de la API server | Evita el throttling del servicio (4.000 GET por vault y 10 s, dato de la presentación) |

## Lo nuevo para un perfil SysOps/K8s
Los conceptos de identidad y RBAC son conocidos. Lo nuevo es el **código**: clientes `SecretClient` y proveedor `load()` con `DefaultAzureCredential`, excepciones que se reintentan y las que no (`ResourceNotFoundError`, `HttpResponseError`, `ServiceRequestError`), versionado/rotación y estrategias de caché y refresco.

## Preguntas de repaso (knowledge check de la presentación)
> Respuestas razonadas por nosotros (el PDF no las trae): **a confirmar con el docente**.

| # | Pregunta (resumen) | Respuesta propuesta |
|---|---|---|
| M1-1 | App que lee secretos pero no puede crear ni borrar: ¿qué rol? | A. Key Vault Secrets User |
| M1-2 | 500 req/s con una clave que rota cada 90 días: ¿qué caché? | B. Caché en memoria con TTL de 1 hora |
| M2-1 | ¿Qué guarda App Configuration en una referencia a Key Vault? | C. Un URI al secreto + metadatos y content type específico |
| M2-2 | Roles para resolver referencias desde App Configuration | A. App Configuration Data Reader en el store + Key Vault Secrets User en el vault |

El razonamiento está en la nota de cada módulo.

## Preguntas de debate (de la presentación)
1. 15 ajustes de un pipeline (endpoint, deployment, batch size, reintentos, 3 feature flags, API key de OpenAI, cadena de BD y 6 más): ¿cómo se reparten entre App Configuration y Key Vault? ¿Cuáles llevan label? ¿Cuáles son referencias? ¿Qué roles necesita la identidad de la app? (Propuesta: todos en App Configuration salvo API key y cadena de BD, que van a Key Vault y se exponen como referencias; labels para los valores que cambian por entorno; flags como feature flags; la identidad necesita Data Reader + Secrets User.)
2. «Todo en Key Vault por simplicidad» frente a «todo en App Configuration»: ¿qué sacrifica cada uno? (Key Vault: sin labels ni feature flags, throttling y coste por operación en valores que no son secretos; App Configuration: secretos sin versionado/auditoría por objeto ni rotación. Arquitectura complementaria.)

## Ejercicios fuera de los dos labs
El PDF solo enlaza dos ejercicios, y coinciden con las dos guías oficiales (`app-sec-config/01-…` y `02-…`). El índice de https://microsoftlearning.github.io/mslearn-azure-ai/ no muestra más para este tema (revisado el 01/12/2026).
