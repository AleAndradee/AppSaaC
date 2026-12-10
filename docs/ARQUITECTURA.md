# Arquitectura y plan de desarrollo: Asamblea y PictoVoz

> Estado: **propuesta con todas las decisiones tomadas; pendiente del visto bueno final para empezar la Fase 1**.
> Se basa en el prompt del cliente, en las 34 respuestas de `GUIA_CONTINUAR.md` y en los puntos A-G del apartado 12.

---

## 1. Resumen en una frase

Una app Android nativa (Kotlin + Jetpack Compose) que **funciona sin conexión**. Guarda todo en una base de datos local
dentro de la tablet. Habla con MP3 propios o, si no los hay, con la voz de Android. Está pensada para usarse en tablets
**compartidas por varios alumnos**, cada uno con su perfil y sus ajustes de accesibilidad.

---

## 2. Tecnologías

| Parte | Elección | Por qué |
|-------|----------|---------|
| Lenguaje | **Kotlin** | Lo pide el cliente y es el estándar en Android. |
| Interfaz | **Jetpack Compose + Material 3** | Respuesta 3. Hace fácil aplicar alto contraste, tamaños grandes y quitar animaciones. |
| Versión mínima | **Android 8.0 (API 26)** | Respuesta 2. |
| Orientación | **Solo horizontal** (`sensorLandscape`) | Respuesta 4. |
| Arquitectura | **MVVM**: pantalla, ViewModel y repositorio | Separa la interfaz de los datos y permite hacer tests. |
| Inyección de dependencias | **Hilt** | Simplifica crear la voz, la base de datos, etc. |
| Base de datos | **Room** (SQLite) **cifrada entera con SQLCipher** (`net.zetetic:sqlcipher-android`); la clave se genera al azar y se protege con el **Android Keystore** | Lo pide el cliente. Todos los datos se quedan en la tablet, cifrados (punto B). |
| Asincronía | **Corrutinas + Flow** | La interfaz se actualiza sola cuando cambian los datos. |
| Navegación | **Navigation Compose**, sin transiciones | Respuesta inmediata y sin animaciones. |
| Imágenes | **Coil** | Carga fotos y pictogramas descargados. |
| Audio MP3 | **MediaPlayer** de Android | Es sencillo y no añade librerías. |
| Voz sintética | **TextToSpeech** de Android, `es-ES` | Respaldo mientras no haya MP3 (respuesta 16). |
| Reconocimiento de voz | **SpeechRecognizer** de Android, `es-ES`, preferiblemente sin conexión | Respuestas 20 y 21. |
| Red (solo para ARASAAC) | **OkHttp + kotlinx.serialization** | Se usa únicamente para descargar pictogramas (respuestas 13 y 14). |
| Seguridad del PIN | **PBKDF2-HMAC-SHA256 + sal** (incluido en Android) | Respuesta 25. No necesita librerías externas. |
| Tipografía | **Andika** (OFL), incluida en `res/font` | Respuesta 29. |
| Tests | **JUnit** (lógica) + **tests de Compose** (pantallas, en el emulador) | Se ejecutan en el PC con Android Studio. |

---

## 3. Estructura del proyecto

Un único módulo `app`, organizado por capas y, dentro de la interfaz, por funcionalidades:

