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
