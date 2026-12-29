# CLAUDE.md — Botones de la línea de costura (lives-andon-costura)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta.

## Qué hace
Panel de BOTONES FIJOS por línea de costura, en celular o tablet (no hay botones físicos). Un toque enciende el botón (queda de color, con su reloj) y otro toque lo apaga; cada vez queda un registro con línea, botón, hora de inicio y de fin. No es un formulario: nadie escribe nada para registrar (pedido expreso de Christian, 11/11/2026, tras descartar un primer diseño por máquina con formulario).
- `index.html` — **panel de la línea** (única pantalla por ahora; link directo, se usa en planta).
  - Elige la línea una sola vez (queda en el equipo; `?linea=4` o `?linea=LIN-0003` la fija y ya no pregunta).
  - 6 botones, siempre en el mismo lugar: Cambio de estilo, Paro de máquina, Llamar supervisor, Llamar Calidad, Falta material, Duda de ficha. Salen de la tabla `and_botones`: se agregan, quitan o renombran ahí, sin tocar la pantalla.
  - LÓGICA (definida por Christian, 11/11/2026): el botón principal (código `CAMBIO`) cambia de nombre según lo que hará al tocarlo. Línea sin iniciar: dice «Inicio de operación» y los otros 5 están grises. Al tocarlo la línea queda EN PRODUCCIÓN, todo se activa y el botón pasa a decir «Cambio de estilo». Al tocar «Cambio de estilo» entra otro estilo (etapa CAMBIO): el botón vuelve a decir «Inicio de operación», queda encendido con el reloj del cambio, y los otros 5 SIGUEN activos, porque lo que pase ahí es tiempo muerto que cuenta como demora para iniciar el siguiente estilo. Al tocar «Inicio de operación» la línea vuelve a producción. Después del primer inicio los 5 botones ya no vuelven a gris.
  - Cada toque de los otros botones queda ligado a su estilo (`padre_id`) con su etapa (`etapa` = CAMBIO o PRODUCCION). Al pasar de una etapa a otra, lo que siga encendido se apaga solo (`cierre_auto`).
  - ALMUERZO Y FIN DEL DÍA (pedidos de Christian, 11/11/2026): abajo, más pequeños, van «Almuerzo» y «Finalizar día». «Almuerzo» es una PAUSA: encendido dice «Fin de almuerzo», los demás botones no responden y ningún reloj cuenta; al volver, la línea sigue donde estaba y lo que estaba encendido sigue encendido; arriba dice «En almuerzo». «Finalizar día» es un CIERRE (no una pausa; así lo pidió para empezar cada día de cero): apaga todo lo encendido, el estilo sale de la línea y la línea vuelve a «Sin iniciar»; queda una sola fila en la tabla con su hora; el día siguiente se empieza con «Inicio de operación», que pregunta el estilo. Los minutos de todo registro descuentan los almuerzos reales de su línea; el almuerzo fijo de 11:00 a 11:45 ya no se descuenta.
  - Arriba, junto a la línea, sale el estilo y la etapa («Sin iniciar» / «En producción» / «En cambio de estilo»), y «Elegir estilo» si aún no lo eligieron. El estilo se pregunta al primer inicio («¿Qué estilo está en la línea?») y en cada cambio («¿Qué estilo entra?»).
  - Con el cambio encendido, varios botones pueden estar encendidos a la vez. «Deshacer» 8 segundos tras cada toque (quita el inicio o vuelve a encender).
  - Al encender «Cambio de estilo» sale la ventana «¿Qué estilo entra?» con los estilos de la base de OPs (`ops`), los 24 más recientes como botones y un buscador «Buscar estilo…» (teclado numérico). Se puede tocar «Después» y elegirlo luego con «Elegir estilo» en la lista de hoy.
  - Abajo, los registros de hoy de esa línea (inicio, fin, qué pasó, minutos).
  - REINICIAR (pedido de Christian, 13/11/2026): debajo de esa tabla, a la derecha, va «↺ Reiniciar». Pregunta «¿Reiniciar Línea N?» y, al confirmar, la lista de hoy queda vacía y la línea vuelve a «Sin iniciar». En la base lo de hoy queda anulado (no se borra); lo de días anteriores que seguía encendido se cierra, no se anula. Solo sale si hay algo que reiniciar y la persona puede registrar. No tiene «Deshacer»: un reinicio por error lo recupera Claude en la base (ver `AD09`).
  - Se pone al día sola cada 15 segundos (varios equipos en la misma línea).
  - Los contenedores propios llevan la clase `lsand-menu` para que lives-franja no meta los botones en una barra.
- Pendiente (segunda entrega): dashboard de análisis con Excel LIVES (minutos por botón, por línea y por día; duración de cada cambio de estilo). La vista `publico_and_registros` ya existe para eso.

