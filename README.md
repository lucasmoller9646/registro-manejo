# Registro de manejo · Rural Bioenergía / Ypoti — versión 5.2.0

App offline para el registro diario de manejo. Módulos de pasto: entrada pasto, salida de animales, mortalidad, nacimiento, pesaje de auditoría, pesaje simple, aplicación de medicamento y pérdida de botón electrónico. Módulos de intensivo (solo Ypoti): entrada RIP, entrada confinamiento, descarga de camión, salida a faena, informe Padroniza, escore de heces y escore de lama.

Abrir en el celular: https://ypoti.com/apps/manejo/ y agregar a la pantalla de inicio (la dirección vieja https://lucasmoller9646.github.io/registro-manejo/ sigue funcionando y avisa de la mudanza).
La URL del servidor y el correo de trazabilidad ya vienen configurados dentro del app: no hay que configurar nada en cada teléfono.

## Novedades 5.2.0
- Informe de sanidad y mortandad de **todas las estancias** en un solo PDF (para usuarios con todas las estancias): tapa con el cuadro por estancia y los animales con contorno rojo, y después el informe de cada una. Hasta 45 días sale con fotos.
- Los informes ya no quedan «Generando…» sin fin: cada parte que llega queda guardada en el teléfono, y si se bloquea la pantalla o se cierra el app sigue desde ahí. Hay un límite de tiempo y el PDF sale con lo que llegó. Se ve el avance («Generando 8 de 17») y al tocarlo se puede armar en el momento.
- Un informe lento ya no frena la sincronización de los registros.

## Novedades 5.1.1
- Informe de mortandad: el % sobre el rodeo ya no cuenta la faena interna ni el abigeo, igual que los recuadros de arriba.

## Novedades 5.1.0
- Informe de mortandad: arriba de todo, cuántas muertes fueron por causas evitables (sanitarias), inevitables y desconocidas, con el detalle de cada grupo. Faena interna y abigeo van aparte.
- Cada animal muerto dice cuántos días llevaba en la propiedad (desde su última entrada registrada en el app) y sale con contorno rojo si llevaba menos de 30 días o si había recibido alguna medicación en su historia, en cualquier estancia.
- Si el servidor no devuelve una parte a tiempo, el informe lo dice en lugar de omitirla.
- Requema y Poleo pasan a causas evitables; Parto y Ataque de animal, a inevitables.

## Novedades 5.0.3
- Ya no se crean borradores en blanco al empezar un registro y salir sin cargar nada; los que ya existen se ven como «sin datos cargados» y, al abrirlos otro día, toman la fecha de hoy.

## Novedades 5.0.2
- En la computadora, las opciones de la izquierda quedan juntas (guías, lluvias, plan de suplementación, informes, configuración): antes la lista de registros las separaba y había que bajar mucho. La lista de registros se desplaza sola, a la derecha. En el teléfono no cambia nada.

## Novedades 5.0.1

- **Medicamento incompleto, señalado en el lugar**: al tocar «Continuar», el app lleva la pantalla al primer medicamento que falta, marca en rojo el campo vacío (nombre, dosis o unidad) y escribe debajo qué falta; si ese medicamento no se aplicó, indica tocar «✕ Quitar». El mensaje de abajo dice lo mismo en una línea por medicamento. El rojo se va al corregir.

## Novedades 5.0.0 (solo el app; el servidor sigue en 4.22.1)

Rediseño del inicio y del aspecto de todo el app, con la identidad de ypoti.com (beige, verde y vino; letra Work Sans), más limpia: un solo color de acción y sin bordes de color por tipo.

- **Inicio en cuatro pestañas** (barra fija abajo): *Inicio*, *Registros*, *Campo* y *Más*. En la computadora se ve todo junto, sin la barra.
- **Inicio**: saludo, bloque **Para resolver** (cabezas en CURRAL, borradores, registros en cola o sin guardar, lotes sin suplemento; solo aparece si hay algo), botón **Nuevo registro**, **Solicitud de transferencia**, cuatro **atajos** a los tipos que más registra ese teléfono, las **guías** (estancia y confinamiento) y los **últimos registros**.
- **Registros**: la lista de siempre, con **búsqueda** y filtros (Todos, Borradores, Pendientes, En la base, Informes).
- **Campo**: guía de la estancia, guía del confinamiento, lluvias y plan de suplementación.
- **Más**: usuario y Salir, generar informes, IA, envíos por WhatsApp y configuración.
- **Encabezado fijo** y más bajo; el estado de la señal dice «En línea» o «Sin señal».
- **Tipos de registro** en lista con iconos de línea (antes, mosaicos con bordes de color).
- Tratorista: ve **Registro de trato** y **Diesel** como botones principales y los *Lotes activos*.
- No cambia ningún dato ni el servidor: los botones, formularios, borradores y la sincronización son los mismos.

## Novedades 4.23.0 (solo el app; el servidor sigue en 4.22.1)

- **Servidor en Supabase.** El app ya no habla directo con el Apps Script: manda cada pedido a la función `manejo` del Supabase (`https://qrzziubrtdvlblukdtff.supabase.co/functions/v1/manejo`), que hoy lo reenvía al mismo Apps Script y anota cada pedido (tipo, usuario, tiempo, error) para ver fallas en vivo. Los pedidos van pasando a responderse en el Supabase uno a uno, sin publicar otra versión del app.
- **Respaldo automático.** Si el Supabase no atiende (sin conexión con él o respuesta distinta de 200), el mismo pedido va al Apps Script de antes; como en ese caso el pedido nunca llegó al servidor, no hay registros repetidos.
- Los enlaces de solicitud (`?sol=…`) siguen funcionando: la función los redirige al Apps Script.
- Incluye la 4.22.2 (IDE del bastón en otros formatos).

## Novedades 4.22.2 (solo el app; el servidor sigue en 4.22.1)

- Archivo del bastón y de la báscula: además de la IDE de 8 a 20 dígitos, se aceptan IDE con separadores (982.000123456789, 982-000123456789), con prefijo de letras (FDX982…, EID:982…), con decimal sobrante (982000123456789.0) y en notación científica de Excel cuando trae todos los dígitos (9,82000123456789E+14).
- Si Excel ya cortó los dígitos (9,82E+14) la IDE no se adivina: el aviso explica que hay que cargar el archivo original, sin pasar por Excel.
- Si no hay ninguna IDE válida, el aviso muestra ejemplos de lo que trae la columna.

## Novedades 4.22.1 (solo el app; el servidor sigue en 4.22.0)
- En celulares Android, fuera del app Ypoti Campo, aparece el aviso «Ypoti Campo ya está en Google Play» con el botón para instalar la app oficial («Más tarde» lo oculta por 12 horas). En iPhone y dentro del Ypoti Campo no aparece.

## Novedades 4.22.0 (app y servidor)
- 🌧️ Lluvias como el app «Registro de Lluvias»: en el registro, los pluviómetros de la estancia son botones grandes y los mm se cargan con un número grande, − / ＋ y atajos 5 · 10 · 20 · 30 · 50 · 80.
- Pantalla nueva «🌧️ Lluvias» (inicio): **Gráficos** por año y estancia/pluviómetro (total del año, mismo período del año anterior, mes más lluvioso, tabla mensual, barras contra el año anterior, una línea por año en mm o acumulado, promedio de todos los años, % de lluvia por mes, comparación de pluviómetros, total del año y tabla mes × pluviómetro; Excel y PDF con gráficos) e **Historial** (período, lista de lecturas, Excel, PDF; los administradores pueden borrar una lectura).
- Servidor: `lluvia_datos` (todas las lecturas que el usuario puede ver), `lluvia_borrar` (administradores) e `importarLluviasHistoricas()` para traer el histórico de la planilla «Registro de Lluvias - Datos» (2023 en adelante; se puede correr de nuevo: solo agrega lo nuevo).

## Novedades 4.21.1 (solo el app; el servidor sigue en 4.21.0)
- **Informe de lluvias en una sola página**: resumen arriba; a la izquierda el acumulado por pluviómetro (y la media de la estancia cuando tiene más de uno) con barras del acumulado; a la derecha el gráfico de lluvia por día con la línea del acumulado; abajo la grilla día por día (una fila por pluviómetro, coloreada por los mm; con más de 45 días, por semana).
- Pluviómetros: los cargan los propios usuarios con «＋ Otro: escribir el nombre» (queda en la lista para todos); si la estancia todavía no tiene ninguno, el app abre directo el campo del nombre.

## Novedades 4.21.0 (app y servidor)
- **🌧️ Lluvia (pluviómetro)**: nuevo registro para todas las estancias. Se elige el pluviómetro de la estancia (o «＋ Otro» y se escribe el nombre, que queda en la lista), cuántos mm marca, si se vació después de leer y una foto opcional. Si la lectura anterior de ese pluviómetro quedó sin vaciar, la lluvia es la diferencia: el app lo muestra al cargar y el servidor lo recalcula en la hoja `lluvias` (también si las lecturas llegan desordenadas o se edita una); si marca menos que la anterior sin vaciar, toma la lectura entera y lo avisa.
- Lista de pluviómetros por estancia en 📬 Envíos automáticos › ⚙ Parámetros (con las últimas lecturas).
- **Informe de lluvias** (📑 Generar informes › 🌧️ Lluvias): período elegido; acumulado por pluviómetro y por estancia (media de cada día), días con lluvia, mayor lluvia, gráfico de barras por día con la línea del acumulado y tabla día por día por estancia. Quien tiene todas las estancias puede pedir «Todas las estancias».
- El tipo «Lluvia» entra en 🔔 Avisos (por defecto, en el resumen del día).

## Novedades 4.20.0 (app y servidor)
- **La RIP en la guía de la estancia de la Ypoti**: los pastos con lotes de la RIP del Bovino.OS tienen el borde verde agua y, abajo del nombre, «RIP N cab». Al tocar el pasto: la ficha de cada lote (dueño, categoría, dieta y fase, días de comedero y de trato, consumo de MS en kg/cab/día y en % del peso vivo, peso estimado y de salida, faena prevista, lectura de comedero, señales) y el botón «🍽 Detalle del trato» con el consumo día por día y la curva. Sin pasto elegido, el resumen de la RIP (cabezas, lotes, pastos y los potreros del Bovino.OS que no están en el mapa). El PDF de la guía de la Ypoti suma la tabla de la RIP. El potrero del Bovino.OS se busca en el mapa: PA13B → A13, PC01A → C1A, «A29-30» cubre A29 y A30.
- **Sanidad, mortandad y morbilidad: el confinamiento como otra estancia**, «Confinamiento Ypoti»: los registros de la Ypoti con lugar = confinamiento (baia), las entradas al confinamiento y las salidas a faena. Aparece para elegir después de la Ypoti en el informe de sanidad y mortandad y en el sanitario; en los informes automáticos sale como fila aparte (también en los envíos solo de la Ypoti). Su rodeo sale del Bovino.OS (cabezas en los corrales; la hoja `confinamiento_envios` guarda ahora `cabezas en corrales` en cada foto para el stock medio). La Ypoti queda solo con el pasto.

## Novedades 4.19.0 (app y servidor)
- **🔔 Avisos por tipo de registro** (📬 Envíos automáticos › pestaña 🔔 Avisos, solo administración): cada tipo se pone en **en el momento** (WhatsApp con el PDF enseguida), **solo en el resumen** del día o **no avisar**.
- Por defecto, las **transferencias de ganado** avisan en el momento a la estancia de **origen** y a la de **destino**: pedido (solicitud de transferencia), envío (salida a otra estancia de la empresa, por «estancia de la empresa» o por el código de destino de la COTA) y llegada (entrada o descarga de un traslado interno). Todo lo demás va al resumen del día.
- **Resumen del día** (19:00 por defecto, se cambia en la misma pestaña): un PDF con íconos (tarjetas de registros, cabezas que entraron y salieron, muertes, nacimientos, medicados, inconformidades, y cada registro por tipo con su enlace al PDF) y un WhatsApp corto. Cada estancia recibe el suyo (las personas de esa estancia, sin los tratoristas, y los contactos de «Avisos de la Ypoti» y parecidos); la gestión (quien tiene todas las estancias, y los contactos de los avisos de todas) recibe uno con todas, con una tabla por estancia. Correo a quien tenga correo en los contactos. Sin registros en el día, no sale nada. Botones «👁 Ver el de hoy» y «📤 Mandar ahora».
- Configuración en la Propiedad del script `AVISOS_TIPOS` (la escribe el app). Historial: `envios_historial` (informe `resumen_diario`).

## Novedades 4.18.3 (app y servidor)
- **Escore de lama: siempre 3 fotos por baia**, de costado. Cada foto tiene su nota: la IA la da y la persona la corrige tocando otro número, o la pone antes sin esperar a la IA. La nota de la baia es la **media de las 3** (redondeada para el color y la situación; la media con decimales queda en la hoja). Hoja `escore_lama`: columnas nuevas `nota_media` y `notas_fotos`; `fuente` puede ser IA, persona o «IA + persona».

## Novedades 4.18.2 (app y servidor)
- **Escore de lama: una sola foto por baia**, de costado, de un animal con suciedad media (que represente la baia), con las patas enteras. La IA da la nota de esa foto; la persona puede tocar la nota igual que antes. Animal de referencia con las líneas ajustadas: la 2 en la mitad de la caña y la 3 en la mitad de la rodilla. Los registros viejos con varias fotos siguen valiendo (promedio).

## Novedades 4.18.1 (app y servidor)
- **Escore de lama con 4 notas** (pedido del director del confinamiento: con 7 notas la evaluación visual confunde): 1 **Limpia** (barro hasta la corona), 2 **Sucia** (hasta la mitad de la caña), 3 **Muy sucia** (hasta la mitad de la rodilla), 4 **Emergencial** (panza). Nuevo animal de referencia con las 4 líneas. Si el barro queda entre dos líneas, la IA usa la nota de arriba.

## Novedades 4.18.0 (app y servidor)
- **🥾 Escore de lama** (solo Ypoti, confinamiento): una o más fotos por baia; la IA da la nota de 1 a 7 de cada foto comparando con el animal de referencia (1 Pezuña · 2 Corona · 3 Menudillo · 4 Media caña · 5 Rodilla · 6 Sobre rodilla · 7 Panza). La nota de la baia es el promedio redondeado de las fotos; la persona puede tocar la nota (sin señal o sin esperar a la IA) y esa vale. Sin señal la IA lee las fotos después.
- Hoja `escore_lama` (una fila por baia), fotos en Drive (`fotos_escore_lama_<fecha>_<id>`), PDF del registro y informe del período en «📑 Generar informes › 🥾 Escore de lama»: resumen por nota, baias vencidas (> 7 días sin evaluar), mapa pintado del confinamiento e historial.
- Servidor: `leer_foto` clase `lama`, `lama_fotos`, `lama_historial`. Modelo: propiedad `ANTHROPIC_MODEL_LAMA` (opcional; si no, el de heces o claude-sonnet-4-5).
- Mapas: Ybypora «29» → **19** y «Rio» → **PINDAY**; Santa Clara A17 dividido norte-sur en **A17** (este) y **A18** (oeste).

## Novedades 4.17.2 (solo el app; el servidor sigue en 4.17.1)
- **Mapa de Santa Clara con los pastos nuevos.** El área nueva, que era un polígono único «B16-31», ahora está dividida como en el campo: B16 a B27 y «B28 Hasta B31» (en el archivo venía «C19»; quedó **B19**, como en el ControlPasto). B6 y B7 se redibujaron con las líneas nuevas: B7 crece hacia el norte y el este (62,3 ha) y B6 hacia el norte (59,7 ha). El resto de la estancia no cambia. Santa Clara queda con 46 piquetes.

## Novedades 4.17.1 (app y servidor 4.17.1)
- **Aparte con los archivos reales de la báscula (Tru-Test).** Un pasto escrito solo («A17», «A22») ya no se confunde con una baia (las baias van de 01 a 10). Un pasto que hoy está dividido («A31» → A31a y A31b) queda sin destino y el app pregunta a cuál fue. Si «Potrero actual» y «Clasificación» dicen lugares distintos, se usa el Potrero actual y queda una inconformidad para justificar. La columna «Sanitacion» (vacunas del aparte) se guarda en cada animal y en la hoja de medicamentos, con el texto tal cual.
- **Archivos que llegan al número de WhatsApp de la API.** La Meta avisa cada mensaje al servidor (webhook). El servidor anota el mensaje en la hoja `whatsapp_recibidos`, baja el archivo, lo guarda en Drive (carpeta `whatsapp_recibidos`) y, si es el informe de carcasa por animal (planilla con columnas Brinco y Carcaça, hoja «SEM BOTAO» opcional), lo carga solo como **Informe Padroniza** del usuario «Padroniza» en Ypoti: peso de carcasa por animal, SEC, botón leído, peso vivo, rendimiento (fuera de 48–62 % queda como dudoso), botones sin animal y animales embarcados sin carcasa. Contesta a quien mandó con el resumen. El mismo archivo dos veces no se carga dos veces.
- Configuración: propiedad `WHATSAPP_VERIFY_TOKEN` (la misma palabra en la Meta › Webhook) y, opcional, `WHATSAPP_ENTRADA_NUMEROS` para aceptar archivos solo de esos números.

## Novedades 4.17.0 (app y servidor 4.17.0)

**Ypoti: camiones, CURRAL y aparte**
- En Ypoti ya no aparecen «Entrada pasto» ni «Salida de animales» (los camiones van por la Descarga de camión y la Salida a faena). «Entrada RIP» y «Entrada confinamiento» pasan a ser un solo registro: **🔀 Aparte del corral**.
- **Descarga de camión.** Boitel: no se pregunta de dónde vienen (siempre es externo, sin precinto). Animal propio: «Traslado interno» o «Compra». Recién después de elegir aparece la lista: con Compra, las órdenes del app de compras para la estancia; con Traslado interno, las salidas de otras estancias de la empresa hacia Ypoti (por la COTA) de los últimos 45 días que todavía no se descargaron. Tocar una completa la cantidad y deja el registro vinculado (columna `traslado_id`).
- Traslado interno: **3 fotos del precinto y la foto de la chapa** por camión.
- Toda descarga deja los animales en el lote **CURRAL** (pendiente de aparte).
- **Número grande en el inicio** (para quien usa Ypoti): animales «En CURRAL, pendiente de aparte» = cabezas de las descargas − cabezas de los apartes (más la propiedad `CURRAL_AJUSTE` del Apps Script, si hace falta corregir a mano). Tocarlo abre un Aparte del corral.
- **Aparte del corral.** Un solo archivo de la báscula, grande. Cada animal trae su aparte en una columna: `P-xxx` pasto (P-A37), `R-xxx` RIP (R-C01A → piquete PC01A del BovinOS), `C-xxx/yyy` confinamiento, baia y lote del BovinOS (C-H09/358). También entiende el formato de antes («H09-L358», «C2A»). Primero ubica cada animal sin IA, con los pastos de Ypoti y las baias del confinamiento; lo que no reconoce lo manda a la IA (marcado «IA») o se escribe a mano. Resumen por destino con cabezas y peso medio; cada animal queda en la base con su destino, pasto/baia y lote.

