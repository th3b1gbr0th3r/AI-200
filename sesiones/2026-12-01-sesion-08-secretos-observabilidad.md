# Sesión 9 · 01/12/2026 · LP8 Secretos y configuración + LP9 Observabilidad

## Cómo seguir esta clase (hilo conductor)
**Idea del día:** dos learning paths cortos que juntos forman el dominio de examen *«Secure, monitor, and troubleshoot»* (20-25 %):
- **LP8:** sacar los secretos y la configuración del código (Key Vault y App Configuration, siempre con `DefaultAzureCredential` y RBAC, sin claves).
- **LP9:** ver por dentro lo que hace la app (OpenTelemetry → Application Insights → KQL → alertas).

**Estado: PREPARADA, sin ejecutar.** Las notas y los README de los 4 labs se prepararon el 01/12 antes de clase, con la guía oficial y el código copiado literal. Marcar cada casilla cuando esté hecha y verificada.

Clase de 18:00 a 22:00 (≈ 3 h 40 min útiles). Orden: teoría LP8 → labs LP8 → teoría LP9 → labs LP9. En cada lab, el **cleanup va antes de documentar** (las credenciales caducan) y se verifica con `az group exists` hasta que dé `false`.

## Material
- Presentación LP8: [`AI-200T00A-08`](../docs/AI-200T00A-08_Manage%20application%20secrets%20and%20configuration%20for%20AI%20solutions.pdf) (25 págs., 2 módulos).
- Presentación LP9: [`AI-200T00A-09`](../docs/AI-200T00A-09_Observe%20and%20troubleshoot%20apps%20on%20Azure.pdf) (29 págs., 2 módulos, 2 ejercicios, los mismos labs). Bajada del Drive el 01/12 con `curl` (la carpeta se lee con el enlace; la extensión de Chrome no conectaba). Las notas de LP9 ya están contrastadas con ella.
- Knowledge checks: [LP8](../docs/LP8%20-%20Knowledge%20check.pdf), **contestado antes de clase** (1-A, 2-B, 3-C, 4-A), y [LP9](../docs/LP9%20-%20Knowledge%20check.pdf), **que se contesta al final de la clase** (no mirar antes la chuleta de KQL ni la tabla de spans de las notas).

## Plan en casillas

### A. LP8 · Secretos y configuración · ≈ 1 h 30 min
- [ ] **A1. Teoría** → [índice](../docs/modulos/08-secretos-configuracion.md) · [M1 Key Vault](../docs/modulos/08-1-keyvault.md) · [M2 App Configuration](../docs/modulos/08-2-appconfiguration.md). ≈ 30 min.
- [ ] **A2. Lab LP8-01 · Manage secrets with Azure Key Vault** · [README](../labs/lp8-01-keyvault/README.md). ≈ 30 min.
  - **No usa AKS**, aunque la URL de la guía diga `aks`. Basta con `REQUESTS_CA_BUNDLE`.
  - Cleanup: borrar el RG y **purgar el vault** (soft-delete).
- [ ] **A3. Lab LP8-02 · Retrieve settings and secrets from App Configuration** · [README](../labs/lp8-02-appconfig/README.md). ≈ 30 min.
  - App Configuration Standard es el recurso más caro del bloque.
  - Cleanup: borrar el RG y **purgar el store y el vault**.

### B. LP9 · Observabilidad · ≈ 2 h
- [ ] **B1. Teoría** → [índice](../docs/modulos/09-observabilidad.md) · [M1 OpenTelemetry](../docs/modulos/09-1-opentelemetry.md) · [M2 KQL, logs y alertas](../docs/modulos/09-2-kql-logs-alertas.md) (incluye una chuleta de KQL para SysOps: shell/PromQL → KQL). ≈ 30 min.
- [ ] **B2. Lab LP9-01 · Instrument an app with OpenTelemetry** · [README](../labs/lp9-01-opentelemetry/README.md). ≈ 45 min.
  - Paso 5: comprobar con `curl` que el proxy deja salir hacia la ingesta de Application Insights. Si no, la telemetría no llega **y no da error**.
- [ ] **B3. Lab LP9-02 · Query logs with KQL** · [README](../labs/lp9-02-kql-logs/README.md). ≈ 40 min.
  - La regla de alerta tiene coste mensual: borrar el RG nada más acabar.
- [ ] **B4. Cleanup extra de LP9:** comprobar si se ha creado un workspace de Log Analytics **por defecto, fuera del RG** del lab (`DefaultResourceGroup-<región>`) y borrarlo. Detalle en el cleanup de cada README.

### C. Cierre
- [ ] **C1. Inventario final:** `az group list -o table` sin grupos del curso; revisar Key Vault y App Configuration en soft-delete (`az keyvault list-deleted`, `az appconfig list-deleted`). Si caducan las credenciales, anotar «no verificado».
- [ ] **C2. Saneado:** los `.env` de LP9 **no se suben** (cadena de conexión de Application Insights y correo), ya están en `.gitignore`. Los de LP8 solo tienen la URL del recurso y sí se suben.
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
