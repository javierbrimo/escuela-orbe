# Web de la Escuela Orbe

**Qué hay:** la web inventada de la Escuela Orbe para la clase 1 (y para todo el curso). Son 3 páginas: `index.html` (el máster), `solicitar.html` (el formulario) y `gracias.html`, más `estilos.css`. Funciona en móvil y en ordenador. El contenido es el mismo que el de los mapas de calor (`../mapas-de-calor/`), para que todo cuadre.

**Qué hay que saber:**
- Arriba de cada página sale un aviso de que es una web de práctica y la escuela no existe. El pie lo repite.
- **El formulario no envía ni guarda nada:** al pulsar "Enviar" lleva a la página de gracias.
- Lleva `noindex` para que Google no la muestre en búsquedas.
- No tiene GA4 ni Clarity (decidido el 26 nov: con 18 alumnos no hay datos que cruzar).
- Detalles que están puestos a propósito (no tocarlos, ver `../soluciones-profesor.md`):
  - "¿Se puede pagar a plazos?" responde "Consulta con tu asesor".
  - La página de gracias no dice cuándo te van a llamar.
  - Hablar con un antiguo alumno está escondido en un enlace pequeño.

## Cómo publicarla gratis en GitHub Pages (una vez, unos 10 minutos)

No hace falta saber programar ni instalar nada. Todo se hace en la web de GitHub.

1. **Crear la cuenta.** Entra en github.com y regístrate con tu Gmail personal. El nombre de usuario sale en la dirección de la web: `<usuario>.github.io`. Elige uno neutro (por ejemplo, `escuela-orbe-docente`) si no quieres que salga tu nombre.
2. **Crear el repositorio** (la "carpeta" de la web). Arriba a la derecha, **+ → New repository**:
   - Repository name: `escuela-orbe`.
   - Marca **Public**. GitHub Pages gratis solo funciona con repositorios públicos.
   - Marca **Add a README file**.
   - Pulsa **Create repository**.
3. **Subir los archivos.** Dentro del repositorio: **Add file → Upload files**. Arrastra los 4 archivos de esta carpeta: `index.html`, `solicitar.html`, `gracias.html` y `estilos.css`. Este README no hace falta. Abajo, pulsa **Commit changes**.
4. **Encender la web.** En el repositorio: **Settings → Pages** (menú de la izquierda). En "Build and deployment":
   - Source: **Deploy from a branch**.
   - Branch: **main** y carpeta **/ (root)**.
   - Pulsa **Save**.
5. **Esperar 1–2 minutos** y recargar esa misma página. Arriba saldrá **"Your site is live at https://<usuario>.github.io/escuela-orbe/"**. Esa es la dirección que das a los alumnos. Puedes convertirla en un código QR para la slide.

**Para cambiar algo después:** entra en el archivo dentro del repositorio, pulsa el lápiz (Edit), cambia el texto y pulsa **Commit changes**. En 1–2 minutos se actualiza la web. También puedes subir el archivo nuevo con **Add file → Upload files** y sustituye al anterior.

**Para quitarla al acabar el curso:** Settings → Pages → Unpublish, o borrar el repositorio (Settings → al final, Delete this repository).

**Publicada (30 nov 2026):** https://javierbrimo.github.io/escuela-orbe/ — repositorio `javierbrimo/escuela-orbe` en GitHub (cuenta personal). QR en `../qr/qr-web-orbe.png`. Si cambias algún archivo, súbelo otra vez con Add file → Upload files: la web se actualiza en 1–2 minutos.

**Mapas de calor (30 nov 2026):** `mapas.html` + `mapas.bin` = "Área del curso" (enlace en la barra negra de arriba). Los 5 mapas van **cifrados** en `mapas.bin`: sin la clave no se pueden ver, ni siquiera descargando el archivo de GitHub. Clave actual: `mapas-orbe` (da igual mayúsculas o espacios). Para cambiarla: `node ../mapas-de-calor/cifrar-para-web.mjs "nueva-clave"` y subir otra vez `mapas.bin`. En móvil, el menú sale como ☰ (igual que en el mapa de clics).