**Salida a faena**
- Las notas sanitarias de la planilla de la báscula («Notas sobre el animal»: Casco…) quedan como **enfermedad del animal** en la hoja `medicamentos` (sin medicamento), y entran en el informe sanitario. «Casco» → Casco ligera (Casco severa si la nota dice severa/grave); lo que no es casco lo busca la IA en la lista de enfermedades del protocolo.
- La baia escrita se concilia con la de la planilla («Baia confinament» / «Potrero actual»): si quedó vacía se completa sola; si no coincide, pide explicación (inconformidad).

**Mapa de Ybypora** con el shapefile nuevo del 10/12/2026: 48 pastos con los nombres del ControlPasto (01, 01A…01C, 03A…03C, 07A…07D, 14a/14b, 25a/25b, PIQUETE CORRAL/LECHERA/TROPA). Todos los lotes de hoy del ControlPasto caen en un pasto del mapa, salvo los del piquete «PINDAY» (no está en el mapa). El original quedó en tools/shp_fazendas/originais/2026-12-10.

## Novedades 4.16.6 (solo el app; el servidor sigue en 4.16.4)

- **Ypoti: A13 y C16 como en el ControlPasto.** A13A, A13B y A13C pasan a ser un solo pasto «A13» (111,8 ha; las cercas reales salen en diagonal del bebedouro del medio). C16C y C16A pasan a ser un solo pasto «C16» (57,5 ha, en dos partes). Ypoti queda con 71 pastos.

## Novedades 4.16.5 (solo el app; el servidor sigue en 4.16.4)

- **Mapa de Ypoti con las divisiones del ControlPasto.** Con el boceto de Lucas y las líneas que se ven en el NDVI del 13/11/2026: A37-38, A39-40, A41-42, A54-55 y A56-57 pasan a A37 y A38, A39 y A40, A41 y A42, A54 y A55, A56 y A57; A29-30-33 pasa a «A29-30» y «A33»; A31 a «A31a» (oeste) y «A31b» (este); A46 a «A46a» y «A46b» (la franja del norte); a A32 se le sacó la franja de cultivo del este (15,8 ha). Ypoti queda con 74 pastos (antes 66). El original quedó en tools/shp_fazendas/originais/2026-12-09.

## Novedades 4.16.4 (app y servidor 4.16.4)

- **Mapa del registro de trato con el plan de suplementación.** Al elegir el lote en el mapa, cada pasto que tiene un lote en el plan se pinta según cuándo toca: rojo atrasado, naranja hoy, azul más adelante (leyenda abajo con la cantidad de cada uno). Debajo del nombre del pasto: los sacos que tocan (hoy/atrasado) o la fecha del próximo trato.
- En el panel: el plan del pasto elegido (lote, suplemento, cuándo, sacos para cuántos días) y «📋 Todos los planes (N)»: la lista completa, ordenada por urgencia; tocar uno lleva el pin a su pasto.
- **«Lote y piquete» con la opción Confinamiento (solo Ypoti).** En mortalidad, aplicación de medicamento, nacimiento, pesajes y pérdida de botón se pregunta «¿Dónde están los animales?»: Pasto (como antes: lote del ControlPasto y piquete opcionales) o Confinamiento: la **baia es obligatoria** (no deja continuar sin ella) y se elige en el mapa de las baias del confinamiento; el lote (Feed Manager) es opcional.
- El servidor guarda la nueva columna `lugar` en la hoja `registros` («confinamiento»); el PDF y el WhatsApp dicen «Baia» en lugar de «Piquete».
- **«📋 Hoy toca» del registro de trato, compacto.** Una línea por pasto (pasto · lote · sacos), plegable («ver lista» / «ocultar»; se pliega solo cuando son más de 3), con el total de sacos y los atrasados en el título y la lluvia una sola vez arriba cuando es la misma para todos.
- **Registro de trato: «🔁 Hubo sobras» y «📦 Se acaba la ración en la caja».** Dos botones que se marcan al cargar; van a la hoja `tratos` (columnas `hubo_sobras` y `racion_acabando`, «sí»), al PDF y al WhatsApp del registro.
- **Entrada con camión: la tarjeta de órdenes de compra** sale solo con animal propio y «Proveedor externo» elegido (con «Estancia de la empresa» o boitel no aparece), y usa los colores del tema (en el modo oscuro ya no queda blanca y sin leer).

## Novedades 4.16.3 (solo el app; el servidor sigue en 4.16.2)

- **Registro de trato: «Días» se llena solo.** Es para cuántos días se carga el comedero. Viene del plan del lote (con el ajuste por lluvia) o, si el lote no tiene plan, del protocolo del suplemento: Adensado y Proteico cada 3 días, Balanceado Terneiro cada 1. Antes, sin plan, quedaba siempre en 1.
- Debajo dice de dónde viene («Viene del protocolo de Proteico: cada 3 días»). Si la persona lo cambia a mano se respeta y avisa cuál era lo normal; al cambiar de suplemento o de lote vuelve a lo automático.
- Al cambiar de estancia (o quedar sin lote) ya no queda el aviso viejo de sacos («Distinto de lo calculado… alcanza para…»).

## Novedades 4.16.2 (app y servidor 4.16.2)

- **Bolsa de 30 kg por defecto.** Los protocolos (Adensado, Proteico, Balanceado Terneiro), el suplemento nuevo del plan y el producto nuevo de los parámetros de trato vienen con bolsa de 30 kg (antes 25).
- Un plan o parámetro guardado con un protocolo en la bolsa vieja de 25 kg pasa solo a 30 kg. Un suplemento propio que alguien cargó con otro tamaño se respeta; el tamaño se sigue pudiendo cambiar en cada suplemento.
- Los tratos ya registrados no cambian (cada uno guarda los kg de la bolsa con que se hizo).

## Novedades 4.16.1 (app y servidor 4.16.1)

- **Pedido de acceso: «¿Qué trabajo hace?».** El formulario de registro ahora pregunta la función: Capataz, Campero, Tratorista, Comisario o Administrador (obligatorio).
- Se guarda en la nueva columna `funcion` de la hoja `usuarios` (el servidor la agrega solo) y aparece en el correo de aprobación («Trabajo: …»).
- **Tratorista** queda con `rol = tratorista` al aprobarse: entra directo al módulo de trato.
- **Administrador** no da permisos solo: queda con `rol = normal` y el correo avisa «ponga rol = administrador» si corresponde.

## Novedades 4.16.0 (app y servidor 4.16.0)

- **Compras que todavía no llegaron, en la entrada:** en una entrada (pasto, RIP o descarga de camión) de un proveedor externo aparecen arriba, como tarjetas, las órdenes del app de compras para esa estancia que todavía no llegaron (o llegaron en parte: «35 de 40 cab»): vendedor, intermediario, cabezas, categoría, peso de origen, km y fecha de compra. Al tocar una, el app marca «Proveedor externo», completa la cantidad y la raza (si están vacías) y muestra el **peso de origen** y el **rango normal de quiebre** de esa compra. Al cargar el archivo de la báscula aparece el **quiebre** («420 → 310 kg · quiebre 26,2 %») y si está dentro de lo normal o no. «Cambiar de orden» y «No es una compra» la quitan. Sin la tarjeta, el vínculo sigue como antes (por COTA, guía o probable).
- **Lo normal** sale del estudio de quiebre del app de compras (hoja `estudio_quiebra`, regresión con 1.300+ lotes: km, peso de compra, categoría, días hasta el pesaje y raza): esperado ± 1,96 desvíos del lote (el 95 % de los lotes). La propiedad `COMPRAS_ALERTA_Z` cambia el 1,96.
- **Al guardar en la base, en el momento** (antes, hasta 15 minutos después): la llegada va a la hoja `llegadas` del app de compras (con columnas nuevas al final: `km`, `quiebre_esperado_pct`, `quiebre_min_pct`, `quiebre_max_pct`, `quiebre_alerta` = alta/baja) y a la planilla **COMPRAS DE DESMAMANTES** (BD COMPRAS): fecha de llegada (K) y peso promedio de báscula (W), de donde salen el peso con desbaste (V), la quiebra por cabeza (X) y el **DESBASTE** (Y).
- **Quiebre fuera de lo normal → aviso:** correo y WhatsApp a Pedro (hoja `usuarios` del app de compras; propiedad `COMPRAS_ALERTA_A` para cambiar a quién) y WhatsApp a quien registró la llegada. Una vez por llegada (otra solo si el quiebre cambia). Queda anotado en la hoja `compras_alertas`.
- **BD COMPRAS por ID APP:** la fila de cada compra se busca por la columna ID APP y no por el número de fila guardado en la orden (que falla cuando alguien ordena la planilla: el 03/12/2026 las filas 2861 y 2862 estaban cruzadas). Con varios camiones del mismo lote, W pasa a ser el promedio ponderado por cabezas; un valor escrito a mano no se pisa.
- **Avisos de WhatsApp más cortos y con íconos** (📅 🚚 🐂 ⚖️ 🧾 🩺 💬), sin la lista de avisados; el detalle completo va en el PDF. Son modelos nuevos de la Meta (`manejo_corto_1…8`): en el Apps Script ejecutar **crearModelosNuevosWhatsApp** y, cuando la Meta los apruebe, **estadoModelosWhatsApp** (los activa). Mientras tanto sale el formato viejo, pero ya sin la lista de avisados.

## Novedades 4.15.15 (solo el app; el servidor sigue en 4.15.12)

- **PDF con su nombre, corregido:** la 4.15.14 abría el PDF en una dirección `pdf/<nombre>.pdf` servida desde el equipo, pero el «Guardar» del visor de Chrome vuelve a pedir esa dirección al sitio (sin pasar por el app) y bajaba una página de error con extensión .htm. Ahora, en la computadora, el PDF se abre en el visor como antes **y además se descarga con su nombre** (por ejemplo `informe_sanidad_y_mortandad_Ybypora_2026-11-01_a_2026-11-30.pdf`): Chrome pregunta dónde guardarlo con el nombre ya puesto, o lo deja en Descargas. En el celular queda como siempre. Lo que guardó la 4.15.14 en el equipo se borra solo.

## Novedades 4.15.14 (app) y servidor 4.15.12

- **Servidor 4.15.12 — «El tiempo de espera … para obtener el candado ha expirado»:** el servidor usa un candado para que dos teléfonos no escriban la misma fila a la vez. Hasta la 4.15.11, cada registro tenía el candado tomado durante todo el trabajo: crear el PDF, el JSON y las fotos en Drive, escribir las hojas, **rehacer entera la hoja «animales»** (unas 25 mil filas del libro de eventos → 18 mil animales), mandar el correo y encolar el WhatsApp. Con la base de hoy eso tarda decenas de segundos, y con varios teléfonos mandando juntos a la mañana los demás esperaban más de 30 s y recibían el error (los registros quedan «en cola» y se reintentan solos). Ahora: los archivos de Drive se crean antes de tomar el candado; el candado cubre solo las filas de la planilla y se suelta antes del correo y del WhatsApp; la hoja «animales» se rehace de fondo (el disparador de cada minuto, como máximo cada 2 minutos y nunca dos a la vez), y los informes de mortandad y de sanidad la ponen al día antes de leerla. El aviso de «animal ya muerto en la base» lee el libro de eventos directamente, así que sigue siendo inmediato. La espera máxima del candado pasó de 30 a 90 s. Si el teléfono reintenta un registro que ya había llegado, los archivos que se crearon de más van a la papelera.
- El aviso de lotes nuevos sin suplemento (lee el ControlPasto de todas las estancias) corre una vez por hora en vez de cada 15 minutos.
- ~~PDF con su nombre por una dirección propia~~: no funcionó para guardar (ver 4.15.15).

## Novedades 4.15.13 (solo el app; el servidor sigue en 4.15.11)

- **Mapa de Cerro Memby corregido** (52 pastos, ahora con los mismos nombres del ControlPasto): el antiguo «01» se dividió en **01 A** (27,9 ha) y **01 B** (9,46 ha); el que se llamaba «01 A» pasó a **02 A** y el «02 A» a **02 B**; «8» y «08/09 B» pasaron a **08 A** y **08 B**; «08/09» y «9» se juntaron en **09 A** (34,73 ha). Con eso cada lote cae en su pasto: antes los lotes del 01A se dibujaban en el pasto que en realidad es el 02 A, los del 02 A en el 02 B, y los del 02 B quedaban fuera del mapa. El NDVI por pasto también coincide, porque el repositorio ndvi-fazendas ya usa este mismo mapa.

## Novedades 4.15.12 (solo el app; el servidor sigue en 4.15.11)

- **Elegir el pasto en el mapa mientras el teléfono todavía busca los lotes:** antes, si se tocaba «Usar este pasto» antes de que llegaran los datos del ControlPasto, el trato decía «El ControlPasto no tiene un lote ahí» aunque lo tuviera. Ahora el mapa dice «⟳ Buscando los lotes del ControlPasto… Puede tocar «Usar este pasto»: el lote se completa solo cuando llegue», y el trato muestra el pasto con «⟳ Buscando los lotes del ControlPasto de este pasto…». Cuando llegan: si el pasto tiene un lote, se completa solo (lote, cabezas, peso medio y sacos); si tiene varios, aparece un botón por lote para elegir con un toque; si no tiene, lo dice. Lo que la persona ya escribió (cabezas, peso) no se pisa, y «Listo» antes de tiempo pide esperar unos segundos. Lo mismo en el formulario de registro («Elegir el pasto en el mapa»): el lote se completa solo al llegar.
- **Lotes del ControlPasto siempre al día en el teléfono:** las estancias de uso diario (todas, si la persona tiene hasta 4; si tiene más, la del app, la de la guía y la del trato) se actualizan solas cuando lo guardado tiene más de 30 minutos: al abrir el app, al volver a él, al recuperar la señal y cada 10 minutos con el app abierto. Así el trato, el mapa y la lista tienen los lotes al instante, sin esperar al servidor. Los datos de una estancia ocupan unos 16 kB.
- Un solo pedido al servidor por estancia a la vez: el mapa, la lista del trato y la actualización de fondo comparten el mismo (antes cada uno pedía de nuevo y el teléfono esperaba más).

## Novedades 4.15.11 (incluye todo lo de la 4.15.10)

- **Detalle del corral (Guía del confinamiento):** al tocar un corral aparece **«📈 Detalle del corral (curva de consumo)»**. Abre una pantalla propia, como el historial del pasto, con la ficha completa de cada lote del corral, la **curva de consumo grande** (% del peso vivo o kg MS/cab, con la curva esperada «prior», la «posterior», las franjas de la dieta y el mínimo de 1,8 % PV en la terminación) y el **consumo día por día** de los últimos 14 días (los días debajo del mínimo en rojo).
- **Si la foto no trae las curvas**, el detalle lo dice claramente: las curvas las arma el app de integración de la oficina (ypoti-integracao) y tiene que estar en la versión con «curva no app». Al actualizarlo, aparecen con la foto siguiente.
- **NDVI de la estancia entera + 2 km alrededor:** en la Guía de la estancia → NDVI, la imagen ya no se recorta a los pastos: se ve toda la estancia (caminos, montes, aguadas) y, cuando el repositorio ndvi-fazendas lo genera, una franja de **2 km alrededor** (Sentinel-2, 20 m). Sin pasto elegido, la ficha muestra el **NDVI medio de la estancia** (media de los pastos en la última imagen, mínimo y máximo, y cuántos pastos están debajo de 0,45).
- **Informes que quedaban «Generando…»:** la carga instantánea del ControlPasto tarda 1 a 2 minutos en responder y el servidor la pedía en medio de cada informe (análisis de mortandad, parte sanitaria, conclusión de la IA): con varios informes a la vez se pasaba de los 6 minutos del Apps Script y el teléfono lo reintentaba sin fin. Ahora la carga la lee sola el servidor cada 15 minutos (disparador refrescarCargaPasto, que se instala solo) y los informes usan la última leída; además el servidor ahora entiende el formato real de la respuesta (QtAnm, PVCab, UA y los animales del piquete sin lote), que antes venía «sin lotes reconocibles».
- En el teléfono: los informes se arman de a uno; las partes extra del informe de mortandad (IA, análisis, sanidad) se piden juntas y con 3 minutos de tope cada una (si una no llega, el informe sale sin esa parte); si el servidor no responde, se reintenta una sola vez y después queda en error con «Toque el informe para reintentar».
- **Protocolos nutricionales en el plan de suplementación:** todas las estancias ya traen tres protocolos, con la dosis en g por 100 kg de peso vivo por día: **Adensado** 30 a 50 g (cada 3 días si no llueve), **Proteico** 80 a 120 g (cada 3 días si no llueve) y **Balanceado Terneiro** 1.000 a 1.400 g (todos los días). En cada lote se elige el protocolo y los días se ponen solos; el cálculo de bolsas usa la dosis del medio y la pantalla, el «Hoy toca» del tratorista y el PDF del trato muestran los kg por día entre la dosis mínima y la máxima. Cada estancia puede editar las dosis, los días y los kg de la bolsa (vienen con 25 kg).
- **Lluvia:** cuenta como lluvia un día con **más de 15 mm y 70 % de probabilidad o más**. Los planes guardados con el valor anterior (5 mm / 60 %) pasan solos al nuevo.
- **WhatsApp más prolijo:** los avisos automáticos (cada registro, informes, solicitud de transferencia para Ronei) salen con un renglón por dato, emojis y negritas: título, estancia, quién, y debajo fecha/lote/piquete, los datos del registro, la observación y a quién se avisó. La solicitud de transferencia tiene su propio formato (categoría, origen y destino con código, guías, total en letras, naturaleza, fecha, quién solicita, observación y el enlace). La Meta exige modelos aprobados: en el editor de Apps Script ejecutar una vez **crearModelosNuevosWhatsApp** y luego **estadoModelosWhatsApp**; cuando todos están aprobados, el formato nuevo se activa solo (mientras tanto sale el de siempre).
- **Correo del app: app@ypoti.com.** Los registros (PDF y JSON), las decisiones de las solicitudes de transferencia y los avisos de usuario nuevo pendiente llegan a **app@ypoti.com**. Los teléfonos cambian solos al abrir el app y, mientras alguno no se actualice, el servidor igual manda a app@ypoti.com lo que llegue con el correo viejo. Un correo elegido a mano en Configuración se respeta. El correo con el enlace de aprobación sigue yendo a Ronei.
- **Mapas de pastos nuevos en la guía:** **La Esperanza** ahora tiene sus 138 pastos con nombre (Miolo B/C/D/E/F, Lomada, Tarumã, Estrella, Zanja Moroti, Esperanza, Jatayba, Invernadita, Mborevi, Tacurupita, Pysyry…; antes era un solo polígono de pastura), **Cerro Memby** sus 52 pastos y **Bella Vista** sus 89 pastos (el mapa vino con el nombre «Luna Blanca»). Con eso, la lotación, los lotes de cada pasto, el historial y el NDVI por pasto funcionan también en estas tres estancias.
- El servidor reconoce «24 A/C» como los pastos 24 A y 24 C del ControlPasto (Cerro Memby).
- El entorno de 2 km lo genera el repositorio **ndvi-fazendas** (archivo `ndvi/run.py` nuevo): una imagen por estancia, solo de la última pasada limpia del Sentinel-2, sin tocar la serie de 10 m, las obras ni la página del NDVI.
- **Plan de suplementación en masa:** cada lote tiene una casilla. Se marcan varios lotes (o «Marcar todos los que se ven», que respeta el buscador y el filtro) y se toca el suplemento en la barra de arriba (**Adensado · 3 d**, **Proteico · 3 d**, **Balanceado Terneiro · 1 d** o **Quitar suplemento**): todos quedan con ese protocolo y sus días. Después se marcan otros y se toca otro suplemento, y al final «Guardar el plan». Filtro arriba de la lista: **Todos / Sin suplemento / Con suplemento**.
- **Un lote repartido en varios potreros sale una sola vez** en el plan (cabezas sumadas, peso medio ponderado, potreros juntos «12a, 12b»); antes salía repetido y la cuenta de bolsas usaba solo uno de los potreros.
- **El plan abre al instante:** antes la pantalla quedaba vacía («Sem opções» en el suplemento) mientras el servidor traía el plan. Ahora muestra en seguida el último plan guardado en el teléfono («⟳ Mostrando el plan guardado en este teléfono · buscando la versión más nueva…») y se actualiza solo; la primera vez, dice «Cargando…» en vez de quedar vacía.
- **Lotes nuevos del ControlPasto sin suplemento:** al abrir el app, el capataz o la administración ven arriba **«⚠ Lotes del ControlPasto sin suplemento: Lusipar (3)»**; al tocarlo abre el plan con el filtro «Sin suplemento». El resumen del plan también lo dice. Además, el servidor revisa cada 15 minutos y manda un WhatsApp a la gente de la estancia (o a la administración si no hay nadie) cuando aparece un lote nuevo que no está en el plan, pidiendo cargar su suplemento. Solo cuenta para estancias que ya tienen plan; la primera pasada solo toma nota de los lotes que ya existen (no avisa por ellos).
- **Trato:** la lista de lotes del ControlPasto ya no dice «hace falta señal» mientras los está buscando (decía eso aunque hubiera wifi): ahora dice «⟳ Buscando los lotes…» y distingue sin señal, error del servidor y estancia sin lotes. Los suplementos del trato son los protocolos (Adensado = sal adensada, Proteico, Balanceado Terneiro) con su dosis y la bolsa.
- **Versión de computadora:** en la dirección vieja, el aviso «El app se mudó» ocupa todo el ancho arriba y los registros quedan al lado de los botones (antes empujaba la lista abajo y los registros salían angostos). Los botones de deslizar de cada registro aparecen al pasar el mouse.