```
app/src/main/java/es/pictovoz/app/   (applicationId: es.pictovoz.app)
├── PictoVozApp.kt                 ← Application (Hilt)
├── MainActivity.kt                ← única Activity: horizontal, modo quiosco
│
├── core/                          ← servicios que usa toda la app
│   ├── voz/
│   │   ├── VozService.kt          ← decide entre MP3 y TTS, gestiona la cola y los subtítulos
│   │   ├── TtsEngine.kt           ← TextToSpeech es-ES: elegir voz, velocidad
│   │   ├── ReproductorMp3.kt      ← MediaPlayer
│   │   └── SubtitulosState.kt     ← último texto dicho (para la barra de subtítulos)
│   ├── escucha/
│   │   ├── EscuchaContinua.kt     ← SpeechRecognizer en bucle, con pausa mientras la app habla
│   │   └── ComandosVoz.kt         ← "agua", "baño", "ayuda", nombre de pictograma → acción
│   ├── seguridad/
│   │   └── HashPin.kt             ← PBKDF2 + sal, comparación en tiempo constante
│   ├── accesibilidad/
│   │   ├── TalkBackDetector.kt    ← saber si TalkBack está activo
│   │   └── LeerAlPasar.kt         ← Modifier que dice cada ficha al pasar el dedo
│   └── quiosco/
│       └── Quiosco.kt             ← fijar pantalla (startLockTask) y liberarla con el PIN
│
├── data/
│   ├── db/                        ← Room: AppDatabase, entidades, DAOs, migraciones
│   ├── semilla/                   ← datos de demo (alumnos, vocabulario, normas…)
│   ├── archivos/                  ← guardar fotos y MP3 en almacenamiento interno privado
│   ├── arasaac/                   ← cliente de la API de ARASAAC y paquetes
│   └── repositorio/               ← un repositorio por área (Perfiles, Pictos, Asamblea, Audio…)
│
├── domain/
│   ├── modelo/                    ← clases de datos limpias (Alumno, Pictograma, Norma…)
│   └── logica/                    ← lógica pura y fácil de probar:
│       ├── AnalisisPalabra.kt     ←   letras, vocales, consonantes
│       ├── CalendarioLogica.kt    ←   ayer / hoy / mañana
│       └── ReinicioDiario.kt      ←   ¿es un día nuevo? → reiniciar la Asamblea
│
└── ui/
    ├── tema/                      ← colores Fitzgerald, alto contraste, tamaños, Andika, sin ripple
    ├── comun/                     ← componentes: TarjetaPicto, BotonGrande, TecladoPin, BarraSuperior,
    │                                 BarraSubtitulos, BotonVolverIndice…
    ├── acceso/                    ← pantalla de perfiles + teclado PIN + recuperación por pregunta secreta
    ├── asamblea/                  ← portada, índice, las 9 secciones y el fin
    ├── comunicador/               ← tira de frase, frases rápidas, filtro, buscador y rejilla
    ├── cuidadora/                 ← panel con sus secciones
    └── accesibilidad/             ← diálogo de ajustes por alumno
```

---

## 4. Modelo de datos (Room)

Todo se guarda en la tablet (respuesta 27). Los archivos (fotos y MP3) van al **almacenamiento interno privado** de la app,
y en la base de datos solo se guarda su ruta.

### Perfiles y seguridad
| Tabla | Campos principales |
|-------|-------------------|
| `alumno` | id, nombre, edad (5-18), necesidad (TEA / VISION / AUDITIVA / MOTORA / NINGUNA), pinHash, pinSal, colorAvatar, dibujoAvatar, orden |
| `ajustes_alumno` | alumnoId, altoContraste, grande, leerAlPasar, subtitulos, controlVoz, velocidadVoz (0,6–1,1; empieza en 0,85), nombreVoz (vacío = automática) |
| `config_cuidadora` | (una sola fila) pinHash, pinSal, preguntaSecreta, respuestaHash, respuestaSal, intentosFallidos, bloqueadoHasta, quioscoActivo |

- Al **crear un alumno o cambiar su necesidad**, `ajustes_alumno` se rellena con los valores por defecto de esa necesidad.
  Son los mismos que en la demo (`CONDSET`):
  - TEA: todo desactivado.
  - Visión: alto contraste + grande + leer al pasar.
  - Auditiva: subtítulos.
  - Motora: grande + control por voz.

### Pictogramas y audio
| Tabla | Campos principales |
|-------|-------------------|
| `pictograma` | id, texto, categoría (PERSONAS / VERBOS / SUSTANTIVOS / ADJETIVOS / SOCIAL), origen (PROPIO / DIBUJO_CUIDADORA / FOTO / ARASAAC), claveDibujo, rutaImagen, arasaacId, paqueteId, visible, orden |
| `paquete` | id (colores / higiene), nombre, instalado, fechaDescarga |
| `audio_grabado` | clave (`picto:<id>` o `frase:<clave>`), rutaArchivo |

- Las **frases de la app** también pueden tener su MP3 (respuesta 17). Cada frase tiene una clave fija, por ejemplo
  `frase:saludo_asamblea` o `frase:normas_bien`. El panel de cuidadora mostrará la lista de frases para subir su MP3.

### Asamblea: contenido editable (respuesta 11)
| Tabla | Campos |
|-------|--------|
| `norma` | id, texto, pictoRef, zonaCorrecta (BIEN / MAL), orden |
| `actividad_agenda` | id, texto, pictoRef, orden |
| `palabra_dia` | id, palabra, silabas (p. ej. "CA-SA"), pictoRef, orden |
| `emocion` | id, texto, pictoRef, orden |
| `alumno_lista` | id, nombre, orden ← lista de "Pasamos lista", separada de los perfiles (respuesta 9) |

### Asamblea: estado del día (respuesta 7)
| Tabla | Campos |
|-------|--------|
| `estado_asamblea` | (una fila, común a la tablet) fecha, diaSemana?, diaMes?, mes?, año?, tiempo?, estacion?, palabraActual, numeroDia, normasColocadas, agendaHecha, ausentes |
| `emocion_alumno` | alumnoId, fecha, emocionId ← la emoción es por alumno |

