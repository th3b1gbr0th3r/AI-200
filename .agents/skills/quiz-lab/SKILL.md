---
name: quiz-lab
description: >-
  Repaso interactivo de los labs del curso AI-200. Muestra un menú con todos los labs documentados
  en el repo, el alumno elige uno y recibe preguntas tipo test (una a una) sobre lo que se hizo,
  con evaluación inmediata de cada respuesta y resumen final.
  Úsalo cuando el usuario diga "quiz", "quiz-lab", "repasar un lab", "hacer lab con menú" o "examen de labs".
---

# Quiz de labs — repaso con menú y evaluación

Objetivo: que el alumno compruebe que **entiende** cada lab (no solo que lo ejecutó), con preguntas tipo examen y corrección inmediata. Idioma: español.

## 1. Menú de labs (dinámico)
1. Descubre los labs documentados: `ls labs/*/README.md`. Un lab cuenta si tiene README. Marca con «sin ejecutar» los que su README diga *preparado, no ejecutado* (el quiz de estos usa solo la guía y el README).
2. Muestra el menú con la herramienta `ask_question` (máx. 4 opciones por pregunta, sin numerar ni añadir «Other» porque la UI los añade automáticamente):
   - **Paso 1 · Learning path:** deduce los LP de los prefijos de `labs/` (`lpN-…`) y de los ficheros `docs/LPN - Knowledge check.pdf` / `docs/AI-200T00A-0N_*.pdf`. Muestra los **3 LP más recientes** y una cuarta opción «Otros LP / Mezcla de todos», que abre una segunda pregunta con el resto de LP y «Mezcla de todos».
   - **Paso 2 · Lab:** los labs de ese LP (más «Todos los de este LP»). Usa opciones claras con código + título corto y estado (p. ej. `LP5-02 · Vector search en PostgreSQL (completado)`). Si el LP **no tiene labs en `labs/`**, ofrece «Teoría + knowledge check del LP» y avisa de que el quiz sale solo del PDF del módulo y del knowledge check.
   Si se añaden labs o LP nuevos, aparecen solos: no hay lista fija.
3. Pregunta también el **nivel** con `ask_question`: *Repaso (5 preguntas)* · *Examen (10 preguntas)* · *Solo errores y troubleshooting*.

## 2. Preparar las preguntas
Lee, del lab elegido: `README.md` (pasos con comando, salida real y comprobación), la nota del módulo (`docs/modulos/NN-*.md`) y, si la hay, el knowledge check (`docs/tests/`). Si el LP no tiene nota de módulo, usa el PDF del módulo (`docs/AI-200T00A-0N_*.pdf`) y `docs/LPN - Knowledge check.pdf`: léelos con `read_file` o `pdftotext "<pdf>" -` (solo lectura; si necesitas un temporal, usa `tmp/` en la raíz del repo, nunca fuera). Los PDF son material del curso: no copies preguntas literales del knowledge check; reformúlalas como escenario. **Las preguntas salen solo de lo documentado**: nada inventado. Mezcla estos tipos:
| Tipo | Ejemplo de enfoque |
|---|---|
| Concepto | por qué identidad gestionada y no credenciales de ACR |
| Comando | qué comando comprueba X / qué hace cada flag |
| Lectura de salida | dada una salida real de un paso del README, qué indica |
| Troubleshooting | síntoma → causa → arreglo (incidencias reales del lab) |
| Analogía K8s | qué objeto de Kubernetes equivale |
| Cleanup | qué comando borra y cómo se verifica (y por qué `az group exists` = `false` no vale si la sesión es otra suscripción) |
| Diseño de datos | clave de partición, RU/s, consistencia, índices vectoriales (HNSW/IVFFlat/DiskANN) vs. coste de la consulta |

Reglas de las preguntas: formato examen MS (enunciado de escenario, 3-4 opciones, una correcta), distractores plausibles, sin pistas por longitud ni posición (varía la posición de la opción correcta), y sin IDs, claves ni datos personales. Si el lab no tiene material suficiente para N preguntas, hazlas menos y dilo.

## 3. Hacer el quiz (una pregunta por vez)
Por cada pregunta, usa `ask_question` (una sola pregunta por llamada; prefija el enunciado con `[P3/5]`; opciones concisas, sin numerar y sin añadir «Other»; **nunca marques cuál es la correcta ni uses el prefijo `(Recommended)`**). Si hace falta mostrar un fragmento largo de YAML, SQL o salida real, escríbelo en un bloque de código en el texto justo antes o dentro del enunciado. Tras cada respuesta, antes de la siguiente, evalúa:
- **✅ / ❌** y la opción correcta.
- **Por qué**: 1-3 líneas; para cada distractor elegido, qué lo hace incorrecto.
- **Dónde se practicó**: enlace al paso del README.
- Si falló: cómo recordarlo (analogía K8s o regla mnemotécnica) y, si es un comando, la comprobación que lo demuestra.
No reveles la siguiente pregunta antes de evaluar la actual. Si el alumno escribe una respuesta libre (opción «Other» de la UI), evalúa su razonamiento igualmente.

## 4. Resumen final
Tabla `pregunta · tema · resultado`, nota (aciertos/total y %), **puntos débiles** (temas fallados) y qué repasar (enlaces a README/nota del módulo). Después ofrece, sin hacerlo por defecto:
1. Guardar el resultado y los fallos en `docs/tests/quiz-<lab>-AAAA-MM-DD.md` (sin datos personales).
2. Añadir un fallo relevante como aprendizaje en `docs/aprendizajes.md` (vía skill `aprender`).
3. Repetir solo las falladas, otro lab, o terminar.

## Reglas
- Solo lectura sobre Azure: este skill **no ejecuta** `az` ni crea recursos. Si una pregunta de cleanup lo menciona, solo explica.
- Si el alumno pide ayuda con Azure a mitad del quiz, delega en el agente `oscar` mediante `invoke_subagent`, y retoma la pregunta pendiente.
- Todo comando que se mencione en una explicación lleva su comprobación (comando de verificación + resultado esperado + qué hacer si no coincide).
