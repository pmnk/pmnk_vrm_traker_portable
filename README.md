# PIM Tracker — Manual de Usuario (Edición Portable)

> **PIM Tracker es el nuevo nombre de VRM Tracker** desde la versión 0.2.7. Es el mismo programa, y conserva tus ajustes. El archivo todavía se llama `vrm_traker.exe`.

> 🌐 **Idioma / Language:** **Español** · [English](docs/MANUAL.en.md) · [日本語](docs/MANUAL.ja.md) · [简体中文](docs/MANUAL.zh.md)  
> Creado por **pmnk** • Twitch: [twitch.tv/thepmnk](https://www.twitch.tv/thepmnk)  
> Web oficial: [pmnkvt.com](https://pmnkvt.com) • Descargas portables: [github.com/pmnk/pmnk_vrm_traker_portable](https://github.com/pmnk/pmnk_vrm_traker_portable)  
> Guía visual con capturas: **[pmnkvt.com/guide](https://pmnkvt.com/guide?lang=es)**

**PIM Tracker** es una aplicación nativa de escritorio para **Windows 10/11** escrita en Rust que te permite animar **avatares 3D `.vrm`** (VRM 0.x y VRM 1.0), **avatares 2D por capas `.pmnk`** hechos con PIM RIG2D y **PNGTubers por micrófono** (PNG, GIF, WebP y secuencias de frames), **100% autónoma** (sin instalar Python, Unity ni librerías externas). Todos los trackers (cámara, manos, seguimiento por ratón y física) inician **desactivados por defecto** para que actives únicamente lo que quieras usar.

---

## Tabla de contenido

1. [Descarga, instalación y actualizaciones](#1-descarga-instalación-y-actualizaciones)
2. [Inicio rápido y controles de la ventana 3D](#2-inicio-rápido-y-controles-de-la-ventana-3d)
3. [Avatares: 3D (.vrm), 2D (.pmnk) y PNGTuber](#3-avatares-3d-vrm-2d-pmnk-y-pngtuber)
4. [Cámara IA, guía por ratón, teléfono y micrófono](#4-cámara-ia-guía-por-ratón-teléfono-y-micrófono)
5. [Seguimiento de manos 3D y bailes (.vrma)](#5-seguimiento-de-manos-3d-y-bailes-vrma)
6. [Apariencia, ropa, piel y poses](#6-apariencia-ropa-piel-y-poses)
7. [Expresiones faciales y atajos globales](#7-expresiones-faciales-y-atajos-globales)
8. [Salida limpia para OBS Studio y Discord](#8-salida-limpia-para-obs-studio-y-discord)
9. [Integración con Twitch (Canjes de Puntos + Chat)](#9-integración-con-twitch-canjes-de-puntos--chat)
10. [Idiomas y traducciones personalizadas](#10-idiomas-y-traducciones-personalizadas)
11. [Solución de problemas frecuentes](#11-solución-de-problemas-frecuentes)

---

## 1. Descarga, instalación y actualizaciones

### Descarga portable (recomendada)
1. Descarga **`VRM-Traker-v0.3.0-con-clave.zip`** desde [pmnkvt.com](https://pmnkvt.com) o desde el repositorio portable. Lleva contraseña para que el antivirus no lo bloquee al bajarlo: **`pmnk123`**.
2. Descomprime la carpeta en cualquier ubicación con permisos de escritura (por ejemplo `C:\VRM-Traker\`).
3. Ejecuta **`vrm_traker.exe`**.
   - **Instancia única:** si intentas abrir `vrm_traker.exe` cuando ya está ejecutándose, enfoca automáticamente tu ventana abierta en lugar de abrir copias repetidas.
   - Si Windows SmartScreen muestra *«Windows protegió su PC»* la primera vez, pulsa **Más información → Ejecutar de todas formas**.

### Estructura de carpetas
| Archivo / Carpeta | Función |
|---|---|
| `vrm_traker.exe` | Ejecutable principal nativo de Windows. |
| `portable.flag` | Activa el modo portable (guarda todo dentro de `data/`). |
| `tracking_models/` | Modelos neuronales MediaPipe ONNX (rostro 478 pts y expresiones, cuerpo 33 pts y manos 21 pts) y motor ONNX Runtime. |
| `locales/` | Idiomas oficiales integrados (`es.json`, `en.json`, `ja.json`, `zh.json`). |
| `data/config/` | Tu configuración, biblioteca de rutas `.vrm`/`.vrma`, reglas de Twitch y posiciones (`config.json`). |
| `data/languages/` | Tus traducciones personalizadas `.json`. |
| `data/models/` | Carpeta sugerida para guardar modelos `.vrm` si lo deseas. |
| `data/cache/` | Caché temporal para descargas de actualizaciones. |

### Actualizaciones sin perder tus datos
- Ve a **Ajustes → Actualizaciones** y pulsa **Buscar actualizaciones**.
- Al actualizar, tu carpeta `data/` (modelos recientes, `.vrma`, ajustes e idiomas propios) **se conserva intacta**. Al abrir el programa se comprueba solo: si hay una versión nueva verás un punto rojo en **Ajustes**. No se instala nada sin que lo pidas.
- Se cambian el programa, los idiomas y los modelos de seguimiento. Si algo falla, sigues con la versión que tenías. *(Hasta la 0.1.8 el botón solo renovaba los idiomas: con la 0.1.9 ya funciona, también al actualizar desde una versión anterior.)*
- **Si tu antivirus bloquea el programa:** no lo abras. Comprueba que lo descargaste de pmnkvt.com o del GitHub oficial y cuéntanoslo en [pmnkvt.com/feedback](https://pmnkvt.com/feedback). Para reponerlo, copia la última versión sobre tu carpeta: `data/` se conserva.

---

## 2. Inicio rápido y controles de la ventana 3D

Al abrir **PIM Tracker** verás dos ventanas:
- **Panel de Control:** se abre a pantalla completa; desde **Inicio** puedes activar/apagar en 1 clic tu avatar, cámara, micrófono, salida OBS, Twitch y poses rápidas.
- **Barra de arriba:** arrástrala para mover la ventana. A la derecha se cambia el idioma, junto a los botones de minimizar, maximizar y cerrar.
- **Cómo funciona:** cada parte del menú tiene este botón arriba, al lado del idioma. Enseña tres pasos cortos para usarla y un enlace a la [guía completa](https://pmnkvt.com/guide). Al principio sale abierto; ciérralo y no vuelve a salir hasta que lo pulses.
- **Tema:** en **Ajustes → Tema** eliges los colores del panel y de la barra del avatar: Neón, Negro puro, Menta, Atardecer, Sakura o Claro. En **Mi tema** pones dos colores y un fondo claro u oscuro, y el programa ajusta los demás para que todo se lea. **Copiar código** guarda tu tema en un texto corto: quien lo pegue tendrá tus colores. Tu personaje y OBS no cambian.
- **Ventana del Avatar (3D):** ventana flotante independiente lista para usar en tu escritorio o capturar en OBS *(por defecto NO se superpone sobre otras ventanas; puedes activar «Siempre encima» si lo deseas en **Apariencia → Ventana**)*. Con dos monitores se abre en el otro, para que el panel no la tape.

### Controles con el ratón sobre la ventana del avatar
| Acción | Control |
|---|---|
| **Girar cámara** | Arrastrar con clic izquierdo *(en modo sin bordes: clic derecho)* |
| **Mover personaje (X / Y)** | Arrastrar con clic derecho o botón central |
| **Acercar / Alejar (Zoom)** | Rueda del ratón *(rango ampliado hasta 14 m para modelos grandes)* |
| **Mover teclado 3D en vivo** | `Shift` + arrastrar con clic izquierdo (cuando el teclado virtual está visible) |
| **Acercar la «Vista manos»** | Rueda del ratón sobre el recuadro *(con la imagen acercada, arrastra para elegir qué parte se ve)* |
| **Cargar `.vrm` o `.vrma`** | Arrastrar y soltar el archivo directamente sobre cualquiera de las dos ventanas |

En la barra inferior de la ventana del avatar también tienes accesos rápidos para **Enfoque** (*Rostro / Busto / Cuerpo*), **Vista manos**, **Pose**, **Cámara** (mirar al frente, fijar cabeza, mover y girar), **Teclado 3D** y **Ocultar (OBS)**.

---

## 3. Avatares: 3D (.vrm), 2D (.pmnk) y PNGTuber

Cada tipo tiene su pestaña y recuerda lo que usabas. Mirar una pestaña no cambia el personaje: cambia cuando pulsas **Usar** o abres un archivo. También puedes pasar de uno a otro desde **Inicio**.

### Avatares 3D (`.vrm`)
1. Abre **Avatares → 3D (.vrm)**.
2. Pulsa **`+ Añadir avatares .vrm...`** o arrastra uno o varios archivos `.vrm` a la ventana.
3. **Sin duplicar archivos:** PIM Tracker guarda únicamente la ruta original de cada archivo y extrae su miniatura automáticamente.
4. Cambia entre vista **Tarjetas** o **Lista**, busca por nombre o creador y haz clic en **Usar** para cambiar de personaje al instante.

> **El programa enseña lo que sirve con tu avatar.** Con un 2D o un PNGTuber no salen las manos, los bailes, las poses, la física del pelo ni la iluminación 3D: una nota pequeña dice qué es solo de 3D. Todo vuelve al poner un `.vrm`, y tus ajustes se conservan.

### Avatares 2D por capas (`.pmnk`)
Son dibujos con movimiento, hechos con **PIM RIG2D**, mi otro programa gratuito: [pmnkvt.com/rig2d](https://pmnkvt.com/rig2d).
1. Abre **Avatares → 2D (.pmnk)** y pulsa **Abrir modelo .pmnk…**, o arrastra el archivo a la ventana.
2. **Se mueve con** la **Cámara**, con el **Ratón** o con los dos: manda la cámara mientras vea tu cara. La boca sigue también al micrófono.
3. **Expresiones:** Normal, Feliz, Enfado, Triste y Sorpresa. Ponlas con un clic, con una tecla o con un canje de Twitch. Con la cámara, también tus gestos mueven la cara.
4. **Tamaño y movimiento:** ajusta el tamaño, céntralo y elige si respira o se oscurece en silencio.
5. **Acciones de este modelo:** si quien lo hizo añadió las suyas en el modo Avanzado de PIM RIG2D, salen con su nombre. Púlsalas para ponerlas o quitarlas, o déjalas a medias con el deslizador.
6. **Colores:** en **Apariencia → Colores** cambias el pelo, los ojos, la piel, la cara o la ropa, cada uno por su lado, o todo a la vez. Se guarda para ese modelo y su archivo no se modifica.
7. **Datos del modelo** enseña quién lo dibujó y qué permite hacer con él. Si lo guardas otra vez en PIM RIG2D, aquí se actualiza solo.

### Modo PNGTuber (reactivo por micrófono)
Ideal si usas uno o varios PNGs sin cámara ni modelo 3D:
1. Abre **Avatares → PNGTuber (PNG)** y pulsa **Activar modo PNGTuber**.
2. Enciende tu micrófono y carga por estado **1, 2 o 4 imágenes** (`Callado`, `Hablando`, `Parpadeando callado`, `Parpadeando hablando`) en formato **PNG, JPG, GIF animado o WebP animado** (sincronizados).
3. **Secuencias de PNGs al hablar:** agrega 2 o más imágenes ordenadas (o arrastra 3+ imágenes a la ventana) y elige entre **Ciclo animado (FPS)** o **Por volumen del micrófono** (silencio → suave → fuerte / gritando).
4. **Física 2D por voz:** rebote vertical al empezar a hablar, *Squash & Stretch*, respiración suave, temblor al gritar, atenuación en silencio (estilo Discord Reactive) e inclinación opcional hacia el ratón.
5. **Estados, atajos y Twitch:** crea perfiles y estados ilimitados con teclas globales propias, salida transparente OBS a 60 FPS en 2do plano y canjes de Twitch (incluso para cambiar temporalmente de 3D a un PNGTuber meme y volver solo).
6. **Colores:** en **Apariencia → Colores** cambias el brillo, la saturación o el tono de todas las imágenes del perfil. Tus archivos no se modifican.

---

## 4. Cámara IA, guía por ratón, teléfono y micrófono

### Cámara y seguimiento facial (IA 478 puntos)
- Ve a **Cámara y Voz → Cámara**, elige tu webcam y pulsa **Encender cámara**.
- **La cámara no se enciende sola** al abrir el programa. Si quieres que lo haga, marca **Encender cámara al abrir el programa**.
- **Privacidad por defecto:** tu video real permanece oculto y solo se muestra la malla facial 3D (puedes activar *Mostrar mi rostro real* si deseas verlo al calibrar).
- Pulsa **Centrar mi rostro** mirando al frente, con la cara tranquila, para calibrar el ángulo `0°` y tus expresiones.
- **Expresiones de tu cara** (activado de serie): el personaje sonríe, se enfada, se pone triste o se sorprende contigo, y su boca copia la forma de la tuya. También funciona con el teléfono como cámara.
  - **Intensidad:** súbela si te cuesta que reaccione; bájala si exagera.
  - **Si pone una cara que no es la tuya**, quédate un segundo con la cara tranquila y pulsa **Centrar mi rostro**: el programa aprende así cómo es tu cara en reposo.
  - **Compruébalo** en **Opciones avanzadas y telemetría**: hay una barra por cada expresión.
  - Tu modelo `.vrm` tiene que incluir esas expresiones. Si no las trae, esa parte no cambia.
- La vista previa muestra los **FPS reales** de tu webcam. Si son menos de 25, añade luz: el seguimiento irá más fluido.
- Si el parpadeo por cámara falla con gafas o poca luz, puedes desactivar **Seguimiento de ojos por cámara** para usar parpadeo automático natural.

### Guía por ratón cuando no hay cámara
- Si apagas la cámara o no se detecta tu rostro y activas la opción **Seguir el ratón con la cabeza (cuando la cámara está apagada)** (desactivada por defecto en instalaciones limpias), el avatar girará suavemente la cabeza hacia donde muevas el cursor en pantalla.

### Usar el teléfono como cámara
Tu teléfono puede hacer de webcam: mueve la cara, los brazos y las manos del personaje. La imagen va directa a tu PC, por tu red o por el cable USB, sin pasar por internet.

1. En el PC, ve a **Cámara y Voz → Teléfono** y pulsa **Conectar teléfono**. Verás cuatro cifras y la IP de tu PC.
2. En un teléfono con Android 8 o posterior, instala la app **PIM Tracker Cámara** desde [pmnkvt.com/phone](https://pmnkvt.com/phone) o con el código QR del programa. La app solo conecta la cámara: sin PIM Tracker abierto en el PC no hace nada.
3. Conecta el teléfono al Wi-Fi del mismo router que tu PC. El PC puede ir por cable de red. Abre la app y escribe las cuatro cifras: solo las pide la primera vez.
4. Apoya el teléfono frente a ti, a la altura de la cara, y deja la app abierta.

- **Botones de la app:** **Solo malla** oculta tu imagen en el teléfono y deja las líneas de la cara, los brazos y las manos. **Cambiar** pasa de la cámara frontal a la trasera. **Oscurecer** deja la pantalla casi negra mientras la cámara sigue. El botón del **globo** cambia el idioma de la app: español, inglés, japonés o chino.
- **Por cable USB, sin Wi-Fi:** toca **Usar el cable USB** en la app y sigue los pasos. El teléfono comparte su Internet con el PC por el cable, y la app encuentra el PC por ahí. Si lo enchufas con la cámara en marcha, se pasa sola al cable. Con el Wi-Fi del teléfono apagado, el PC puede gastar tus datos móviles.
- **iPhone o sin instalar la app:** en el programa, abre **iPhone o sin instalar la app: usar el navegador** y apunta a ese código QR. El navegador avisará de que la conexión no es privada. Es normal: el certificado lo crea tu propio PC.
- **¿Vas a enseñar el panel en un directo?** Pulsa **Ocultar IP**, junto a la IP: sale como `x.x.x.x` en todo el programa y se tapa el código QR que la lleva dentro. El teléfono se conecta igual, y **Copiar** sigue copiando la IP real.
- **¿No encuentra el PC?** Si Windows pregunta si PIM Tracker puede usar la red, pulsa **Permitir**. Si en el panel sale un aviso rojo, Windows está bloqueando la conexión: el botón del aviso abre la lista donde se marca el permiso. Comprueba que el teléfono no esté en una red de invitados. Si sigue igual, toca **Escribir la IP del PC** en la app; el panel enseña una IP por cada conexión del PC (cable, Wi-Fi o USB). Si están ocultas, pulsa antes **Mostrar IP**.
- **Si ya usas una app de captura facial** (**iFacialMocap** o **Waidayo**): elígela en **App / Protocolo**, en la segunda tarjeta, pulsa **Activar conexión** y escribe en la app la IP que sale ahí. En iFacialMocap va en **Destination IP address**, sin el puerto; también puedes escribir en el panel la IP del teléfono. La app envía solo los gestos de la cara. Si algo falla, el panel dice por qué.
- Las apps que añaden una cámara a Windows, como **Iriun** o **Camo**, y la cámara virtual de OBS se eligen en la pestaña **Cámara**.

### Micrófono y Lip-Sync (vocales A/I/U/E/O)
- Ve a **Cámara y Voz → Micrófono y Boca**, elige tu micrófono y activa **Activar micrófono en vivo**.
- Ajusta **Volumen del micrófono**, **Filtro de ruido de fondo** (línea amarilla en el medidor) y **Apertura máxima de boca** para que la boca se mueva natural al hablar sin abrirse de más.

---

## 5. Seguimiento de manos 3D y bailes (.vrma)

### Modos de manos (**Manos y Bailes → Tracking de Manos**)
- **Teclado + Ratón:** muestra un teclado y un ratón 3D frente al avatar en las poses **De pie relajado**, **Sentado (escritorio)** y **Sentado descansando**. Al escribir, cada tecla la pulsa el dedo que le toca y se ilumina; con el ratón, los dedos índice y medio pulsan los botones. El teclado tiene 61 teclas y sigue la posición de las tuyas, así que vale para cualquier idioma, con la Ñ incluida. Las teclas F1 – F12, el teclado numérico y las flechas también mueven las manos. Puedes ajustar la altura, la distancia, la inclinación y, por separado, el tamaño del teclado y del ratón. En **Cámara y Voz → Teléfono** eliges si te siguen el teclado, el ratón o un **mando compatible con Xbox**.
- **Mando:** al conectar un mando compatible con Xbox, el avatar deja el teclado y el ratón y sujeta un mando 3D: mueve los sticks y pulsa los botones y gatillos contigo. Al desconectarlo, vuelven el teclado y el ratón. Ajusta su tamaño (0.8x – 1.4x), altura, distancia e inclinación en **Manos y Bailes**. Se ve en las mismas poses que el teclado, y no durante los bailes. Un mando de PlayStation o Switch necesita un programa que lo haga pasar por Xbox.
- **Vista manos:** un recuadro en una esquina enseña las manos desde arriba, con el teclado o el mando, mientras tu personaje sigue de frente. También sale en OBS. Enciéndela en la barra del avatar o en **Apariencia → Poses y Posición → Manos vistas desde arriba → Encima del personaje**, donde eliges la esquina y el tamaño (25 – 70 %). Viene apagada, y se oculta en los bailes y en las poses sin teclado ni mando.
  - **Acércala o aléjala** (50 – 300 %) con la rueda del ratón sobre el recuadro. Con la imagen acercada, arrastra para elegir qué parte se ve. El teclado y el mando guardan cada uno su medida, y también tienes los deslizadores en **Apariencia → Poses y Posición** y en el botón **Cámara** de la barra del avatar.
  - **Aparte, en OBS:** las manos salen por su propia dirección y las colocas donde quieras de tu escena. Pasos en el apartado 8.
- **Colores:** al final de **Manos y Bailes → Tracking de Manos** eliges los del teclado y el ratón (carcasa, teclas y luces) y los del mando (carcasa, empuñaduras, sticks y luces). Los botones A, B, X e Y conservan los suyos. **Restablecer colores** vuelve a los originales.
- **Cámara (Manos):** el avatar copia tus brazos enteros frente a la webcam: hombros, codos, muñecas, giro de la palma y los 21 puntos de cada mano. Funciona en todas las poses; durante un baile manda el baile. Si tus manos salen de la imagen, el avatar vuelve poco a poco a su pose.
  - **Colócate** de forma que se vean los hombros y, si puedes, los codos. No hace falta que se vea todo el cuerpo.
  - **Compruébalo** en el recuadro de esa misma página o en la vista previa de **Cámara y Voz → Cámara**: dibujan tus brazos en vivo.
  - **Si va lento,** mira los FPS que marca la vista previa. Con poca luz, muchas webcams bajan de 30 a 15 FPS y todo el seguimiento se nota más lento: añade luz delante de ti.
  - **Si se pierden los dedos,** acércate: de lejos y con las manos de canto, el brazo se sigue pero los dedos no.
- **Desactivado:** mantiene las manos relajadas según la pose elegida.

### Bailes rítmicos y animaciones `.vrma` (**Manos y Bailes → Bailes y Animaciones**)
- Incluye **8 bailes grabados a personas reales:** Macarena, Salsa, Twist, Cabbage Patch, Charlestón, Baile de los pajaritos, Danza india y Danza libre. Ajusta su **Velocidad** (0.5× – 1.5×), su **Energía del baile** y si se repiten en **Bucle**.
- **El baile que pones aquí para al salir de la pestaña.** Para que siga mientras usas otra parte del programa, ponlo desde **Twitch → Lanzador** o con un canje.
- Si tenías reglas de Twitch con los bailes de la 0.2.4 o anteriores, siguen funcionando: cada una lanza ahora uno de estos.
- **Biblioteca `.vrma` y renombrado:** pulsa **`+ Añadir animaciones .vrma...`** (o arrastra un `.vrma` a la ventana). Al importar, PIM Tracker te pide un **nombre personalizado** (proponiendo el nombre del archivo en lugar del genérico `"Animation"`) y además puedes pulsar **Renombrar** en cualquier baile guardado. Tus bailes aparecen directamente en la cuadrícula **Tus bailes personalizados (.vrma)** y en el selector **Bailar** de Twitch.
- **Posición de cámara al bailar:** configura una posición por defecto para todos los bailes o una específica por cada baile (*Cuerpo completo*, *Plano medio*, *Rostro* o *Posición personalizada* con **Capturar posición actual**). Al iniciar el baile, la cámara se mueve suavemente y al terminar **regresa a tu posición original**.
- Al abrir el programa **nunca arranca bailando** aunque hayas dejado un baile activo al cerrar.

---

## 6. Apariencia, ropa, piel y poses

La sección **Apariencia** enseña las pestañas que sirven con tu avatar:
- **Iluminación** (solo 3D): 4 estilos rápidos (*Anime Natural*, *Cálido*, *Neón Gamer*, *Suave Pastel*) más controles de luz principal, relleno, sombras toon, brillo de bordes, sombra en el suelo, exposición y saturación.
- **Ojos y Texturas** (solo 3D): cambia los ojos, la cara, el pelo, la piel o la ropa de tu modelo. Se guarda por separado para cada modelo y tu archivo `.vrm` no se modifica.
  - **Piel:** seis estilos (*Porcelana*, *Rosada*, *Maquillada*, *Natural*, *Con pecas* y *Con brillo*) con rubor, labios, contorno, pecas y poros, cada uno con su deslizador. **Luz: De estudio** ilumina a todo el personaje con una luz suave; con **La de «Iluminación»** manda esa pestaña. **La del modelo** lo quita todo.
  - **Resplandor** (`0 – 1.5`) enciende una luz propia con un halo, ideal para los ojos, que también puede subir y bajar sola. **Brillo**, **Saturación** y **Teñir** cambian el color.
  - **Texturas:** pulsa **Guardar textura…** para sacar el dibujo en PNG, píntalo en tu programa y cárgalo con **Cambiar imagen…** (PNG, JPG o WebP). No muevas después ese archivo: el programa lo lee desde donde lo guardaste.
  - **Nombre:** ponle uno a una textura (por ejemplo «Mechas») para elegirla en los canjes de Twitch. Las que se llaman igual cambian juntas, también en otros modelos.
  - **Quitar con el canje «Dejar calvo»:** aparece en las texturas del pelo. Desmárcalo si esa textura es un gorro, unas orejas o un adorno.
  - **Restablecer todo el modelo** le devuelve su aspecto original.
- **Físicas** (solo 3D): todo lo que se mueve solo.
  - **Ropa con movimiento real:** la ropa del modelo cuelga, se arruga y choca con el cuerpo. Viene apagada, porque usa más procesador: en uno de 8 núcleos, cerca de un 3 % en **Normal** y un 9 % en **Fino**. Solo se mueven las partes cuyo nombre dice que son ropa; en **Prendas** eliges cuáles y de qué tela es cada una (algodón, punto, vaquera, seda, cuero o nailon).
  - **Calcular con:** el **Procesador** deja la gráfica libre para el juego. Con la **Gráfica**, lo que gasta la ropa en el procesador baja casi a la mitad; si el juego ya la tiene al máximo, puede perder algún fotograma.
  - **Con el ratón, sobre la ropa:** en la ventana del avatar, haz clic y arrastra para **tirar de ella** o **echarle agua**. **Mover la cámara** deja el ratón como siempre.
  - **Se puede romper:** si tiras mucho, se abre. En el pecho y las caderas no se abre nunca. **Arreglar la ropa** la deja como nueva, y con **Se arregla sola** los rotos se cierran poco a poco.
  - **Agua:** **Cubo de agua** (de 30 a 1000 ml, cada vez en un sitio distinto), **Lluvia** y **Secar**. La ropa mojada se oscurece, gotea y se seca sola en los minutos que digas.
  - **Física y movimiento corporal natural:** los hombros y la columna acompañan a la cabeza, con respiración y cambios de peso.
  - **Física del cabello y ropa (SpringBone + Colisiones):** opcional, para los modelos que traen esos huesos.
    - Compatible con **VRM 0.x** (`secondaryAnimation`) y **VRM 1.0** (`VRMC_springBone`).
    - Al abrir un modelo, el programa mide la forma de su cuerpo y la suma a los colisionadores que traiga, para que el pelo, la ropa y los brazos lo atraviesen menos.
    - Puedes activarlo/desactivarlo cuando quieras y regular su suavidad (`0.25 – 1.80`).
- **Colores** (2D y PNGTuber): brillo, saturación y tinte del dibujo, como se explica en el apartado 3.
- **Fondo:** pon algo detrás de tu personaje. El modelo 3D y la imagen 2D llevan cada uno el suyo.
  - **Elige uno de los 8 incluidos** o carga el tuyo con **Añadir archivo…**, o arrastrándolo a esta pestaña. No muevas después ese archivo: el programa lo lee desde donde está.
  - **Formatos:** imágenes PNG, JPG, WebP, BMP y HDR; GIF y WebP animados; y vídeos MP4, MOV, MKV, WebM, WMV y AVI, sin sonido. Solo en 3D, también fotos y vídeos de 360° y escenas GLB o glTF.
  - **Dónde se ve:** en la ventana del avatar, en OBS o en los dos. Con un fondo en OBS, la salida deja de ser transparente.
  - **Ajustes:** llena la pantalla, acércalo, muévelo, desenfócalo, oscurécelo o ponlo como en un espejo. Cada fondo recuerda los suyos.
  - **Alrededor, 360°:** la foto o el vídeo rodea al personaje y gira con la cámara. En las escenas 3D, el suelo se pone solo bajo los pies; desde aquí las giras, las mueves o cambias su tamaño.
  - **Color de la ventana:** lo que se ve cuando no hay fondo. El verde y el azul sirven para capturar la ventana en OBS.
- **Efectos:** el contorno y 23 efectos de cámara. Se ven en la ventana del avatar y en OBS, con el modelo 3D y con la imagen 2D.
  - **Toca uno para ponerlo** y otra vez para quitarlo. Puedes juntar varios, y cada uno tiene su deslizador de fuerza. **Quitar todos** los apaga de una vez.
  - **Contorno** pone un borde alrededor de tu personaje para que resalte. Elige su color o **Arcoíris**, el **Grosor** y el **Resplandor**.
  - **Ojo de pez** tiene tres formas: redondo con fondo negro, redondo solo con el aro, o toda la ventana. En OBS, el fondo negro tapa lo que haya detrás; con **Redondo, solo el aro** se sigue viendo.
  - Los demás: **Cámara en mano**, **Bordes oscuros**, **Colores separados**, **Ensueño**, **Bajo el agua**, **Cinta VHS**, **Interferencias**, **Píxeles**, **Cómic**, **Blanco y negro**, **Cine antiguo**, **Arcoíris**, **Neón**, **Dibujo a lápiz**, **Cámara térmica**, **Holograma**, **Lluvia en el cristal**, **Latido**, **Remolino**, **Espejo**, **Caleidoscopio** y **Cabeza abajo**.
  - También puedes ponerlos como canje de Twitch, para que duren solo un rato.
- **Posición** (2D y PNGTuber): tamaño y sitio del dibujo en la ventana y en OBS.
- **Poses y Posición** (solo 3D): 5 poses predefinidas, el encuadre de la cámara y las manos vistas desde arriba.
- **Ventana:** modo siempre visible, sin bordes, fondo transparente, bloqueo de clics (*click-through*) y tamaños rápidos.
- La salida a OBS tiene ahora su propia sección en el menú: **OBS** (apartado 8).

---

## 7. Expresiones faciales y atajos globales

En la pestaña **Expresiones**:
1. Elige la **Duración del gesto**:
   - **Siempre:** queda fija hasta que la vuelvas a pulsar o elijas *Volver a cara neutra*.
   - **Temporal:** regresa sola a cara neutra después de los segundos configurados.
2. Asigna una **tecla rápida** a cada expresión (*Feliz*, *Enojado*, *Triste*, *Sorprendido*, *Neutral*) y a **Lengua fuera**. Los atajos funcionan en segundo plano incluso mientras juegas o usas otra aplicación.
3. En **Lengua** eliges cómo se mueve (*Quieta*, *De lado a lado*, *Arriba y abajo*, *Relamerse*, *Jadeo de perrito* u *Ondas*) y cuánto asoma (`50 – 300 %`). Funciona con los modelos de VRoid Studio. Si tu modelo trae su propio gesto de lengua, solo entra y sale.
4. En **Animaciones automáticas** puedes activar/desactivar Lip-Sync, seguimiento de ojos, seguimiento de cabeza por ratón, parpadeo automático, respiración y física de cabello.

---

## 8. Salida limpia para OBS Studio y Discord

Si quieres capturar **únicamente el avatar**, sea 3D, 2D o PNGTuber, sin que aparezcan botones, barras ni el panel de control:

1. Abre **OBS** en el menú. Ahí están las tres direcciones: el personaje, la pantalla de canjes y las manos.
2. Elige el modo de fondo:
   - **Fondo transparente real (PNG alfa):** ideal para superponer sobre tu juego en OBS sin usar filtro Chroma Key.
   - **MJPEG ultrarrápido:** con opción de fondo verde Chroma Key (`#00FF00`) para máxima fluidez.
   - Si tienes un fondo puesto en **Apariencia → Fondo**, OBS recibe al personaje con él. Apaga allí **En OBS** para volver a la transparencia.
3. Pulsa **Activar salida limpia OBS** y haz clic en **Copiar URL** (`http://127.0.0.1:18765/obs`).
4. En **OBS Studio**, añade una **Fuente de Navegador**, pega la URL y ajusta el ancho/alto a tu gusto.
5. **Puedes ocultar o minimizar la ventana del avatar sin pausar OBS:** PIM Tracker cambia automáticamente a renderizado GPU fuera de pantalla (FBO) para que la señal de OBS siga fluida sin interrupciones.
6. *(Opcional)* **Las manos en otra fuente:** en **Manos vistas desde arriba** elige **Aparte, en OBS**, copia su dirección (`http://127.0.0.1:18765/hands`) y añade otra **Fuente de Navegador** de 800 × 600. El personaje sigue saliendo por la suya, ya sin el recuadro. Quita **Con fondo y marco** si quieres solo las manos y el teclado o el mando, sin nada detrás. Para acercarlas, abre **Cámara** en la barra del avatar: aparece un recuadro que solo ves tú. Durante los bailes y en modo 2D no se ven.
7. *(Opcional)* **Imágenes, vídeos y sonidos de tus canjes:** en **OBS → Pantalla de canjes**, copia la dirección de la **Pantalla de canjes** (`http://127.0.0.1:18765/screen`) y añade otra **Fuente de Navegador** con el tamaño de tu escena (por ejemplo, 1920 × 1080), encima de todo. Para oír los sonidos por OBS, marca **Controlar audio vía OBS**.
8. **¿Capturabas la ventana del avatar por su título?** Se llama «PIM Tracker» desde la 0.2.7: vuelve a elegirla una vez en OBS.
9. *(Opcional)* Para usarlo en **Discord, Zoom o Meet**, pulsa **Iniciar cámara virtual** dentro de OBS.

---

## 9. Integración con Twitch (Canjes de Puntos + Chat)

Conecta tu canal para que tus espectadores activen bailes, expresiones, efectos y poses, o transformen a tu personaje en vivo. La sección **Twitch** tiene cuatro pestañas: **Reglas**, **Canjes**, **Eventos** y **Lanzador**.

### Reglas: qué hace cada canje o comando

1. Ve a **Twitch → Reglas**.
2. Pulsa **Iniciar sesión con Twitch**: se abrirá tu navegador para autorizar **PIM Tracker** en 1 clic (no necesitas crear apps ni configurar Client ID manualmente).
3. Al autorizar, PIM Tracker se conecta automáticamente a **EventSub** (canjes de Puntos del Canal) y al **Chat**, y carga la lista de tus recompensas activas.
4. Pulsa **`+ Nueva regla de Twitch`** para abrir el **Asistente paso a paso**:
   - **1. ¿Cómo se activa?** Con un **Canje de Puntos del Canal** (elígelo de la lista), con un **Comando de Chat** (ej. `!macarena`) o con un **Botón o tecla**, sin Twitch. Cualquiera de ellos puede tener además su propia tecla.
     - **¿Quién puede usarlo?** En los comandos: cualquiera, o solo suscriptores, VIP o moderadores (también varios a la vez), o solo tú. Tú puedes siempre. No se puede elegir a los seguidores, porque el chat de Twitch no dice quién lo es.
   - **2. ¿Qué hará el avatar?** Toca una casilla:
     - **Bailar** o **Animación .vrma:** elige también dónde se pone la cámara mientras dura.
     - **Expresión facial**, **Cambiar pose**, **Cambiar a PNGTuber / estado** y **Detener baile**.
     - **Cambiar color o textura:** toca una parte entera (pelo, ropa, ojos…) o una sola textura, que se ilumina en el avatar al señalarla. Después elige el color, cuánto tiñe y el resplandor. **Todo el avatar** y las partes enteras sirven también en 2D: con imágenes sueltas cambia todo el dibujo, y con un modelo `.pmnk`, también por partes.
     - **Dejar calvo:** quita todo el pelo. Si con él se va un gorro o unas orejas, tócalos para que se queden.
     - **Sacar la lengua:** elige cómo se mueve y cuánto asoma. Funciona con los modelos de VRoid Studio y con los que traen su propio gesto de lengua.
     - **Efecto de cámara:** cualquiera de ellos, o varios a la vez, con su fuerza.
     - **Lanzar algo:** tu avatar recibe el golpe y pone cara de sorpresa. Funciona con el 3D, el 2D y el PNG.
       - **22 a elegir:** los que manchan (tomate, huevo, tarta, bola de nieve, globo de agua), los líquidos del color que quieras (agua, slime, pintura), los que rebotan (pato de goma, chancla, martillo, pelota, pez, bola de papel, hueso, monedas, corazones, rosas, estrellas), los besos, que se quedan pegados, y las lluvias de confeti y de corazones.
       - **Imagen propia:** usa la tuya, mejor un PNG con fondo transparente.
       - Decides la cantidad, el tamaño, la fuerza del golpe, a dónde va, el volumen y cuánto dura la mancha.
       - En OBS se ve dentro del recuadro de tu avatar. El golpe suena en tu PC y también por la «Pantalla de canjes», si la tienes puesta en OBS.
     - **Ropa y agua:** **Lluvia**, **Secar la ropa** o **Arreglar la ropa**. El cubo está en **Lanzar algo → Agua**. Necesitan las **Físicas** encendidas en ese modelo.
     - **Leer el mensaje en voz alta:** una voz lee lo que escribe el espectador, sin internet ni coste, y el personaje mueve la boca. De entrada usa las voces de Windows; con **Descargar voces naturales** (unos 400 MB, una sola vez) tienes 10 voces mucho más humanas, 5 de mujer y 5 de hombre, en español, inglés, japonés y 28 idiomas más. El chino lo lee Windows, si tiene instalada una voz china. Son voces creadas con IA: avisa a tu público, por ejemplo en el título del canje, y no las uses para hacerte pasar por alguien. **Escuchar** las prueba solo en tu PC. Eliges la voz, el volumen, la velocidad, el tono, el máximo de letras y las palabras que no se leen. En **Gente a la que no se le lee nada** escribes los nombres de quien no quieras oír. Los enlaces no se leen, y si un mensaje no se puede leer (solo lleva enlaces o emojis, o está en un idioma sin voz), dice «Lo siento, no puedo leer esto». A las teclas pegadas («aaaaaaa») y a los textos copiados una y otra vez les contesta con una broma; si quitas esa opción, los lee una o dos veces. Las risas se leen. El canje tiene que pedir un texto; con un comando, lee lo que va detrás.
     - **Mostrar en pantalla:** una imagen, un GIF, un vídeo o un sonido encima de tu escena de OBS. Eliges un sitio fijo o al azar, el tamaño, cuántas salen y cómo entran. Necesita la **Pantalla de canjes** (apartado 8).
     - **Cambiar modelo .vrm:** elige otro de tus modelos por su retrato.
   - **3. ¿Con qué avatar funciona?** Con el modelo 3D, con la imagen 2D, con los dos o solo con los que marques en **Elegir modelos**. Así un mismo canje puede hacer una cosa con un modelo y otra distinta con otro. Si el canje lo creaste desde el programa, se apaga solo en Twitch cuando no sirve y se enciende al volver.
   - **4. Tiempo y enfriamiento:** cuánto dura y cuánto hay que esperar para repetirlo. En los comandos puedes poner además una espera para cada persona, así nadie lo repite sin parar y los demás sí pueden usarlo. Al acabar vuelven tu color, tu pelo, tu pose o tu modelo. Con **Sin límite**, el cambio se queda hasta que lo quites.
   - **Ver en el avatar mientras edito** enseña cada cambio al momento, también en OBS. Apágalo si estás en directo.
5. Usa **Probar** en cualquier regla para verificarla antes del stream. Mientras un cambio está puesto, su tarjeta enseña el tiempo que queda y el botón **Quitar**. Revisa el **Registro en vivo de Twitch** abajo.

### Eventos: seguidores, suscripciones, bits y raids

Tu personaje puede reaccionar solo, sin que nadie canjee nada. Ve a **Twitch → Eventos**, deja encendido **Escuchar lo que pasa en el canal** y elige un evento. Cada uno tiene su mensaje y sus acciones, y puedes usar las dos cosas o solo una.

**El mensaje**, el mismo para todos tus modelos:

- **Leer en voz alta**, **Escribir en OBS** o las dos cosas.
- Toca una frase hecha, como «@ana te ha seguido», o escribe la tuya. `{name}` es el nombre y `{amount}`, la cantidad. Si pones `@{name}`, la arroba se ve en pantalla y la voz no la dice.
- Con los bits y las suscripciones puede salir también el mensaje que escriba la persona.
- Para el escrito, arrástralo al sitio donde quieras que salga y elige el tamaño, los segundos, el recuadro, los colores y cómo entra. **Usar este aspecto en todos los eventos** lo copia a los demás, y cada uno conserva su imagen. Necesita la **Pantalla de canjes** (apartado 8).
- **Tipo de letra:** hay unas cuantas a mano y, en **Todas las de tu PC…**, cualquiera que tengas instalada en Windows.
- **Imagen, GIF o vídeo:** ponla encima, debajo, a un lado, de fondo o suelta en otro sitio. También puede ir dentro del recuadro. El vídeo se repite mientras dura el mensaje y su sonido sale por OBS.

**Lo que hace tu avatar**, con **+ Añadir acción**: un baile, un color, un efecto, lanzarle cosas… Puedes añadir varias, y cada una vale para todos tus modelos o solo para los que elijas.

| Evento | Desde cuánto puedes elegir |
|---|---|
| **Seguidor nuevo** | — |
| **Suscripción** nueva o renovada | Meses que lleva |
| **Suscripciones regaladas** | Cuántas de una vez |
| **Bits** | Cuántos |
| **Raid** | Cuánta gente llega |

- **Varias acciones distintas** salen a la vez: así juntas un baile y un color.
- **Varias de la misma clase:** sale la del mínimo más alto que se alcance. Con un tomate desde 1 bit y un martillo desde 1000, quien manda 1500 lanza el martillo. Si hay varios bailes con el mismo mínimo, sale uno al azar, y lo que hayas hecho para el modelo que llevas va antes que lo general.
- **Lanzar algo:** pueden caer más cosas cuantos más bits, más gente o más regalos.
- **Permiso para los seguidores:** si ya habías iniciado sesión con una versión anterior, pulsa **Dar permiso en Twitch** una vez. Lo demás llega por el chat, sin permisos nuevos y también sin iniciar sesión.
- Quien deja de seguirte y vuelve a seguirte no lo activa otra vez hasta que reconectes. Los nombres con palabras de tu lista de «Palabras que no se leen» no se dicen ni se escriben.
- **Probar todo** lo pone en marcha sin esperar a que pase de verdad.

### Canjes: créalos y cámbialos sin abrir Twitch

En **Twitch → Canjes** ves todos los canjes de tu canal.

- **`+ Nuevo canje`:** ponle nombre, precio, color, descripción y límites. Al crearlo, eliges qué hace.
- **Interruptor:** lo enciende o lo apaga en Twitch. Apagado, tus espectadores no lo ven.
- **Cambiar qué hace**, **Editar** y **Eliminar** están en cada canje.
- **Busca, filtra y ordena:** los activos, los desactivados, los que no hacen nada, los que sirven en 3D o en 2D, por nombre o por precio.
- **Apagar los que no sirven según uses 3D o 2D** viene activado. Los que apagas tú se quedan apagados.
- **Los que tienen 🔒** los creaste en la página de Twitch, y Twitch no deja que otro programa los cambie. Con **Editar** o **Eliminar** puedes abrirlos en Twitch o **Pasarlo a PIM Tracker**: eliminas el de Twitch y el programa crea uno igual al momento, que sigue haciendo lo mismo.
- **Permiso:** si ya habías iniciado sesión con una versión anterior, pulsa **Dar permiso en Twitch** la primera vez. Hace falta para crear y cambiar canjes.
- La imagen de un canje solo se puede poner en la página de Twitch.

### Lanzador: sin Twitch ni internet

En **Twitch → Lanzador** pones en marcha cualquier regla con un clic, estés o no en directo.

- **`+ Nuevo botón`** crea uno solo para ti, por ejemplo un sonido, un tomatazo o una lluvia de confeti.
- Con **✏** cambias lo que hace y le pones una tecla. Funciona también con un juego delante.
- Abajo está la dirección de la **Pantalla de canjes** para OBS.

> Nota: Los **Canjes de Puntos del Canal** requieren una cuenta de Twitch Afiliado o Partner. Los **Comandos de Chat (`!comando`)**, las raids, los bits y las suscripciones funcionan en cualquier canal incluso sin iniciar sesión, y el **Lanzador** no necesita ni canal.
>
> Los bailes que lanza el chat se ignoran con el 2D y con el PNGTuber. Si tienes oculta la ventana del avatar, el baile sale solo por OBS.

---

## 10. Idiomas y traducciones personalizadas

- Usa el menú de arriba a la derecha, o ve a **Ajustes → Idioma**, y selecciona entre los 4 idiomas integrados: **Español (`es`)**, **English (`en`)**, **日本語 (`ja`)** y **简体中文 (`zh`)**.
- **Crea tu propia traducción:** despliega *Crear o gestionar traducciones personalizadas (.json)*, descarga cualquiera de las plantillas oficiales, edita los textos en un editor de texto y cárgala con **Importar traducción (.json)...**. Se guardará en `data/languages/` y no se perderá al actualizar.

---

## 11. Solución de problemas frecuentes

- **La cámara no muestra mi rostro:** por privacidad el video real viene desactivado; solo se dibuja la malla facial. Si quieres ver tu video para encuadrar, marca *Mostrar mi rostro real* en **Cámara y Voz → Cámara**.
- **El modelo `.vrm` se ve muy grande o cortado:** usa la rueda del ratón sobre la ventana del avatar para alejarlo (hasta 14 m) o pulsa **Enfoque → Cuerpo** en la barra inferior.
- **El parpadeo tiembla o se queda cerrado (gafas / poca luz):** desactiva *Seguimiento de ojos por cámara* en **Cámara y Voz → Cámara** para usar parpadeo automático.
- **Los dedos no se mueven al escribir:** tienes ocultos el teclado y el ratón 3D. Enciéndelos en **Manos y Bailes → Tracking de Manos**.
- **El baile se para solo:** pasa al salir de su pestaña si lo pusiste ahí. Ponlo desde el **Lanzador** o con un canje.
- **El pelo atraviesa el pecho:** asegúrate de tener activada la casilla *Activar física de cabello y ropa* en **Apariencia → Poses y Posición**.
- **Mi vídeo de fondo no se abre:** los MP4 (H.264) funcionan en todos los equipos. Algunos WebM (VP8 y VP9) necesitan un complemento gratuito de Microsoft: la pestaña **Fondo** enseña un botón para conseguirlo.
- **No encuentro las manos, los bailes o la iluminación:** son solo para avatares 3D. Vuelven al poner un `.vrm`.
- **OBS ya no sale transparente:** tienes un fondo puesto. Apaga **En OBS** en **Apariencia → Fondo**.
- **No puedo crear canjes:** Twitch solo da puntos del canal a afiliados y socios; mientras tanto, usa comandos de chat o el **Lanzador**. Si ya tienes puntos, pulsa **Dar permiso en Twitch** en **Twitch → Canjes**.
- **La imagen o el sonido de un canje no sale en OBS:** añade la **Pantalla de canjes** como fuente de navegador (apartado 8) y comprueba que la salida OBS está activa.
- **Las voces naturales no se descargan:** pulsa otra vez **Descargar voces naturales**; sigue donde se quedó. Necesitas unos 400 MB libres. Mientras tanto, lee una voz de Windows.
- **No lee los mensajes en voz alta:** el canje tiene que pedir un texto al espectador. Se activa en **Twitch → Canjes → Editar → El espectador tiene que escribir algo**.
- **No aparecen mis canjes en Twitch:** verifica que hayas iniciado sesión con el botón morado **Iniciar sesión con Twitch** y pulsa **Actualizar canjes**.

---

*PIM Tracker — Desarrollado por **pmnk** ([twitch.tv/thepmnk](https://www.twitch.tv/thepmnk))*
