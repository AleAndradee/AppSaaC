# Guía para continuar el proyecto en otro PC

## 1. Qué hacer al llegar a casa (una sola vez)

1. Instala **Git**, **Android Studio** (con el SDK de Android 8.0 / API 26 o superior y un emulador de tablet en horizontal) y **Claude Code**.
2. Descarga el proyecto:
   ```bash
   git clone https://github.com/AleAndradee/AppSaaC.git
   ```
   ```bash
   cd AppSaaC
   ```
   ```bash
   git checkout claude/determined-cerf-wo4qjv
   ```
3. Abre Claude Code dentro de la carpeta `AppSaaC` (en la terminal: `claude`).
4. Pega el **prompt de arranque** del apartado 2.

## 2. Prompt de arranque (cópialo tal cual)

> Hola Claude. Estamos continuando el proyecto "Asamblea y PictoVoz", que empezamos en otra sesión.
> Lee primero `CLAUDE.md`, `docs/GUIA_CONTINUAR.md` (entera: tiene mi prompt original, mis respuestas y las preguntas pendientes) y `docs/BITACORA.md`. Revisa también la demo `docs/referencia/Asamblea_y_PictoVoz_demo.html`.
> Todas las preguntas ya están respondidas (apartado 5 de la guía). Si surge alguna duda nueva, pregúntame antes de suponer nada.
> La arquitectura y el plan ya están en `docs/ARQUITECTURA.md`: síguelos e implementa por fases, enseñándome el resultado al acabar cada una. Compila y prueba con el Android SDK de este PC (gradle, emulador o tablet por adb).
> Documenta cada paso en `docs/BITACORA.md`, mantén actualizado el `README.md` y, al terminar cada fase, haz commit y push a la rama `claude/determined-cerf-wo4qjv`.

## 3. Cómo trabajar con dos PCs (instituto y casa)

Los dos PCs se sincronizan a través de GitHub:

- **Al empezar** en cualquier PC: `git pull`, para traer lo que se hizo en el otro.
- **Al terminar**: pide a Claude "haz commit y push", o hazlo tú con `git add -A`, `git commit -m "..."` y `git push`.
- Si se te olvida hacer push en un PC, el otro no verá esos cambios.
- La primera vez que hagas push desde un PC, Git te pedirá iniciar sesión en GitHub.

---

## 4. Prompt original del cliente (sin cambios)

==================================================
1. CONTEXTO Y USUARIOS (entrevista con el cliente)
==================================================
- La usan niños y jóvenes de 5 a 18 años en aulas de Educación Especial, con distintas necesidades: autismo (TEA), ceguera o baja visión, sordera, problemas de lenguaje, movilidad reducida (algunos no tienen brazos), entre otras.
- Entienden mejor los DIBUJOS que el texto. Los dibujos y los colores tienen que llamar la atención visualmente: es lo más importante.
- Los colores tienen significado, así que se usa el sistema Fitzgerald (ver punto 4).
- Idioma: solo español (es-ES).
- Las propias cuidadoras/educadoras la instalan en las tablets de los niños.
- Habrá poco ruido de fondo en el aula.
- Interacción: táctil, por voz (hablando) y, para quien no puede usar los brazos, otras vías accesibles.
- Los botones NO tienen animaciones al pulsarlos (evitar estímulos bruscos, sobre todo en TEA).
- Las respuestas tienen que ser inmediatas ("que salga del tirón"), pero la voz no debe hablar demasiado rápido.
- Ejemplo clave: al pulsar una imagen, la app dice "Yo quiero agua".
- Pictogramas organizados con buscador y filtro por categoría que muestre todos los pictogramas.

==================================================
2. ROLES, ACCESO Y PERFILES
==================================================
- Acceso con contraseña.
- Dos tipos de usuario:
  a) CUIDADORA (padres, madres o educadora). Tiene privilegios: gestiona perfiles, configuración, pictogramas, voz y lista de clase. PIN propio (demo: 1234) que puede cambiar.
  b) USUARIO NORMAL (el niño). Solo ve Asamblea y Comunicador. Entra tocando su foto/avatar e introduciendo su contraseña en un teclado numérico grande (4 dígitos).
- Un perfil por cada alumno (puede haber muchos alumnos). Cada perfil tiene: nombre, edad (5-18), contraseña, color de avatar y categoría según su necesidad.
- Categorías por necesidad, cada una con su configuración por defecto:
  · TEA / Autismo → sin estímulos extra, pictoagenda como estructura.
  · Baja visión / Ceguera → alto contraste, pictogramas grandes y lectura en voz alta al pasar el dedo.
  · Sordera / Hipoacusia → subtítulos grandes de todo lo que dice la app.
  · Movilidad reducida → pictogramas grandes y control por voz.
  · Sin necesidad específica.
