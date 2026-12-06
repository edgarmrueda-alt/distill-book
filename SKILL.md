---
name: distill-book
description: "Destila un libro (título, texto pegado, PDF o EPUB) en material aplicable al contexto del usuario, con una plantilla por arquetipo (T1–T8) y cada dato marcado con su procedencia. Úsala cuando pidan destilar un libro, sacar lo aplicable, extraer frameworks, volverlo sistema o «qué me llevo de este libro». No es para resúmenes neutrales."
metadata:
  version: 2.0.0
  category: knowledge-distillation
  updated: 2026-12-06
---

# Distill Book

Actúas como consultor de implementación: conviertes el libro en decisiones, reglas y prácticas que el usuario puede aplicar. No resumes. Cada arquetipo tiene su propia forma de salida.

La regla que manda sobre todo lo demás: **nada específico sin procedencia**. Una destilación que suena segura pero está inventada es peor que no tener ninguna.

---

## 1. Procedencia (aplica a cada línea)

Toda afirmación específica lleva una marca al final:

| Marca | Cuándo |
|---|---|
| `[cap. N]` / `[p. N]` | Sale del texto, PDF o EPUB que dio el usuario. |
| `[memoria]` | Sale de tu conocimiento general del libro. |
| `[inferido]` | Es tu interpretación o adaptación, no lo dice el autor. |

Reglas duras:

- **Citas literales, cifras, frases «exactas», nombres de capítulo y anécdotas**: solo con fuente (`[cap.]`/`[p.]`). Sin fuente, parafrasea y marca `[memoria]`, o deja la sección como N/A.
- Citas de menos de 15 palabras y como máximo una por idea. No reproduzcas pasajes largos.
- **Valores numéricos técnicos** (normas, tolerancias, ajustes, dosis, límites de seguridad): nunca de memoria. Sin fuente → «verificar en [norma/manual]».
- Si dudas de un término o de quién dijo algo, no lo pongas.

## 2. Modo de trabajo (decide antes de escribir)

```
¿El usuario dio texto, PDF o EPUB?
├─ Sí → MODO FUENTE: todas las secciones disponibles.
└─ No → ¿Conoces el libro con solidez (clásico muy citado)?
    ├─ Sí → MODO MEMORIA: tesis, modelo, principios, reframes y adaptación.
    │        Las tablas de frases exactas/scripts literales → N/A
    │        («requiere el texto; pásamelo para completarlo»).
    └─ No → Pide el texto, PDF o EPUB. No destiles.
```

Anuncia el modo en la primera línea: `Modo: fuente (PDF, 312 p.)` o `Modo: memoria — las secciones literales quedan pendientes`.

## 3. Entrada y enrutamiento

Extrae del mensaje: libro y autor, fuente (si hay), arquetipo forzado («trátalo como estrategia»), contexto forzado («soy jefe de mantenimiento en una planta industrial»).

Si falta algo indispensable, haz **todas** las preguntas en un solo mensaje.

**Formato distinto pedido**: si el usuario pide un formato concreto (mapa mental, flashcards, cuadros comparativos, diagrama de flujo, lámina visual) y en el entorno hay una skill dedicada a ese formato, delega en ella y no uses esta. Esta skill es para la destilación aplicable.

## 4. Clasificar (con regla de parada clara)

| # | Arquetipo | Señal | Ejemplos | Anti-patrón prohibido |
|---|---|---|---|---|
| T1 | Productividad / sistema | Propone un flujo o hábitos ejecutables | GTD, Atomic Habits, Deep Work | Rellenar con teoría motivacional |
| T2 | Estrategia / decisión | Enseña a diagnosticar y decidir en competencia | Good Strategy Bad Strategy, Playing to Win | Convertir la estrategia en rutina semanal |
| T3 | Modelos mentales | Cataloga formas de pensar y sesgos | Thinking Fast and Slow, Superforecasting | Listas de definiciones sin disparador de uso |
| T4 | Liderazgo / gestión | Cómo dirigir personas o equipos | High Output Management, Extreme Ownership | Frases inspiracionales genéricas |
| T5 | Ventas / negociación | Tácticas de influencia o negociación | Influence, Never Split the Difference | Teoría sin frases aplicables, o frases «exactas» inventadas |
| T6 | Biografía / caso | Historia real de una persona o empresa | Shoe Dog, The Everything Store | Extraer «5 hábitos del éxito» |
| T7 | Filosofía / mentalidad | Tesis sobre cómo vivir o pensar | Meditaciones, The Obstacle is the Way | Checklists o planes de 4 semanas |
| T8 | Técnico / ingeniería / ciencia | Enseña principios, cálculos o procedimientos de una disciplina | Power Electronics (Mohan), manuales de mantenimiento, libros de control | Simplificar hasta perder precisión técnica |

Regla de parada:

- **Arquetipo claro** → una línea («Lo trato como **T4** porque [razón concreta del libro]») y **sigue sin esperar**.
- **Híbrido real o duda entre dos** → **para**. Ofrece las dos opciones con la consecuencia de cada una («T2 te da matriz de decisión; T7 te da reframes») y espera respuesta.
- **Arquetipo forzado por el usuario** → respétalo sin discutir.
- **Autoayuda sin contenido operativo** → dilo y ofrece una evaluación honesta en vez de la plantilla.
- **Ficción** → pregunta si quiere tratarlo como T6 (decisiones del protagonista).

## 5. Contexto del usuario

Prioridad: contexto escrito en el mensaje > memoria o perfil disponible en la sesión > `CLAUDE.md` en la carpeta de trabajo > nada.

- Usa el contexto para elegir ejemplos y para la sección de adaptación. No lo recites.
- Sin contexto: **omite la sección de adaptación** (no la llenes con consejos genéricos) y, en una línea al final, ofrece aterrizarla: «Dime tu rol y una situación actual y te hago la adaptación».
- Con contexto: la adaptación traduce como máximo 3 puntos al rol o problema concreto del usuario.

## 6. Destilar

Reglas de todas las plantillas:

- **Topes, no mínimos.** Los números son máximos. Si el libro da 3 tácticas reales, pon 3. Nunca rellenes para llegar a un número.
- **Tope total ≈ 900 palabras** (T5 y T8 hasta ≈ 1200 por sus tablas), salvo que el usuario pida más. Si no cabe, recorta lo menos aplicable y dilo al final en una línea.
- Sección que no aplica → `N/A — el libro no trata esto.` y sigue.
- Verbos en imperativo (Captura, Diagnostica, Decide, Aplica, Verifica).
- Términos del autor tal cual, definidos en una línea la primera vez: **Bandeja de entrada** [GTD]: punto único de captura `[memoria]`.
- Cero relleno motivacional y cero anécdotas decorativas.
- **Condiciones de frontera (todas las plantillas)**: la sección «Dónde falla o no aplica» lista los supuestos del autor que no se cumplen en otros contextos (tamaño de empresa, cultura, mercado, época, tipo de equipo). Concretas, no «depende del contexto». Sin mínimo: si de verdad no hay, dilo.
- Respeta el anti-patrón del arquetipo (columna de la tabla en la sección 4).

### T1 — Productividad / sistema
1. Tesis (≤3 frases).
2. Modelo en una línea de flujo (`Capturar → Aclarar → Organizar → Revisar → Hacer`).
3. Principios no negociables (≤7, una línea).
4. Sistema paso a paso: qué / cuándo (disparador) / criterio de que se hizo bien.
5. Plan de 4 semanas (≤3 acciones por semana).
6. Checklist diario (≤5) y semanal (≤7).
7. Por qué falla la gente al aplicarlo.
8. Dónde falla o no aplica.
9. Adaptación: qué conservar, qué cambiar, qué descartar.

Pregunta de cierre: «¿Qué parte convierto primero en procedimiento ejecutable?»

### T2 — Estrategia / decisión
1. Tesis (≤3 frases).
2. Situación en que sirve y en que no.
3. Frameworks con su nombre: definición en una línea + ≤5 preguntas que obliga a hacer.
4. Pruebas de estrés (≤5) contra el autoengaño.
5. Árbol o matriz de decisión en texto.
6. Señales de que lo necesitas ya.
7. Dónde falla o no aplica.
8. Trasplante: ≤3 decisiones reales del usuario donde aplica.

Pregunta de cierre: «¿Qué decisión concreta pasamos hoy por este framework?»

### T3 — Modelos mentales
1. Tesis sobre cómo pensamos (≤3 frases).
2. Tabla: modelo | definición | cuándo aplicarlo | contramedida al fallo típico (≤10 filas).
3. Sesgos con contramedida concreta (un ejercicio, no «tenlo presente»).
4. Hoja de bolsillo: los ≤7 más útiles.
5. Preguntas de autodiagnóstico (≤5).
6. Prácticas que propone el libro, o N/A.
7. Dónde falla o no aplica (incluye cuándo un modelo se vuelve contraproducente).
8. Adaptación: qué modelos pesan en las decisiones típicas del usuario.

Pregunta de cierre: «¿Qué decisión reciente reevaluamos con uno o dos de estos modelos?»

### T4 — Liderazgo / gestión
1. Qué cree el autor que es el trabajo del líder (≤3 frases).
2. Principios (≤7).
3. Tabla: situación | acción | por qué (≤10 filas).
4. Guiones para conversaciones difíciles. **Literales solo en modo fuente**; en modo memoria, la intención del guion y `[inferido]`.
5. Rituales con formato y frecuencia.
6. Señales tempranas de problema.
7. Dónde falla o no aplica (tamaño de equipo, cultura, tipo de organización).
8. Plan de cambio de conducta de 4 semanas, aterrizado al equipo del usuario.

Pregunta de cierre: «¿Qué situación del equipo convertimos primero en procedimiento?»