- **Reinicio diario:** al abrir la Asamblea, si `estado_asamblea.fecha` no es hoy, se vacía todo y se guarda la nueva fecha.
- El calendario empieza **vacío** (respuesta 8). La cuidadora tiene el botón **"Poner fecha de hoy"**.

---

## 5. Pantallas y navegación

```
Perfiles (¿Quién eres?)
 ├─ toca alumno ──► Teclado PIN ──► App del alumno
 └─ toca Cuidadora ► Teclado PIN ──► App de cuidadora
                      └─ "¿Olvidaste el PIN?" ► Pregunta secreta ► PIN nuevo

App (barra superior fija: avatar · Asamblea · Comunicador · [Panel cuidadora] · Accesibilidad · Salir)
 ├─ Asamblea: Portada ► Índice ► {Normas, Calendario, Tiempo, Estaciones, Palabra, Número,
 │                                Pictoagenda, Lista, Emociones} ► Fin ► (Comunicador)
 ├─ Comunicador
 ├─ Panel cuidadora (solo con el rol de cuidadora)
 └─ Diálogo Accesibilidad (siempre visible)
Barra de subtítulos fija abajo (grande si el alumno tiene "subtítulos").
```

- En el rol de cuidadora hay un **"alumno activo"**, como en la demo: es el alumno al que se aplican la edición y los ajustes.
- **Salir** vuelve a la pantalla de perfiles. Con el modo quiosco activo, salir de la app (no solo del perfil) pide el PIN de cuidadora.

---

## 6. Voz

```
decir(texto, clave?)
  1. Si suena algo, se corta (no se acumulan voces).
  2. Se publica el texto en SubtitulosState (barra de subtítulos).
  3. ¿Hay un MP3 para la clave? → MediaPlayer
     Si no → TextToSpeech es-ES, con la velocidad del alumno (0,85 por defecto) y la voz elegida
     o la "más natural".
  4. Mientras habla, la escucha continua se PAUSA, para que la app no se oiga a sí misma.
```

- **"Voz más natural":** entre las voces `es-ES` instaladas, se elige la de mayor calidad que **no necesite red**.
- **TTS calentado al arrancar la app**, para que la primera frase "salga del tirón".
- **Voz natural definitiva** (Gemini, ElevenLabs o grabaciones): se decide al final (respuesta 16). La arquitectura ya
  lo admite: basta con añadir MP3 por clave.

---

## 7. Accesibilidad

