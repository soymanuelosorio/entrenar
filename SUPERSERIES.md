# Superseries: la ronda como unidad

Decisión del 23 de diciembre de 2026, versión 86. Aplica a la pantalla de entrenar (`Index.html`) de la app de Manuel.

## El problema

Martín prescribe los ejercicios emparejados en superserie con tres reglas: cero descanso entre los dos, 2 minutos al cerrar la pareja, y 10 segundos antes de la repetición al fallo en la última serie efectiva de la semana 3.

Hasta la versión 84 la app enseñaba un ejercicio a la vez y ofrecía un botón «Sigue con <el otro>». Eso describe una secuencia, no una superserie: quien la sigue termina todas las series del primero y después las del segundo, y descansa donde no toca. Manuel lo dijo así: «Hoy parecería que primero es uno y luego el otro».

## La decisión

**La unidad de la interacción es la ronda, no la serie.** Una ronda es una serie de A, una serie de B, y ahí el descanso de 2 minutos.

- Los dos ejercicios de la pareja viven en una sola tarjeta.
- Marca el primero y el foco salta solo al segundo: no hay botón ni pregunta.
- Marca el segundo y arrancan los 2 minutos.
- El descanso cero entre los dos no se dibuja: no es un paso, no existe.
- Mientras la ronda está abierta no se dibuja ningún reloj. Donde iría el cronómetro va la acción siguiente: «Sin descanso · sigue el otro ejercicio». El cronómetro aparece cuando la ronda se cierra, que es cuando el descanso existe de verdad.

## El lenguaje de «dónde estoy» (decisión del 23 dic 2026, cerrada)

Manuel señaló el contorno discontinuo como lo que más le sirvió de la pantalla y pidió unificarlo: **en la pantalla hay un solo contorno discontinuo y siempre quiere decir «aquí estás»**.

- **Relleno quiere decir hecho**: la fila marcada va en verde con su check.
- **Discontinuo quiere decir el presente**: el contorno discontinuo rodea la ronda activa, la primera con alguna fila sin marcar, y se mueve con él.
- **El anillo de turno** marca la fila dentro de la ronda. Es otra pregunta: el anillo dice qué fila toca, el discontinuo dice en qué ronda está.
- Cuando la tarjeta se termina no hay ronda activa y no queda ningún discontinuo: la señal desaparece porque ya no hay un «aquí».
- Las filas de calentamiento **ya no llevan borde discontinuo**. Se reconocen por su etiqueta CALENT. y su fondo tenue, y eso alcanza. Antes lo llevaban y competía con la señal de la ronda: dos cosas discontinuas en pantalla, y la de la fila no quería decir «estás aquí».

**Regla para el futuro:** una señal nueva de «usted está aquí» tiene que hablar este mismo idioma (discontinuo = presente), no inventar otro color, otro borde ni una animación. Y no puede haber dos cosas discontinuas en pantalla a la vez: la señal funciona porque es única.

Dónde vive en el código: `.ronda.activa` pone `border:1.5px dashed var(--accion)` sobre el bloque de la ronda; `pintar()` arma cada bloque con su `data-ronda` y `pintarRondaActiva_()` recalcula cuál es la activa cada vez que se marca una serie. Las rondas inactivas llevan el mismo borde en `transparent`, para que nada se mueva al cambiar de ronda. `.serie.calent` conserva el fondo tenue y perdió `border-style:dashed`.

## Lo que NO cambia

- **Los contadores siguen contando series, no rondas.** Manuel lo decidió el 23 dic: pasar el conteo a rondas habría movido sus números sin avisar. La ronda es la unidad con la que se entrena, no la que se cuenta. El servidor no se tocó: `macros.gs` quedó igual que en la versión 85.
- La prescripción no se toca: kilos, reps y series se leen de la hoja tal como los manda Martín. La app no escribe en la hoja.
- El aviso de «te falta una serie» sigue contando series del día.

## Cómo se reconoce una pareja

Por la columna `Bloque` de la pestaña `Ejercicios`: los emparejados empiezan con «Superserie» (`Superserie A`, `Superserie B`, ...). El resto de bloques (`Legs`, `Chest & Shoulders`, `Back & Biceps`) no se toca. Si un día no tiene ninguna superserie, la pantalla se comporta exactamente como antes.

Las rondas se arman por posición: la serie 1 de A con la serie 1 de B, la 2 con la 2, y así. No se inventan emparejamientos ni se reordenan series.

