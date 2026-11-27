# Navidad Mágica

Juego de memoria con 18 pares de motivos navideños, avatares de temporada, fotos propias de perfil, música original y efectos de sonido.

## Probarlo

Abre `index.html` en un navegador moderno. **Practicar sin conexión** funciona en una sola laptop. Las cartas navideñas son símbolos incluidos en la página, así que no requieren descargar imágenes.

## Publicarlo con GitHub Pages

El repositorio solo necesita `index.html` en la raíz. En GitHub, abre **Settings → Pages**, selecciona **Deploy from a branch**, elige `main` y `/(root)`, y pulsa **Save**. Cuando GitHub Pages publique el sitio, comparte la dirección `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

## Jugar en línea

1. Cada participante abre la página publicada y escribe su nombre. Puede escoger un avatar navideño o cargar una imagen de hasta 5 MB.
2. El anfitrión pulsa **Crear sala en línea** y comparte el enlace de invitación por WhatsApp.
3. Los compañeros abren ese enlace y pulsan **Unirme a la partida**.
4. Cuando estén listos, el anfitrión pulsa **Empezar partida**.

La sala no impone un límite de jugadores; el rendimiento depende del navegador y la conexión. El anfitrión mantiene el juego sincronizado y debe dejar su navegador abierto. Todos necesitan internet para jugar desde laptops separadas. Los turnos rotan automáticamente: solo el jugador al que le toca puede voltear cartas; si encuentra una pareja, conserva el turno.

La música y los efectos se generan en el navegador. Los navegadores requieren una interacción del jugador para permitir audio; por eso la música empieza al crear/unirse a una sala o iniciar la práctica. Los dos botones de la esquina superior permiten controlar música y efectos por separado.

Algunas redes corporativas bloquean conexiones P2P de PeerJS; en esas redes se necesitaría configurar un servidor TURN.
