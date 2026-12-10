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
> No supongas nada: hazme las preguntas que sigan pendientes (de la 8 a la 34) y espera mis respuestas antes de programar.
> Después propón la arquitectura y el plan de desarrollo, y ve implementándolo por fases. Compila y prueba con el Android SDK de este PC (gradle, emulador o tablet por adb).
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

## 5. Respuestas ya dadas (1-7)

| # | Pregunta | Respuesta |
|---|----------|-----------|
| 1 | Estado del repo | Estaba vacío. Se empieza desde cero y la demo queda guardada en `docs/referencia/`. |
| 2 | Dispositivos | Todo tipo de tablets y dispositivos con **Android 8.0 (API 26) o superior**. |
| 3 | Interfaz | **Jetpack Compose**. |
| 4 | Orientación | **Solo horizontal**. |
| 5 | Pruebas | Claude debe ir compilando y probando con Android Studio / SDK. En la nube no se pudo (`dl.google.com` bloqueado), así que se hará en el PC local. |
| 6 | Tablets | **Compartidas por varios alumnos**: el centro da el material. Si es posible, la app se **donará a las familias** de los niños. |
| 7 | Estado de la Asamblea | Como en la propuesta: **común a la tablet**, con **reinicio automático cada día**, y la **emoción por alumno**. |

## 6. Preguntas pendientes (8-34)

En cada una va la propuesta de Claude entre paréntesis.

**Uso en el aula**
8. Calendario: ¿empieza con la fecha real o el niño la elige desde cero como ejercicio? *(Propuesta: vacía, con un botón de cuidadora "poner fecha de hoy".)*
9. "Pasamos lista": ¿lista de nombres separada de los perfiles, como en la demo, o sacada de los perfiles? *(Propuesta: separada.)*
10. Confirmar colores: colegio = naranja, casa = verde.
11. ¿Son editables por la cuidadora las palabras del día, la pictoagenda, las normas y las emociones? *(Propuesta: palabras y pictoagenda editables; normas y emociones fijas.)*
12. ¿Modo quiosco (fijar pantalla) para que el niño no salga de la app? *(Propuesta: sí, como opción de la cuidadora.)*

**Pictogramas**
13. ¿Pictogramas oficiales de ARASAAC (licencia CC BY-NC-SA, solo uso no comercial)?
    - a) Incluir los PNG oficiales en la app.
    - b) Pasar a Android los dibujos de la demo.
    - c) Usar b) como base y que la cuidadora descargue más de la API de ARASAAC con WiFi.

    ¿El proyecto es no comercial? *(Propuesta: c.)*
14. ¿De dónde se descargan los paquetes por WiFi? *(Propuesta: de la API de ARASAAC.)*
15. Fotos reales: ¿cámara, galería o las dos? *(Propuesta: las dos.)*

**Voz**
16. ¿Hay MP3 grabados con voz humana? ¿Se prepara un script para ElevenLabs? Necesitaría una clave de API vuestra. *(Propuesta: script + estructura; de momento, voz de Android.)*
17. ¿MP3 también para frases y pantallas de la Asamblea? *(Propuesta: sí, buscando cada audio por texto clave.)*
18. Frase rápida: ¿debe decir "Yo quiero agua" o "Yo quiero beber agua"? La demo dice la segunda.
19. Velocidad de la voz: ¿una para toda la tablet o una por alumno? *(Propuesta: por alumno, empezando en 0,85.)*

**Accesibilidad**
20. Control por voz sin brazos:
    - a) Escucha continua.
    - b) Palabra de activación.
    - c) Pulsador Bluetooth.

    *(Propuesta: a, solo en los perfiles que lo tengan activado.)*
21. Reconocimiento sin conexión: ¿la cuidadora descarga el paquete de español de Android, con una guía en el README?
22. ¿Compatibilidad con "Accesible con interruptores" de Android o con pulsadores? *(Propuesta: que la app funcione bien con TalkBack e interruptores, sin un sistema propio.)*
23. ¿Hay alumnos ciegos que usen TalkBack? Habría que evitar que la app y TalkBack hablen a la vez.
24. Normas, cuando el niño falla: ¿el borde rojo se queda hasta el siguiente toque o desaparece a los 2,5 s?

**Seguridad y RGPD**
25. Los PIN se guardan como hash (PBKDF2): la cuidadora no podrá ver el PIN de un alumno, solo cambiarlo. ¿De acuerdo?
26. ¿Bloqueo tras varios fallos? *(Propuesta: 30 s tras 5 fallos, solo en el PIN de cuidadora.)*
27. ¿Exportar e importar copia cifrada? ¿Desactivar la copia de Android en Google Drive? *(Propuesta: desactivar la copia de Google y no exportar por ahora.)*
28. PIN de cuidadora olvidado: ¿cómo se recupera? *(Propuesta: no se puede; hay que reinstalar.)*

**Diseño**
29. ¿Tipografía Andika (licencia OFL)? *(Propuesta: sí.)*
30. Avatar: ¿color + dibujo, o también foto del niño? *(Propuesta: sin foto, por privacidad.)*

**Entrega**
31. Reto de prueba del README: ¿alguno concreto o lo propone Claude?
32. ¿Te vale el nombre `docs/BITACORA.md`? *(Se está usando ya.)*
33. Git: commits por módulo en la rama `claude/determined-cerf-wo4qjv`, sin pull request salvo que se pida. ¿Correcto?
34. Plan por fases:
    1. Base del proyecto, datos, Room, seguridad y voz.
    2. Login y perfiles.
    3. Comunicador.
    4. Asamblea.
    5. Panel de cuidadora.
    6. Accesibilidad y control por voz.
    7. Paquetes, tests y documentación.

    ¿Enseñar el resultado al terminar cada fase o hacerlo todo de seguido?

## 7. Notas técnicas de la sesión 1

- La demo HTML ya tiene los cambios obligatorios del punto 3 (sin canciones, LSE, barrido ni mirada).
  Su código es una buena referencia de los datos: el vocabulario `BASE`, los `PACKS`, `CONDSET` (la accesibilidad por defecto de cada necesidad) y los textos que dice la voz.
- Detalle a tener en cuenta: en la demo, el control por voz exige tocar el botón "Hablar". Eso no sirve para alumnos sin brazos (ver la pregunta 20).