## Novedades 4.15.9

- **Botones propios en el inicio:** debajo de «＋ Nuevo registro» quedan **🗺 Guía de la estancia**, **🐂 Guía del confinamiento** (usuarios de la Ypoti), **📑 Generar informes** (buscar animal, trazabilidad, sanidad y mortandad, consumo de suplemento) y **🤖 IA** (pedir informe o preguntar). El tratorista ve solo «🗺 Lotes activos (ControlPasto)».
- **Guía siempre a mano:** una vez por día, al entrar al app con señal, el celular baja solo los datos del ControlPasto de sus estancias, la última imagen NDVI de su estancia y la guía del confinamiento (Bovino.OS). Al abrir la guía se ve lo guardado al instante; si hay algo más nuevo se actualiza de fondo con un aviso discreto arriba («⟳ actualizando…»). El botón ⟳ actualiza en el momento. Sin señal abre igual.
- **Historial del pasto:** al tocar un pasto, «📈 Historial del pasto» muestra la lotación semana a semana del último año (UA/ha, con los colores de la lotación), las entradas y salidas de cada semana, indicadores (semanas ocupadas, lotación media cuando estuvo ocupado, descanso medio entre ocupaciones, última entrada y salida) y la lista de manejos del pasto (entradas, salidas, transferencias, cambios de piquete, pesajes), como en el app operacional.
- **NDVI en la guía:** opción «NDVI» arriba del mapa: la última imagen del app NDVI (Sentinel-2 / Landsat) pintada sobre los pastos con la misma escala, y el NDVI de cada pasto al tocarlo.
- **Lluvia en la guía:** los próximos 8 días de lluvia en la estancia (Open-Meteo), con los días de lluvia marcados.
- Servidor: pedido nuevo `pasto_historial` y el pronóstico en `mapa_pasto`.

## Novedades 4.15.8

- **Guía de la estancia con el stock real del ControlPasto:** las cabezas, lotes y potreros de hoy salen directo de la **carga instantánea** del ControlPasto (`ControlPastoService.LstFz_CargaInst`: estancia → pastos → piquetes → lotes), en vez de sumar los movimientos al último cierre (ese cálculo se desviaba cuando un movimiento faltaba o venía con otro lote, y era lo que la gente de la estancia veía mal). Lo mismo para el mapa de la estancia en el app (lotes por pasto al elegir lote y piquete) y para los lotes del plan de suplementación. Los movimientos del mes, la mortandad y la serie siguen saliendo del manejo.
- Si el ControlPasto no responde o no trae una estancia, esa estancia sigue con el cálculo anterior y la guía lo dice («stock: último cierre + movimientos» y un aviso arriba). El encabezado de cada sección dice de dónde salió el stock y a qué hora se leyó.
- **Trato según la lluvia:** el plan de suplementación tiene una sección nueva «3 · Lluvia». Con el pronóstico de los próximos 8 días en la estancia (Open-Meteo, en el centro del mapa de la estancia), si va a llover antes de los días del plan, el tratorista carga solo hasta el día de la lluvia (mínimo 1 día) y las bolsas se recalculan. Ej.: plan de 3 días y lluvia mañana → «para 1 día en vez de 3». Cuenta como lluvia un día con 5 mm o más y 60 % de probabilidad o más (la estancia lo cambia). Se ve en el plan (tira de 8 días con los días de lluvia en azul), en «📋 Hoy toca», en el formulario del trato, en el WhatsApp de la mañana y en el PDF del trato del día. Sin pronóstico, se carga para los días del plan.
- Para uso de la empresa, Open-Meteo pide el plan pago (API Standard): con la Propiedad del script `OPENMETEO_API_KEY` el servidor usa `customer-api.open-meteo.com`; sin ella usa el servidor gratuito (solo para pruebas).
- Servidor: la carga del día queda guardada 15 minutos. Para que la guía salga al instante, en el Apps Script ejecutar una vez **instalarCargaPasto** (la renueva cada 10 minutos). **verCargaInst** muestra cómo el servidor leyó la carga (cabezas por estancia y campos), para controlar contra la pantalla del ControlPasto.

## Novedades 4.15.7 (solo el servidor .gs)

- **Aviso de cada movimiento a toda la estancia, también a quien tiene TODAS:** cada registro mandado a la base avisa por WhatsApp a todas las personas de esa estancia y, desde ahora, también a los usuarios con TODAS las estancias y a los administradores (para el app son de todas las fazendas). El tratorista con TODAS sigue recibiendo solo lo suyo. Quien no cargó su WhatsApp en el app no recibe nada.
- **Solicitud de transferencia por WhatsApp a quien aprueba:** además del correo, Ronei (CONFIG.APROBADOR) recibe un WhatsApp con el resumen (categoría, origen → destino, animales) y el enlace para aprobar o rechazar. El número sale de su contacto en Envíos automáticos (mismo correo) o de la Propiedad `APROBADOR_WHATSAPP`.

## Novedades 4.15.6

- **Dirección nueva: https://ypoti.com/apps/manejo/** (índice de los apps: https://ypoti.com/apps/). El servidor del sitio copia solo cada versión que se sube a GitHub en menos de un minuto. En la dirección vieja (GitHub) el inicio muestra «📍 El app se mudó a ypoti.com/apps/manejo» con el botón **Abrir la nueva dirección**; si en ese celular queda algo sin enviar, primero pide esperar el envío. En la dirección nueva hay que agregar el ícono de nuevo y entrar con el código.
- **Varios apps en el mismo dominio:** al actualizarse, el app borra solo sus propias copias guardadas (antes borraba todas las del dominio, lo que habría vaciado la copia sin señal de Orden de compra y Maquinaria).
- **Seguridad (servidor .gs):** las claves viejas de 4 números (por estancia, maestra y de aprobación) salieron del código, que es público en GitHub, y ya no se aceptan. Todos entran con su código personal de 6 números. La computadora de la oficina usa el `CONFINAMIENTO_TOKEN` (también para la base de pasto y la importación SENACSA) o un código de administrador. El enlace de aprobación de traslados pide la **Propiedad del script `CLAVE_APROBACION`** (valor nuevo) o el código personal de un administrador, con teclado de hasta 8 números. `CLAVE_MAESTRA` y `CLAVES_ESTANCIA` quedan como Propiedades opcionales. La firma de las aprobaciones usa un secreto propio (`FIRMA_SECRETO`, se crea solo).

## Novedades 4.15.5

- **Las versiones nuevas llegan rápido.** Con el app abierto, mira cada 2 minutos si se subió una versión nueva (antes, cada 15) y también cada vez que se vuelve al app, se recupera la señal o se vuelve a la pantalla. En el inicio, en la pantalla del código o en la configuración se actualiza sola en segundos y avisa «App actualizado a la versión …».
- **En medio de un registro no se corta nada:** aparece arriba una barra verde «Versión nueva …: se instala al terminar este registro» con el botón **Actualizar ahora**, que guarda lo escrito como borrador y actualiza. Si no se toca, se instala sola al volver al inicio.
- **Con señal débil:** si la página tarda más de 6 s se abre la copia guardada, pero la descarga de la versión nueva sigue de fondo y queda guardada para la próxima vez (antes se cortaba y el celular podía quedar días en la versión vieja).
- **Sin bucles:** si al recargar el servidor todavía entrega la página vieja, el app espera (45 s, 2, 5 y 10 min) antes de volver a intentar.

## Novedades 4.15.4

- **El mismo camión dos veces:** se puede cargar la misma chapa en dos camiones del registro (el camión hizo dos viajes). Ya no bloquea con «Hay dos camiones con la misma chapa»; el segundo bloque dice «🔁 Mismo camión que arriba: 2º viaje de la chapa …».
- **Lectura de fotos por la IA cuando falla la conexión:** antes, si la foto no llegaba al servidor (señal débil) o el servidor respondía otra cosa, el app decía «La IA no pudo leer la chapa» aunque la IA nunca la hubiera visto. Ahora prueba hasta 3 veces (la última con la foto más chica, que pesa menos) y, si igual falla, dice el motivo: «La foto no llegó a la IA (señal débil…)», «La IA tardó demasiado» o «El servidor no respondió bien». La copia para la IA pesa un poco menos.
- Servidor: la API de la farmacia en Apps Script (POST con el token en el cuerpo; 4.15.3) y el aviso de cada registro a toda la estancia, con el autor y la lista de avisados (4.15.1 y 4.15.2).

## Novedades 4.15.2 (solo el servidor .gs)

- El aviso de cada registro le llega **también a quien lo cargó** (aunque sea de la administración), además de a todas las personas de la estancia.
- El texto del aviso termina con **«Avisados (N): …»**, la lista de las personas a las que se mandó (si no entra entera, «y N más»; el resumen se acorta para que la lista siempre entre).

## Novedades 4.15.1 (solo el servidor .gs)

- **Aviso a toda la estancia:** cada registro que se manda a la base (nuevo o editado; los borradores no) llega por WhatsApp, con el resumen y el PDF del registro, a **todas las personas de esa estancia**: los usuarios aprobados que tienen la estancia en su lista y su WhatsApp registrado, tratoristas incluidos. No le llega a quien lo cargó. Los números de Brasil lo reciben en portugués. La administración (todas las estancias) sigue recibiendo lo que diga «Aviso de cada novedad» en Envíos automáticos. Para apagarlo: propiedad del script `AVISO_ESTANCIA` = `no`.

## Novedades 4.15.0

- **Plan de suplementación** (🌾 en el inicio; lo ven el capataz y la administración, no el tratorista). Por estancia: los suplementos que hay, con su dosis (g por 100 kg de peso vivo por día) y los kg de la bolsa; y para cada lote del ControlPasto, el suplemento y cada cuántos días se carga el comedero. El lote se sigue por el ControlPasto: si cambia de pasto, el plan y el aviso dicen el pasto nuevo.
- **Tratorista:** en el Registro de trato aparece «📋 Hoy toca» con los pastos del día (y los atrasados). Al tocar uno se completan el lote, las cabezas, el peso, el suplemento, la dosis y los días; el app calcula los sacos. Si pone más o menos, dice para cuántos días alcanza y cuándo vuelve a tocar. **Cada mañana** (06:00, se cambia en el plan) le llega un **WhatsApp** con todos los pastos que tocan ese día y un PDF con la lista.
- **Informe «Consumo de suplemento»** (Generar informes): por lote (kg, bolsas, g por cabeza por día y g/100 kg reales al lado de lo planeado), por suplemento, por bolsa y cada trato. PDF y Excel.
- **Pegar fotos:** en todos los lugares de foto se puede pegar una foto copiada: en la computadora con Ctrl+V (va al lugar de foto que se tocó último) y en el celular con «📋 Pegar foto copiada».
- **Lectura de fotos por la IA:** la IA recibe la foto sin girar (antes las fotos apaisadas le llegaban de costado) y en mejor calidad; si el modelo rápido no lee, prueba con el más capaz. El botón: lee los dígitos aunque no se vea la palabra SIAP o falten los primeros, y el app completa el número con los brincos activos de la estancia. La chapa: busca la placa y no confunde el número pintado en el camión.
- **Precinto solo en el traslado entre estancias de la empresa** (sale de una recría nuestra y entra en otra). Entradas y salidas preguntan de dónde vienen / a dónde van (se completa sola con la COTA); en compras, ventas y faena solo la chapa y, opcional, la foto del camión.
- **Guías (COTA):** primero el QR; si no se lee, la IA saca los datos de esa misma foto de la COTA (sin pedir otra); si tampoco, a mano. La COTA resuelta queda como una tarjeta chica de una línea (✅ QR, 🤖 IA, ✍️ a mano): con 10 camiones y 10 guías no se confunden.
- **Entrada pasto** sin lote ni pasto.
- **Pérdida de botón:** se escribe el número del botón nuevo y el app sabe que es el mismo animal (el botón nuevo sigue con toda la historia; buscar el número viejo avisa por cuál se cambió). La foto es opcional.
- **Informe de trazabilidad:** stock inicial y final del ControlPasto, con entradas, salidas y muertes del ControlPasto al lado de las de los registros del app, y lo que no cierra.
- **Escore de heces también en la RIP:** dieta «RIP» con el piquete como en el Bovino.OS (ej.: PC01A).
- La curva de consumo de la guía del confinamiento ya funciona con los datos del ypoti-integracao (paquete 2026-11-20a).

## Novedades 4.14.0

- **Diseño para computadora y tablet grande.** En pantallas de 900 px o más el app se arma solo en dos columnas: a la izquierda las acciones (Nuevo registro, Informes…), a la derecha la lista de registros. Las opciones de cada registro (Editar, PDF, Borrar…) aparecen al pasar el mouse, sin deslizar. Los formularios se centran y las fichas de registro se ven en 3 o 4 columnas. En los mapas (guía de la estancia, guía del confinamiento) el mapa ocupa la pantalla y la ficha va en una columna a la derecha. En ⚙ Configuración › **Pantalla** se elige Automático, Siempre como en el celular o Siempre como en la computadora.
- **Buscar un animal** ya no se queda en «Buscando…»: el servidor lee solo la columna necesaria, el app muestra los segundos que lleva, corta a los 3 minutos con «↻ Intentar de nuevo» y dice cuánto tardó el servidor.
- **Animal muerto en la base:** al escribir el brinco de un animal que figura muerto (en cualquier registro), aparece un aviso con la fecha y la causa, y se elige **Corregir el número**, **Seguir igual** (queda anotado en el registro) o **Cancelar el registro**.
- **Última medicación:** en la aplicación de medicamento, al escribir el brinco se ve la última medicación de ese animal (cuándo, qué, cuánto y quién). En rojo si fue hace 7 días o menos.
- **Stock de la farmacia:** al elegir el medicamento se ve cuánto hay en la farmacia de la estancia, para cuántos días alcanza, cuánto usa esta aplicación y cuánto queda, el lote que vence primero y si hay pedido en camino. Necesita la API del app de la farmacia (pedido en `pedido_api_farmacia.md`) y las propiedades del script `FARMACIA_API_URL` y `FARMACIA_API_TOKEN`. Sin ellas no se muestra nada.
- **Informe de sanidad y mortandad:** el informe sanitario y el de mortandad son ahora uno solo, en el app (PDF con las dos partes y el Excel) y en los envíos automáticos.
- **Informe de trazabilidad:** cada registro tiene un ícono con el enlace al PDF en el Drive.
- **Guía del confinamiento:** la ficha de cada lote muestra la **curva de consumo** (en % del peso vivo o kg MS/cab), con las franjas de la dieta, el mínimo de 1,8 % PV en terminación (días debajo en rojo) y las curvas esperada y posterior, como en el ypoti-integracao. Llega cuando el app de integración mande los campos nuevos (`pedido_app_integracao_curva_consumo.md`). Además, el mapa se vuelve a encuadrar cuando llegan los datos.
- **WhatsApp de cada usuario:** se pide al pedir el código y, para los usuarios que ya existen, la primera vez que abren el app (se cambia en ⚙ Configuración). Cada usuario puede programar **sus propios informes por WhatsApp** (📬 Mis informes por WhatsApp), solo de sus estancias.
- **Envíos automáticos:** la pantalla muestra «Cargando los envíos programados…» con los segundos, y mientras tanto muestra lo último guardado.

## Novedades 4.13.4

