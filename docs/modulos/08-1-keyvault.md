# LP8 · Módulo 1 · Secretos de aplicación con Azure Key Vault

Volver al [índice de LP8](08-secretos-configuracion.md). Lab: [LP8-01 · Key Vault](../../labs/lp8-01-keyvault/README.md). Fuente: presentación del módulo 1 (lo que no tiene enlace sale de ahí; si un límite importa, verificar en Microsoft Learn).

## Objetivos del módulo (presentación)
- Explicar cómo Key Vault organiza secretos, claves y certificados y cuándo usar cada uno.
- Recuperar secretos con el SDK y managed identity.
- Gestionar versionado y rotación sin cortes.
- Implementar caché para reducir llamadas manteniendo seguridad y frescura.

## Tres tipos de objeto
| Objeto | Para qué | Detalle |
|---|---|---|
| Secret | Cadenas arbitrarias: API keys, cadenas de conexión, contraseñas | Hasta 25 KB |
| Key | Operaciones criptográficas **en el servidor** | El material de la clave nunca sale del vault |
| Certificate | Ciclo de vida de X.509 con integración con CA | Renovación y TLS |

Analogía K8s: secret = `Secret`; certificate = cert-manager; key = un HSM/KMS (como el KMS provider que cifra etcd).

## Organización y control de acceso
- **Un vault por aplicación y entorno**: limita el radio de impacto y simplifica los RBAC.
- **RBAC, no access policies**: `Key Vault Secrets User` para la identidad de la app (solo lectura), `Key Vault Secrets Officer` para operadores (crear/actualizar/borrar). El lab despliega con `--enable-rbac-authorization true`.
- **Soft delete** activo por defecto; **purge protection** recomendada en producción (con ella el borrado no se puede purgar hasta que pase la retención). Consecuencia práctica en los labs: borrar el resource group deja el vault en *soft-deleted* y su nombre reservado; ver cleanup del lab.

## SDK Python (`azure-keyvault-secrets`)
```python
client = SecretClient(vault_url=url, credential=DefaultAzureCredential())
secret = client.get_secret("openai-api-key")      # valor + metadatos
secret.value; secret.properties.version; secret.properties.created_on
for p in client.list_properties_of_secrets(): ... # inventario SIN valores
```
| Excepción | Significado | ¿Reintentar? |
|---|---|---|
| `ResourceNotFoundError` | El secreto no existe: error de configuración | No |
| `HttpResponseError` | Fallo de autenticación/autorización o del servidor: revisar RBAC | No (arreglar) |
| `ServiceRequestError` | Fallo de red transitorio | Sí |

`list_properties_of_secrets()` es el patrón de mínimo privilegio para auditoría: sabes qué hay sin leer valores. (Con RBAC, listar requiere un rol con permiso de listar; `Secrets User` lo trae. *Detalle no verificado.*)

## Versionado y rotación
- Cada `set_secret()` crea **una versión nueva** con identificador único; la anterior se conserva.
- `get_secret(name)` devuelve la última versión **habilitada**; `get_secret(name, version=…)` una concreta.
- Tres estrategias de rotación: manual, automatizada (Event Grid: evento de caducidad cercana, ver LP7-02) y **doble credencial** (dos claves activas, se rota una mientras la otra sirve).
- Cero downtime: la app captura el fallo de autenticación, **relee el secreto** (obtiene la última versión) y reintenta sin reiniciar. Pon `expires_on` y engancha Event Grid para automatizarlo.

Analogía K8s: rotar un `Secret` obliga a reiniciar pods (si va en variable de entorno) o a esperar el refresco del volumen; aquí la app relee bajo demanda.

## Caché
- Key Vault limita a **4.000 GET por vault cada 10 s** (dato de la presentación).
- Caché por proceso con TTL = punto de partida recomendado. Caché distribuida reduce llamadas totales pero añade complejidad. Invalidación por Event Grid = frescura casi inmediata.
- **Regla de TTL:** adaptarlo a la frecuencia de rotación (rotación de 90 días → TTL de 1 hora).
- Usa `time.monotonic()` (no se ve afectado por cambios del reloj del sistema).

## El lab en una línea
Vault RBAC `kv-exercise-<hash>` con dos secretos de ejemplo; app Flask local que los recupera (con metadatos), lista propiedades, crea una versión nueva (rotación simulada) y demuestra una caché de 30 s (2 llamadas para 10 accesos).

## Test (propuestas, a confirmar)
- **M1-1 → A.** Secrets User es solo lectura de valores. Secrets Officer permite crear/borrar; Key Vault Contributor es de **plano de gestión** (administra el vault, no concede leer secretos con RBAC).
- **M1-2 → B.** Sin caché: 500 req/s × 10 s = 5.000 GET > 4.000 límite, throttling seguro. Precarga sin refresco: la rotación de 90 días rompería la app. TTL de 1 h: pocas llamadas y la clave nueva se recoge en 1 h (con doble credencial no hay corte).

## Errores comunes
| Síntoma | Causa |
|---|---|
| `Forbidden` / `HttpResponseError` aun habiendo creado el vault | Falta el rol de datos (ser Owner de la suscripción no da acceso a secretos con RBAC) o no se ha propagado (2-5 min) |
| `ResourceNotFoundError` | Falta ejecutar «Store secrets» o nombre mal escrito |
| `KEY_VAULT_URL environment variable must be set` | No se hizo `source .env` en esta terminal |
| Vault no se puede recrear con el mismo nombre | Está *soft-deleted*: `az keyvault purge` (o `recover`) |
| Secretos con el valor completo en logs/UI | Truncar siempre en la UI (el lab recorta a 20 caracteres) |

## Preguntas de repaso propias
1. ¿Por qué `get_secret` sin versión es seguro frente a una rotación? Devuelve la última versión habilitada; la app solo debe reintentar tras fallo de auth.
2. ¿Qué rol das a una API en AKS que solo lee secretos? `Key Vault Secrets User` a la identidad (workload identity) con ámbito el vault, no la suscripción.
3. ¿Qué pasa con la caché de 1 h si rotas una clave y no hay doble credencial? Hasta 1 h con la clave vieja: por eso la doble credencial o la invalidación por evento.
