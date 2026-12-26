# El prompt

Cópialo completo, cambia lo que está entre `[corchetes]` y pégalo en Claude Code, abierto en una carpeta vacía.

**Necesitas:** [Node.js](https://nodejs.org) 20 o superior, Google Chrome, [ffmpeg](https://ffmpeg.org/download.html) y, si quieres salir en el video, una toma tuya en vertical y sin editar. Si te falta algún programa, el prompt le pide a la IA que te ayude a instalarlo. **Sale:** un storyboard, tres variantes para escoger y, con tu aprobación, un video MP4 vertical.

```text
Haz un video vertical que muestre la misma toma dos veces al mismo tiempo: «Antes», cruda, y «Después», editada, con luz de color y un estilo de texto distinto en cada frase. Debajo, un tablero muestra todos los estilos en bucle. La edición es la protagonista y se demuestra sola.

MIS DATOS
- Marca: [nombre]. Logo: [logo.png con fondo transparente]. Cuenta: [@micuenta]
- La toma: [toma.mp4, vertical, de unos 25 segundos, yo hablando a la cámara, sin textos ni cortes]. Si no la tengo, usa un avatar.
- A quién le hablo: [dueños de negocios que publican videos]
- Qué se compara: [la misma toma, sin editar y editada]. Rótulos: [Antes] y [Después]
- Lo que se dice, frase por frase: [mi guion, o el de abajo]
- Palabra para comentar: [ESTILO] y qué recibe la persona: [cuál estilo le queda a su marca]
- Colores: [los míos, o los de aquí]
- Duración: [27 segundos]. 1080x1920, 30 cuadros por segundo.
La toma tiene que ser cruda de verdad. Si ya trae textos encima, avísame y pídeme la original: no los tapes.

ANTES DE EMPEZAR
- Revisa si tengo Node.js 20 o superior, Google Chrome o Chromium, y ffmpeg con libx264. Si falta algo, muéstrame una sola lista: qué es, para qué sirve, cuánto pesa y si cuesta. Instálalo solo cuando te diga que sí (winget en Windows, Homebrew en Mac, el gestor de paquetes en Linux).
- Con mi permiso, instala en esta carpeta puppeteer-core y, si hace falta el avatar, three y guarda en fuentes/ las letras en woff2, con licencia abierta. El video no debe depender de internet.
- Todo tiene que correr igual en Windows, Mac y Linux: arma las rutas con path.join y busca Chrome donde lo pone cada sistema.
- Si falta un dato de MIS DATOS, pregúntamelo en un solo mensaje. No inventes cifras, clientes, testimonios, funciones ni resultados. Lo que sea de ejemplo, dímelo.

LA COMPOSICIÓN, FIJA TODO EL VIDEO (x, y, ancho, alto, en píxeles)
- «Antes»: 59, 536, 400 x 697, esquinas de 36. La toma tal como salió de la cámara.
- «Después»: 432, 234, 586 x 1039, esquinas de 40. Más grande y montada sobre la otra. Todas las frases van aquí adentro, entre 450 y 940 de ancho y entre 750 y 1070 de alto: sobre el pecho, nunca sobre la cara.
- Tablero de estilos: 255, 1290, 560 x 560, esquinas de 64. Es adorno: nada importante depende de él, porque la aplicación tapa esa zona.
- Rótulos en Outfit 800, encima de cada cuadro: 74 px el de «Después» y 64 el de «Antes». El de «Después» queda a unos 200 px del borde de arriba: es la única excepción a la zona segura, porque el video se entiende sin él.
- Fondo: degradado de #FFD02A a #FFAE00 con la luz de una ventana inclinada, hecha de cuadros crema al 62 %, borrosos, que se mueven muy despacio. Sombra corrida 26 px a la derecha y 30 abajo, marrón #A85C00 al 50 %.

LAS ESCENAS
La persona no se corta nunca: la toma sigue de largo y solo cambian las frases. Entre paréntesis va el estilo.
1. 0,0-2,6 · «esta / Versión / usa la misma toma cruda» (selección)
2. 2,6-4,8 · «SOLO CAMBIA / la edición» (contorno). Termina con el destello.
3. 4,8-6,2 · «más / Elegante» (dorada)
4. 6,2-7,7 · «le da / Más Cine» (firma)
5. 7,7-9,1 · «a tu negocio» (óvalo)
6. 9,1-10,5 · «sin perder / Fuerza» (brasa)
7. 10,5-12,0 · «En Ninguna / Frase» (a mano)
8. 12,0-16,5 · SIN FRASE. En «Después» aparecen tres pantallas de un editor inventado, grandes y en ángulo.
9. 16,5-18,5 · «Lo mejor es que / sirven para» (subrayado)
10. 18,5-20,2 · «todos / estos / negocios» (acento), con tres iconos que saltan desde abajo: tienda, tijeras y cubiertos.
11. 20,2-21,7 · «Mira abajo / los estilos» (letras). La persona señala el tablero.
12. 21,7-23,2 · «ELIGE HOY / tu favorito» (contorno, en otro color)
13. 23,2-27,0 · «comenta / ESTILO / @micuenta» (selección) y mi logo. Todo puesto antes de los 24,2 s y quieto hasta el final.
Con mi grabación mandan mis palabras: transcríbela, dame la transcripción para corregirla y haz que cada palabra aparezca cuando la digo. En el nuestro, que dura 22,3 s, cinco frases quedaron por debajo de un segundo: se ve ágil, pero cuesta leerlas. Aquí van con más aire.

LOS ESTILOS DE TEXTO
La línea fuerte llega casi al ancho disponible, entre 95 y 150 px; las otras miden entre 0,5 y 0,8 de ella, y nunca menos de 56. «em» es el tamaño de la letra. Las líneas van apretadas y a veces montadas, pero se leen las dos.
- SELECCIÓN. Arriba, pluma (Kaushan Script). La fuerte, Outfit 800 azul #1B34F0 dentro de una caja blanca girada medio grado. La caja nace como una raya vertical y se abre a los lados en 0,34 s; las letras salen del centro. A los 0,22 s saltan dos tiradores con bolita, abajo a la izquierda y arriba a la derecha. Debajo, el resto se escribe con cursor, una letra cada 0,05 s.
- CONTORNO. Mayúsculas blancas y, debajo, letra gruesa con degradado amarillo a naranja que corre despacio y un halo naranja pegado. Detrás, el signo @ repetido tres veces, enorme, solo en línea fina: aparece, se apaga cuando entra la frase y vuelve con la línea fuerte.
- DORADA. Pluma en degradado rosado a carmín, 1,25 veces la medida normal, que pasa de borrosa a nítida en 0,26 s. Un bucle fino abraza la primera letra.
- FIRMA. Pluma en dorado, letra por letra, una cada 0,035 s, con el mismo bucle.
- ÓVALO. La frase sube palabra por palabra y un óvalo de trazo irregular, amarillo, la encierra en 0,42 s. Las puntas se cruzan, como a mano.
- BRASA. Bodoni Moda itálica 800, 1,2 veces, en degradado de amarillo a naranja y rojo que se mueve, con halo rojo corto. Se enciende con un parpadeo.
- A MANO. La primera línea cruza desde la izquierda y frena en 0,4 s. La segunda, Caveat 700, 1,5 veces, celeste e inclinada 3 grados, se escribe letra por letra.
- SUBRAYADO. La frase entra de golpe, un poco angosta, y se estira con un rebote. Un marcador amarillo, más grueso en el centro, la subraya en 0,5 s.
- ACENTO. Tres líneas apretadas; la del medio, Instrument Serif itálica amarilla, corrida a la derecha y montada sobre las otras.
- LETRAS. Cada letra entra girando 24 grados y subiendo, una cada 0,045 s. La segunda línea se desliza desde la derecha.
- Solo en el tablero: barrido (cruza a toda velocidad), sube (palabra por palabra), cartel (Anton dorada entre dos líneas de DM Mono), pluma blanca que se escribe, hielo (Bodoni celeste) y menuda (serif fina).
Entradas de 0,3 a 0,4 s con frenada larga; salida en 0,05 s, justo antes de la frase siguiente. Lo que cruza rápido deja su huella: suma una copia por cada 3 px de recorrido, repartidas en medio cuadro. Al llegar una línea nueva, las de arriba suben un poco y el bloque queda centrado.

LA EDICIÓN DE «DESPUÉS»
- Sube el contraste a 1,16 y la saturación a 1,12. Encima, un tinte multiplicado: ámbar #FFB000 a la izquierda, azul #3A55FF a la derecha y azul violeta #4A4FD8 arriba y abajo. Luego suma, en modo pantalla, una lámpara ámbar a la izquierda y otra azul a la derecha.
- El tinte respeta a la persona: marca su cabeza y sus hombros, y ahí déjalo casi blanco con bordes muy suaves. Si no, la piel queda azul.
- Acercamiento lento hacia la cara, de 1 a 1,03 en cada frase.
- Detrás de cada frase, una sombra ovalada muy suave, casi negra, al 64 % en el centro. Es lo que hace legible la letra sobre la ropa.
- Destello, una sola vez: una luz amarilla entra desde la esquina de abajo a la derecha, cubre el cuadro en 0,28 s y se va en 0,1. Tapa el cambio de frase.

EL TABLERO
Quince teclas en tres columnas, azul #1429D8 con borde claro que brilla hacia adentro. Cada una muestra un estilo con una frase propia («Texto firme», «Una firma Elegante», «EN GRANDE», «Pasa Rápido»). Se repite cada 2,97 s: arranca de cerca, a 1,46 y borroso, se aleja en 1 s y las teclas del centro empiezan primero. Cuando todo llegó, se queda quieto.

LAS TRES PANTALLAS (escena 8)
Un editor inventado, gris oscuro, sin marcas ni parecido con uno real: 1,1 s de cuadrícula de estilos que se desplaza; 0,9 s de línea de tiempo con un estilo elegido; y el resto, una palabra que cambia de naranja a amarillo mientras gira una rueda de color. Van inclinadas, como si se grabara el monitor. Entran y salen con un desenfoque de 0,15 s.

SI NO HAY GRABACIÓN: EL AVATAR
Haz con three.js un personaje propio, de vinilo mate, frente a una pared gris con luz plana y fea: es la toma cruda. Cabeza grande, manos con gestos (abre, señala, junta, invita), boca que se mueve con las sílabas del guion, parpadeo y respiración. Expórtalo aparte como toma.mp4 y trátalo igual que una grabación.

QUE SE LEA, POR ENCIMA DE CUALQUIER EFECTO
- Tamaños mínimos en 1080 de ancho: frase 72 px, palabra suelta 150 px, texto de apoyo 56 px, llamada a comentar 66 px; peso 600 o más.
- Contraste mínimo con el fondo, medido en el peor cuadro: 4,5:1 en frases grandes y 7:1 en texto de apoyo.
- Cada frase queda entera y quieta 0,3 s por palabra, y nunca menos de 1 s. Mídelo con código, desde que termina de entrar hasta que empieza a salir. La escena se puede mover; la frase, no.
- En vertical, todo lo importante va entre los 270 y los 1440 px de alto y entre los 64 y los 940 px de ancho: el resto lo tapan los botones de la aplicación. Nada cruza por encima de un texto mientras se lee.
- Deja aire alrededor de cada letra en máscaras y recortes: las tildes, la ñ, la «g» y el «¿» son lo primero que se corta.
- El cierre queda completo y quieto al menos 2,5 s: logo, «Comenta», la palabra y mi cuenta.

CÓMO SE DIBUJA
- Una página con un solo lienzo <canvas> del tamaño final y una función dibuja(t) que pinta el segundo t completo, sin depender del cuadro anterior. El mismo t da siempre la misma imagen, en cualquier orden.
- Prohibido Math.random, Date, setTimeout y las animaciones de CSS. Para el azar, una función con semilla.
- Tres archivos: datos.js (textos, colores, logo y tiempos), efectos.js (piezas que se repiten) y escenas.js. Cambiar una frase no debe tocar el dibujo.
- Espera a que carguen letras e imágenes antes del primer cuadro. Lo que no cambia se dibuja una vez y se reutiliza.
- La toma se lee por cuadros, no reproduciendo el video: adelantar un <video> no siempre cae en el cuadro exacto. ffmpeg la pasa a JPG a 30 por segundo y la página carga solo los que necesita, por grupos.
- «Antes» y «Después» leen el mismo cuadro de la misma toma, con el mismo reloj, siempre. Si se desfasan, la comparación pierde sentido.
- estilos.js guarda cada estilo de texto como una receta: letra, tamaño de cada línea, color, entrada, ritmo y adorno. Las frases grandes y el tablero usan las mismas recetas.

CÓMO SE EXPORTA
- Un servidor local de Node en 127.0.0.1 y puppeteer-core abren Chrome sin ventana. No captures la pantalla: es lo más lento.
- La página pide dibuja(i/30) y codifica cada cuadro ahí mismo con VideoEncoder (WebCodecs): avc1.640029, 40 Mb/s variables, por procesador, formato annexb y un cuadro clave al empezar cada parte. Espera cuando haya más de 2 cuadros en cola y manda los trozos a Node en orden, con fetch.
- Trabaja por partes de 60 cuadros, cada una en su archivo. Si Chrome se cierra, ábrelo y sigue en la parte que falta.
- ffmpeg une las partes en orden (con -r 30 antes de la entrada, porque el H.264 suelto no trae tiempos) y deja el MP4: H.264 yuv420p, -crf 18, etiquetas bt709, 30 cuadros por segundo, faststart, sin audio salvo la voz de mi grabación.
- Compara un cuadro del MP4 con el mismo cuadro del lienzo. Si un color plano cambia más de 3 niveles de 255, o si Chrome no trae H.264, manda cada cuadro como PNG a ffmpeg con scale=out_color_matrix=bt709:out_range=tv.

TRES PASOS, SIN SALTAR NINGUNO
Primero escribe en una frase el propósito: quién mira, qué se lleva y qué hace después. Una escena que no le sirva a esa frase, sobra.
1. STORYBOARD. Dibuja con el mismo código del video un cuadro final por escena, a tamaño real, y júntalos en una hoja con el segundo, el texto y qué pasa. Muéstramela y detente hasta que la apruebe.
2. VARIANTES. Con el storyboard aprobado, dibuja las escenas 1, 2, 6 y 13 en tres versiones que se distingan de verdad: A, el amarillo y azul de aquí; B y C, con otro fondo, otra luz sobre la toma, otra letra base y otros colores en cada estilo. Ponlas lado a lado, con letra (A, B, C…). Puedes recomendar una; elijo yo, o te pido combinar.
3. VIDEO. Solo con el storyboard y la variante aprobados. Antes del final, saca un borrador a la mitad del tamaño para revisar el movimiento. Cada versión lleva número nuevo (video_v1.mp4, video_v2.mp4); nunca reemplaces una anterior.
El video no lleva música ni efectos, salvo que los pida. Si uso mi grabación, conserva mi voz limpia y nada más: ffmpeg la copia al unir las partes. Con avatar, el archivo sale mudo y te digo cómo cambiarlo: mismo nombre de archivo, misma duración y tres medidas (cabeza y hombros).

ANTES DE MOSTRARME ALGO
Mira tus propias imágenes; no respondas de memoria. Con un solo «no», corrige y vuelve a mirar.
1. A 200 px de ancho, ¿leo todas las frases sin esfuerzo? ¿Ninguna está tapada, cortada o montada sobre otra?
2. ¿Cada frase cumple tamaño, contraste, tiempo y zona segura, medidos?
3. ¿Hay un color que manda y puedo señalar de dónde viene la luz? ¿Las sombras le hacen caso?
4. ¿Alguien que no conoce la marca entiende sin sonido qué es y qué hacer?
5. ¿Ningún cuadro parece plantilla, diapositiva o calcomanía?
Con el video hecho, además:
6. Saca 6 cuadros por segundo y míralos todos. Mira de a uno los 6 anteriores y los 6 posteriores a cada corte: busca saltos, bordes sin pintar y destellos que no pusiste.
7. Dibuja el mismo segundo dos veces, con otros en medio: deben salir idénticos.
8. Comprueba con ffprobe tamaño, duración, 30 cuadros por segundo y que no haya más audio que mi voz, si la hay.
9. ¿«Antes» y «Después» muestran el mismo gesto en todos los cuadros? ¿Alguna frase tapa la boca o los ojos?
Al entregar, dime qué revisaste y qué quedó sin resolver.

LÍMITES
Usa solo mis imágenes y lo que dibujes con código. Nada de generadores de video, plantillas, logos ni pantallas de otras empresas, ni cuadros de videos ajenos.
```