- **Envíos automáticos:** la pantalla ya no se traba con «undefined is not an object (evaluating 'E.whatsapp.token')». Si el servidor responde sin el estado del WhatsApp o sin la lista de envíos, el app lo dice con claridad (y muestra qué llegó), en vez de cortar.
- El servidor informa su versión en `ping` y en el estado de los envíos (`servidor: v4.13.4`).
- **Informe automático de mortandad completo** (también el de todas las estancias): proyección de 12 meses en los indicadores (con el color de la meta), gráfico de la mortandad mes a mes del ControlPasto con los colores de la meta, gráfico de estacionalidad, muertes por raza, animales muertos que habían recibido medicación y **mapa satelital por estancia** con cada muerte numerada como en la lista (columna «Mapa»): rojo evitable, naranja inevitable, violeta evitable con 60 días o menos desde la llegada. El mapa usa el servicio Maps de Apps Script: la primera vez puede pedir autorización (ejecutar cualquier función a mano en el editor).
- **Archivos de báscula:** las líneas de título antes de los encabezados (ej.: «PESAJE DE LLEGADA - CAMION 1») ya no hacen perder la columna del peso; y si el peso promedio no tiene sentido (más de 1.500 kg o menos de 15 kg) el app avisa (báscula que guardó el peso sin la coma).

## Novedades 4.13.3

- **Máquinas del diesel con buscador.** La máquina ya no se elige en una lista cerrada: se escribe parte del nombre, el número interno o la norma de reparto (por ejemplo «hilux 2023», «6135», «pala», «6.10») y la lista se va filtrando; se toca la máquina para elegirla. Vienen en el app las **182 máquinas de Logística** (normas de reparto del SAP, lista del 19/11/2026), así funciona sin señal. Arriba salen las del SAP de esa estancia y las que tienen la estancia en el nombre (YPOTI, LUSIPAR, STA CLARA…). Si no está, la última opción es **➕ Otra máquina: «lo escrito»**.
- En ⚙ Parámetros › Máquinas hay una opción **Todas las estancias** para sumar máquinas que valen en todas (hoja `maquinas`, estancia `*`).
- Se corrigió el selector «Carga a máquina / Entrada al tanque», que se veía aplastado arriba del formulario.

## Novedades 4.13.2

- **Diesel: entrada al tanque.** El módulo ⛽ Diesel tiene ahora dos opciones arriba: **Carga a máquina** (como antes: máquina y fotos del reloj) y **Entrada al tanque** (cuando llega el camión cisterna). En la entrada se saca la foto de la **nota de remisión o de la factura**; con señal, la IA lee el tipo de documento, el número, el proveedor, la fecha y los litros, y los deja escritos para revisar. Sin señal se escriben a mano. Obligatorios: foto, tipo, número y litros (hasta 60.000 L). En la hoja `diesel`: columnas `movimiento`, `documento_*`, `proveedor`, `tanque`, `url_foto_documento`; si el mismo documento del mismo proveedor ya estaba cargado, `documento_repetido` dice cuál.
- **Meta de mortandad: 1,10 % a 1,30 % al año.** En el informe de mortandad (PDF del app y envío automático) y en el informe sanitario: **rojo** arriba de 1,30 %, **verde** debajo de 1,10 %, **ámbar** dentro de la meta. La proyección de 12 meses y los últimos 12 meses del ControlPasto van en color; la meta del período es proporcional a los días (0,09 % a 0,11 % por mes); el gráfico mensual tiene las dos líneas de la meta.

## Novedades 4.13.1 (solo el servidor .gs)

Pedido del app de compras (19/11/2026), para que el cierre de la compra tenga la quiebre aunque el gado se pese otro día:

- **Peso de llegada desde un pesaje posterior.** Cuando la entrada vinculada a una orden no tiene peso (solo bastón en la llegada), el servidor busca la primera pesada posterior de esos mismos IDE en un pesaje simple o de auditoría, hasta 15 días después de la llegada, y pone el peso medio en `llegadas`. Columnas nuevas en `llegadas` (y en `compras_vinculos`): `peso_llegada_fuente` (balanza_llegada o pesaje_posterior), `fecha_pesaje_llegada`, `registros_pesaje` (ids de los registros de pesaje usados, separados por coma) y `cabezas_pesadas`. Con peso posterior `quiebre_pct` queda vacío: la recuperación de peso la descuenta el app de compras con los pesos individuales de `ids_individuales`. Se recalcula hasta 30 días después de la llegada (por si el pesaje se carga tarde). En BD COMPRAS, W se llena con ese peso solo si está vacío.
- **Raza vista en la llegada.** Columnas `raza` (Zebu, Híbrido o Mezclado) y `raza_fuente` en `llegadas`: la que elige el capataz en la entrada pasto (Cebú → Zebu, Híbrido, Mixto → Mezclado); en entrada RIP y descarga de camión, la del archivo de la báscula si trae raza (80 % o más de una clase; si no, Mezclado).
- Las columnas que lee el app de compras no cambian de nombre.

## Novedades 4.13.0

- **Integración con el app de compras de ganado** (Orden de compra de ganado):
  - al cargar una entrada (entrada pasto, entrada RIP, descarga de camión), la revisión muestra la orden de compra de ese camión: proveedor, intermediario, cabezas compradas contra contadas y peso de compra contra peso de llegada (quiebre). Se encuentra por el número de COTA o de guía; si no, como «probable» por destino, propietario de la COTA y fecha. Se puede elegir otra o marcar «No es esta compra»; el registro guarda la orden (datos.compra);
  - cada 15 minutos el servidor lleva la llegada al app de compras: hoja `llegadas` en su base (cabezas, quiebre, muertes en los primeros 60 días) y, en COMPRAS DE DESMAMANTES › BD COMPRAS, la fecha de llegada (K) y el peso promedio de báscula (W), solo si están vacíos. Aquí queda la hoja `compras_vinculos`. Pausar: `COMPRAS_APAGADO = si`.
- **Muertes en los primeros 60 días desde la llegada**: en el informe de mortandad el animal va circulado (en la lista y en el mapa) con el **proveedor** y el **intermediario**; el resumen las cuenta por proveedor y por intermediario y avisa cuando hay más de una del mismo. **No cuentan las inevitables** (rayo, víbora, enroscado en el alambrado…) ni abigeo / faena interna. Proveedor e intermediario: de la orden de compra vinculada; si no hay, del libro de animales, de la planilla de la balanza (columna comisionista) o del SENACSA (vendedor). El informe automático de mortandad trae las dos tablas.
- `pedido_app_compras_llegadas.md`: qué escribe el app de manejo en la base del app de compras y qué conviene mostrar allá.

## Novedades 4.12.1

- Informe de mortandad: los gráficos de barras van en dos columnas (índice estacional | mortandad mensual; por causa | por raza), así el informe ocupa menos páginas.
- El animal que murió después de recibir medicamento se destaca solo en «Ocurrencias» (fondo rojo, con fecha, producto, dosis, enfermedad, quién lo aplicó, días hasta la muerte y la foto del registro de medicamento); ya no hay sección aparte arriba.
- El mapa de la estancia empieza en página nueva cuando no entra entero.

## Novedades 4.12.0

- **Usuario tratorista** (columna `rol` = `tratorista` en la hoja usuarios): en el inicio ve solo 🌾 Registro de trato, ⛽ Carga de diesel y 🗺 Lotes activos (la guía de la estancia con los lotes del ControlPasto). El servidor no le acepta otros registros. Los usuarios normales y los administradores tienen además los dos módulos entre los tipos de registro.
- **🌾 Registro de trato**: el lote se elige en el mapa (o en la lista de lotes activos); con las cabezas y el peso medio del ControlPasto el app calcula los sacos: cabezas × peso medio × gramos por 100 kg de PV ÷ 100 000 ÷ kg por saco, redondeado hacia arriba (por defecto 100 g/100 kg y saco de 25 kg). Los sacos vienen ya cargados y se pueden cambiar con − / +. Toque ✓ Listo y sale solo a la base (hoja `tratos`, con su PDF).
- **⛽ Carga de diesel**: máquina de la lista de la estancia (llega del SAP por el app de integración, o se agrega a mano) u "otra"; foto del reloj del surtidor antes y después; la IA lee los números y el app calcula los litros. Sin señal, se escriben los números a mano y sale después. Hoja `diesel`, con las dos fotos en Drive.
- **⚙ Parámetros** (nueva pestaña de 📬 Envíos automáticos, solo administración): productos del trato (g por 100 kg de PV y kg por saco), máquinas por estancia y clasificación de las causas de muerte (evitable, inevitable, sin determinar, no es muerte).
- **Informe de mortandad por intervalo de fechas** (atajos: mes pasado, este mes, 30 días, 90 días, este año). Nuevo:
  - stock medio del período (ControlPasto, día a día), % de mortandad del período y proyección a 12 meses **con estacionalidad** (índice por mes del año calculado con el historial de muertes del ControlPasto de todas las estancias, ajustado a la estancia cuando tiene historia suficiente) y sin ella; referencia: real de los últimos 12 meses y meta de 1,20 % al año;
  - gráficos: índice estacional, mortandad mensual de la estancia, evitables / inevitables (barra apilada), causas coloreadas por grupo y muertes por raza;
  - **animales que murieron después de recibir medicamento**: sección propia (fecha, producto, dosis, enfermedad, quién, días hasta la muerte y la foto) y la ocurrencia destacada en rojo;
  - abigeo y faena interna no cuentan como muerte en el %.
- **Al cargar una mortalidad**, si el animal había sido medicado, el app lo avisa debajo del botón (con la foto del registro de medicamento), siempre que haya señal.
- **Archivo de la balanza → IA (en el servidor)**: el archivo entero va con el registro; el servidor lo ordena después (disparador de 15 minutos): cada columna a un campo estándar (raza, sexo, categoría, proveedor, guías, potrero anterior, sanidad, precio…), valores de raza, sexo y categoría a una lista estándar, números, fechas e IDE normalizados. Resultado en la hoja `balanza_datos`; completa raza, sexo y categoría vacíos en `ids_individuales`. Las columnas y valores ya vistos quedan en `balanza_columnas` y `balanza_diccionario` (se pueden corregir a mano) y no se le vuelven a preguntar a la IA.
- **Informe automático de mortandad**: también trae evitables / inevitables y la proyección anual.
- **Avisos de cada novedad**: nueva opción "🚜 Trato y diesel" (apagada en los avisos que ya existían, para no mandar un WhatsApp por cada trato).
- **App de integración**: `pedido_app_integracao_maquinas_sap.md` explica cómo mandar la lista de máquinas del SAP (`{tipo:'maquinas_base', token, maquinas}`).

## Novedades 4.11.0

- **📬 Envíos automáticos** (nuevo botón en el inicio, solo para administradores con todas las estancias). Tres pestañas:
  - **Contactos**: nombre, cargo, WhatsApp (con el código del país; un 09… de Paraguay se convierte solo en 5959…), correo, idioma del WhatsApp (español o portugués) y activo/inactivo.
  - **Envíos**: cada envío dice qué informe va, de qué estancias, cada cuánto, a qué hora, para quién y por dónde (WhatsApp, correo o los dos). Se puede editar, pausar, ver la vista previa en PDF y mandar en el momento.
  - **Historial**: los informes que salieron, con el período, los destinatarios, el resultado del WhatsApp y el enlace al PDF en el Drive.
- **Informes que el servidor arma y manda solo** (PDF + correo con el informe en el cuerpo):
  - Informe de mortandad: muertes por estancia y por causa, % sobre el rodeo del ControlPasto contra la meta (0,10 % al mes, proporcional al período), potreros con casos repetidos y cada ocurrencia con enlace al PDF, al mapa y a las fotos.
  - Resumen de manejo: registros por estancia y tipo, entradas y salidas (cabezas, peso, origen y destino), pesajes, inconformidades y borradores abiertos.
  - Informe sanitario: aplicaciones y animales tratados por enfermedad y medicamento; morbilidad y mortalidad por estancia contra la meta.
  - Stock y lotación: cabezas, lotes y UA/ha por estancia (hoy y media de 12 meses), movimientos del mes y del mes anterior, mortalidad de 12 meses y activos en el SENACSA.
  - Confinamiento (Ypoti): cabezas por dueño y por fase, faenas de los próximos 15 días, lotes con la fecha de faena vencida y lotes con riesgo.
  - Pendientes e inconformidades: borradores sin terminar, registros que siguen solo en el teléfono e inconformidades del período.
  - Análisis de la IA: informe gerencial de todas las estancias elegidas (un solo pedido a la IA).
- **Alcance**: todas las estancias o las que se elijan; con varias, un solo PDF (con el detalle por estancia) o un PDF por estancia (en "todas", solo las que tienen datos).
- **Frecuencia**: diaria, semanal (día de la semana), quincenal (días 1 y 16) o mensual (día 1 a 28 o el último), a la hora elegida (hora de Paraguay). **Período**: automático (el día anterior, los 7 días anteriores, la quincena o el mes anterior), acumulado del mes, acumulado del año o últimos 30 días. Stock y confinamiento son una foto del día.
- **Aviso de cada novedad** (en el momento) reemplaza a la lista fija de la 4.10: cada envío de este tipo dice qué estancias, qué novedades (registros guardados, informes PDF del app, importación del SENACSA), quién y por dónde. La primera vez se carga solo con la lista que había (Lucas, Santiago, Ronei y Rodrigo todo; Paulinho solo la Ypoti), así que nada cambia hasta que se edite.
- **Servidor**: nuevo `envios.gs`; hojas `envios_contactos`, `envios_programados` y `envios_historial`. El disparador `procesarEnviosProgramados` (cada 15 minutos) se instala solo al guardar el primer envío; si no se puede, ejecutar `instalarEnviosProgramados`. La cola de WhatsApp ahora lleva los destinatarios de cada aviso (columnas `para` y `correos`) y también manda los correos. El disparador de cada minuto ya no abre la planilla cuando no hay nada nuevo (ahorra la cuota diaria de disparadores).

## Novedades 4.10.0

- **Avisos por WhatsApp** desde el número institucional de la Ypoti (+595 976 218401). Avisa de tres cosas:
  - cada registro guardado en la base, nuevo o editado, con el PDF del registro adjunto (los borradores no avisan);
  - cada informe en PDF que se genera en un teléfono, con el PDF adjunto: trazabilidad, mortandad, sanitario, guía de la estancia, guía del confinamiento e informe de la IA;
  - cada importación del historial del SENACSA, con el resumen.
- **Quién recibe**:
  - Lucas, Santiago, Ronei y Rodrigo reciben todo.
  - Paulinho recibe solo lo de la Ypoti (registros e informes de la Ypoti y la guía del confinamiento).
  - Lucas y Ronei lo reciben en portugués; Santiago y Rodrigo, en español.
  - La lista se cambia sin tocar el código: propiedad `WHATSAPP_DESTINOS` del Apps Script.
- **Cómo sale**:
  - El app nunca espera al WhatsApp: el aviso entra en la hoja `whatsapp_cola`.
  - Un disparador de cada minuto lo manda con los modelos aprobados `manejo_aviso` (texto) y `manejo_aviso_pdf` (con el documento).
  - Reintenta solo los errores pasajeros, durante 48 horas como máximo, y nunca manda dos veces a la misma persona.
  - El teléfono manda solo los informes generados desde que tiene esta versión. Sin señal, los manda cuando vuelve la conexión.
- **Servidor (.gs)**, nuevo archivo `whatsapp.gs`. Una sola vez, en el editor:
  1. Propiedad del script `WHATSAPP_TOKEN` (la pega Lucas).
  2. Ejecutar `crearModelosWhatsApp`.
  3. Esperar con `estadoModelosWhatsApp` a que los modelos queden APPROVED.
  4. Ejecutar `probarWhatsApp` (manda solo a Lucas).
  5. Ejecutar `instalarAvisosWhatsApp` (crea el disparador).
  - Para pausar los envíos: `WHATSAPP_APAGADO = si`.

## Novedades 4.9.1

- **Historial del SENACSA de todas las estancias** (planillas del 09/11/2026: Ypoti, Ypoti 2 / Oro Verde, Lusipar, Santa Clara, Santa Maria, Ybypora, Bella Vista y La Esperanza — 127.533 eventos de 42.939 animales). Cada planilla trae los animales cuyo último establecimiento es esa estancia, con toda su historia (dónde se identificaron y por dónde pasaron); un mismo animal no aparece en dos planillas.
- **Importación de varias planillas a la vez, o directamente el .zip** que manda el SENACSA (Informes › Buscar un animal › Importar). Se manda en tandas de 4.000 filas (unas 32 tandas para todo; el último paso arma el resumen de cada animal).
- Nuevo tipo de evento del SENACSA **Reidentificación** (botón aplicado de nuevo; 20 animales en Bella Vista): cuenta como ubicación y aparece en la historia del animal.
- Servidor más liviano con 43 mil animales: la lista de brincos y la búsqueda leen solo las columnas que usan, y el chequeo de un brinco lee solo su fila.

## Novedades 4.9.0

- **🔎 Buscar un animal** (Informes, para todos los usuarios): se escribe el brinco — los 15 dígitos, la serie y el número SIAP ("SIAP 00015 6338") o los últimos números (si hay varios, se elige de una lista) — y aparece toda la historia del animal: situación según el SENACSA (activo en tal estancia desde tal fecha, faenado en tal frigorífico, dado de baja, en un establecimiento de terceros), dónde se identificó y de quién era, cuándo y de quién se compró, el **mapa "Por dónde pasó"** (estancias de la Rural en su lugar; establecimientos de terceros en el centro del departamento, con línea de puntos, porque el SENACSA no da sus coordenadas; puestos de control de Pozo Colorado, Concepción y Villa Florida), los **pesajes** del app con la ganancia diaria entre uno y otro, y la **historia completa** mezclando los eventos del SENACSA y los registros del app (pesajes, mortalidad, medicamentos, movimientos), cada uno marcado con su fuente. Avisa si el app y el SENACSA no coinciden en la estancia. Sin señal se ven los últimos 30 animales buscados en ese teléfono.
- **Importar la planilla del SENACSA** (solo administradores con todas las estancias, dentro de "Buscar un animal"): el .xls de historial de DIs que entrega el SENACSA, tal cual (el app lee el formato de Excel 97-2003). Se puede importar todas las veces que haga falta: lo que ya estaba no se repite. Primera planilla: Estancia Santa Maria (0101190045), 2217 eventos de 767 animales.
- **Chequeo de los brincos con el SENACSA al cargar un registro**: si el animal, en la fecha del registro, estaba según el SENACSA en otra estancia o en un establecimiento de terceros, o ya había sido faenado o dado de baja, aparece en el campo del brinco ("⚠ Según el SENACSA el 09/11/2026 estaba en Santa Maria…") y como **inconformidad** que hay que justificar para guardar. Vale para mortalidad, pérdida de botón, medicamento, pesajes y salidas; en las entradas (que vienen de otra estancia) solo se controla faena y baja. Tolera 30 días por el atraso de las COTAs. Los animales que no están en el historial importado no se controlan.
- **Ayuda de brincos**: los animales que el SENACSA ubica activos en una estancia se suman a la lista de brincos sugeridos de esa estancia.
- **Servidor (.gs):** nuevo archivo `senacsa.gs` (pedidos `senacsa_importar`, `buscar_animal`, `animal_situacion`) y hojas `senacsa_eventos` y `senacsa_animales` (ver Base_de_datos_trazabilidad.md). Publicar en la misma implementación (Nueva versión).