| Ajuste | Cómo se implementa |
|--------|--------------------|
| Táctil directo | Siempre activo. Respuesta al soltar el dedo, **sin ripple ni animaciones** (se desactiva la indicación por defecto de Compose y las transiciones de navegación). |
| Alto contraste | El tema cambia a fondo negro, texto blanco y bordes amarillos (#FFD600). Los pictogramas se muestran sobre una placa blanca para que se vean bien. |
| Grande | Escala de tamaño ×1,3 en fichas y letra, y rejilla con menos columnas. |
| Leer al pasar el dedo | Un `Modifier` detecta el dedo moviéndose por encima de las fichas y dice cada una **una sola vez**. **Se desactiva solo si TalkBack está activo**, para no hablar a la vez (respuesta 23). |
| Subtítulos | Barra inferior con letra muy grande y fondo negro, que dura más tiempo. |
| Control por voz | **Escucha continua** mientras la app está en primer plano, solo si el alumno lo tiene activado (respuesta 20). Reconoce "agua", "baño", "ayuda" o el nombre de cualquier pictograma. Pide el permiso de micrófono y avisa si falta el paquete de español sin conexión (respuesta 21). |
| TalkBack e interruptores | Todas las fichas tienen `contentDescription`, rol de botón y orden lógico (respuestas 22 y 23). Con TalkBack, la app habla solo como resultado de una acción (por ejemplo, decir la frase), no al recorrer la pantalla. |
| Tamaño mínimo | 48 dp en todos los botones (supera los 44 px pedidos). Las fichas de pictograma, mucho más grandes. |

---

## 8. Seguridad y RGPD

- **PIN** de alumno y de cuidadora, y **respuesta secreta**: se guardan con PBKDF2-HMAC-SHA256 y una sal aleatoria.
  Nunca se guardan en texto claro (respuesta 25).
- **Bloqueo** de 30 s tras 5 fallos, **solo para el PIN de cuidadora** (respuesta 26).
- **Recuperación** con pregunta secreta (respuesta 28). La respuesta se compara sin tener en cuenta mayúsculas, tildes ni espacios.
- **Sin copias en la nube:** `allowBackup="false"` y `dataExtractionRules` excluyen todo (respuesta 27).
- **Base de datos cifrada entera** con SQLCipher; la clave, protegida con el Android Keystore (punto B).
- **Red:** solo para descargar pictogramas de ARASAAC. No se envía ningún dato del alumno.
- **Archivos privados:** las fotos y los MP3 se guardan en el almacenamiento interno, invisible para otras apps.
- **Sin fotos de los niños** (respuesta 30).
- **Atribución de ARASAAC** visible en el panel de cuidadora, en "Acerca de" y en el README.

---

## 9. Pictogramas

- **De serie:** los ~70 dibujos de la demo (SVG) se pasan a **VectorDrawable**. Mantienen el estilo ARASAAC
  (trazo negro grueso y colores planos), funcionan sin conexión y no dependen de ninguna licencia.
- **ARASAAC** (respuestas 13 y 14):
  - Buscar: `GET https://api.arasaac.org/v1/pictograms/es/search/{palabra}`
  - Imagen: `https://static.arasaac.org/pictograms/{id}/{id}_500.png`
  - **Paquetes** Colores e Higiene: cada palabra tiene un **id de ARASAAC elegido a mano y fijado en el código** (punto G).
    Se descarga el PNG, se guarda en local y aparece en el Comunicador con su categoría Fitzgerald.
  - **Buscador libre** en el panel: la cuidadora busca una palabra, ve los resultados y elige uno.
- **Creados por la cuidadora:** palabra + categoría + (dibujo de la app | foto de la cámara | foto de la galería) (respuesta 15).
- **Borde Fitzgerald** de 5 dp en todas las fichas y en la tira de frase.

---

## 10. Plan por fases

Al final de cada fase: compilar, pasar los tests, hacer capturas o un APK para enseñártelo, actualizar la bitácora
y hacer commit + push. **No se pasa a la fase siguiente sin tu visto bueno** (respuesta 34).

| Fase | Contenido | Qué podrás ver |
|------|-----------|----------------|
| **1. Base** | Proyecto Gradle, tema (Fitzgerald, Andika, sin animaciones, alto contraste y grande), Room con los datos de demo, VozService (TTS + MP3 + subtítulos), HashPin, pictogramas de serie en vector | App que arranca en horizontal y una pantalla de prueba con fichas que hablan |
| **2. Acceso y perfiles** | Pantalla "¿Quién eres?", teclado PIN, roles, bloqueo y pregunta secreta, barra superior, Salir, diálogo de Accesibilidad | Entrar como Leo o como cuidadora; ajustes por alumno funcionando |
| **3. Comunicador** | Tira de frase, Decir, Borrar, Limpiar, frases rápidas, filtro Fitzgerald, buscador, MP3 por pictograma | "Yo quiero beber agua" funcionando |
| **4. Asamblea** | Portada, índice, las 9 secciones, fin, reinicio diario, emoción por alumno | La Asamblea completa |
| **5. Panel de cuidadora** | Perfiles, alumno activo, voz, PIN, MP3, crear pictograma (dibujo, cámara o galería), lista de clase, edición de normas, agenda, palabras y emociones, modo quiosco, restablecer demo | Todo el panel |
| **6. Accesibilidad avanzada** | Escucha continua, leer al pasar, TalkBack e interruptores, aviso de paquete sin conexión | Probar con TalkBack y con la voz |
| **7. ARASAAC, pulido y documentación** | Cliente de la API, paquetes, buscador, atribución, tests finales, README con instalación y reto de prueba | Versión completa + README |
| **(Final)** | Voz natural: Gemini, ElevenLabs o grabaciones | Se decide entonces |

---

## 11. Pruebas

- **Tests unitarios** de la lógica pura: hash del PIN, análisis de la palabra, ayer/hoy/mañana, reinicio diario,
  comandos de voz, valores de accesibilidad por necesidad, bloqueo de la cuidadora.
- **Tests de Compose** en el emulador: login, construir una frase, normas con error (borde rojo) y con acierto.
- **Pruebas manuales** en el emulador de tablet en horizontal, con TalkBack activado.

---

## 12. Decisiones extra tomadas al diseñar la arquitectura

| Punto | Tema | Decisión |
|-------|------|----------|
| A | Nombre del paquete | **`es.pictovoz.app`**. Nombre visible: "Asamblea y PictoVoz". |
| B | Cifrado | **Base de datos entera cifrada** con SQLCipher; la clave, en el Android Keystore. |
| C | Voz instalada | **Una por alumno**, igual que la velocidad. |
| D | Sílabas de palabras nuevas | **Automático + corregir**: la app propone la división en sílabas (reglas del español) y la cuidadora puede corregirla. |
| E | Distribución | **Archivo APK** que instala el centro o la familia. El README explica cómo instalarlo ("orígenes desconocidos"). |
| F | Modo quiosco | **Fijar pantalla normal** (`startLockTask`), sin dispositivo gestionado. |
| G | Paquetes ARASAAC | **Pictogramas elegidos a mano** por Claude para cada palabra, con su id fijado en el código. |
