# HANDOFF · App de entrenamiento de Manuel

Documento para que otra persona u otro agente tome este proyecto sin tener que preguntar nada.
Estado: 23 de diciembre de 2026. Todo lo que dice aquí se verificó contra el código publicado, la hoja real y el repo, no contra notas anteriores.

---

## 1. Qué es y qué no es

Es una app web personal de entrenamiento, de un solo usuario: Manuel Alejandro Osorio (Manu). La abre en el iPhone en el gimnasio, marca cada serie, apunta kilos y repeticiones, y ve cuánto le falta para su competencia.

**Lo que hace:** muestra el entrenamiento del día, guarda kilos, repeticiones y la casilla de cada serie, lleva el descanso, muestra la semana, los récords, la racha, la portada con progreso, una cuenta atrás hasta la competencia, una barra de sesiones con hitos por mes, y un aviso cuando al día le queda una sola serie.

**Lo que NO hace, y es la regla más importante del proyecto:**

- **Martín prescribe. La app solo lee.** Martín Bueno es el preparador de Manuel. El plan que está en la hoja es lo que Martín manda, y la app no puede inventar ejercicios, series, repeticiones, kilos objetivo ni metas.
- Si el plan se acaba, la app dice "Día sin entrenamiento". No rellena el hueco con nada. Ese hueco es que falta el siguiente mesociclo de Martín, no un fallo de la app.
- No propone entrenamiento nuevo, no sugiere progresiones, no calcula metas propias. Cualquier mecánica nueva tiene que leer lo que el plan ya dice y mostrar el avance contra eso.
- No manda notificaciones push (Apps Script no puede). No hay app nativa ni tienda.

---

## 2. Dónde vive cada cosa