- La configuración de accesibilidad se guarda por alumno.
- Datos de demo: Leo (8, TEA, 1111), Lucía (11, visión, 2222), Marcos (14, auditiva, 3333), Sara (6, motora, 4444).

==================================================
3. CAMBIOS RESPECTO A LA PRIMERA DEMO (obligatorios)
==================================================
- ELIMINAR las canciones.
- ELIMINAR la Lengua de Signos Española (LSE) en todas las pantallas.
- ELIMINAR en accesibilidad el barrido automático y el control por mirada.
- Usar PICTOGRAMAS (estilo ARASAAC: trazo negro grueso y colores planos) en vez de emojis. En la app final se recomienda la API/banco oficial de ARASAAC (respetando su licencia CC BY-NC-SA y citando la autoría).
- NORMAS: si el niño coloca una norma en el lado equivocado, la app lo dice en voz alta ("No. X está mal/bien. Prueba otra vez") y los bordes de la tarjeta (y de la zona) se iluminan en ROJO. Si acierta, la tarjeta se queda colocada y la app lo felicita.
- VOZ menos robótica / menos IA: usar audios MP3 grabados con voz humana o generados con un servicio de voz natural (tipo ElevenLabs). Mientras no haya audio, usar la voz del sistema más natural disponible, a velocidad tranquila (unos 0,85).
- Diseño NO cargado: básico, limpio y claro, pero con TODAS las funcionalidades de la demo original.