## Los casos raros, uno por uno

1. **Solo queda uno de los dos en la ronda.** Si el otro no tiene serie en esa posición (o ya la marcó), la ronda se cierra con el que está y arranca el descanso. Nunca se pide una serie que no existe.
2. **Los dos tienen reps o número de series distintas.** Cada fila conserva su propia prescripción: no se promedian ni se copian. Ejemplo real: Pull over cuerda tiene 4 filas y Dominadas 3 (a peso corporal, sin reps). La última ronda lleva solo el Pull over.
3. **Marca el segundo antes que el primero.** Se acepta igual. El turno salta al que falta y el descanso arranca cuando la ronda queda completa, sin importar el orden.
4. **Deja una a medias y se va, o vuelve después.** Nada se marca solo. Al volver, el turno está en la primera fila sin marcar de la primera ronda incompleta, así que se ve dónde iba. El descanso arranca cuando cierra la ronda, no antes.
5. **Un ejercicio que no está emparejado.** Se comporta exactamente como antes: tarjeta de un ejercicio, «Sigue con» y el descanso de siempre (2:30 en los grandes, 1:15 en los aislamientos).

## Detalles que conviene no deshacer

- El descanso de la superserie es 120 s (`DESC_SUPERSERIE`), que son los 2 min que pide Martín. El de los ejercicios sueltos sigue saliendo de `descansoDe(nombre)`. No unificar los dos: son dos prescripciones distintas.
- La tarjeta lleva los dos nombres en el título y cada uno abre su propia referencia (fotos y cómo se hace).
- Cada fila repite el nombre del ejercicio: con dos en la misma tarjeta no habría otra forma de saber cuál es cuál.
- La línea de progresión («Hoy 40 kg · subes 2,5 desde el 19 dic») se esconde en las tarjetas de pareja: cada fila ya trae su kg y sus reps de la hoja, y dos progresiones en una tarjeta era ruido.
- La nota de la pareja quita el «Superserie con X» (ya se ve en la tarjeta) y deja lo que sí dice algo: «nuevo: busca tu peso», «al fallo, sin peso, sin métodos».
- El botón de abajo sigue llevando a la tarjeta siguiente («Sigue con Remo mancuerna»). Lo que desapareció es el «sigue con» hacia el otro del par: a ese ya te lleva la app sola.
- El cronómetro y los atajos de 45 s / 1 min / 2 min se esconden mientras quede una fila sin marcar en la ronda abierta (`actualizarDescanso_()`), y vuelven en cuanto la ronda se cierra. Si alguien quita eso, vuelve el «descanso cero» dibujado como si fuera un paso, que es justo lo que se quería evitar. Un descanso que ya esté corriendo no se esconde.

## Cómo verificarlo

1. Abrir la pantalla de entrenar un miércoles o un sábado (los días de superserie): los dos primeros ejercicios deben salir en una sola tarjeta, con «Ronda 1 de 4» y las dos filas.
2. Marcar la primera fila de una ronda: el foco se va a la segunda y el cronómetro no arranca.
3. Marcar la segunda: el cronómetro arranca en 2:00.
4. Abrir un día sin superseries (piernas, pecho): debe verse como siempre.

## Si hay que volver atrás

El cambio está entero en `Index.html`. Volver a la versión 84 desde *Implementaciones* devuelve el comportamiento anterior sin tocar datos. En el código, lo nuevo son las funciones `esPar_`, `inicioTarjeta_`, `finTarjeta_`, `miembrosTarjeta_`, `notaPareja_`, `filaSerie_`, `pintarTurno_`, `limpiarTurno_`, `marcarTurnoInicial_`, `turnoTrasMarcar_` y `engancharFilas_`, más los ajustes en `pintar()`, `siguiente()`, `anterior()`, `irAEjercicio()`, `autoSiguiente()`, `pintarLista()`, `pintarRef()` y el CSS de `.rondas`, `.ronda`, `.rondaTit`, `.serie.par` y `.serie.turno`.

## Lo que queda abierto

- El aviso de 10 segundos antes de la repetición al fallo de la semana 3 no está construido. No lo ha pedido todavía y no se inventó.
- Si Martín cambia el emparejamiento, basta con que la columna `Bloque` siga diciendo «Superserie ...» en los dos. Si los mete en un bloque con otro nombre, hay que ajustar `esPar_`.
