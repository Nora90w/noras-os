# Nora's OS 11 · Competitive Edition

Una personalización de **Windows 11** para jugar: limpia, liviana, con instalador propio, cuenta local y un optimizador que mide antes y después.

> Nora's OS es Windows 11 de Microsoft con otra configuración, no un sistema operativo independiente. Este proyecto no está asociado a Microsoft. Aquí no hay ninguna ISO ni archivos de Windows: cada persona usa su ISO oficial y su propia licencia.

## Qué hace

- **Instalador propio:** bienvenida, cuenta local, cualquier teclado de Windows, elección de disco y particiones con confirmación, progreso real y verificación. No pide internet ni cuenta Microsoft.
- **Limpieza:** quita las aplicaciones promocionales, Edge, widgets y Copilot.
- **Equipos chicos:** con un disco de hasta 128 GB se apagan el espacio reservado de Windows y, en los que no son laptop, la hibernación. Con menos de 15 GB de RAM queda encendida la compresión de memoria. «Restaurar todo» lo devuelve.
- **Menos RAM al jugar:** «Liberar RAM» cierra solo los programas que marques, antes de abrir el juego. No trabaja de fondo.
- **Energía según el equipo:** Máximo rendimiento en las torres y Alto rendimiento en laptops, todo en uno y mini PC. El procesador puede descansar cuando no haces nada.
- **DNS más rápido:** mide varios servicios públicos y el de tu conexión, y deja el de menos ms, con respaldo por si uno falla. Acelera abrir páginas y programas; no cambia el ping dentro de una partida.
- **Nora's Apps (Rust):** programas por secciones (juegos, navegadores, chat y música, drivers y paneles, periféricos, rendimiento, estudio, programación y utilidades), siempre en su versión más nueva. Se bajan del sitio del fabricante, directo o por winget, y se comprueba quién los firma antes de instalarlos. Excepción: NVIDIA Profile Inspector no trae firma y se compara con la huella SHA-256 que publica GitHub. Se entra a cada sección, se elige programa por programa y la lista completa se muestra antes de instalar. Microsoft Store, Office y OneDrive son opcionales; Edge no está.
- **Nora's Update (Rust):** detecta los componentes y ofrece el driver más nuevo de Windows Update y de los sitios de NVIDIA, AMD (gráfica y chipset) e Intel, además de Windows, Visual C++, DirectX y tus programas (con winget). Instala solo lo que marques. Las novedades, también las de Nora's OS, se buscan solo cuando abres Nora's Update: no revisa de fondo, no avisa y nunca instala por su cuenta. También pausa Windows Update por 5 semanas o lo reactiva.
- **Ajustes:** cada grupo de cambios se activa o desactiva por separado, y el benchmark se puede repetir cuando quieras.
- **Optimizar tu gráfica:** ajusta el panel de NVIDIA, AMD o Intel (latencia baja, texturas y tope de FPS según tu monitor). Muestra cada cambio antes y se puede deshacer. No toca voltajes, relojes, ventiladores ni la energía máxima.
- **Nora's Benchmark:** mide procesador, memoria, disco, gráfica y latencia, sin ningún juego abierto. Tarda de 2 a 6 minutos. Antes revisa cargador, batería y memoria libre, y espera la misma temperatura para comparar parejo. Repite lo que varía y confirma dos veces cada cambio, para bien o para mal. «Comprobar el benchmark» mide dos veces sin cambiar nada para saber si es confiable. Hace pruebas cortas con pausas, para no dejar nada al 100 % ni calentar el equipo. No mide FPS.
- **Energía según tu equipo:** torre y laptop usan planes distintos. En laptops, los núcleos rápidos responden rápido y descansan en reposo. El procesador nunca queda fijo al 100 %.
- **Programas al inicio y Servicios:** cada persona elige qué se abre con Windows y qué servicios quedan en automático, manual o desactivado. La carpeta «Configuración de Nora's OS» trae un acceso directo a cada configuración.
- **Nada se abre solo mientras juegas:** Steam, Epic, EA, Battle.net y GOG se instalan sin inicio automático. Se cambia en Administrador de tareas > Inicio.
- **Modo de rendimiento:** Alto es el recomendado y deja apagadas las animaciones de ventanas, menús y listas. Máximo apaga además notificaciones, programas al inicio, servicios y dispositivos que no uses: avisa antes, dice qué se pierde con cada cosa y se puede volver a Alto. Nunca ofrece cámara, monitor, red, Bluetooth, sonido, temporizadores ni control de temperatura. Microsoft Defender queda encendido; un botón abre Seguridad de Windows para que decida cada persona. También muestra qué programas usan tu RAM.
- **Bloc de notas de Windows** incluido.
- **Mejores núcleos:** Windows dice cuáles son los rápidos y el benchmark lo confirma, uno por uno y sin calentar. En torre, todo en uno y mini PC los juegos van primero a los rápidos; en laptop decide Windows para no subir la temperatura. Si la medición no lo confirma, no se cambia nada. Los Ryzen X3D de dos grupos conservan el plan Equilibrado, que es el que usa AMD. Nunca se amarra un juego a unos núcleos.
- **Programación de GPU por hardware (HAGS):** se deja siempre apagada. En RTX 40 y 50 eso desactiva DLSS Frame Generation.
- **Guías en el escritorio:** qué revisar en la BIOS y cómo bajar el retraso, según los componentes detectados. Solo recomiendan: la BIOS no se toca.
- **Optimizador (Rust):** mide el equipo, aplica el perfil y reinicia. Solo vuelve a medir si el equipo se colgó o se apagó de golpe, o si tú lo pides. Si después cambia un driver, se ajusta solo.
- **Reversible:** cada cambio queda anotado y se deshace desde Nora's OS 11 > Restaurar.