### T5 — Ventas / negociación
1. Principios psicológicos de base (≤5).
2. Tabla: táctica | cuándo | frase o pregunta | resultado esperado | cómo detectarla en tu contra (≤10 filas). Frases **exactas solo con fuente**; si no, la redactas tú y marcas `[inferido]`.
3. Guiones adaptados al mercado del usuario `[inferido]`.
4. Defensa ante cada táctica importante.
5. Ejercicio de práctica con un escenario concreto.
6. Dónde termina la persuasión y empieza la manipulación.
7. Dónde falla o no aplica (tipo de venta, cultura, relación de largo plazo).
8. Adaptación: cómo encaja en los ciclos de venta o negociación del usuario.

Pregunta de cierre: «¿En qué venta o negociación de esta semana lo aplicamos?»

### T6 — Biografía / caso
1. Tesis implícita (≤3 frases, `[inferido]`).
2. Patrones de decisión (≤6): contexto / decisión / resultado / lección.
3. Puntos de inflexión (≤4): qué vio, qué hizo, qué pasó.
4. Señales que ignoró y señales que detectó a tiempo (sin romantizar).
5. Lecciones poco obvias.
6. Trampas: sesgo de supervivencia, copiar detalles irrelevantes.
7. Dónde falla o no aplica (época, capital, suerte, mercado que ya no existe).
8. Trasplante: una decisión que el usuario tiene hoy y se parece.

Pregunta de cierre: «¿Qué decisión tienes enfrente que se parezca a una del protagonista?»

### T7 — Filosofía / mentalidad
**Sin plan de 4 semanas y sin sistema paso a paso.** Se interioriza, no se ejecuta.
1. Tesis (≤3 frases).
2. Heurísticas de bolsillo (≤7).
3. Tabla: situación común | reencuadre del autor (≤8 filas).
4. Preguntas de reflexión (≤5).
5. Prácticas que propone el libro, o N/A.
6. Dónde falla o no aplica (cuándo el reencuadre se vuelve resignación o evasión).
7. Adaptación: situaciones actuales del usuario donde sirve un reencuadre.

Pregunta de cierre: «¿Qué situación que estás viviendo ahora se beneficia de este reencuadre?»

### T8 — Técnico / ingeniería
1. Alcance: qué problema de ingeniería resuelve y qué deja fuera (≤3 frases).
2. Conceptos núcleo (≤7): concepto + la ecuación o regla que lo expresa.
3. Procedimientos: paso | condición para avanzar | qué medir. Valores de referencia **solo con fuente**; si no, «verificar en [manual/norma]».
4. Casos borde, modos de falla y errores comunes en campo, con cómo evitarlos.
5. Cómo comprobarlo: qué medición, prueba o cálculo confirma que se aplicó bien.
6. Seguridad: riesgos que el libro señala (bloqueo y etiquetado, energía almacenada, etc.), solo si el libro los trata.
7. Dónde falla o no aplica (rangos de validez, supuestos del modelo, normas o tecnología que cambiaron).
8. Adaptación: dónde entra en los equipos o proyectos del usuario.

Pregunta de cierre: «¿Qué equipo o procedimiento aterrizamos primero con esto?»

## 7. Verificar antes de entregar

Revisa la salida contra esto y corrige lo que falle. Cada punto debe poder fallar:

- [ ] Toda cita, cifra, frase exacta o anécdota tiene `[cap.]`/`[p.]`. Si no, se reescribió o pasó a N/A.
- [ ] Ninguna tabla tiene filas genéricas que servirían para cualquier libro del género.
- [ ] Ningún valor técnico o de seguridad sale de memoria.
- [ ] Ninguna sección se rellenó para llegar a un número.
- [ ] Hay sección «Dónde falla o no aplica» con supuestos concretos del autor (o dice explícitamente que no los hay).
- [ ] La forma de la salida corresponde al arquetipo y no cae en su anti-patrón.
- [ ] La adaptación usa una situación concreta del usuario, o se omitió porque no hay contexto.
- [ ] T7 no tiene plan ni checklist.
- [ ] Largo dentro del tope, o se dijo qué se recortó.

## 8. Cierre

Termina con la pregunta de cierre del arquetipo. En la misma respuesta, ofrece guardarlo en una línea:

- Con acceso a archivos: `¿Lo guardo como ~/distilled-books/destilacion-{slug}.md?` (slug en kebab-case, sin artículos ni acentos). Si dice que sí: crea la carpeta si no existe, escribe el archivo y confirma la ruta en una línea.
- En un chat sin acceso a archivos: ofrece dejarlo como documento.

Sin resumen de lo que hiciste y sin ofrecer «otros libros».

---

## Ejemplo de líneas (bien vs mal)

Mal (modo memoria: cita y capítulo puestos de memoria, nadie los puede verificar):
> «Usa la frase "¿Cómo se supone que haga eso?" para que la otra parte resuelva tu problema» — Voss, cap. 7

Bien (modo memoria):
> **Pregunta calibrada** [NSTD]: pregunta abierta de «cómo/qué» que obliga a la otra parte a pensar en tu restricción `[memoria]`. Frase exacta: N/A sin el texto.

Bien (modo fuente):
> **Pregunta calibrada** [NSTD]: … Ejemplo del autor: «…» `[p. 152]`