## Novedades 4.8.0

- **Nuevo informe "🐂 Guía del confinamiento" (solo usuarios de la Ypoti).** En Informes aparece solo para quien tiene permiso para la Ypoti. Abre un mapa **solo de los corrales** (sin pastos), pintado por el criterio elegido (empieza por la fase de la dieta), con la leyenda, el resumen (cabezas, lotes, corrales ocupados), la lista "Para mirar hoy / esta semana" de las señales del Consultor y, al tocar un corral, la ficha de cada lote. El botón **📄 PDF** arma la guía: resumen, mapa pintado, resumen por línea, "para mirar", todos los lotes de los corrales (la celda del corral con el color del criterio) y, aparte, los lotes del Bovino.OS que están en potreros. Sin señal se arma con la última foto guardada en el teléfono.
- **La guía de la estancia (pastura) vuelve a ser solo de pastos:** no mezcla los corrales ni los lotes del Bovino.OS.
- **De cuándo es la foto:** "foto de las 17:16 (hace 20 min)"; si pasan más de 3 horas sin foto nueva, avisa que el app de integración de la oficina (con la VPN del Bovino.OS) no está mandando.
- **Servidor (.gs):** cada foto que llega también se escribe en la planilla del app: pestaña `confinamiento` (la foto de ahora, un lote por renglón) y `confinamiento_envios` (un renglón por envío, para ver que llegan cada hora). El app de integración manda la foto cada hora: ver `pedido_app_integracao_confinamento.md`.

## Novedades 4.7.1 (solo el servidor .gs)

- **Los datos del ControlPasto vuelven a contar.** Desde octubre la API devuelve la operación como **código** (1 entrada, 2 salida, 3 muerte, 4 transferencia, 5 cambio de piquete, 6 pesaje, 8 previsión) y no como texto. El servidor guardaba "3", "4"… y no los contaba: las estancias quedaron sin entradas, salidas, muertes ni transferencias desde el último IAS41. Ahora se traducen los códigos, también en los movimientos ya guardados (no hace falta releer).
- **Nuevo `verApiControlPasto()`** (Ejecutar en el editor): muestra los campos crudos que manda la API y un ejemplo por código, para revisar el piquete y el peso, que en los movimientos nuevos vienen vacíos.

## Novedades 4.7.0

- **El "Mapa de la estancia" de la Ypoti muestra el confinamiento (Bovino.OS).** Arriba del mapa aparecen el botón **🐂 Confinamiento** (lleva a los corrales) y un selector para pintar los corrales con los mismos criterios de "Currais e lotes" del app de escritorio: dueño (boitel × propio), fase de la dieta, cabezas por corral, fecha prevista de faena, señales del Consultor, consumo en % del peso vivo, consumo de MS, lectura de comedero, entrega × previsión, peso estimado y días de comedero (mismos colores y leyenda). Al tocar un corral se ve la ficha de cada lote: cabezas (entradas y muertes), dueño, categoría y genética, dieta y fase, días de comedero, consumo de MS y % del peso vivo, peso estimado y de salida, faena prevista, lectura de comedero y los motivos del Consultor. Los lotes del Bovino.OS que están en pastos de la Ypoti pintan esos pastos y aparecen al tocarlos. Abajo: total de cabezas, lotes y corrales ocupados, y de cuándo es la foto (con aviso si tiene 2 días o más). Sin señal se ve la última foto guardada en el teléfono.
- **De dónde salen los datos:** la API del Bovino.OS solo responde en la red de la Ypoti, así que el app de escritorio **ypoti-integracao** manda una foto de los lotes activos al servidor del app (`ferramentas/enviar_confinamento_app.py --enviar`, o solo cada 2 horas desde el segundo plano si existe la variable `REGISTRO_MANEJO_TOKEN_CONF`). Solo la ven los usuarios con permiso para la Ypoti.
- **Servidor (.gs):** nuevo archivo `confinamiento.gs` incluido en `servidor_apps_script.gs` (pedidos `confinamiento_base` y `mapa_confinamiento`). Crear en Propiedades del script `CONFINAMIENTO_TOKEN` (16 caracteres o más; el mismo valor va en la variable de Windows `REGISTRO_MANEJO_TOKEN_CONF` del PC de la Ypoti). Publicar en la misma implementación (Nueva versión).
- **Informe de mortandad, mapa más limpio (retroactivo, sirve para los informes de octubre):** en las estancias **sin mapa en el app** (Bella Vista, Cerro Memby…), un punto a más de 15 km de la mediana de las demás muertes del mes no se dibuja (se avisa en la lista); las muertes con el **mismo punto** (a menos de 50 m: registradas desde la sede con "Ubicación del teléfono") van como un solo marcador **×N** con una nota; y si la estancia no tiene mapa y todas las muertes tienen el mismo punto, no se dibuja el mapa y se explica por qué.

## Novedades 4.6.5

- **Los informes ya no dejan afuera el último día del período.** La planilla devuelve la fecha del evento como fecha (Date); el servidor la pasaba a texto con la hora ("2026-10-31T00:00:00") y la comparaba con el fin del período ("2026-10-31"): como texto, la primera es "mayor", y todo lo del último día quedaba afuera. Caso real: el informe de mortandad de Lusipar de octubre de 2026 salió con 29 muertes y faltaba la del 31/10 (brinco 05864 7416). Afectaba la consulta de los informes de **mortandad** y de **trazabilidad** (PDF y CSV de brincos) de todas las estancias; el informe de la IA y el sanitario ya comparaban solo la fecha. Ahora se compara solo la fecha.
- **Servidor (.gs):** publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión) y volver a generar los informes de octubre que se hayan sacado antes.

## Novedades 4.6.4

- **Informe de mortandad liviano para el teléfono.** En Lusipar, octubre de 2026 (29 muertes, 58 fotos), el servidor mandaba todas las fotos enteras en una sola respuesta de unos 20 MB: en la computadora el informe salía en minuto y medio, pero en el teléfono, con la señal del campo, quedaba en "Generando…". Ahora el servidor manda **miniaturas de Drive de 480 px** (unos 40 KB cada una, pedidas de a 20 en paralelo) y **solo las fotos del mes del informe** (las muertes del mes anterior se usan solo para contar). La respuesta baja a unos 3 MB y el PDF también sale más liviano. Si Drive no entrega la miniatura de alguna foto, esa va entera, como antes.
- **Ubicación de la muerte, controlada al elegir el punto.** El app compara el punto con el mapa de la estancia del registro:
  1. **dentro de la estancia:** todo bien;
  2. **fuera pero cerca** (hasta 3 km del límite): todo bien, con una nota;
  3. **lejos y dentro de otra estancia:** avisa "el punto cae dentro de …" y ofrece **Cambiar la estancia** (si la persona tiene permiso para esa estancia);
  4. **lejos de todas las estancias:** aviso en el momento y, al continuar, una **inconformidad obligatoria**: se puede guardar, pero hay que explicar por qué el punto quedó ahí (por ejemplo, murió en un traslado). La explicación queda en la base (`justificaciones`).
  En los casos 3 y 4 el punto **no se dibuja en el mapa del informe de mortandad** (deformaba el mapa: el caso de Lusipar, octubre de 2026); la muerte sigue en la lista, con "ATENCIÓN: a … km de la estancia". El control se hace al armar el informe, así vale también para las muertes ya cargadas. El registro guarda `ubic_chequeo` (estado, km, otra estancia).
- **Servidor (.gs):** cambia la consulta del informe (`fotos_desde`, `fotos_px`). Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión). Con el app nuevo y el servidor viejo, el informe sale igual que antes (pesado).

## Novedades 4.6.3

- **Un registro que ya está en la base no queda "En cola".** Caso de Lusipar (mortalidad del 31/10/2026, versión 2): el servidor la guardó a las 11:09, con PDF, JSON y fotos, pero el teléfono la seguía mostrando "En cola". Ahora, en cada sincronización, el app compara con la lista de la base: si la base ya tiene esa versión (o una mayor), el registro pasa solo a "En la base" y el historial dice "confirmado al sincronizar".
- **El correo ya no tumba el envío.** El servidor manda el correo al final, cuando el registro, el PDF y las fotos ya están guardados; si el correo fallaba (por ejemplo, por la cuota diaria de correos de Google), respondía con error y el teléfono creía que el registro no había llegado. Ahora responde "guardado" con un aviso, y la falla del correo queda anotada en la hoja `log`.
- **La cola nunca se traba.** Todo pedido al servidor tiene límite de tiempo (si la señal se corta a mitad, el pedido se da por fallido y se reintenta), y si el teléfono no puede guardar (por ejemplo, sin espacio libre) el app lo dice en vez de quedarse esperando.
- **El error queda a la vista.** En la pantalla del registro, debajo de "En cola", aparece "Último intento de envío (hora): motivo", para que quien está en el campo pueda mandar una captura.
- **PDF:** si no se puede generar, la pantalla lo dice con un botón "↻ Intentar de nuevo" (antes podía quedar en "Generando PDF…"); desde la lista, si el teléfono no deja abrir el PDF, avisa que quedó en Descargas.
- **Servidor (.gs):** cambia el envío del correo. Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión).

## Novedades 4.6.2

- **Informe de mortandad: ya no se pierden fotos.** El servidor descartaba sin aviso toda foto de más de 400 KB al armar el informe mensual; las fotos del animal en el pasto, con mucho detalle, pasan de ese tamaño (caso de Ybypora, 17/10/2026: 420 KB), y esa muerte salía solo con la foto del botón. Ahora entra hasta 2,5 MB por foto (30 MB por informe), y el app achica cada foto a 800 px antes de ponerla en el PDF, así el archivo sale más liviano que antes.
- Cada muerte tiene siempre dos lugares, en el mismo orden: **foto del animal** y **foto del botón**. Si una no se puede incluir, en su lugar va un recuadro que dice por qué ("no se cargó", "archivo muy pesado", "no se pudo leer en Drive"…), en vez de desaparecer.
- **Servidor (.gs):** cambia la consulta del informe (`con_fotos`). Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión). Con el app nuevo y el servidor viejo, la foto pesada sigue sin llegar, pero el PDF ya muestra el recuadro.

## Novedades 4.6.1

- **↩ Informar otra … después de guardar.** En la pantalla del registro guardado aparece arriba de todo, a la vista sin bajar, el botón **"↩ Informar otra aplicación de medicamento"** ("otra entrada pasto", "otra mortalidad", "otro nacimiento", etc., según el tipo). Lleva directo al paso 2 de un registro nuevo del **mismo tipo y la misma estancia**, con la fecha de hoy, sin volver al inicio ni elegir de nuevo; en medicamento mantiene la carga simple o masiva. Es el botón principal cuando el registro ya está en la base o en cola para subir solo (también sin señal); si el registro todavía necesita la contraseña de la estancia, "Guardar en Banco de Datos" sigue siendo el principal y el botón va justo debajo. No aparece en la solicitud de transferencia ni al editar.
- **Aplicación de medicamento:** los botones **"➕ Agregar otro brinco"** y **"➕ Agregar otro medicamento"** son más grandes, de ancho completo y con fondo verde, con una línea de ayuda ("otro animal tratado igual" / "a los mismos animales, con su dosis").

## Novedades 4.6

- **🩺 Informe sanitario (morbilidad y mortalidad), en la pestaña Informes.** Reproduce los informes que hoy se arman en la planilla FOCO ("Controle de ronda sanitária" y "Controle de mortes"), por estancia y período, a partir de los registros de mortalidad y de aplicación de medicamento publicados en la base:
  - **PDF:** cuadros de resumen (muertes, % de mortalidad, medicaciones, animales medicados, % de morbilidad); **mortalidad mensual** con gráfico y la meta de 0,1 % por mes; **morbilidad mensual**; causas de muerte, de morbilidad (síntomas) y de medicación; medicamentos usados (aplicaciones, animales y dosis total); corrales con más casos; y al final, apaisadas, las planillas **Controle de mortes** y **Controle de ronda sanitária** con las mismas columnas que FOCO.
  - **Excel (formato FOCO):** hojas `BD Mortes` y `BD Medicações` con las columnas exactas de FOCO (más el IDE completo), para pegar en la planilla de siempre, y hojas de resumen `Mortalidade`, `Morbidade`, `Causas` y `Medicamentos`.
  - **Cómo se calcula (igual que FOCO):** % de mortalidad del mes = muertes ÷ rodeo medio del mes (promedio del stock del 1º del mes y del 1º del mes siguiente, del ControlPasto); medicaciones = eventos distintos (fecha, animal, síntoma); animal medicado (caso nuevo) = primera vez que el animal se trata en el año, contado en el mes de ese primer tratamiento; % de morbilidad = casos nuevos ÷ rodeo acumulado expuesto (entradas del mes + stock inicial del año × días del mes ÷ 365). El rodeo sale del ControlPasto; si no está disponible, el informe sale igual, sin las columnas de %, y lo avisa.
  - La tabla mensual de mortalidad muestra al lado las muertes que registró el **ControlPasto** en el mismo mes (en ámbar cuando no coinciden con el app), para controlar que las dos fuentes digan lo mismo.
- **Datos del animal (opcional) en mortalidad y en medicamento simple:** sexo (macho/hembra), raza (Nelore, Híbrido, Cebú, otra) y, en mortalidad, si se hizo **necropsia**. Nada es obligatorio: si no se cargan, el informe los toma de la hoja `animales` (lo que se sabe del animal por su entrada). El corral es el piquete de "➕ Lote y piquete" y el lugar de la muerte es el pasto donde cayó la ubicación GPS.
- **Planilla de aplicación masiva:** acepta columnas opcionales `Sexo`, `Raza` y `Corral` (y `Síntoma` como sinónimo de enfermedad), así se puede pegar directamente la ronda sanitaria. La planilla modelo ya las trae.
- **Servidor (.gs):** nuevo pedido `informe_sanitario`; columnas nuevas `sexo`, `necropsia`, `lugar_muerte` en `registros` y `sexo`, `raza` en `medicamentos` (se agregan solas al final). Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión): sin eso, el botón del informe sanitario responde que el servidor no conoce el pedido.

## Novedades 4.5

- **Salida a faena (solo Ypoti, tile 🏭 en "Intensivo").** Para el camión que sale del confinamiento al frigorífico:
  - **Camión:** solo la **chapa** (escrita o con 🤖 Leer con foto; esa foto queda como foto del camión). **No se pide la foto ni el número del precinto.** Varios camiones en el mismo registro, como en la salida.
  - **COTA:** el QR de la guía, como en la salida (si no se lee, foto de la guía o Nº de guía).
  - **Animales:** cantidad contada y archivos (solo báscula, o bastón + báscula), con las mismas inconformidades de siempre.
  - **¿De qué baia salen?** La **baia del confinamiento es obligatoria** (el lote Feed Manager es opcional). Se escribe como en el cartel ("c5" queda C-05) o se toca en el **🗺 mapa del confinamiento**. El mismo botón de mapa aparece ahora también en la entrada confinamiento.
  - En la base: `tipo_evento = salida_faena`, grupo intensivo, `piquete` = baia, `origen` "Confinamiento · baia …" y `destino` "Faena"; los animales quedan con estado **"a faena"** en la hoja `animales` (pasan a "faenado" cuando llega el informe Padroniza). El PDF y el correo dicen de qué baia salieron.
- **Servidor (.gs):** reconoce `salida_faena` (intensivo, etiqueta, estado de los animales). Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión).

## Novedades 4.4

- **Escore de heces (solo Ypoti, tile 🔎 en "Intensivo").** Una evaluación es una sesión con varias baias:
  - **La baia** se escribe como en el cartel (F-08, f8, F 08…) o se toca en el **🗺 mapa del confinamiento** (las 210 baias de las líneas A a U, del archivo `linhas_confinamento.geojson`). Con GPS, el app propone sola la baia donde está parado. Se elige la **dieta** (adaptación, crecimiento o terminación); días de cocho e IMS % PV son opcionales.
  - **10 bostas por baia, una foto por bosta** (cámara o galería). La IA sugiere la nota de cada foto con la tarjeta de 1 a 5 (1 Líquida · 2 Suave · 3 Pastosa · 4 Firme · 5 Dura); la nota queda puesta para confirmar y la persona la cambia con un toque. Cuando la persona no coincide con la IA, la bosta queda marcada.
  - **Nota de la baia** igual que la planilla: pastosa suma 1, firme y suave 0,5, dura y líquida 0; sobre 10 bostas, la nota sobre 10. Desde 8,5 es deseable; de 7 a 8,5, atención; abajo de 7, peligro.
  - **✓ Guardar baia y evaluar otra** deja el editor listo para la próxima. Todo queda en el teléfono (las fotos en un almacén aparte, para que el borrador no pese) y **va a la base de datos recién al final**, con ✓ Guardar. El escore no manda borradores a la base.
  - **Protocolo:** el app sugiere 3 baias por línea, intercaladas (una de terminación, una de crecimiento y otra), distintas de las de la semana anterior, y muestra cuántas van de las 63 del día. Es una ayuda: se puede evaluar cualquier baia.
  - **Sin señal:** la IA lee las fotos cuando vuelve la señal; si no alcanzó, las lee el servidor al publicar. Esas lecturas quedan marcadas como **a ciegas** (la persona no vio la sugerencia), que es la comparación limpia.
  - **Al publicar,** las fotos suben a Drive en tandas de 6 (`fotos_escore_heces_<fecha>_<id>`), y después va el registro con el enlace de cada foto.
- **PDF del escore (mejorado respecto a la planilla):** resumen con nota media, deseables / atención / peligro, reparto de las bostas, nota por dieta y **baias para mirar**; tabla **persona × IA**; **mapa del confinamiento con un punto por bosta del color de su nota** y la baia pintada según su estado (un bloque de líneas por página: A a F y G a U); planilla por línea (las baias no evaluadas dicen "No evaluadas esta vez" en lugar de 0,0); y **todas las fotos indexadas** (F-08·1 … F-08·10) con la nota de la IA y la de la persona.
- **Base de datos:** hojas nuevas `escore_heces_baias` (una fila por baia: conteos, nota, estado, coincidencia con la IA) y `escore_heces_muestras` (una fila por bosta: nota de la persona, de la IA, si coinciden, si fue a ciegas, ubicación y enlace de la foto). El correo trae el resumen; si el PDF pasa de 20 MB va solo el enlace.
- **Servidor (.gs):** archivo `heces.gs` (va dentro de `servidor_apps_script.gs`); pedidos nuevos `heces_fotos` y `heces_historial`, y `leer_foto` con clase `heces`. Modelo del escore en la propiedad `ANTHROPIC_MODEL_HECES` (por defecto `claude-sonnet-4-5`). La instrucción de la IA está calibrada con el padrón de este confinamiento (ver *Test_IA_escore_heces_22-10-2026.pdf*). Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión).

