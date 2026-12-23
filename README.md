# entrenar

Envoltura para abrir la app de entrenamiento de Manuel sin la franja azul de Google.

La app en sí **no vive en este repo**: es un proyecto de Google Apps Script sobre su hoja de cálculo. Este repo solo tiene la página que la muestra a pantalla completa y los archivos que esa página necesita.

- App: https://soymanuelosorio.github.io/entrenar/
- App directo a la pantalla de entrenar: https://script.google.com/macros/s/AKfycbwPA3deD7-Y0GB34Kuprc78xdajWXZ2QNM4rM-p1i7F6_6Yt-xFz5Ms68vQ64kgd47rPw/exec?p=entrenar
- **Documentación completa y traspaso: [HANDOFF.md](HANDOFF.md)**

## Qué hay aquí

| Archivo | Qué es |
| --- | --- |
| `index.html` | La página. Un iframe a la app, sin barras, respetando el área segura del iPhone. Escucha el mensaje `entrenar:navegar` que manda la app y cambia el iframe, para que la navegación no se salga del marco. Si el iframe no carga en 6 segundos, muestra un enlace de respaldo. |
| `manifest.webmanifest` | Para instalarla en la pantalla de inicio. |
| `icon-*.png` | Iconos. |
| `ejercicios/` | Fotos de referencia de los ejercicios (dos por ejercicio, las dos posiciones del movimiento). Origen: `free-exercise-db`, dominio público (Unlicense). |

## Reglas

- Aquí solo va la envoltura. El código de la app se edita en Apps Script, no en este repo.
- Si se cambia la URL de la app, se cambia en `index.html` y se comprueba que sigue abriendo sin la franja de Google.
- Cualquier cambio en la app se verifica en el móvil antes de darlo por bueno.
