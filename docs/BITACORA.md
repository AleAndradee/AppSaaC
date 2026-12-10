# Bitácora de desarrollo: Asamblea y PictoVoz

Registro cronológico de lo que se hace, lo que se decide y lo que queda pendiente.

---

## 2026-12-10 · Sesión 1 (en la nube, desde el PC del instituto)

**Hecho**
- Revisada entera la demo HTML de referencia (login con PIN, Asamblea, Comunicador, Panel de cuidadora y Accesibilidad).
  La demo ya cumple los cambios obligatorios del punto 3: no tiene canciones, ni LSE, ni barrido, ni control por mirada.
- Guardada la demo en `docs/referencia/Asamblea_y_PictoVoz_demo.html`.
- Enviadas a la usuaria 34 preguntas antes de empezar. Respondidas: de la 1 a la 7.
- Creados `CLAUDE.md`, `docs/GUIA_CONTINUAR.md` y esta bitácora, para continuar desde otro PC.

**Decisiones**
- Se empieza desde cero, porque el repositorio estaba vacío.
- Android 8.0 (API 26) o superior, en todo tipo de tablets y móviles. Kotlin + Jetpack Compose. Solo horizontal.
- La tablet se comparte entre varios alumnos; la app también podrá donarse a las familias.
- El estado de la Asamblea es común a la tablet y se reinicia cada día. La emoción se guarda por alumno.

**Problemas encontrados**
- Este entorno en la nube no puede descargar el SDK de Android: el host `dl.google.com` está bloqueado y no hay emulador.
  Por eso se seguirá en local, en el PC de casa con Android Studio, donde Claude Code sí puede compilar y probar.

**Pendiente**
- Respuestas a las preguntas de la 8 a la 34 (ver `GUIA_CONTINUAR.md`).
- Después: documento de arquitectura y plan, y la Fase 1.

---

## 2026-12-10 · Sesión 1 (continuación)

**Hecho**
- Con acceso a GitHub concedido, se subió la rama `claude/determined-cerf-wo4qjv`.
- La usuaria respondió las preguntas de la 8 a la 34. Todas están recogidas en `GUIA_CONTINUAR.md`, apartado 5.

**Decisiones destacadas**
- La cuidadora puede editar palabras del día, pictoagenda, normas y emociones.
- Pictogramas: dibujos propios + descarga de la API de ARASAAC (el proyecto es no comercial).
- La voz natural (Gemini, ElevenLabs...) se decide al final. Mientras tanto, TextToSpeech a 0,85, con una velocidad por alumno.
- Control por voz con escucha continua en los perfiles que lo tengan activado. Compatible con TalkBack e interruptores.
- Seguridad: PIN con hash, bloqueo solo para la cuidadora (30 s tras 5 fallos), recuperación con pregunta secreta y datos solo en la tablet.
- Se trabaja por fases, enseñando el resultado al acabar cada una.

**Pendiente**
- Documento de arquitectura y plan (`docs/ARQUITECTURA.md`) para su visto bueno. Después, la Fase 1 en el PC local con Android Studio.

---

## 2026-12-10 · Sesión 1 (continuación 2): arquitectura

**Hecho**
- Escrito `docs/ARQUITECTURA.md`, con:
  - tecnologías;
  - estructura de carpetas;
  - modelo de datos de Room;
  - pantallas y navegación;
  - voz, accesibilidad, seguridad y pictogramas;
  - plan en 7 fases y pruebas.
- Han surgido 7 puntos nuevos (A-G). Todos respondidos por la usuaria.

**Decisiones**
- Paquete `es.pictovoz.app`.
- Base de datos entera cifrada con SQLCipher.
- Voz instalada por alumno.
- Sílabas automáticas que la cuidadora puede corregir.
- Distribución por APK.
- Quiosco con "fijar pantalla" normal.
- Pictogramas de los paquetes ARASAAC elegidos a mano.

**Pendiente**
- Visto bueno de la usuaria a `ARQUITECTURA.md`.
- Fase 1 (base del proyecto), en el PC local con Android Studio.