## Novedades 4.3

- **Brincos: una sola forma de escribir el número.** Cada persona escribía el botón distinto ("SIAP 00350 8539", "350-8539", "3508539", "600010003508539"). Ahora el app lo corrige solo, sin IA: 15 dígitos quedan como están; 9 dígitos (serie + número del botón) se completan con el prefijo SIAP 600010; 7 u 8 dígitos se completan con ceros; y cualquier terminación que coincida con un solo brinco activo de la estancia se completa con ese brinco. Si no se entiende (por ejemplo, solo "8539" y hay dos brincos que terminan así), avisa y lo guarda tal como se escribió. Vale en mortandad, medicamento (simple y planilla), nacimiento (madre y cría), pérdida de botón y caravanas del acta de no arreados. El registro guarda también cómo se escribió (`nro_boton_escrito`, `brinco_escrito`). **El servidor aplica la misma regla al recibir** cada registro (sirve para teléfonos con versiones viejas). En el Excel del frigorífico la regla es estricta: solo se completan los botones que coinciden con un brinco activo.
- **Varios camiones o guías, solo del mismo origen.** El app lo dice en el formulario y no deja guardar si las guías vienen de establecimientos de origen distintos: hay que hacer un registro por cada origen (si no, no se sabe de qué lugar es cada brinco).
- **Lote del ControlPasto por lista o por mapa, y nunca obligatorio.** En "Lote y piquete" y en el origen de los registros intensivos aparecen primero los botones **📋 Lotes del ControlPasto** (lista con buscador, de los datos del mapa de pastos) y **🗺 Elegir en el mapa**: tocando uno se completan el lote y el piquete. Escribir a mano queda como última opción. El lote y el piquete de origen no son obligatorios en ningún registro; **lo único siempre obligatorio es la baia** (del confinamiento o de la RIP). El lote Feed Manager / BovinOS tampoco es obligatorio.
- **Entrada confinamiento y entrada RIP:** la primera pregunta es "¿A qué lote y baia van?"; después el origen y los animales.
- **Botón de la IA estándar en todo el app:** siempre **🤖 Leer con foto**, del mismo tamaño (chapa, precinto, guía, botón de mortandad, brincos del medicamento). Sin fotos repetidas: la foto que lee la IA queda como foto del registro (la de la chapa es la foto del camión; la del botón en medicamento es la foto del registro).
- **Informe Padroniza (solo Ypoti):** registro nuevo que carga el Excel del frigorífico (secuencia, número de botón, peso de carcasa). Lee la fecha, el frigorífico y la cantidad del encabezado, corrige los botones que coinciden con brincos activos, cuenta los "sin botón" y guarda una fila por animal en `ids_individuales` con `peso_fuente = carcasa` (no entra en la GMD). El animal queda con estado `faenado` en la hoja `animales`.
- **📑 Generar informes** (un solo botón en el inicio) con cinco opciones:
  - **Informe de trazabilidad:** todos los registros de la estancia en el período, con dos botones en la lista: **📄 PDF** y **📊 CSV de brincos** (una fila por animal y por registro). El PDF ya no tiene iconos con enlaces a las fotos.
  - **Informe de mortandad:** como el informe mensual: resumen del mes (muertes, mes anterior, causas con porcentajes, potreros, rodeo del ControlPasto), **mapa de la estancia con un punto por muerte y un color por causa**, cada ocurrencia con sus fotos (botón y animal) y una **conclusión escrita por la IA** (causas, manejo y tratamiento; marcada como texto de la IA).
  - **Informe de pastura:** la guía de la estancia de siempre.
  - **Pedir informe a la IA:** la IA lee los registros del período y escribe un informe gerencial (movimientos, mortandad, nacimientos, sanidad, inconformidades, recomendaciones).
  - **Preguntar a la IA:** una pregunta libre sobre los registros de la estancia en el período; la respuesta en texto (se puede copiar) o en PDF. El app avisa que la IA puede equivocarse.
- **Servidor (.gs):** pedido nuevo `informe_ia` (modelo en la propiedad `ANTHROPIC_MODEL_IA`, por defecto `claude-sonnet-4-5`; se puede poner un modelo más potente); `consulta` devuelve además la lista de IDE (`con_ids`) y las miniaturas de las fotos de mortandad (`con_fotos`); brincos normalizados al recibir. Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión).

## Novedades 4.2.1

- **Ningún registro queda "sin guardar en la base" por error.** Al tocar ✓ Guardar, el registro queda autorizado para publicarse en ese mismo momento. Antes, la ubicación del teléfono podía llegar justo después y pisar esa marca: el registro quedaba en el teléfono con la etiqueta roja "Sin guardar en la base" y no salía solo al volver la señal. Ahora sin señal queda "En cola" y sale solo.
- **Rescate automático:** los registros hechos con la versión 4 que quedaron en esa situación se autorizan y se publican solos en la próxima sincronización (no se tocan los rechazados por el servidor, las solicitudes de transferencia ni los registros de versiones anteriores a la 4).
- La chapa del camión se ve entera (el botón 📷 Leer ya no achica el campo).
- Textos: el aviso de edición dice que la versión nueva va sola a la base; la ayuda de la COTA ya no pide la foto de la guía.

## Novedades 4.2

- **Aplicación de medicamento en otro orden:** primero *simple o masiva*, después **1 · Animales tratados** (botón **📷 Foto** al lado de cada brinco: se saca la foto del botón y la IA escribe el número sola), **2 · Enfermedad** y **3 · Medicamentos aplicados**.
- **Aviso de la IA igual en todo el app:** mientras lee aparece una ruedita con "🤖 La IA está leyendo … en la foto…" (botón, chapa del camión, precinto o guía) y el campo lo dice también; al terminar, "🤖 La IA leyó …: X. Revise: si está mal, corríjalo." El campo queda siempre editable. Se puede seguir completando lo demás mientras la IA lee.
- **La IA sabe que la foto puede estar girada** (de costado, cabeza abajo o espejada) y no inventa números que no se leen. Vale para todas las lecturas.
- **Mortandad:** el orden ahora es foto del botón → foto del animal → causa de muerte → Nº de botón → ubicación. Así la IA va leyendo el botón mientras se completa el resto, y el número aparece escrito solo.
- **Entradas y salidas con báscula:** se elige **Solo báscula** (cuentan todos los animales de la báscula) o **Bastón + báscula** (cuentan los del bastón; la báscula solo da el peso, y los que están en la báscula y no en el bastón no se cuentan).
- **Guía (COTA):** ya no se pide la foto de la primera página. Se lee el QR; **solo si el QR no se puede leer** aparece la opción de sacar la foto de la guía y la IA completa Nº de guía, COTA y cantidad (para revisar). Si la IA tampoco puede, alcanza con escribir el Nº de guía.
- **Raza:** nueva opción **Mixto**.
- Servidor (.gs): instrucciones de la IA para fotos giradas y lectura de la guía. Publicar en la **misma implementación** (Administrar implementaciones › ✏️ › Nueva versión).

## Novedades 4.1.1 (solo el servidor .gs)

- La guía y el mapa de pastos reconocen los nombres que la API del ControlPasto usa para algunas estancias (por ejemplo "Estancia Bella Vista" = Bella Vista; "Lusipar Central" = Lusipar; "YBY PORÃ" = Ybypora).
- El área de pasto de La Esperanza ya no se cuenta dos veces (el mapa trae la pastura y, además, sus divisas): la lotación de La Esperanza queda bien.
- Base de pasto (`pasto_semente.json`): se genera en la computadora, en la carpeta ypoti-integracao, con `python ferramentas/enviar_base_pasto_app.py` después de importar el IAS41 nuevo, y se sube a mano a la carpeta **controlpasto** dentro de la carpeta del app en el Drive. El servidor usa el archivo más nuevo y completa los días siguientes con la API del ControlPasto.

## Novedades 4.1

- **El app se actualiza solo.** Ya no hace falta borrar y volver a instalar el app. La página se pide siempre primero a internet (sin señal se usa la guardada) y el app revisa cada 15 minutos, y cada vez que se abre, si hay una versión nueva en GitHub; si la hay, se recarga sola en un momento seguro (en el inicio o en la pantalla del código, nunca en medio de un formulario: lo escrito ya está guardado) y avisa "App actualizado". Para publicar una versión basta con subir `index.html` y `sw.js` a GitHub (GitHub Pages tarda hasta ~10 minutos en servir los archivos nuevos). Los teléfonos que tienen la 4.0 reciben la 4.1 la segunda vez que abren el app después de subirla; de ahí en adelante, todo es automático.
- **Servidor (.gs):** el app usa siempre la misma dirección del Apps Script, así que lo nuevo del servidor vale apenas se publica, sin tocar los teléfonos, **siempre que se publique en la misma implementación**: Implementar › Administrar implementaciones › ✏️ (editar) › Versión: *Nueva versión* › Implementar. No use "Nueva implementación": cambia la dirección y los teléfonos dejarían de encontrar el servidor.
- **Sin zoom de pellizco en el app** (ni doble toque): la pantalla ya no se agranda sin querer. El único lugar donde se pellizca es el mapa.
- **Mapa nuevo:** el pin queda **fijo en el medio de la pantalla** y se mueve el mapa (arrastrar; tocar un lugar lo trae al pin; pellizcar o + y − para acercar). Los botones (OK, Cancelar, +, −, ◎) quedan siempre a la vista, aunque el navegador muestre sus barras.
- **Mapas de los pastos de cada estancia** (shapefiles de Ypoti, Ybypora, Lusipar, Santa Clara, Oro Verde, Cafetalera, La Esperanza, Santa Maria y Cielo Azul) vienen dentro del app y se ven **sin señal**. En la mortandad se marca el lugar sobre el mapa de pastos (el satélite queda como opción) y el registro anota en qué pasto fue (también con "📍 Ubicación del teléfono").
- **Guía de la estancia:** el botón abre el mapa de la estancia de la persona (la que tiene su ubicación), con el punto azul de dónde está ("Usted está en el pasto A13A"). Con **Lotación hoy** o **Media 12 meses**, cada pasto se pinta según la carga del ControlPasto: azul = sin animales (descansando), rojo = menos de 0,8 UA/ha, amarillo = 0,8 a 1,4, verde claro = 1,4 a 2, verde oscuro = más de 2 (UA = 450 kg). Tocando un pasto se ven sus lotes (cabezas y peso). El PDF de la guía sigue disponible con el botón 📄 PDF.
- **Elegir el pasto en el mapa** en "Lote y piquete" (y en el lote/piquete de origen de la entrada a confinamiento): se pone el pin sobre el pasto y el app completa el **piquete** como lo escribe el ControlPasto y el **lote** que está ahí (si hay varios, se elige; si el ControlPasto todavía no tiene lotes cargados en ese pasto, se anota solo el piquete).
- Servidor: pedido nuevo `mapa_pasto` (lotes por pasto y lotación de hoy / media de 12 meses, con el código del usuario). Los pastos de La Esperanza todavía no tienen nombre en el mapa (solo las divisas): ahí la lotación es de la estancia entera. Ita Vera (otro grupo) y Luna Blanca no entran en el app. Para actualizar los mapas: `python3 tools/shp_a_js.py <carpeta por_camada>` regenera `src/fazendas_geo.js`.

## Novedades 4.0

**Usuarios con código personal**
- **Lo primero que pide el app es el código personal de 6 números** (teclado tipo celular). Cada persona tiene el suyo: por el código el app sabe quién es (el nombre sale solo en "Quién registra") y qué estancias puede elegir. Ya no se piden las contraseñas de 4 números por estancia: ni al guardar, ni en el borrador, ni en el informe.
- **"No tengo código: pedir uno":** la persona escribe su nombre (queda en MAYÚSCULAS), marca las estancias donde hace registros y elige su código. El pedido llega a la hoja **`usuarios`** de la planilla (carpeta compartida del Drive) con estado `pendiente`, y se manda un correo a la administración.
- **Administración en la hoja `usuarios`:** `estado` = `aprobado` / `rechazado` / `bloqueado` (o `pendiente`); `rol` = `normal` o `administrador`; `estancias` separadas por coma (o `TODAS`; `Otra` para retiros y estancias escritas a mano); `codigo` se puede cambiar (la persona entra con el nuevo). También se pueden agregar personas escribiendo una fila nueva. Un código bloqueado o cambiado deja de valer en la siguiente sincronización. Por seguridad, después de 40 códigos equivocados en 15 minutos el ingreso se bloquea 15 minutos.
- **Dos tipos de usuario** (el pedido mencionaba "tres" pero detallaba dos): **normal** — ve y edita los registros de sus estancias (los suyos y los de sus compañeros); **administrador** — ve todas las estancias. Toda edición queda en el log con quién la hizo; en la base hay columnas `creado_por`, `creado_por_id` y `modificado_por`, y el log tiene la columna `usuario`.
- Sin señal se puede entrar con un código que ya se usó en ese teléfono (queda guardado cifrado). Botón **Salir** en el inicio y en Configuración.

**Todo se sincroniza con la nube**
- Con el app abierto, **cada minuto** se sincroniza el teléfono con la nube: sube lo nuevo (registros, borradores, ediciones) y baja lo que cambió. También al tocar **⟳ Actualizar**, al tocar **Borrador** y al **Guardar**.
- **✓ Guardar ya lo manda solo a la base de datos** (sin contraseña); sin señal queda en cola.
- **Lo incompleto también va a la base como BORRADOR**, aunque no se toque "Borrador": mientras se escribe (cada minuto) y al salir del formulario.
- **Si se pierde el teléfono:** en otro, se entra con el código y vuelven solos los registros y borradores de esa persona. Los de los compañeros aparecen en "En la nube · de sus estancias" y se traen con un toque. "Recuperar de la nube" (en Configuración) queda para traer registros más viejos.

**IA para leer fotos** (API de Claude; la clave va SOLO en el servidor)
- **Foto del precinto** (salidas, llegadas a Ypoti, entradas de estancias de la empresa): lee el número y lo anota en el nuevo campo **"Nº de precinto(s)"** del camión (columna `nros_precinto` en registros y `nro_precinto` en camiones).
- **Foto del camión / 📷 Leer** junto a la chapa: lee la chapa y la anota.
- **Foto del botón** (mortandad) y **📷 en cada brinco** (medicamento): lee los 9 números del botón SIAP (ej. "00350 6968") y anota la caravana en el formato de la base: **600010** + 9 números (600010003506968), o el brinco activo de la estancia que termina en esos números.
- Siempre se puede corregir lo que leyó la IA. Para activarla: en Apps Script, **Configuración del proyecto › Propiedades del script › agregar `ANTHROPIC_API_KEY`** con la clave del Claude Console (opcional `ANTHROPIC_MODEL`; por defecto `claude-haiku-4-5`). Para probarla, ejecute `probarIA` en el editor. Sin la clave, el app funciona igual pero no lee las fotos.

**Otros ajustes**
- **Mortandad:** la imagen satelital del PDF ahora muestra un **radio de 3 km** (más cerca, con escala de 1 km). Los registros viejos se rehacen solos al generar el PDF con señal.
- **Ypoti:** "Entrada confinamiento" se separó en dos módulos: **Descarga de camión** (propio/boitel, camiones, precintos, COTAs, cantidad, báscula y bastón; sin lote ni piquete) y **Entrada confinamiento** (propio/boitel, de dónde vienen, animales, **piquete y lote Feed Manager**; sin camión).
- **Medicamento:** se anota la **enfermedad** (lista del protocolo de recría 15/05/2026: neumonía, casco ligera/severa, diarrea, timpanismo, tristeza parasitaria, lesión, polioencéfalo, intoxicación, requema, queratoconjuntivitis ligera/severa, u otra). Al elegirla, **sugiere y carga los medicamentos del protocolo**; con el peso aproximado del animal calcula las dosis por peso (ej. ROFLIN 2 ml cada 15 kg). La planilla masiva tiene la columna opcional "Enfermedad". En la base: columna `enfermedad` en registros y en medicamentos.
- Datos obligatorios: como en la 3.11, si falta alguno se puede seguir, pero hay que explicar cada uno en la página de inconformidades.
- Corrección: un borrador ya enviado a la base ya no borraba la copia del teléfono en la nube.

**Para instalar:** subir `index.html` y `sw.js` a GitHub; pegar `servidor_apps_script.gs` en Apps Script y **Implementar › Administrar implementaciones › Nueva versión**; agregar `ANTHROPIC_API_KEY` en Propiedades del script; crear el primer administrador (pedir un código desde el app y, en la hoja `usuarios`, poner `estado` = aprobado y `rol` = administrador).

## Novedades 3.12

- **Modificar una solicitud de transferencia vuelve a la aprobación.** En una solicitud ya enviada, el botón pasa a ser "✎ Modificar solicitud (vuelve a la aprobación)". Al cambiar la cantidad (u otro dato) y tocar "Enviar solicitud", **no se crea una solicitud nueva**: la misma solicitud pasa a la versión 2, vuelve a "Pendiente" con un enlace nuevo y Ronei recibe un correo "[MODIFICACIÓN de solicitud]" que dice qué cambió (por ejemplo "Total de animales: 100 → 120") y que, si la aprueba, la versión anterior queda cancelada. Mientras tanto sigue valiendo la versión aprobada anterior. El enlace del correo viejo avisa que la solicitud fue modificada y manda a usar el más reciente.
- **PDF firmado con las dos versiones.** Al aprobar la modificación, el PDF firmado trae primero la versión nueva con su firma digital y después la versión anterior con su firma original y un sello grande **CANCELADA** ("Reemplazada por la versión 2, aprobada el …; este documento ya no tiene validez"). Si la modificación se rechaza, la versión anterior aprobada aparece con el sello **SIGUE VIGENTE**. En la hoja `solicitudes` quedan `modifica_version`, `cambios` y `versiones_anteriores` (cada versión con su decisión, firma, PDF y la fecha en que quedó cancelada).
- Hay que subir `index.html` y `sw.js` y pegar el `.gs` nuevo (Nueva versión).

## Novedades 3.11

