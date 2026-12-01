# Sesión 9 · 01/12/2026 · LP8 Secretos y configuración + LP9 Observabilidad

## Cómo seguir esta clase (hilo conductor)
**Idea del día:** dos learning paths cortos que juntos forman el dominio de examen *«Secure, monitor, and troubleshoot»* (20-25 %):
- **LP8:** sacar los secretos y la configuración del código (Key Vault y App Configuration, siempre con `DefaultAzureCredential` y RBAC, sin claves).
- **LP9:** ver por dentro lo que hace la app (OpenTelemetry → Application Insights → KQL → alertas).

**Estado: PREPARADA, sin ejecutar.** Las notas y los README de los 4 labs se prepararon el 01/12 antes de clase, con la guía oficial y el código copiado literal. Marcar cada casilla cuando esté hecha y verificada.

### Planning del docente (01/12)
| Hora | Bloque | Aquí |
|---|---|---|
| 18:00-18:20 | Corrección del knowledge check de LP8 (4 preguntas) | Ya contestado: 1-A, 2-B, 3-C, 4-A (ver A1) |
| 18:20-19:20 | Teoría LP9: M1 OpenTelemetry y M2 logs y métricas | B1 |
| 19:20-19:50 | **Lab 23** · `[AI-200-LP09M01]` Instrument an app with OpenTelemetry | B2 |
| 19:50-20:10 | Descanso | — |
| 20:10-21:50 | **Lab 24** · `[AI-200-LP09M02]` Query logs with KQL | B3 + B4 |
| 21:50-22:00 | Knowledge check de LP9 (4 preguntas) | B5 |

Numeración de la plataforma confirmada por el planning: LP9 = labs 23-24, así que **LP8 = labs 21-22** (deducido). En cada lab, el **cleanup va antes de documentar** (las credenciales caducan) y se verifica con `az group exists` hasta que dé `false`.

## Material
- Presentación LP8: [`AI-200T00A-08`](../docs/AI-200T00A-08_Manage%20application%20secrets%20and%20configuration%20for%20AI%20solutions.pdf) (25 págs., 2 módulos).
- Presentación LP9: [`AI-200T00A-09`](../docs/AI-200T00A-09_Observe%20and%20troubleshoot%20apps%20on%20Azure.pdf) (29 págs., 2 módulos, 2 ejercicios, los mismos labs). Bajada del Drive el 01/12 con `curl` (la carpeta se lee con el enlace; la extensión de Chrome no conectaba). Las notas de LP9 ya están contrastadas con ella.
- Knowledge checks: [LP8](../docs/LP8%20-%20Knowledge%20check.pdf), **contestado antes de clase** (1-A, 2-B, 3-C, 4-A), y [LP9](../docs/LP9%20-%20Knowledge%20check.pdf), **que se contesta al final de la clase** (no mirar antes la chuleta de KQL ni la tabla de spans de las notas).

## Plan en casillas

### A. LP8 · Secretos y configuración (en clase solo la corrección; los labs quedan pendientes)
- [x] **A1. Knowledge check LP8** contestado antes de clase: 1-A (Secrets User), 2-B (caché con TTL de 1 h), 3-C (URI + metadatos), 4-A (Data Reader + Secrets User). Se corrige de 18:00 a 18:20: anotar aquí si el docente da otra respuesta.
- [ ] **A2. Teoría** → [índice](../docs/modulos/08-secretos-configuracion.md) · [M1 Key Vault](../docs/modulos/08-1-keyvault.md) · [M2 App Configuration](../docs/modulos/08-2-appconfiguration.md). Fuera de clase.
- [ ] **A3. Lab 21 (supuesto) · LP8-01 Key Vault** · [README](../labs/lp8-01-keyvault/README.md). Fuera de clase. **No usa AKS** aunque lo diga la URL. Cleanup: borrar el RG y **purgar el vault**.
- [ ] **A4. Lab 22 (supuesto) · LP8-02 App Configuration** · [README](../labs/lp8-02-appconfig/README.md). Fuera de clase. Cleanup: borrar el RG y **purgar el store y el vault**.

### B. LP9 · Observabilidad (la clase de hoy)
- [ ] **B1. Teoría** → [índice](../docs/modulos/09-observabilidad.md) · [M1 OpenTelemetry](../docs/modulos/09-1-opentelemetry.md) · [M2 KQL, logs y alertas](../docs/modulos/09-2-kql-logs-alertas.md) (incluye una chuleta de KQL para SysOps: shell/PromQL → KQL). 18:20-19:20.
- [ ] **B2. Lab 23 · `[AI-200-LP09M01]` Instrument an app with OpenTelemetry** · [README](../labs/lp9-01-opentelemetry/README.md). 19:20-19:50 (30 min en el planning; la previsión real es de 40-50 min).
  - Paso 5: comprobar con `curl` que el proxy deja salir hacia la ingesta de Application Insights. Si no, la telemetría no llega **y no da error**.
- [ ] **B3. Lab 24 · `[AI-200-LP09M02]` Query logs with KQL** · [README](../labs/lp9-02-kql-logs/README.md). 20:10-21:50.
  - La regla de alerta tiene coste mensual: borrar el RG nada más acabar.
- [ ] **B4. Cleanup extra de LP9:** comprobar si se ha creado un workspace de Log Analytics **por defecto, fuera del RG** del lab (`DefaultResourceGroup-<región>`) y borrarlo. Detalle en el cleanup de cada README.

- [ ] **B5. Knowledge check LP9** ([PDF](../docs/LP9%20-%20Knowledge%20check.pdf)), de 21:50 a 22:00, y repaso con las notas.

### C. Cierre
- [ ] **C1. Inventario final:** `az group list -o table` sin grupos del curso; revisar Key Vault y App Configuration en soft-delete (`az keyvault list-deleted`, `az appconfig list-deleted`). Si caducan las credenciales, anotar «no verificado».
- [ ] **C2. Saneado:** los `.env` de LP9 **no se suben** (cadena de conexión de Application Insights y correo), ya están en `.gitignore`.
- [ ] **C3. Registro:** actualizar esta sesión, `docs/aprendizajes.md` (`/aprender`) y el estado en `docs/00-plan/README.md`.

## Preguntas para el docente
- **LP8:** respuestas del knowledge check (las de las notas son propuestas). ¿Entran en el examen los feature flags (salen en el PDF pero ningún lab los practica) y el CSI Secrets Store driver de AKS (no sale en el PDF)? ¿El usuario temporal puede purgar el vault y el store?
- **LP9:** ¿el PDF cubre también dashboards y workbooks? ¿Hay que recibir el correo de la alerta (el usuario temporal puede no tener buzón)? ¿Cómo se reparten los spans en las tablas (`requests` frente a `dependencies`)? ¿Se ve el trazado de agentes de IA (`gen_ai.*`)?
- **General:** ¿qué se dio en las clases del 19/11 al 26/11? ¿Cuántas clases quedan?

## Pendiente arrastrado
LP6 (Redis) y LP7 (servicios backend) siguen **preparados y sin ejecutar**: ver el plan de [la sesión 7](2026-11-17-sesion-07-recuperacion.md) (bloques B y C). También quedan los labs 13 y 14 de LP5 (bloque A).

## Recordatorio de limpieza
```bash
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
az group delete --name <rg> --no-wait --yes
az group exists --name <rg>    # repetir hasta que devuelva false
```
Resultado esperado: `false`. Si sale `No subscription found` o `AuthorizationFailed`, las credenciales han caducado: anotarlo como «no verificado» y seguir. El borrado lo lanza el alumno.
