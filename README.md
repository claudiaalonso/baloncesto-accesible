# Baloncesto Accesible

Juego de baloncesto para Windows con el reglamento FIBA, pensado para jugar con el teclado y un lector de pantalla (NVDA, JAWS o Narrador). Todo lo que pasa en la pista se oye en 3D: los botes, los pases, el aro, la red, el silbato, la bocina y el público. Narran el partido voces neuronales en castellano, con un narrador, un ayudante que te avisa de lo que te toca hacer y un analista.

## Descargar

**[Descargar la última versión (BaloncestoAccesible.zip)](https://github.com/claudiaalonso/baloncesto-accesible/releases/latest/download/BaloncestoAccesible.zip)**

Aquí solo está siempre la última versión.

## Instalar y jugar

1. Descarga el zip y descomprímelo donde quieras (por ejemplo, en el escritorio).
2. Abre la carpeta `BaloncestoAccesible` y ejecuta `BaloncestoAccesible.exe`.
3. La primera vez, el juego te propone *Aprende a jugar*: una lección práctica de unos minutos con las cuatro teclas. Después está siempre en el *Tutorial*, con más lecciones y todos los sonidos.

No hace falta instalar nada más. Mejor con auriculares, por el sonido 3D. Las instrucciones completas están en el archivo `LEEME.md`, dentro de la carpeta del juego, y la ayuda de las teclas, en el propio juego (F1 durante un partido y *Controles* en el menú principal).

## Si Windows o el antivirus avisan

El juego es seguro, pero no está firmado (el certificado cuesta dinero cada año), y Windows y algunos antivirus desconfían de los programas nuevos sin firma. Es un falso aviso:

- **Para que Windows no avise**: antes de descomprimir, sobre el zip pulsa la tecla Aplicaciones (o Mayúsculas+F10), elige *Propiedades* y, en la pestaña *General*, ve con Tab hasta la casilla *Desbloquear*, márcala con Espacio y pulsa *Aceptar*. Después descomprime.
- **Si sale «Windows protegió su PC»**: ve con Tab hasta *Más información*, pulsa Intro y luego elige *Ejecutar de todas formas*.
- **Si el antivirus lo pone en cuarentena**: en *Seguridad de Windows*, *Protección contra virus y amenazas*, *Historial de protección*, elige el aviso del juego y, en *Acciones*, *Restaurar* o *Permitir en el dispositivo*. Con otro antivirus, búscalo en su cuarentena, restáuralo y añade la carpeta del juego como excepción. Si puedes, cuéntanos qué antivirus usas y el nombre del aviso: así le pedimos que lo corrija.

Las actualizaciones que instala el propio juego no deberían volver a dar el aviso de Windows.

## Cómo se juega: cuatro teclas

El juego mueve a tu jugador y tú decides qué hacer cuando la voz te avisa:

- **Espacio**: en ataque, tirar; en defensa, robar. Y cuando el rival se pasa el balón cerca de ti, suena un silbido corto: Espacio enseguida mete la mano en el pase.
- **A**: pasar al compañero más libre.
- **X**: en ataque, entrar a canasta; en defensa, taponar.
- **C**: regatear al defensor que te tapa.
- **M** dice el marcador y **R** repite lo último.

Las ayudas (tirar sin medidor, sacar por ti, salir de la zona, tirar si se acaba la posesión, los avisos...) vienen activadas y se quitan una a una en *Opciones*.

## Qué tiene

- Partido contra el ordenador, con tres dificultades y una dificultad automática que se adapta a ti.
- Liga ACB con Copa del Rey, playoffs y Euroliga, temporada tras temporada.
- Ligas propias: crea la liga que quieras, de cualquier país; el juego busca sus equipos y pabellones en internet, o los escribes tú.
- Mi carrera: un solo jugador, desde la cantera hasta lo más alto.
- Copa del Mundo FIBA con las selecciones, con su clasificación previa como en la FIBA (en casa y fuera).
- Partida en línea contra otra persona, en tu red o por internet sin abrir puertos del router, y con chat de voz.
- Entrenamiento, concurso de triples, pizarra del entrenador y logros.

## Actualizar a una versión nueva

Tu partida no se pierde al actualizar: desde la 0.62.0, tu configuración, tu liga, tu carrera, tus logros y tus plantillas se guardan en tu carpeta de usuario de Windows (`%APPDATA%\BaloncestoAccesible`), fuera de la carpeta del juego.

- **Con el actualizador** (desde la 0.61.0): al abrir el juego te avisa si hay una versión nueva y la instala solo. También en el menú principal, *Buscar actualizaciones*.
- **Con el enlace de descarga**: descomprime el zip nuevo donde quieras. La versión nueva encuentra tu partida.

Si vienes de una versión anterior a la 0.62.0, la primera vez que abras la nueva te ofrecerá traer tu partida de la copia antigua (la busca en el escritorio, las descargas, los documentos y tu carpeta de usuario). Se copia, no se mueve.

## Cambiar los nombres de los jugadores

En el menú principal, *Plantillas*: eliges el equipo y el jugador y cambias su nombre, su apellido, su dorsal o su posición, y también el nombre del equipo. El narrador dice el nombre nuevo al momento, y puedes oír cómo lo dice y corregir su pronunciación. Al cambiar un apellido no se pierden sus estadísticas, lesiones ni lo que ha mejorado entrenando.

## Créditos

Los sonidos son grabaciones con licencia libre (créditos en `sonidos\CREDITOS.txt`, dentro del juego) y las voces son de Piper (créditos en `voces\LEEME.txt`).