## Base de datos (Supabase lives-datos) — prefijo `and_`
Registros en `registro_sql/`: `AD03_andon_costura_botones_fijos.sql` (panel de botones fijos, resultado final de las migraciones ad03 y ad04) y `AD04_andon_costura_botones_requieren_cambio.sql` (migración ad05) y `AD05_andon_costura_dos_etapas.sql` (migración ad06: etapas CAMBIO y PRODUCCION) y `AD06_andon_costura_inicio_de_operacion.sql` (migración ad07: botón principal «Inicio de operación» / «Cambio de estilo») y `AD07_andon_costura_pausas_almuerzo_y_fin_de_dia.sql` (migración ad08: pausas) y `AD08_andon_costura_finalizar_dia_es_cierre.sql` (migración ad09) y `AD09_andon_costura_reiniciar_linea.sql` (migración ad10: acción `reiniciar`) son los vigentes. `AD01` y `AD02` son el diseño anterior por máquina, ya borrado de la base; se guardan solo como historia.
- `and_botones` (catálogo con código: CAMBIO, PARO, SUP, CAL, MAT, FICHA, la pausa ALM y el cierre FIN; color azul/rojo/ambar/gris; `pide_estilo`; `pausa`; `cierre`; `nombre_encendido`).
- `and_registros` (línea por código de `cat_lineas`, botón, inicio, fin, usuario de inicio y de fin, `estilo` si el botón lo pide; deshacer un inicio = `anulado`). Solo un registro en curso por línea y botón.
- `and_parametros` (`REGISTRO_LIBRE`; `ALMUERZO_INICIO` y `ALMUERZO_FIN` quedaron sin uso desde las pausas, se conservan por si se pide el descuento fijo como seguro).
- Puerta única: `and_api(p_accion, p)` → `inicio`, `panel`, `pulsar`, `deshacer`, `estilos`, `poner_estilo`, `reiniciar`. Las escrituras devuelven el panel completo.
- Apoyo: `and_puede` (permiso), `and_supervision_`, `and_par`, `and_minutos_(inicio, fin, línea)` (minutos sin contar las pausas de esa línea; con línea vacía no descuenta), `and_panel_` (interna).
- Vista: `publico_and_registros`.
- Lee de otras herramientas: `cat_lineas` (ojo: LINEA 4 = `LIN-0003`) y `ops` (lista de estilos). No usa Storage.
- Las tablas se leen libres; escribir solo por `and_api`.

## Quién puede registrar
Libre durante las pruebas (`and_parametros.REGISTRO_LIBRE` = SI). Rodrigo (rcamogliano): supervisión, ve todo y no guarda. Lo registrado se firma con `?usuario=` o con «Identificarme» (opcional fuera del portal). A Sistemas: `and_puede` es la pieza que reemplazan con su seguridad.

## Regla de uso acordada con Christian (11/11/2026)
- Se toca el botón de la CAUSA (Falta material, Paro de máquina, Duda de ficha). «Llamar supervisor» es para cuando el problema no es ninguno de los otros.
- Botones distintos pueden estar encendidos a la vez (ej. Cambio de estilo + Paro de máquina); sus minutos se superponen, no se suman.
- Nada se marca antes del primer «Inicio de operación» de la línea.
- Para el análisis: duración del cambio = registro CAMBIO (inicio → fin); tiempo del estilo en la línea = inicio → `cerrado`; paros y esperas de cada etapa = registros con ese `padre_id` y su `etapa`.
- El mismo botón no se enciende dos veces en una línea: dos máquinas paradas a la vez cuentan como un solo paro. Se dejó así; si en planta pasa seguido, el botón de paro tendría que llevar la cuenta.

## Límites conocidos
- Depende de que alguien toque, y de que vuelva a tocar para terminar: un botón olvidado encendido infla los minutos (el reloj a la vista ayuda a notarlo).
- Si olvidan tocar «Almuerzo», ese tiempo cuenta como tiempo muerto de lo que esté encendido; si olvidan «Finalizar día», lo encendido sigue contando toda la noche. Seguro posible, no hecho: descontar el almuerzo fijo si ese día nadie lo marcó.
- Un cambio de estilo a medias al finalizar el día se corta ahí: al día siguiente la línea entra directo a producción y el tiempo de cambio del segundo día no queda como cambio (límite aceptado por Christian el 11/11/2026; se le ofreció que el cambio continúe al día siguiente y eligió el cierre simple).
- Con el registro libre, cualquiera en planta puede reiniciar su línea con dos toques (avisado a Christian el 13/11/2026). Para el uso real conviene dejarlo solo para el supervisor o para Christian.
- No se sabe qué máquina paró ni el motivo fino: se decidió no pedirlo para no cansar a quien toca.
- Con una tablet compartida no se sabe qué persona tocó si no se identifica.
- La cronología que originó la herramienta (cambio al estilo 24323 de Theory en la Línea 4, oct-2026; 24323 es un estilo, no una OP) tiene más detalle por máquina del que este panel recoge.

## Franja de título (desde el 22/12/2026, pedido de Christian)
`index.html` lleva arriba la franja LIVES con logo, nombre y adornos animados propios (semáforo, timbre y cronómetro; fondo verde igual al de Cambio de estilo desde el 29/12/2026), como Cambio de estilo pero con otros dibujos. Bloque `apBandaCss` + `<header id="apBanda">`. Sin líneas ni dibujos que recorran el borde (Christian, 22/12/2026). Se quita al entregar el paquete a Sistemas.