## Qué no toca

Windows Update, Defender, Firewall, Secure Boot, TPM, seguridad basada en virtualización, audio, red, Bluetooth, impresoras, recuperación, activación ni los anticheats. No fuerza prioridades, afinidades, temporizadores, HPET, MSI ni overclock.

## Requisitos

- Para crear la ISO: Windows 10 u 11 de 64 bits, 40 GB libres y la [ISO oficial de Windows 11](https://www.microsoft.com/software-download/windows11). En esa página, la que hace la Herramienta de creación de medios baja menos (unos 5,8 GB) y también sirve.
- Para instalarla: los [requisitos de Windows 11](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements): 4 GB de RAM, 64 GB de disco, UEFI con Secure Boot y TPM 2.0. El instalador avisa si falta alguno.
- Una licencia de Windows 11. Sin ella queda la marca de agua de activación, y el proyecto no la quita.

## Crear tu ISO

1. Descomprime el constructor de Nora's OS y pon tu ISO oficial dentro.
2. Abre `Construir.cmd` y acepta el permiso de administrador. También puedes arrastrar tu ISO sobre él.
3. Al terminar, `Noras_OS_11_x64.iso` queda en `salida`, junto a su SHA256 y un informe.
4. Elige cómo instalarla:
   - **Con pendrive:** pásala con [Rufus](https://rufus.ie) (NTFS si la imagen supera 4 GB). Si Rufus ofrece cambiar opciones de Windows, déjalas todas sin marcar: el instalador ya es el de Nora's OS.
   - **Sin pendrive:** abre la ISO con doble clic en Windows y ejecuta `Instalar sin pendrive.exe`. Copia el instalador a tu disco y lo abre una sola vez al reiniciar; si algo falla, el siguiente encendido vuelve a tu Windows. Pide UEFI, espacio libre y BitLocker suspendido. El disco desde donde se instala no se puede borrar completo.
5. En el instalador puedes usar un disco completo, una partición, un espacio libre, o sacarle los GB que quieras a una partición sin borrar sus archivos. Haz antes una copia de lo importante.

Por defecto usa la edición Pro. Si tu licencia es Home: `construir.ps1 -Edicion Home`.

La ISO que creas es para tus equipos: la licencia de Windows no permite compartirla.

## Licencia

Nora's OS es gratis, con código cerrado: puedes usarlo, pero no venderlo, modificarlo ni redistribuirlo. Lee [LICENSE](LICENSE).