- **Borrador a la base de datos.** Al tocar "Borrador" el app guarda en el teléfono (como antes) y además pide la contraseña de 4 números de la estancia y manda el borrador a la base de datos. En la hoja `registros` queda una fila con `estado_registro` = **BORRADOR** y la lista de lo que falta en `items_faltantes` (por ejemplo "Falta cargar el archivo de la báscula"), sin PDF ni correo. Así se ve el trabajo del día aunque el CSV de la báscula llegue al día siguiente. Cada vez que se toca "Borrador" se actualiza la misma fila (la contraseña se pide una vez por registro). Sin señal queda "Borrador · por enviar" y sube solo al volver la señal. Cuando se guarda el registro completo, la misma fila pasa a COMPLETO (o COMPLETO CON FALTANTES JUSTIFICADOS) y los archivos del borrador van a la papelera. Los borradores no cambian el estado de los animales (hoja `animales`); sus filas en `ids_individuales` llevan `borrador = sí`. No entran en el informe de trazabilidad (se avisa cuántos hay) ni en "Recuperar de la nube" como registros publicados.
- **Datos obligatorios sin completar → justificación.** Si falta un dato obligatorio, al tocar "Continuar" el app muestra la lista; si se toca "Continuar" otra vez, pasa a la página de inconformidades con una tarjeta por cada dato que falta ("✎ Falta la foto del animal", etc.), con "‹ Volver y completar" y el campo "¿Por qué no se pudo completar?", obligatorio uno por uno. El registro guarda `faltantes` (dato y motivo) y la base las columnas `cantidad_items_faltantes`, `items_faltantes` y `justificacion_faltantes`; el PDF y el correo las muestran. Lo que está mal escrito (números de COTA o guía, chapas o brincos repetidos, totales incoherentes, ubicación fuera del Paraguay) y las preguntas que definen el formulario no se pueden saltar; las solicitudes de transferencia tampoco (van al aprobador).
- **Entrada de un proveedor externo: foto del camión en lugar del precinto.** En las entradas con camión hay una pregunta nueva, "Los animales vienen de: Estancia de la empresa / Proveedor externo", que se completa sola al leer la COTA (si el establecimiento de origen no es de la empresa, es proveedor externo; en confinamiento, el boitel también). De un proveedor externo no se pide el precinto: el lugar de las fotos pasa a ser "Foto del camión (opcional)". En la base: columna `proveniencia` en `registros` y `proveniencia` / `foto_camion` en `camiones`; las fotos van a Drive como `camion1_…`.
- **Guía de la estancia:** si el servidor todavía es el anterior o no tiene la base de pasto, el app ahora dice exactamente qué falta hacer.
- Hay que subir `index.html` y `sw.js` y pegar el `.gs` nuevo (Nueva versión).

## Novedades 3.10.1

- **Mapa de mortandad fijo dentro del Paraguay.** El mapa para marcar dónde está el animal muerto ya no deja poner el punto fuera del país: lo que queda fuera aparece oscurecido y la frontera marcada con una línea amarilla; si se toca o se arrastra el punto hacia afuera, el punto se frena en la frontera (del lado paraguayo) y avisa "El punto tiene que quedar dentro del Paraguay". La vista tampoco se puede llevar fuera del país (el centro queda dentro del rectángulo del Paraguay y el zoom mínimo muestra el país entero). El GPS del teléfono se rechaza si da fuera del Paraguay (pide marcar el punto en el mapa), y al guardar se valida de nuevo. Se toleran 1,5 km de la línea porque el contorno es aproximado en los ríos de frontera.
- Hay que subir `index.html` y `sw.js` (el servidor no cambia).

## Novedades 3.10

- **🗺 Ver guía de la estancia** (debajo de "Informe de trazabilidad"). El capataz elige la estancia y el app arma un PDF con los animales a pasto según el ControlPasto: cabezas, UA, área y carga de hoy (UA/ha) con la media de 12 meses; entradas, salidas y muertes del mes y mortandad de 12 meses; el **mapa de carga por potrero** hoy y la media de los cierres de 12 meses (azul descansando; rojo hasta 0,5; naranja 0,5–1; amarillo 1–1,5; verde 1,5–2; verde oscuro más de 2 UA/ha); la carga mes a mes con la media del grupo y las cabezas; la tabla por potrero con los lotes de hoy; entradas/salidas/mortandad de 6 meses y los últimos movimientos del ControlPasto. Es la misma cuenta del app de escritorio (lotacao_pasto_*.pdf): para Ypoti al 15/10/2026 da 7.260 cabezas, 5.065 UA, 3.816 ha, 1,33 UA/ha hoy y 1,76 de media. Lusipar sale con una sección por fazenda del ControlPasto (Lusipar, Lusipar 1 y Lusipar 2); las estancias sin mapa (Santa Maria, Bella Vista, Cerro Memby, La Esperanza) traen la tabla de potreros ocupados. No pide contraseña: solo lee. La guía queda en la lista del teléfono para abrirla sin señal (la nueva reemplaza a la anterior de la misma estancia); sin señal queda pendiente y se arma sola al volver.
- **Dónde están los datos.** El servidor guarda una base de pasto en el Drive del app (carpeta `controlpasto`): los cierres mensuales de stock por lote (IAS41), los movimientos de los lotes y los mapas de los potreros. Se carga con `pasto_semente.json`, que genera el app de escritorio (`ypoti-integracao/ferramentas/enviar_base_pasto_app.py`; con `--enviar` la manda directo con la clave maestra) — repetir cada vez que se importa un IAS41 nuevo. Encima, el servidor lee la **API del ControlPasto** cada 6 horas (desde el último movimiento menos 15 días) y reemplaza, por estancia, el tramo que la API devuelve.
- **Credenciales del ControlPasto fuera del código y de GitHub.** Van en el proyecto de Apps Script › Configuración del proyecto › Propiedades del script: `CONTROLPASTO_USUARIO` y `CONTROLPASTO_CLAVE` (opcional `CONTROLPASTO_URL`). Nadie que use el app las ve ni las escribe. Probar con Ejecutar › `probarControlPasto` (muestra las estancias que ve ese usuario) e instalar la lectura automática con Ejecutar › `instalarSincronizacionPasto` (una vez).
- Hay que subir `index.html` y `sw.js`, pegar el `.gs` nuevo (Nueva versión), cargar las propiedades y mandar la base de pasto.

## Novedades 3.9.1

- **Varios medicamentos y varios brincos en la carga simple.** Cuando un animal enfermo recibe más de un remedio, o el mismo tratamiento se da a varios animales a la vez, ya no hace falta un registro por cada uno. En "Aplicación de medicamento → Carga simple" hay dos listas, igual que los camiones: **+ Agregar otro brinco** (una fila por animal, con la misma sugerencia de brincos activos y ✕ para quitar) y **+ Agregar otro medicamento** (un bloque por remedio, con su dosis y unidad, y ✕ Quitar). Abajo aparece el resumen "Se van a registrar 6 aplicaciones: 3 animales × 2 medicamentos. Cada animal recibe todos los medicamentos de la lista."
- El registro guarda una aplicación por cada combinación brinco × medicamento (`datos.aplicaciones`), así que la hoja `medicamentos` y el historial de cada brinco salen igual que antes, sin cambios en el servidor. La revisión, el PDF (con la tabla de detalle y la foto, si hay) y la lista del inicio muestran los animales y los medicamentos. Se avisa si un brinco o un medicamento está repetido; los bloques de medicamento que quedaron vacíos se ignoran.
- Para planillas grandes sigue estando la carga masiva. Hay que subir `index.html` y `sw.js` (el servidor `.gs` no cambia).

## Novedades 3.9

- **Contraseñas de 4 números con teclado tipo celular.** Todas las contraseñas (las de cada estancia, la de "Otra", la maestra y la de aprobación de solicitudes) pasan a ser de 4 números. Al pedirlas, el app abre un teclado numérico grande (1–9, ⌫, 0, ✓) con 4 puntos que se van llenando; al tocar el cuarto número se envía sola. Lo usan "Guardar en Banco de Datos", "Enviar solicitud", el informe de trazabilidad y "Recuperar de la nube"; la página de aprobación de Ronei también tiene el mismo teclado.
- **El app ya no lleva las contraseñas.** Antes el app traía el SHA-256 de cada contraseña para avisar al instante si era incorrecta; con 4 números eso permitiría descubrirlas en segundos, así que ahora las verifica el servidor (pedido `verificar_clave`): con señal, el teclado avisa "Contraseña incorrecta" y se vacía; sin señal, la acepta, el registro queda en cola y, si al sincronizar el servidor la rechaza, sale de la cola y queda anotado en el historial para volver a pedirla.
- **Límite de intentos.** El servidor cuenta las claves incorrectas: después de 8 en 15 minutos bloquea esa estancia (o la maestra, o la de aprobación) durante 15 minutos (`CONFIG.MAX_FALLOS`).
- Las claves nuevas están en `contrasenas_por_estancia.txt` (no subir ese archivo a GitHub). Hay que subir `index.html` y `sw.js`, pegar el `.gs` nuevo con **Nueva versión** y avisar a cada capataz su clave nueva: las anteriores dejan de funcionar en cuanto se publica el servidor.

## Novedades 3.8.2

- **Sugerencia de brincos activos.** En mortalidad (Nº de botón) y en la carga simple de medicamento (brinco), al escribir 3 o más números el app sugiere los brincos activos de la estancia que contienen esos números (primero los que terminan así), con lote y categoría; al tocar uno se completa el número y aparece "✓ Brinco activo en …". Si el número no está en la lista, se avisa y se guarda igual. La lista se baja del servidor (pedido `brincos`) y queda guardada en el teléfono, así también funciona sin señal (se actualiza cada 6 horas con señal). Fuente: hoja `animales` (estado activo y estancia actual) más una hoja opcional **`brincos_activos`** (columnas `ide`, `estancia`, `lote`, `categoria`) que se puede llenar con una exportación del stock de ControlPasto o SIGOR para cubrir los animales que todavía no pasaron por el app. El registro de mortalidad guarda `datos.boton_en_base` (true/false). Hay que pegar el `.gs` nuevo (Nueva versión).

## Novedades 3.8.1

- Solicitud de transferencia: **origen y destino son cajas de selección** (estancias de la lista u "Otra…"), cada una con su **código SENACSA a la derecha**, que se completa solo y queda bloqueado cuando la estancia está en la tabla de códigos; si no está (Cafetalera, Cerro Memby, Cielo Azul u "Otra…"), el código se escribe a mano.

## Novedades 3.8

- **Nada se pierde al cerrar el app.** Todo lo que se escribe en un registro se guarda solo en el teléfono (cada 2 segundos, al tocar "⌂ Salir", al salir por la casita de arriba y cuando el app pasa a segundo plano o se apaga la pantalla), incluidas las fotos, todos los camiones, las COTAs, los archivos de bastón y báscula, la ubicación del mapa y las decisiones del paso de inconformidades. Ya no hace falta tocar "Borrador": el botón pasó a llamarse **⌂ Salir** y arriba del formulario una línea confirma "✓ Guardado en el teléfono hh:mm · ☁ copia en la nube hh:mm". Las ediciones de registros ya guardados también se guardan solas, aparte del registro original: si se cierra el app a mitad de una edición, el registro avisa "Seguir la edición sin terminar" (con opción de descartarla).
- **Copia en la nube y "☁ Recuperar registros de la nube".** Los borradores, los registros terminados que todavía no se publicaron y las ediciones en curso se copian solos al servidor cuando hay señal (nunca la contraseña). Si se reinstala el app, se cambia de teléfono o se borran los datos del navegador, el botón **☁ Recuperar registros de la nube** del inicio (también en Configuración) pide estancia, período y contraseña de la estancia, muestra cuántos registros hay en la base y cuántas copias, y trae a este teléfono lo que falta: los registros publicados (con fotos, desde el JSON guardado en Drive) y las copias de borradores y registros sin publicar, cada uno en su versión más nueva. "Todas las estancias" funciona con la clave maestra. Borrar un borrador del teléfono borra también su copia en la nube; al publicar un registro, su copia se borra sola porque ya está en la base.
- **Más simple para el campo.** Inicio con tres botones cortos (Nuevo registro, Informe de trazabilidad, Solicitud de transferencia) y "Recuperar de la nube"; exportar/importar JSON pasó a Configuración. Mosaicos con íconos grandes (🚚 entrada, 🚛 salida, ✝️ mortalidad, 🐮 nacimiento, ⚖️ pesajes, 💉 medicamento, 🏷️ botón, 🌱 RIP, 🏠 confinamiento), letra un poco más grande, las explicaciones largas plegadas en un botón "ⓘ Ayuda", **lote y piquete** (opcionales) plegados y al final del formulario, y en la pantalla final los archivos PDF/JSON dentro de "📎 Archivos".
- **Mapa de mortalidad.** Se arrastra el **punto rojo** hasta el lugar (o se toca el mapa para ponerlo ahí; arrastrar fuera del punto mueve el mapa) y se aprieta **✓ OK, abajo a la derecha**; "✕ Cancelar" quedó abajo a la izquierda y "Satélite" arriba. Se quitó la opción de escribir coordenadas a mano.
- Servidor 3.8: nuevos pedidos `respaldo`, `borrar_respaldo`, `recuperar` y `recuperar_items`; hoja **`respaldos`** y carpeta de Drive `respaldos_telefonos` (un JSON por registro, se sobrescribe en cada copia); columna `id_json` en `registros` (los registros anteriores se encuentran por la URL del JSON). Hay que pegar el `.gs` nuevo y crear una **Nueva versión** de la implementación.

## Novedades 3.7.1

- Tabla completa de **códigos SENACSA** de los establecimientos propios (Ypoti 0103780002, Oro Verde 0103780080, Lusipar 0210150003, Santa Clara 0210150007, Santa Maria 0101190045, Ybypora 0107240013, Bella Vista 0107120040, La Esperanza 1302220001): la solicitud de transferencia precarga el código al elegir origen o destino, y en las COTAs leídas por QR el app muestra el nombre de la estancia junto al código de origen y destino (panel, revisión y PDF). Cafetalera, Cielo Azul y Cerro Memby no tienen código cargado todavía: se escribe a mano.

## Novedades 3.7

- **Solicitud de transferencia de ganado** (botón propio en el inicio, debajo de "Nuevo registro" y "Generar informe"). Reemplaza la planilla de papel "Declaración de traslado de stock de animales": estancia de origen, categoría, establecimiento y código SENACSA de origen y destino (Santa Maria y Ypoti vienen precargados), cantidad de guías, animales por guía, total (calculado y en letras), naturaleza de la operación, lugar de firma y observaciones. Al final, el botón **"Enviar solicitud"** (con la contraseña de la estancia) guarda el pedido en la base de datos y el servidor manda un correo a Ronei Barrios (`CONFIG.APROBADOR`, roneizoo@gmail.com) con los datos y un **enlace de aprobación**. El enlace abre una página que pide la contraseña de aprobación (`CONFIG.CLAVE_APROBACION`, ver `contrasenas_por_estancia.txt`), muestra los datos y permite **aprobar o rechazar con un comentario**; al decidir, el servidor genera el **PDF firmado digitalmente** (sello con nombre, fecha, comentario y código de verificación SHA-256), lo guarda en el Drive de trazabilidad junto a los demás PDF, lo ofrece para descargar en esa misma página y avisa por correo.
- En el teléfono, la solicitud aparece en "Registros en este teléfono" con estado **Pendiente** (gris), **Aprobada** (verde) o **Rechazada** (rojo); el estado se actualiza solo (con señal, cada 5 minutos y al abrir la solicitud) o con "Consultar estado". Una vez decidida, el usuario puede descargar el mismo **PDF firmado** desde el teléfono. En lugar de "Generar archivos y compartir", la solicitud ofrece **"Mensaje para WhatsApp"**: un texto ordenado con emojis, los datos del pedido y el enlace para el aprobador (se copia o se abre directo en WhatsApp).
- **Estética** renovada al estilo del Simulador Trava do Boi: tipografías Archivo (títulos, botones, mosaicos) e IBM Plex Sans / Plex Mono (texto y números), tarjetas planas, etiquetas en mayúsculas pequeñas, pastillas de estado monoespaciadas, segmentos tipo pestaña y modo oscuro verde profundo; todo sobre la paleta del logo YPOTI.
- Servidor 3.7: hoja **`solicitudes`**, pedido `estado_solicitud`, página de aprobación (`doGet?sol=<token>`, funciones `verSolicitud` / `decidirSolicitud`), `CONFIG.APROBADOR`, `CONFIG.CLAVE_APROBACION` y `CONFIG.EMPRESA`. Hay que pegar el `.gs` nuevo y crear una **Nueva versión** de la implementación (acceso "Cualquier persona", como hasta ahora, para que el enlace funcione sin cuenta de Google).

## Novedades 3.6.1

- **Estética con el logo YPOTI** y paleta derivada del logo: verde institucional `#04522B` (marca, botones, barra de pasos) y bordó `#701E0C` (acento, mortalidad, alertas), fondos crema y modo oscuro ajustado (logo en versión clara). El logo va en la cabecera del app, en el ícono de la pantalla de inicio (`manifest.webmanifest`) y en la cabecera de todos los PDF. Para que el teléfono tome el ícono nuevo hay que subir también `manifest.webmanifest`.

## Novedades 3.6

- **Aplicación de medicamento** (nuevo tipo `medicamento`, grupo pasto). Lo primero que pregunta es **carga simple o carga masiva**.
  - *Carga simple*: brinco del animal (obligatorio), medicamento (al escribir se filtra la lista de 183 artículos veterinarios del depósito — `ARTICULO_VETERIANRIA_RURAL.xlsx`, embebida en el app; si no está, se guarda el nombre tal como se escribió y queda marcado "fuera de la lista"), dosis aplicada (número) y unidad (un., L, ml, g, mg, µg); foto opcional.
  - *Carga masiva*: botón **"Descargar planilla modelo (Excel)"** (genera un `.xlsx` con las columnas Brinco · Medicamento · Dosis · Unidad, más las hojas "Medicamentos" con la lista del depósito y "Unidades"), se completa en Excel y se carga con **"Cargar planilla"** (`.xlsx` o `.csv`). El app valida fila por fila (brinco y medicamento obligatorios, dosis numérica, unidad válida — acepta variantes como "un", "lt", "cc", "mcg") y no deja continuar mientras haya filas con error. Sin foto.
  - El registro guarda `datos.aplicaciones[]` (brinco, medicamento, `codigo_articulo`, `en_lista`, dosis, unidad), `cantidad_animales`, `medicamentos`, `fuera_de_lista`. PDF con tabla de aplicaciones; informe de trazabilidad con tabla propia.
  - Servidor 3.6: nueva hoja **`medicamentos`** (una fila por aplicación, con código de artículo y si estaba en la lista), una fila por animal en `ids_individuales` (detalle "medicamento: …"), columnas `medic_modo`, `medic_aplicaciones`, `medicamentos` y `medic_fuera_de_lista` en `registros`, y la foto `medicamento` en Drive. Hay que pegar el `.gs` nuevo y crear una **Nueva versión**.
- Las planillas modelo se generan en el teléfono sin librerías externas (escritor `.xlsx` propio).

## Novedades 3.5