| Pieza | Dónde | Cuenta |
| --- | --- | --- |
| Código de la app | Proyecto de Google Apps Script **"Recorded Macros ([App] Workout Playbook)"**, id \`1P1NxarqB6lyXxDuZMytQpKz3JIL_CUup1PKcF7YUbx67cDtjE23YGDhq\` | hola.manuelosorio@gmail.com |
| Datos | Hoja de cálculo **[App] Workout Playbook**, id \`1RjRkpB8tyR54crOfV-XgVcwQhFJIQnKCIYeGZgKp8qg\` | hola.manuelosorio@gmail.com |
| App publicada | \`https://script.google.com/macros/s/AKfycbwPA3deD7-Y0GB34Kuprc78xdajWXZ2QNM4rM-p1i7F6_6Yt-xFz5Ms68vQ64kgd47rPw/exec\` | se ejecuta como el dueño, acceso "cualquiera" |
| Envoltura para abrirla sin la franja de Google | Repo \`soymanuelosorio/entrenar\` → GitHub Pages: \`https://soymanuelosorio.github.io/entrenar/\` | soymanuelosorio (GitHub de Manuel) |

Ojo con la URL de \`/exec\`: circuló por el chat una versión con una letra cambiada (\`...QNM4rN-p1i7...\` en vez de \`...QNM4rM-p1i7...\`) y Google responde "the file you have requested does not exist". La buena es la de la tabla.

### Archivos del proyecto de Apps Script

- \`macros.gs\` — 916 líneas (33.568 caracteres). Todo el servidor: leer la hoja, armar los datos, guardar series, enlaces para compartir, \`doGet\`.
- \`Index.html\` — 2.439 líneas. La pantalla de entrenar (la que usa a diario), con su CSS y su JS.
- \`Home.html\` (segundo HTML, 786 líneas) — la portada: "Hola, Manu", tarjetas de progreso, lista de días, hoja de la semana.
- \`appsscript.json\` — manifiesto.

No hay build, no hay \`clasp\`, no hay npm. Se edita en el editor de Apps Script y se despliega desde ahí. El código está escrito en JavaScript viejo a propósito (\`var\`, funciones sueltas), porque corre en el motor V8 de Apps Script y así se evita cualquier sorpresa de compatibilidad.

### Cómo se abre

- **Como la usa Manuel:** \`https://soymanuelosorio.github.io/entrenar/\`. Es una página de GitHub Pages con un iframe a la app; existe solo para que no salga la franja azul de Google ("This application was created by a Google Apps Script user"), que no se puede quitar desde el código.
- **Directo a la pantalla de entrenar:** la URL de \`/exec\` con \`?p=entrenar\`.
- Parámetros de \`doGet\`:
 - \`p=entrenar\` → pantalla de entrenar. Sin \`p\`, portada.
 - \`f=2026-12-22\` → abre un día concreto.
 - \`s= \` → enlace compartido (solo ver o puede marcar). Sin token, modo dueño.
 - \`c=0\` → ignora la caché y recalcula.

### Cómo se despliega

1. Abrir el proyecto en \`script.google.com\`.
2. Botón **Implementar** → **Administrar implementaciones** → lápiz (editar) en la implementación activa.
3. Versión: **Nueva versión** → **Implementar**.
4. La URL no cambia. Cada despliegue sube el número de versión.

Última versión confirmada: **83** (21 de diciembre de 2026). Comprobar el número real en el panel de implementaciones antes de decir que algo está publicado.

**Trampa del despliegue:** Google a veces pide la aprobación en el teléfono de Manuel (segundo factor) para publicar. Eso lo tiene que aprobar él, y las solicitudes caducan rápido. Si aparece, parar y pedírselo; no intentar rodearlo.

---

## 3. La hoja de datos

Una fila por serie. Tres pestañas, y solo tres.

### \`Series\` (726 filas cargadas)

| Col | Campo | Qué es |
| --- | --- | --- |
| A | \`ID\` | Identificador de la serie (\`S0001\`). |
| B | \`Ejercicio_ID\` | A qué ejercicio pertenece (\`E001\`). |
| C | \`Orden\` | Orden de la serie dentro del ejercicio. |
| D | \`Fecha\` | Día del plan (\`2026-12-14\`). |
| E | \`Semana\` | Semana del mesociclo (1 a 4). |
| F | \`Dia\` | Nombre del día (\`lunes\`). |
| G | \`Bloque\` | Grupo muscular o bloque (\`Legs\`, \`Push\`, …). |
| H | \`Ejercicio\` | Nombre visible ("Aductor máquina"). |
| I | \`Serie\` | Etiqueta de la serie (\`S1\`, \`S2\`…). |
| J | \`Kg_objetivo\` | Lo que pide el plan para esa serie. |
| K | \`Reps_objetivo\` | Repeticiones que pide el plan. |
| L | \`Kg_hechas\` | Lo que Manuel levantó. **La escribe la app.** |
| M | \`Reps_hechas\` | Las reps que hizo. **La escribe la app.** |
| N | \`Hecha\` | \`Y\` si la marcó, vacío si no. **La escribe la app.** |

La app escribe exactamente las columnas L, M y N de la fila que corresponde (\`guardarSerie\`, \`macros.gs\` línea 835: \`sh.getRange(fila, 12, 1, 3)\`). No toca el resto. En la columna \`Hecha\` el valor es el texto \`Y\`, no un booleano: cualquier script que cuente series tiene que aceptar \`Y\`.

### \`Ejercicios\` (164 filas)

\`Ejercicio_ID\`, \`Orden\`, \`Fecha\`, \`Semana\`, \`Dia\`, \`Bloque\`, \`Ejercicio\`, \`Total_series\`, \`Nota\`.
Es la cabecera de cada ejercicio del día. \`Total_series\` es cuántas series pide; \`Nota\` lleva la indicación de Martín ("3 x 50 (sin métodos)"). La app usa esta pestaña para saber qué días pide el plan cada semana y para el aviso del calentamiento.

### \`Control\`

\`ID\`, \`Fecha_actual\`. Solo una celda importa: **\`B2\`** es el día que la app considera hoy. La app la avanza sola al cerrar el día (\`siguienteDia\`), y hay una guarda para que dos avances seguidos no se salten un día.

### Datos que no están en la hoja

Están en las propiedades del script (Archivo → Configuración del proyecto → Propiedades):

- \`guia_v1\` — si ya vio la guía inicial.
- \`sonido_v1\` — sonido del temporizador.
- \`excusas_v1\` — días perdonados (enfermedad, viaje) con su motivo.
- \`notas_v1\` — notas por fecha.
- \`compartir_ \` — un enlace compartido por token, con su permiso (\`ver\` o \`marcar\`).
- \`fix_cursor_21dic\` — bandera de una corrección puntual del cursor.

Caché: los datos completos se guardan 600 segundos (\`CACHE_SEG\`) y se invalidan en cada escritura (\`invalidarCache_\`). Si se edita la hoja a mano, la app puede tardar hasta 10 minutos en verlo; se fuerza con \`?c=0\`.

---

## 4. Mecánicas que existen hoy, con sus reglas

### 4.1 Contador de la competencia

- Una constante, una sola línea, arriba de \`macros.gs\`: \`var FECHA_COMPETENCIA = '2027-10-01';\` (línea 27), con un comentario que explica que se cambia solo ahí.
- Los días se calculan en cada apertura (\`diasCompetencia_\`), no salen de la caché, para que el número no se quede viejo a medianoche.
- Se muestra como una línea bajo la pastilla de progreso: "Faltan N días · M semanas para la competencia". Se esconde con el teclado abierto y en modo compacto.
- **La fecha es un sustituto, no un dato.** Manuel compite en la primera o segunda semana de octubre de 2027 y el día exacto no está publicado. El 1 de octubre de 2027 es un valor provisional puesto para que el contador funcione. Cuando se sepa la fecha, se cambia esa línea y nada más.

### 4.2 Camino a octubre (barra de sesiones, ritmo e hitos)

Se abre tocando la línea del contador. Todo se calcula en \`construirTodo_\` (\`macros.gs\` 469-556) con lo que ya hay en la hoja; no inventa nada.

- **Una sesión = un día con al menos una serie marcada.** No es "día completo".
- **Meta:** sesiones hechas + las que caben hasta la competencia al ritmo del plan: \`planSemana × (díasRestantes / 7)\`.
- **Ritmo real:** sesiones hechas divididas por las semanas vividas desde el primer día del plan ("Vas a 4 sesiones por semana. El plan pide 6.").
- **Hitos por mes:** las sesiones que debería llevar el primero de cada mes, hasta octubre de 2027. Se marcan en verde los que ya pasó.
- Debajo, "N días cerrados de M con algo marcado": eso sí cuenta días completos.
- Al cerrar un día sale el aviso "Día cerrado · sesión N de M" y la tira de la semana marca el día.

### 4.3 "Te falta una serie"

Está en \`Index.html\` (líneas 2295-2331), no en el servidor.

- Cuenta las series sin marcar del día que está en pantalla.
- Muestra una franja ámbar sobre la barra de abajo: **"Te falta 1 serie para cerrar el día"**, solo cuando queda **exactamente una**, solo si es el día de hoy y solo si puede escribir (no en enlace de solo ver).
- Al marcar la última, \`cerrarDia_()\` marca el día en la tira, suma la sesión al contador y suelta el aviso "Día cerrado · sesión N de M".
- El conteo incluye todas las filas del día, también la del calentamiento.

**Estado real: no se ha visto funcionar con él.** Manuel dice que no se ha percatado del aviso. Cuando se construyó (21 dic) no se pudo disparar de verdad, porque para llegar a una serie pendiente había que escribir en su hoja; lo que se verificó fue que la franja se pinta. Hay dos explicaciones posibles y no está decidido cuál es: o no se dispara, o se dispara y es demasiado sutil. Se está investigando. **No dar por bueno este aviso hasta verlo con sus datos reales.**

### 4.4 El resto de lo que hay

- Pantalla de entrenar con kilos, reps, casilla por serie, temporizador de descanso con sonido, navegación entre ejercicios y días.
- Tira de la semana y hoja de la semana.
- Récords e hitos: su mejor serie por ejercicio y el siguiente número redondo, calculados en el cliente.
- Racha de días, volumen de la semana contra la anterior, porcentaje del plan.
- Notas por día y "perdones" (día justificado por enfermedad o viaje, que no cuenta como fallado).
- Tema claro/negro/automático y modo compacto.
- Enlaces para compartir con dos permisos: \`ver\` y \`marcar\` (se crean y se revocan desde la app; viven en las propiedades del script).

---

## 5. Decisiones tomadas, con el motivo

1. **El calentamiento se muestra distinto pero hoy sí cuenta en los contadores.** (Ver la decisión abierta nº 1: aquí hay un conflicto sin resolver, no una decisión cerrada.)
2. **La meta por levantamiento no lleva proporción hombros-cintura ni peso mensual.** Decidido el 23 dic: esa parte se descarta. Ojo: **esa mecánica no está construida** (ver trabajo abierto), así que la decisión aplica a lo que se construya, no a código que exista.
3. **La competencia es Men's Physique en el evento WNBF de Bogotá, octubre de 2027.** El día exacto no está publicado; por eso el 1 de octubre de 2027 es una constante provisional y está marcada como tal en el código.
4. **El plan solo se lee, nunca se escribe.** La app no crea filas de plan, no cambia kilos objetivo, no cambia repeticiones. Si el plan está mal, se corrige en la hoja o lo corrige Martín, no la app.
5. **La app no manda notificaciones.** Apps Script no tiene push; se descartó montar correo o WhatsApp con un disparador porque un recordatorio a hora fija es el que uno ignora.
6. **Sin puntos, niveles ni insignias.** Los kilos, las sesiones y las semanas ya son el marcador; gamificación inventada se descarta a propósito.
7. **La franja de Google se resuelve con una página propia, no con código.** La pone Google y no se puede quitar desde dentro; de ahí el repo \`entrenar\`.

---

## 6. Decisiones abiertas (no las cierres tú)

1. **El calentamiento y los contadores.** Manuel respondió el 23 dic que el calentamiento "se queda como está", después de que se le dijera que no suma en los contadores. En el código **sí suma**: el servidor cuenta todas las filas del día en "series hechas" y "series planeadas", y no hay ningún filtro de calentamiento (\`macros.gs\` no tiene ni una referencia a \`calent\`). Lo único que hace la app es etiquetar la primera fila como "CALENT." cuando es de 20 reps y las demás van a otras reps, y numerar desde S1 las de trabajo. Así que "como está" puede querer decir "que no cuente" (lo que se le dijo) o "que se quede el código como está" (donde cuenta). **Preguntar antes de tocarlo.** Si algún día se decide que no cuente, el cambio es en \`construirTodo_\`, no en el HTML.
2. **La fila de más en Pantorrilla.** La hoja tiene 4 filas para Pantorrilla desde la semana 2 (la primera de 20 reps y tres de 50), mientras la nota de Martín dice 3 x 50. La app ya la muestra bien (calentamiento + S1, S2, S3), pero la fila de más sigue en la hoja y suma en los contadores. Borrarla es escribir en sus datos: no se hace sin que él lo pida.
3. **El aviso de "te falta una serie"** (ver 4.3): no se sabe todavía si no se dispara o si es invisible. No se cierra hasta verlo con sus datos.

---

## 7. Trabajo abierto

- **El aviso de "te falta una serie":** en investigación. No está declarado como funcionando.
- **Meta por levantamiento:** propuesta, **no construida**. No hay código ni pestaña \`Metas\` en la hoja. Cuando se construya, tiene que leer el plan de Martín y mostrar avance contra eso, sin inventar valores, y sin proporción hombros-cintura ni peso mensual (decisión del 23 dic).
- **El plan se acaba el 9 de enero de 2027.** La hoja tiene 4 semanas, 24 días y 726 series, del 14 de diciembre al 9 de enero. Del 10 de enero en adelante la app dirá "Día sin entrenamiento" porque no hay plan. Eso no es un fallo: falta el siguiente mesociclo de Martín. No rellenarlo con nada.
- **Resumen del mes para Martín:** se habló de mandarle un resumen mensual y no está definido cómo lo recibe.

---

## 8. Trampas

1. **No escribir en la hoja de entrenamiento sin pedirlo.** Es su registro real de entrenamiento. Para probar, usar el modo de solo ver, un día que no vaya a entrenar, o una copia de la hoja; y decir siempre qué se tocó y cómo se revirtió.
2. **La pantalla no puede romperse en un día de entrenamiento.** Entrena casi todos los días por la tarde, hora de Bogotá. Si un cambio no queda seguro, se deja para después de su sesión. Antes de publicar: abrir la pantalla de entrenar y comprobar que pinta, que los campos responden y que la tira de la semana sigue ahí.
3. **El despliegue puede pedirle aprobación en el teléfono.** Si aparece, parar y pedírselo.
4. **La caché de 10 minutos** hace que un cambio en la hoja hecha a mano no se vea al instante. \`?c=0\` lo fuerza.
5. **La app se ejecuta como el dueño y está abierta a cualquiera con el enlace.** Quien tenga el enlace puede marcar series y escribir en su hoja si el enlace es de permiso \`marcar\`. Los enlaces se revocan desde la app, no se comparten a la ligera.
6. **\`Hecha\` es el texto \`Y\`,** no un booleano. Contar series mirando \`TRUE\` da cero y hace pensar que no hay datos.
7. **La franja de Google no se puede quitar desde el código.** Si alguien la reporta como fallo, no lo es: se resuelve abriendo por GitHub Pages.
8. **El repo \`entrenar\` no es la app.** Es solo la envoltura (iframe, iconos, manifiesto, fotos de ejercicios). El código de la app no está en GitHub: está en Apps Script.

---

## 9. Cómo verificar que sigue viva (5 minutos)

1. Abrir \`https://soymanuelosorio.github.io/entrenar/\` y comprobar que carga la portada sin la franja de Google.
2. Tocar el día de hoy: la pantalla de entrenar debe mostrar los ejercicios con sus series, kilos y reps.
3. Tocar la línea del contador: debe abrir "Camino a octubre" con la barra, el ritmo y los hitos.
4. En la hoja, comprobar que \`Control!B2\` es la fecha que la app muestra como hoy.
5. Si se va a publicar algo: desplegar nueva versión, recargar, y repetir 2 y 3 antes de decir que quedó.

---

## 10. Mapa del código

\`macros.gs\` (servidor):

- Configuración arriba: \`SS_ID\`, nombres de pestañas, propiedades, \`CACHE_SEG\`, \`NOMBRE\`, \`FECHA_COMPETENCIA\`.
- Lectura y armado: \`ss_\`, \`construirTodo_\`, \`datosApp_\`, \`diaDe_\`, \`semana_\`, \`volumenDe_\`, \`progreso_\`, \`pesoCorporal_\`.
- Fechas: \`ymd_\`, \`fechaDe_\`, \`fechaActual_\`, \`diaPendiente_\`, \`diasCompetencia_\`.
- Escritura: \`guardarSerie\`, \`guardarSeries\`, \`siguienteDia\`, \`diaAnterior\`, \`guardarNota\`, \`perdonarDia\`, \`quitarPerdon\`, \`setSonido\`.
- Enlaces: \`crearEnlace\`, \`listarEnlaces\`, \`quitarEnlace\`, \`tokenValido_\`, \`puedeEscribir_\`.
- Entrada: \`doGet\`, \`getTodo\`, \`getDia\`, \`getAjustes\`, \`getWebAppUrl\`.

\`Index.html\` (pantalla de entrenar): \`cargar\`, \`aplicar\`, \`pintarFalta\`, \`cerrarDia_\`, \`pintarComp\`, \`pintarCamino\`, \`pintarRecords\`, \`pintarSemana\`, temporizador y guardado con cola de reintento.

\`Home.html\` (portada): saludo, tarjetas de progreso, lista de días, hoja de la semana.

---

## 11. Quién es quién

- **Manuel** — el dueño y único usuario. Entrena, marca, decide.
- **Martín Bueno** — su preparador. Prescribe el plan. No usa la app.
- **Instinct** — el asistente que construyó la app y la mantiene. Trabaja sobre la cuenta hola.manuelosorio@gmail.com.

Si algo de este documento no coincide con el código, manda el código, y conviene corregir este archivo.

---

## 12. Superseries: la ronda como unidad (23 dic 2026, version 86)

La pantalla de entrenar cambió para los ejercicios emparejados: la tarjeta ahora es la pareja y dentro se camina por rondas (una serie de A, una de B, y ahi los 2 minutos). Los contadores siguen contando series, no rondas: eso no se tocó.

El detalle completo (la decision, los cinco casos raros, que no se debe deshacer y como volver atras) esta en [SUPERSERIES.md](SUPERSERIES.md). Si alguien va a tocar `pintar()` o el cronometro, que lo lea antes.