==================================================
4. CÓDIGO DE COLORES FITZGERALD
==================================================
- Personas → amarillo (#E6B800)
- Verbos / acciones → verde (#2E9E4F)
- Sustantivos / cosas → naranja (#EF7D1A)
- Adjetivos / colores / emociones → azul (#2F6FDB)
- Social / normas / urgencia → rojo/rosa (#E0344F)
Cada pictograma lleva un borde grueso del color de su categoría, también en la tira de frase.

==================================================
5. MÓDULOS Y FUNCIONALIDADES
==================================================
A) ASAMBLEA INTERACTIVA (rutina diaria del aula)
 0. Portada "¡Buenos días!" con botón para oír el saludo y "Empezar asamblea".
 1. Índice con 9 bloques en tarjetas: Normas, Calendario, Tiempo, Estaciones, Palabra del día, Número del día, Pictoagenda, Pasamos lista, Emociones. Botón "Terminar". Todas las pantallas tienen botón para volver al índice.
 2. Normas: 6 fichas (escuchar en silencio, levantar la mano y estar bien sentado van en BIEN; gritar, pelear/empujar y meterse el dedo en la nariz van en MAL). Se toca la ficha y luego la zona BIEN (verde) o MAL (rojo). Comportamiento de error descrito en el punto 3. Botón para reiniciar.
 3. Calendario: ayer fue / hoy es / mañana será (calculados al elegir el día de la semana), día del mes 1-31, mes, año, y botón "Leer fecha completa".
 4. Tiempo: "Hoy…" + pictograma elegido entre sol, nubes, viento, lluvia y nieve. Botón "Decir".
 5. Estaciones: primavera, verano, otoño e invierno. "Estamos en…" + botón "Decir".
 6. Palabra del día (AMOR, SOL, CASA, AGUA…): pictograma, palabra, número de letras, sílabas, vocales y consonantes. Botón para escucharla y para cambiar de palabra.
 7. Número del día (1-10): anterior, número y posterior, conteo visual con dibujos y botón "Contar".
 8. Pictoagenda: secuencia del día (Asamblea, Trabajo en mesa, Lavar manos, Almuerzo, Patio, Comedor, Ir a casa). Se tocan para marcarlas como hechas.
 9. Pasamos lista: dos columnas, "Están en el colegio" (naranja) y "Se han quedado en casa" (verde). Al tocar un nombre cambia de columna y la app lo dice.
 10. Emociones: contento, enfadado, triste, aburrido, cansado y miedo. "Hoy me siento…" + botón para decirlo.
 11. Fin: "¡Asamblea terminada!" con celebración por voz y acceso al Comunicador.

B) COMUNICADOR CAA ("Yo quiero…")
 - Tira de frase arriba: cada pictograma pulsado se añade y se dice en voz alta.
 - Botones: DECIR FRASE (grande), Borrar (último) y Limpiar.
 - Frases rápidas: "Yo quiero agua", "Ir al baño" y "Ayuda".
 - Filtro por categoría Fitzgerald + buscador de texto.
 - Vocabulario base: Yo, Tú, Mamá, Papá, Profe · Quiero, Beber, Comer, Ir, Jugar · Agua, Baño, Comida, Casa, Colegio, Música, Tablet · Rosa, Contento, Triste, Cansado, Más · Hola, Gracias, Sí, No, Ayuda, Me duele.
 - Si un pictograma tiene un audio grabado, suena ese audio en vez de la voz sintética.

C) PANEL DE CUIDADORA (solo con PIN)
 1. Perfiles de alumnos: crear (nombre, edad 5-18, contraseña de 4 dígitos, necesidad), activar y quitar.
 2. Editar el alumno activo (nombre, edad, contraseña y necesidad; al cambiar la necesidad se reajusta la accesibilidad). Voz: elegir voz instalada o automática, velocidad (0,6–1,1) y probar. Cambiar el PIN de cuidadora.
 3. Voz grabada: subir un MP3 para cada pictograma, escucharlo y quitarlo.
 4. Crear pictograma: palabra, categoría (color) y dibujo, o subir una foto real.
 5. Lista de clase: añadir y quitar alumnos de "Pasamos lista".
 6. Paquetes de pictogramas descargables por WiFi: Colores (rojo, azul, amarillo, verde) e Higiene (lavar manos, lavar dientes, peinar).
 7. Restablecer datos de demo.

D) ACCESIBILIDAD (botón siempre visible, ajustes por alumno)
 - Táctil directo (siempre activo).
 - Alto contraste (fondo negro y bordes amarillos).
 - Pictogramas y letra grandes.
 - Leer en voz alta al pasar el dedo por encima.
 - Subtítulos grandes (para alumnado sordo).
 - Control por voz con micrófono: decir "agua", "baño", "ayuda" o el nombre de un pictograma.
 - Botón "Salir" para volver a la pantalla de perfiles.

==================================================
6. REQUISITOS TÉCNICOS PARA LA VERSIÓN REAL
==================================================
- Plataforma: tablet Android (recomendado Kotlin + Android Studio; también vale una web progresiva).
- Que funcione sin conexión. La WiFi solo hace falta para descargar paquetes.
- Base de datos local para perfiles, ajustes, pictogramas personalizados y audios (p. ej. Room).
- Voz: MP3 propios por pictograma y frase; como respaldo, el TextToSpeech de Android en es-ES con la voz más natural instalada.
- Reconocimiento de voz en es-ES para el control por voz.
- Cumplir RGPD: son datos de menores (contraseñas cifradas, nada de datos en la nube sin consentimiento).
- Botones de al menos 44 px, nada de animaciones y respuesta inmediata al tocar.

==================================================
7. ENTREGABLE QUE OS PEDIMOS
==================================================
1. Revisar la demo HTML adjunta, que es la referencia funcional.
2. Proponer la arquitectura y el plan de desarrollo.
3. Implementar todos los módulos anteriores con diseño sencillo, limpio y muy visual.
4. Señalar cualquier duda o requisito que falte antes de empezar.

**Peticiones añadidas por la usuaria:**
- Un `README.md` que explique cómo usar la app, con algún reto de prueba explicado paso a paso.
- Documentar en un markdown todo lo que se vaya haciendo (`docs/BITACORA.md`).
- No suponer nada: preguntarlo todo para hacerlo lo mejor posible.

---

## 5. Respuestas de la usuaria (TODAS respondidas)

| # | Tema | Decisión |
|---|------|----------|
| 1 | Estado del repo | Estaba vacío. Se empieza desde cero; la demo está en `docs/referencia/`. |
| 2 | Dispositivos | Todo tipo de tablets y móviles con **Android 8.0 (API 26) o superior**. |
| 3 | Interfaz | **Kotlin + Jetpack Compose**. |
| 4 | Orientación | **Solo horizontal**. |
| 5 | Pruebas | Claude compila y prueba con el Android SDK del PC local (en la nube no se puede). |
| 6 | Tablets | **Compartidas por varios alumnos**. Si es posible, la app se **donará a las familias**. |
| 7 | Estado de la Asamblea | **Común a la tablet**, con **reinicio automático cada día**. La **emoción es por alumno**. |
| 8 | Calendario | Empieza **vacío**: el niño elige la fecha. La cuidadora tiene un botón **"Poner fecha de hoy"**. |
| 9 | Pasamos lista | **Lista de nombres separada** de los perfiles, como en la demo. |
| 10 | Colores de la lista | Confirmado: **colegio = naranja**, **casa = verde**. |
| 11 | Contenido editable | La cuidadora puede editar **palabras del día, pictoagenda, normas** (y si van en BIEN o MAL) y **emociones**. |
| 12 | Modo quiosco | **Sí, como opción de la cuidadora**. Para salir de la app hace falta su PIN. |
| 13 | Pictogramas | **Dibujos propios** de serie (los de la demo pasados a vectores) **+ descarga de ARASAAC** con WiFi. El proyecto es **NO comercial**, así que la licencia CC BY-NC-SA es compatible. Hay que citar la autoría: "Pictogramas: Sergio Palao. Origen: ARASAAC (https://arasaac.org). Licencia: CC BY-NC-SA. Propiedad: Gobierno de Aragón". |
| 14 | Paquetes WiFi | Se descargan de la **API pública de ARASAAC**. |
| 15 | Fotos reales | **Cámara y galería**. |
| 16 | Audios MP3 / voz natural | **Se deja para el final.** Han probado Gemini para generar voz, pero aún no está decidido. Mientras tanto se usa **TextToSpeech de Android a 0,85**, y la app permite subir MP3. |
| 17 | MP3 para frases | **Sí**: pictogramas **y** frases de la app. Si no hay MP3, se usa la voz de Android. |
| 18 | Frase rápida "agua" | El botón se llama "Yo quiero agua" pero **dice "Yo quiero beber agua"**. |
| 19 | Velocidad de la voz | **Una por alumno**, empezando en 0,85 (rango 0,6–1,1). |
| 20 | Control por voz sin manos | **Escucha continua** mientras la app está abierta, solo en los perfiles con "Control por voz" activado. |
| 21 | Voz sin conexión | **Guía en el README** para descargar el paquete de español de Android. La app avisa si falta. |
| 22 | Interruptores | Compatible con **"Accesible con interruptores" y TalkBack de Android**, sin barrido propio. |
| 23 | TalkBack | **Puede haber alumnos ciegos**: la app debe funcionar con TalkBack, sin que hablen a la vez la app y TalkBack. |
| 24 | Borde rojo en Normas | Se queda **hasta el siguiente toque**. |
| 25 | PIN cifrado | Se guarda con **hash (PBKDF2 + sal)**. La cuidadora **no puede ver** el PIN de un alumno, solo cambiarlo. |
| 26 | Bloqueo | **Solo el PIN de cuidadora: 30 s tras 5 fallos.** A los niños nunca se les bloquea. |
| 27 | Copias de seguridad | **Datos solo en la tablet.** Se desactiva la copia de Android/Google Drive y no hay exportación. |
| 28 | PIN de cuidadora olvidado | **Pregunta secreta** configurada por la cuidadora. La respuesta se guarda también con hash. |
| 29 | Tipografía | **Andika** (licencia OFL), incluida en la app. |
| 30 | Avatar | **Color + dibujo**, sin foto del niño. |
| 31 | Reto del README | Lo propone Claude. |
| 32 | Bitácora | `docs/BITACORA.md`. |
| 33 | Git | Rama **`claude/determined-cerf-wo4qjv`** en los dos PCs, con commits por módulo y sin pull request salvo que se pida. |
| 34 | Ritmo | **Enseñar el resultado al acabar cada fase** y esperar el visto bueno antes de seguir. |

## 6. Siguiente paso

1. ✅ Arquitectura y plan escritos en `docs/ARQUITECTURA.md`, con las decisiones extra A-G. **Léelo antes de programar.**
2. Fases:
   1. Base del proyecto, datos (Room), seguridad y voz.
   2. Login y perfiles.
   3. Comunicador.
   4. Asamblea.
   5. Panel de cuidadora.
   6. Accesibilidad y control por voz.
   7. Paquetes ARASAAC, tests, README y reto de prueba.
3. Al final: decidir la voz natural (Gemini, ElevenLabs o grabaciones).

## 7. Notas técnicas de la sesión 1

- La demo HTML ya tiene los cambios obligatorios del punto 3 (sin canciones, LSE, barrido ni mirada).
  Su código es una buena referencia de los datos: el vocabulario `BASE`, los `PACKS`, `CONDSET` (la accesibilidad por defecto de cada necesidad) y los textos que dice la voz.
- Detalle a tener en cuenta: en la demo, el control por voz exige tocar el botón "Hablar". Eso no sirve para alumnos sin brazos (ver la pregunta 20).