- **Guía, COTA y cantidad en cada COTA**: al leer el QR, el app muestra el Nº de guía, el Nº de COTA y la cantidad de animales declarada **prellenados y bloqueados** (no se pueden editar: se incentiva leer el QR). Si el QR no se pudo leer (escaneo de 30 s o imagen ilegible), los tres campos se habilitan y son **obligatorios** a mano. La suma de animales de todas las guías se compara con la lectura del bastón (`control.declarado_vs_baston`) y, si no coincide, pasa al paso de inconformidades.
- **Fotos apaisadas → retrato**: cualquier foto que se cargue (precinto, guía, animal, botón, nacimiento, acta) y venga en horizontal se gira 90° en sentido antihorario antes de guardarla.
- **Paso de inconformidades** (nuevo, entre el detalle y la revisión): aparece solo si hay algo que revisar; si no, se pasa directo a la revisión y al guardado. Casos: (1) las guías declaran una cantidad distinta de la del bastón/archivo; (2) la cantidad contada no coincide con la lista; (3) animales del bastón sin peso de báscula. En (1) y (2) se puede **volver y corregir** o escribir una **justificación obligatoria**. En (3) se puede **buscar en la base de datos el último peso** de cada animal (hasta 60 días antes de la fecha del registro, el más reciente; necesita conexión) y, para los que sigan sin peso, elegir **escribir el peso**, usar el **promedio** de los pesados del registro o **dejarlos sin peso** (con justificación). Prioridad fija: báscula › histórico › elección del usuario. Cada animal guarda `peso_fuente` (`bascula` / `historico` / `manual` / `promedio`), el registro guarda `datos.inconformidades` (con justificación) y `datos.pesos_completados`; la revisión y el PDF lo muestran (en la lista de pesos: `(h)`, `(m)`, `(p)`). En la base, la GMD de `animales` y la búsqueda de pesos históricos usan **solo pesos reales de báscula**.
- **Pesaje simple** (nuevo tipo `pesaje_simple`, grupo pasto): cargar uno o muchos archivos de báscula sin conteo, sin bastón, sin acta ni inconformidades. El app solo toma IDE y peso. Sirve para alimentar la base de datos con pesajes de rutina.
- **Archivos Excel**: los archivos del bastón y de la báscula pueden ser `.xlsx` (primera hoja), además de CSV/TXT. Se leen en el teléfono sin librerías externas.
- Servidor 3.5: nuevo tipo `pesos` (consulta de últimos pesos por IDE), columnas `peso_fuente`, `peso_origen_fecha` y `peso_origen_registro` en `ids_individuales`; `inconformidades`, `justificaciones`, `cantidad_sin_peso_bascula`, `pesos_historico`, `pesos_manual`, `pesos_promedio` y `declarado_vs_baston` en `registros`; el CSV de IDE en Drive agrega `peso_fuente` y `peso_origen_fecha`. Hay que pegar el `.gs` nuevo y crear una **Nueva versión** de la implementación.

## Novedades 3.4

- **Base de datos de trazabilidad**: `ids_individuales` pasa a ser el libro de eventos por animal (una fila por animal y por registro, también para mortalidad, nacimiento, pérdida de botón y actas de no arreados), con hora, guía, COTA, propietario/establecimiento de origen y destino de la COTA, y, cuando el archivo de la báscula los trae, raza, sexo, categoría, proveedor y nacimiento. Nueva hoja **`animales`** (una fila por IDE: estado activo/salido/muerto, estancia/lote/piquete actual, primer y último evento, pesos de entrada y salida, ganancia total y GMD, guía/COTA/proveedor de entrada, muerte y causa), reconstruida desde el libro de eventos después de cada registro (y a mano con `reconstruirAnimales`). La hoja `cotas` agrega `modo` (qr/manual), `cantidad_animales`, `peso_promedio_kg` y `respondente`. El CSV de IDE en Drive incluye las columnas extra. Todo está explicado en **`Base_de_datos_trazabilidad.docx`** (también `.md`) para TI.
- **Lectura de QR**: en cada COTA hay tres opciones, "Escanear QR", "Foto del QR" y "Subir imagen" (archivo del teléfono o de la computadora). Si el escaneo no lee en 30 segundos, o la imagen no se puede decodificar, el app avisa y ofrece reintentar o cargar a mano el **Nº de guía y el Nº de COTA** (los dos obligatorios); esos campos solo aparecen después de un intento fallido. La COTA cargada a mano se marca como `modo: manual` en el JSON, la planilla, la revisión y el PDF, y alcanza para publicar; la foto de la primera página de la guía sigue siendo obligatoria.

## Novedades 3.3

- El correo de destino por defecto pasa a ser **lucasmoller@ypoti.com** (app y servidor). Los teléfonos que ya tenían el anterior se actualizan solos al abrir el app, salvo que se haya escrito un correo propio en Configuración.
- COTAs: en cada COTA son obligatorios **el QR leído** (con la cámara o con la foto del QR; el número escrito a mano ya no alcanza) **y la foto de la primera página de la guía**.
- **Varios archivos de bastón y varios de báscula**: los botones aceptan varios archivos a la vez (o de a uno, varias veces) y aparecen como fichas con su cantidad y una ✕ para quitar cada uno. Los del bastón se consolidan entre sí por IDE; los de la báscula entre sí por IDE y peso (si una IDE se repite con peso distinto, vale el último cargado y se avisa). El resultado es el mismo que si todo hubiera venido en un solo archivo. En el JSON: `datos.baston.archivos[]`, `datos.bascula_archivos[]` y `archivo_balanza.archivos[]`.
- **Entradas y salidas (y entradas RIP / confinamiento): valen solo los animales del bastón.** La báscula aporta únicamente el peso de cada uno (unión por IDE, tipo PROCV/left join); los animales que están en la báscula pero no en el bastón se descartan (no entran en la lista, en el conteo, en el peso promedio ni en el PDF; solo queda la cantidad en `datos.conciliacion.descartados_bascula`). La barra y los avisos muestran: animales del bastón, con peso, sin peso y el % con peso; se avisa únicamente de los que están en el bastón y no tienen peso. Si no se cargó bastón, se usa la lista de la báscula como antes. El pesaje de auditoría no cambia (solo báscula, varios archivos permitidos).

## Novedades 3.2.2

- PDF de mortalidad en **una sola página**: datos del animal (botón, causa, **lote y piquete** tal como los cargó el informante, ubicación, enlace a Google Maps, observaciones), debajo el mapa del Paraguay y la imagen satelital lado a lado, y abajo las dos fotos (animal y botón) una al lado de la otra, escaladas para entrar en el espacio restante.

## Novedades 3.2.1

- Mapa de la mortalidad: los botones "Cancelar" y "✓ Usar este punto" pasan a la barra superior, siempre visible (en algunos teléfonos la barra de abajo quedaba tapada por el navegador), y el lienzo ya no puede empujar la barra fuera de la pantalla. Nuevo botón "🛰 Satélite / 🗺 Mapa" para alternar entre OpenStreetMap y la imagen satelital de Esri World Imagery.
- PDF de mortalidad: el mapa macro del Paraguay marca el punto siempre (si la coordenada cae fuera del país, se dibuja en el borde con la leyenda "fuera del mapa" en vez de desaparecer) y a la derecha va una **imagen satelital** centrada en el lugar con un círculo de 20 km de radio, escala de 5 km y el punto marcado. La imagen se baja al guardar el registro (o al publicarlo / abrirlo, si en ese momento hay señal) y queda guardada en el JSON como `adjuntos.imagen_satelite`, así el PDF se genera igual sin conexión; si nunca hubo señal, el PDF lo aclara y la imagen se agrega sola al regenerarlo con conexión. El servidor la guarda también como foto suelta en Drive (`..._satelite.jpg`).

## Novedades 3.2

- **Acciones por deslizamiento** en "Registros en este teléfono": deslizando un registro hacia la izquierda aparecen JSON, PDF, Editar y Borrar (los borradores: Editar y Borrar; los informes: PDF y Borrar). Borrar pide confirmación y avisa si el registro todavía no está en la base de datos.
- **Animales no arreados** (pesaje de auditoría): primero se responde si quedaron animales sin pasar por el corral; si sí, se piden la cantidad (obligatoria), el peso medio estimado (opcional), las caravanas/botones identificados cuando fue posible (opcional, uno por línea), el retiro/lugar, el motivo por el que no se pudo hacer el pesaje (obligatorio), fotos, capataz, auditor y conformidad. En el JSON `datos.faltantes {cantidad, peso_medio_estimado_kg, ids[], identificados, sin_identificar, lugar, motivo, capataz, auditor, conformidad}`; en la planilla, hoja `faltantes` (una fila por caravana identificada, o una sola fila con la cantidad si no se identificó ninguna) y columna `faltantes_peso_medio_kg` en `registros`.
- **Informe de trazabilidad** (botón en la pantalla de inicio): se elige estancia y período, se escribe la contraseña de la estancia (o la maestra) y el informe aparece en la lista de registros con el estado "Generando…" (o "Esperando señal" si no hay conexión; se genera solo al volver). El app consulta la base de datos (nuevo tipo de pedido `consulta` en el servidor, que devuelve los registros publicados de esa estancia en el período, con camiones, COTAs, faltantes y enlaces), y arma un PDF apaisado al estilo del cierre mensual: resumen del período y una tabla por tipo de evento para todo el período (entrada pasto, salida, entrada RIP, entrada confinamiento, pesaje de auditoría, mortalidad, nacimiento, pérdida de botón) con informante, fecha y hora, lote/piquete, chapa(s), guía(s), COTA(s), establecimiento de origen/destino según la COTA, cabezas, animales en archivo, peso promedio, causa de muerte, madre, etc. En cada fila hay un **ícono de cámara** (enlace a la carpeta de fotos del registro en Drive) y un **ícono de caravana** (enlace al CSV con las identificaciones y pesos del registro; en mortalidad, a la foto del botón). Tocando el informe listo se abre el PDF.
- Para que esos enlaces existan, el servidor ahora guarda cada foto como archivo suelto en Drive (carpeta `fotos_<registro>` dentro de la carpeta de la estancia) y la lista de IDE como `<registro>_ids.csv`, y agrega a `registros` las columnas `url_fotos`, `url_ids`, `url_foto_boton`, `cantidad_fotos` y `hora_registro`, más la hoja `fotos` (una fila por foto). Los registros publicados antes de esta versión no tienen esos enlaces (el ícono sale gris).

## Novedades 3.1

- Estancias: se agrega **Cerro Memby** (contraseña propia) y la opción **"Otra…"** para escribir a mano el nombre de la estancia o retiro; esos registros se publican con la contraseña "Otra" (ver `contrasenas_por_estancia.txt`). En Drive se crea la subcarpeta con el nombre escrito.
- Lote y piquete: el bloque aclara que no son obligatorios y que el lote se completa solo cuando lo registrado corresponde a un lote específico de ControlPasto, entero y sin desbaste.
- Entrada y salida: hasta **3 fotos de precinto por camión** (cámara o galería, con quitar); en el JSON `adjuntos.fotos_precinto[i]` pasa a ser una lista por camión y `datos.camiones[i].fotos_precinto` trae la cantidad.
- Entrada, salida, entrada RIP y entrada confinamiento: dos archivos, **bastón** (solo IDE, opcional) y **báscula** (IDE y peso). El flujo previsto: cargar el bastón, guardar como borrador, y otro día cargar la báscula; el app concilia las dos listas con barras (bastón, báscula, en ambos) y el **% de IDE que coinciden**, listando las que están solo en el bastón (sin pesar) o solo en la báscula (no leídas). Para cerrar el registro hace falta al menos un archivo; la lista final (`datos.animales`) es la unión con el campo `fuente` ('ambos' / 'bascula' / 'baston'); además `datos.baston {nombre, cantidad, ids}`, `datos.conciliacion {baston, bascula, en_ambos, solo_baston[], solo_bascula[], porcentaje}` y en la planilla `cantidad_bascula`, `cantidad_baston`, `conciliacion_pct`, `solo_baston`, `solo_bascula` (y columna `fuente` en `ids_individuales`). El PDF separa la tabla de la báscula de las listas "solo en el bastón" / "solo en la báscula".
- Pesaje de auditoría: sección **"Animales no arreados o faltantes en corral"** según el Manual de Procedimiento Operativo: se cargan a mano (IDE obligatoria, peso estimado opcional), con retiro/lugar, motivo, fotos (hasta 6), nombre del capataz del retiro y del auditor, y la conformidad de ambos. Esos animales **no** entran en la lista de la báscula ni en `ids_individuales`; van en `datos.faltantes` y `adjuntos.fotos_faltantes`, en la hoja nueva `faltantes` de la planilla (una fila por animal) y en el PDF como "Acta de novedades". El app rechaza una IDE no arreada que también figure en la báscula.

## Novedades 3.0.1

- Lector del archivo de la balanza probado con exportaciones reales de Tru-Test (`;` y `,`), XR5000 (líneas terminadas en CR), archivos con columna `IDV` antes de `IDE`, IDE con espacio ("600 010001073200" → 600010001073200), encabezados con acentos mal codificados, pesos con coma decimal, tabulaciones, archivos solo con IDE y archivos sin encabezado. Solo la IDE es obligatoria: si el archivo no trae columna de peso, o si algunos animales vienen sin peso (vacío o 0), el app lo carga igual y muestra un aviso en rojo con las IDE sin peso; el promedio y el total se calculan solo con los pesados; el JSON lleva `datos.cantidad_sin_peso` y `control.sin_peso`, el PDF marca "sin peso" en la lista y agrega un aviso, y la planilla tiene la columna `cantidad_sin_peso`.
- La COTA y la guía "del archivo" se toman solo cuando la columna trae un único número (las balanzas suelen guardarlo en la primera fila); si cada animal trae un número distinto (historial de compras), no se usan para el cruce con el QR.

## Novedades 3.0

- "Lote (como en ControlPasto)" y "Piquete (nombre de la pastura)" salen de los datos generales y se preguntan al inicio de cada módulo de pasto (en el JSON: `lote_controlpasto` y `piquete`; en la planilla, columna `piquete`).
- Entrada y salida ya no preguntan origen ni destino (están en la guía). Cada COTA lleva, además del QR, una foto de la primera página de la guía (`adjuntos.fotos_guia[]`, columna `foto_guia` en la hoja `cotas`). "Entrada de animales" pasa a llamarse "Entrada pasto" (la clave `entrada` no cambia).
- Nacimiento pide foto del nacimiento (`adjuntos.foto_nacimiento`).
- Mortalidad pide la ubicación de lo ocurrido: ubicación del teléfono (GPS), punto elegido en el mapa (mapa de OpenStreetMap si hay señal; sin señal se pueden escribir las coordenadas). En el JSON `datos.ubicacion {lat, lon, precision_m, fuente}`; en la planilla `ubic_lat`, `ubic_lon`, `ubic_precision_m`, `ubic_fuente`; en el PDF y en el correo va el punto en el mapa y el enlace a Google Maps.
- Pesaje de auditoría pide la cantidad contada a mano y la compara con el archivo (igual que entrada/salida).
- Los módulos se separan en "Pasto" e "Intensivo · solo Ypoti" (el segundo grupo aparece solo con la estancia Ypoti). Nuevos: **Entrada RIP** (origen misma propiedad → lote ControlPasto + piquete; otra propiedad → camiones + guías; conteo + pesaje; destino Lote BovinOS + Piquete) y **Entrada confinamiento** (animal propio o boitel; propio → misma propiedad [recría tradicional → lote ControlPasto + piquete; RIP → lote BovinOS + piquete] u otra propiedad; boitel → propietario; boitel u otra propiedad → camiones + guías; conteo + pesaje; destino Lote Confinamiento BovinOS + Piquete Confinamiento). En el JSON: `grupo` ('pasto'/'intensivo'), `datos.propiedad`, `propietario`, `origen_tipo`, `origen_sistema`, `origen_lote`, `origen_piquete`, `destino_lote`, `destino_piquete` (y `lote_controlpasto`/`piquete` = destino). Mismas columnas en la planilla.

## Novedades 2.1

- Entrada y salida: una misma subida puede tener varios camiones (chapa + foto del precinto de cada uno, botón "+ Agregar otro camión") y varias guías/COTAs (botón "+ Agregar otra COTA"; cada una con su QR). El app controla que la COTA del archivo de la balanza esté entre las cargadas y que la suma de animales declarados en todas las COTAs coincida con los contados. En la planilla hay hojas nuevas `camiones` y `cotas` (una fila por camión / por COTA) y columnas `cantidad_camiones`, `cantidad_cotas`, `total_declarado_cotas`. En el JSON: `datos.camiones[]`, `datos.cotas[]` y `adjuntos.fotos_precinto[]`; `chapa_camion` y `cota_nro` siguen existiendo con los valores unidos por " / ".

## Novedades 2.0

- Borradores: se puede cargar de a poco, tocar "Guardar borrador" y seguir después desde el inicio.
- Campo opcional "Lote ControlPasto" en todos los tipos de registro.
- Del archivo de la balanza se importan solo el ID y el peso (tolera archivos de distintas balanzas).
- Las fotos se pueden sacar con la cámara o elegir de la galería del teléfono.
- Mortalidad: el botón se escribe a mano y la causa se elige de la lista oficial.
- Nuevos tipos: "Pesaje de auditoría" (nombre, estancia, lote, archivo CSV) y "Pérdida de botón electrónico" (botón a mano + foto).
- Pantalla final: botón verde "Guardar en Banco de Datos" (pide la contraseña de la estancia) y, más abajo, "Generar archivos y compartir" (PDF + JSON por WhatsApp, correo u otra app).
- Registros viejos: se abren desde el inicio, se pueden editar y volver a publicar; cada cambio queda en el historial (en el app, en el JSON y en la hoja "log" de la planilla).
- "Importar varios (JSON)": agrega nuevos y reemplaza repetidos / solo nuevos / reemplazar todo. "Exportar todos (JSON)" para pasar registros entre teléfonos.

## Archivos

- `index.html`, `sw.js`, `manifest.webmanifest`: el app. Subirlos al repositorio de GitHub Pages (reemplazar `index.html`).
- `servidor_apps_script.gs`: el servidor (Google Apps Script). Pegar todo el contenido en el proyecto existente y publicar con
  Implementar > Administrar implementaciones > lápiz > Versión "Nueva versión" > Implementar (la URL /exec no cambia).
- `contrasenas_por_estancia.txt`: contraseñas de publicación. NO subir al repositorio.

## Base de datos (Google Sheets, en la carpeta "Banco de datos trazabilidad")

- Hoja `registros`: una fila por registro (si se edita, la fila se reemplaza y sube `version`). Columnas nuevas al final: `lote_controlpasto`, `version`, `modificado_en`, `actualizado_en_servidor`, `nombre_archivo_balanza`.
- Hoja `ids_individuales`: una fila por animal (ide, peso_kg, lote, versión).
- Hoja `log`: historial de cada registro (creado, editado — qué cambió —, autorizado, recibido/actualizado en el servidor).
- Los PDF y JSON quedan en Drive, en una subcarpeta por estancia; las versiones editadas llevan sufijo `_v2`, `_v3`, …
