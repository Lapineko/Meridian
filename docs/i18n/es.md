<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="../../assets/meridian.png" alt="Logotipo de Meridian" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian</h1>

<p align="center">
  <strong>Más allá de las fronteras, tu propio rumbo.</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="Licencia: GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="Plataforma: Windows 10 / 11 x64"></a>
  <a href="../architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI: C++20, Win32, GDI+"></a>
  <a href="../verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS: 17.4 o posterior"></a>
  <a href="../../SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="Privacidad: local primero, telemetría cero"></a>
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> · <a href="zh-TW.md">正體中文</a> · <a href="en.md">English</a> · <a href="fr.md">Français</a> · <a href="de.md">Deutsch</a> · <a href="ja.md">日本語</a> · <strong>Español</strong> · <a href="ko.md">한국어</a>
</p>

---

<p align="center">
  <img src="../screenshot.png" alt="Ventana principal de Meridian" width="850">
</p>

## Descripción general

**Meridian** es una herramienta de simulación y depuración de la ubicación de iOS destinada a desarrolladores y probadores de aplicaciones móviles, que se ejecuta en el escritorio de Windows. Basada en el protocolo de depuración oficial DVT (Developer Tools) de Apple, transmite por USB una coordenada WGS 84 especificada como ubicación simulada a un iPhone o iPad, para depurar el comportamiento LBS de las aplicaciones, la representación de mapas y la lógica de zonas horarias en distintas regiones geográficas.

La interfaz se dibuja de forma nativa con **C++20 + Win32 + GDI+**, sin depender de entornos de ejecución como Electron, Qt o WebView2; la comunicación con el dispositivo la realiza un motor Python empaquetado en un proceso independiente, fijado a `pymobiledevice3 11.12.5`. La interfaz dibuja su propio mapa vectorial del mundo (datos de Natural Earth) e integra 9 preajustes de lugares emblemáticos de Apple. La aplicación ofrece su interfaz en chino simplificado, chino tradicional e inglés (detección automática según el idioma de Windows); los nombres de botones citados en este documento corresponden a la interfaz en inglés.

> Meridian es una herramienta independiente de código abierto, sin ninguna afiliación oficial con Apple Inc.

## Características principales

- **Nativa y ligera**: interfaz dibujada en C++20 / Win32 / GDI+, enlazada estáticamente con el runtime de GCC, sin dependencias de runtimes de UI de terceros.
- **Mapa vectorial propio**: datos terrestres de Natural Earth 1:110m integrados; un clic en el mapa selecciona un punto. Las coordenadas usan WGS 84.
- **Preajustes de lugares**: 9 lugares emblemáticos de Apple en el mundo integrados (véase la sección «Ubicaciones predefinidas» más abajo), o introducción manual de cualquier latitud/longitud.
- **Interfaz de depuración estándar**: utiliza el canal RSD / DVT de pymobiledevice3 para llamar a la interfaz del sistema de simulación de ubicación (Location Simulation), una capacidad de depuración estándar para desarrolladores.
- **Asistencia con el modo de desarrollador**: detecta el estado del modo de desarrollador del dispositivo y puede enviarle una solicitud de activación (la confirmación final se realiza en el dispositivo).
- **Restauración a nivel de sesión**: al terminar una sesión o cerrar la ventana se borra activamente la ubicación simulada; si el dispositivo no confirma la restauración, la interfaz muestra una advertencia persistente en lugar de declarar un falso éxito.
- **Privacidad ante todo**: telemetría cero, sin subida de registros; los identificadores del dispositivo nunca cruzan la frontera entre procesos — la interfaz solo se comunica con el motor mediante tokens temporales aleatorios.
- **Interfaz multilingüe**: chino simplificado / chino tradicional / inglés, seleccionados automáticamente según el idioma de visualización de Windows, con cambio manual.

## Vista de la interfaz

| Espacio de trabajo | Guía de conexión | Acerca de y privacidad |
| :---: | :---: | :---: |
| ![Espacio de trabajo](../screenshot.png) | ![Guía de conexión](../guide.png) | ![Acerca de y privacidad](../privacy.png) |

## Inicio rápido

### Requisitos previos

- **Sistema operativo**: Windows 10 u Windows 11 (x64).
- **Controladores**: instala la aplicación oficial [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k) o la última versión de iTunes para obtener el controlador USB de dispositivos móviles de Apple.
- **Cable**: un cable USB que admita transferencia de datos (original o certificado MFi).

### Pasos

1. Descarga `Meridian-0.1.0-windows-x64.zip` desde la página [Releases](https://github.com/Lapineko/Meridian/releases) de este repositorio.
2. **Extrae el archivo completamente** en una carpeta cualquiera, manteniendo `Meridian.exe` en su posición relativa a las carpetas `engine/`, `data/` y `assets/`.
3. Haz doble clic en `Meridian.exe` para iniciarlo (el idioma de la interfaz sigue al sistema; también puedes cambiarlo con el botón de idioma situado a la izquierda de la barra de pestañas superior).
4. Conecta tu iPhone al PC con un cable USB, desbloquéalo y pulsa **«Confiar en este ordenador»** en el aviso.
5. Comprueba que el modo de desarrollador está activado en el dispositivo (véase la sección «Modo de desarrollador» más abajo) y haz clic en **«Scan Devices»**.
6. Selecciona el dispositivo en la lista desplegable y después haz clic en un preajuste de lugar, en **«You Are Here»** para rellenar una coordenada aproximada de tu red actual, o introduce directamente coordenadas WGS 84, y finalmente haz clic en **«Start Simulation»**.
7. Abre la app Mapas integrada en el iPhone para observar el cambio de ubicación.
8. Al terminar, haz clic en **«Restore Real Location»** y comprueba en Mapas que la ubicación real ha vuelto.

## Modo de desarrollador

La simulación de ubicación requiere que el dispositivo esté en modo de desarrollador. En Windows puedes activarlo de cualquiera de estas dos formas:

**Método 1: activación manual en el teléfono (recomendada)**

Ve a **Ajustes → Privacidad y seguridad → Modo de desarrollador** en el iPhone, actívalo y reinicia cuando el sistema lo pida.

**Método 2: solicitud de activación enviada por Meridian**

El software puede enviar una solicitud de activación del modo de desarrollador al dispositivo seleccionado a través del servicio AMFI; el dispositivo se reinicia después y la confirmación final se realiza siempre en la pantalla del teléfono.

> [!IMPORTANT]
> Debido a los mecanismos de seguridad de iOS, el sistema rechaza la solicitud mientras haya un código de bloqueo definido (el software muestra un error correspondiente). Si quieres usar este método, desactiva primero tú mismo temporalmente el código de bloqueo en **Ajustes → Face ID y código** del teléfono (Face ID también quedará desactivado temporalmente). **Meridian nunca lee, registra ni almacena tu código.** Tras enviar la solicitud, el iPhone se reinicia automáticamente; confirma «Activar modo de desarrollador» en la pantalla del teléfono y **vuelve a activar inmediatamente tu código y Face ID**. Los dispositivos que ya están en modo de desarrollador no necesitan desactivar el código.

## Alcance, límites y compatibilidad

- **Funcionamiento**: la herramienta llama a la interfaz del sistema de simulación de ubicación mediante el protocolo DVT estándar, modificando la coordenada GPS simulada que informa el dispositivo. Una llamada correcta a la interfaz solo significa que el flujo del protocolo se completó — **no es una verificación independiente de la ubicación real del dispositivo**.
- **Versiones del sistema**: el código fuente exige **iOS 17.4 o posterior** (las versiones anteriores se rechazan explícitamente). La disponibilidad en versiones más recientes depende del soporte de `pymobiledevice3 11.12.5` y de la imagen de disco de desarrollador personalizada (DDI) correspondiente; la primera conexión puede requerir descargar por red una imagen que coincida con la versión actual de iOS.
- **Estado de la verificación**: las pruebas unitarias se ejecutan contra dispositivos simulados y cubren la validación de coordenadas, el descubrimiento anónimo de dispositivos, la restauración de sesiones, la detección de desconexión, etc.; **el comportamiento GPS real y la compatibilidad con las últimas versiones de iOS no se han verificado en hardware real** — véase [docs/verification.md](../verification.md). Este documento no constituye ninguna garantía de compatibilidad o de éxito.
- **Restricciones de servicios regionales**: simular coordenadas GPS **no desbloquea, ni promete desbloquear, ningún servicio del sistema sujeto a restricciones regionales** (como Apple Intelligence). La disponibilidad de estas funciones depende del chip del dispositivo, la versión de iOS, el idioma del sistema, los ajustes de Siri y las políticas del lado del servidor de Apple. Según la [documentación oficial de Apple](https://support.apple.com/es-es/121115), en los iPhone comprados en China continental no están disponibles funciones como Apple Intelligence; esta herramienta **no modifica la región de la cuenta de Apple, no altera la región de venta del hardware y no puede eludir la autorización a nivel de sistema o de servidor**.
- **Restauración de la ubicación**: al cerrar la ventana con normalidad o hacer clic en «Restore Real Location», el programa borra activamente el estado simulado. Si se produce una desconexión inesperada, un fallo o una terminación forzada, es posible que la restauración no se haya efectuado — en ese caso la interfaz sigue mostrando una advertencia; vuelve a conectar y haz clic en restaurar, o simplemente reinicia el iPhone (un reinicio restablece la ubicación simulada).
- **Apple Watch**: los accesorios vinculados como el Apple Watch podrían verse afectados sincrónicamente en teoría, pero el autor no posee un dispositivo de este tipo para verificarlo en la práctica ni ha escrito rutinas específicas para el Watch; se agradecen las contribuciones de la comunidad para tales adaptaciones.

## Ubicaciones predefinidas

Los preajustes se definen en [`data/presets.json`](../../data/presets.json); las coordenadas proceden de páginas públicas de Apple (datos estructurados de las páginas de las tiendas; Apple Park es un centro aproximado del campus). Los preajustes solo sirven para elegir rápidamente lugares representativos — a nivel de protocolo todas las coordenadas son equivalentes. Para puntos exactos, introduce directamente valores WGS 84.

| Región | Lugar | Latitud | Longitud |
| :--- | :--- | ---: | ---: |
| Estados Unidos | Campus de Apple Park | 37.334643 | -122.008972 |
| Estados Unidos | Apple Park Visitor Center | 37.332890 | -122.005200 |
| Hong Kong, China | Apple ifc mall | 22.284630 | 114.159172 |
| Japón | Apple Marunouchi | 35.680176 | 139.763855 |
| Reino Unido | Apple Regent Street | 51.514240 | -0.142140 |
| Alemania | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| Francia | Apple Champs-Élysées | 48.872217 | 2.301233 |
| Singapur | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| Australia | Apple Sydney | -33.868890 | 151.206780 |

## Privacidad y transparencia de red

- **Telemetría cero, local primero**: no se registran nombres de dispositivos, números de serie, UDID, historiales de ubicación ni registros de fallos; no hay procesos residentes en segundo plano, sistemas de cuentas ni ningún mecanismo de reporte de datos.
- **Aislamiento entre procesos**: los identificadores del dispositivo solo se usan dentro del proceso del motor en segundo plano; la interfaz solo interactúa mediante tokens temporales aleatorios, sin escritura en disco ni en registros; las salidas sin procesar y los textos de excepción de bibliotecas de terceros se descartan.
- **Comportamiento de red transparente**:
  - Todos los cambios de ubicación se realizan dentro del canal USB entre tu PC y tu propio dispositivo.
  - El primer montaje de una imagen de disco de desarrollador personalizada (DDI) puede requerir conectarse a los servidores oficiales de Apple para descargar una imagen firmada coincidente.
  - Al hacer clic en **«You Are Here»**, el programa realiza una consulta HTTPS de solo lectura a servicios públicos de geolocalización por IP (ipapi.co / ipwho.is) para rellenar una coordenada de referencia aproximada; la consulta no transmite ningún identificador de hardware ni guarda registros de ubicación.

## Arquitectura

- **Interfaz**: `src/main.cpp` — aplicación de una sola ventana en C++20 / Win32 / GDI+, con mapa y controles de dibujo propio y compatibilidad con DPI.
- **Motor**: `backend/bridge.py` — empaquetado con PyInstaller en `engine/meridian-engine.exe`; se comunica con la interfaz mediante tuberías anónimas en formato JSON Lines (comandos por stdin / eventos por stdout), sin shell y sin abrir ningún listener de red.
- **Canal del dispositivo**: descubrimiento USB → comprobación de vinculación y del modo de desarrollador → montaje de la DDI personalizada → UserspaceRsdTunnel → DVT LocationSimulation; durante una sesión se comprueba la presencia USB cada 2 segundos y cada paso tiene un límite de tiempo, con algunas excepciones como la descarga de la DDI.
- Para el diseño detallado, véase [docs/architecture.md](../architecture.md).

## Compilación desde el código fuente

### 1. Compilación cruzada del frontend C++ en WSL

Recomendado: Ubuntu 24.04 (WSL 2) con compilación cruzada de MinGW-w64:

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

El resultado se escribe en `.build/windows/Meridian.exe`, enlazado estáticamente con el runtime de GCC.

### 2. Empaquetado del motor Python en Windows

Ejecuta lo siguiente en Windows PowerShell (Python 3.12 x64), en orden:

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1` realiza, en orden: la suite completa de pruebas unitarias → el empaquetado del motor en `release/Meridian/engine` → las autopruebas del motor y de la interfaz (`--self-test`) → las auditorías de privacidad e información sensible → la generación de `Meridian-0.1.0-windows-x64.zip`, del archivo fuente y de un manifiesto de sumas SHA256, seguido de una prueba de humo del paquete portable. El flujo de CI está en [.github/workflows/build.yml](../../.github/workflows/build.yml).

### 3. Herramientas de línea de comandos y autopruebas

- `ios_location_tool.py`: frontend de línea de comandos opcional, p. ej. `python ios_location_tool.py --preset 1`, `python ios_location_tool.py --lat 37.334643 --lon -122.008972` o `--clear` (requiere instalar antes las dependencias de `requirements.txt`).
- `diagnose_system.py`: imprime una autoprueba de dependencias en formato JSON (sistema, versiones de Python y de pymobiledevice3, resultado de la validación de coordenadas).
- `Meridian.exe --self-test report.json`: ejecuta la autoprueba de la interfaz nativa; `Meridian.exe --render-preview out.png [página 0-2] [idioma 0-2]`: renderiza una vista previa de la interfaz fuera de pantalla.
- `engine/meridian-engine.exe --self-test`: autoprueba de solo importación del motor empaquetado (no conecta ningún dispositivo).

## Contribuir

Se agradecen las mejoras de compatibilidad, accesibilidad, interacción con el mapa y redacción; las convenciones están en [CONTRIBUTING.md](../../CONTRIBUTING.md). Puntos clave:

- La salida stdout del backend solo debe transportar eventos JSON anónimos; no añadas excepciones sin procesar, UDID, nombres de dispositivos ni registros completos de comandos.
- No escribas nunca «comando enviado» como si fuera «ubicación física verificada»; los fallos de restauración deben ser visibles en la interfaz.
- Tras modificar la lógica del dispositivo, ejecuta `python -m unittest discover -s tests -v`.
- Los informes de problemas solo deben contener la versión de iOS, la clase de dispositivo, la versión de la aplicación, el código de error anónimo y los pasos de reproducción; no envíes registros de vinculación, ID de Apple, números de serie ni información de ubicación personal (véase [SECURITY.md](../../SECURITY.md)).

## Descargo de responsabilidad y normas de uso

> [!IMPORTANT]
> Este proyecto es una herramienta de código abierto para pruebas de desarrollo móvil e investigación técnica.

1. **Uso previsto**: exclusivamente para que desarrolladores de aplicaciones móviles depuren escenarios LBS, prueben el comportamiento de mapas entre regiones y realicen investigación académica sobre protocolos de comunicación de bajo nivel.
2. **Abuso prohibido**: el software no debe utilizarse para ninguna actividad que infrinja leyes y reglamentos, viole los derechos legítimos de terceros o perjudique la competencia leal, incluidos, entre otros:
   - pedidos falsos, acaparamiento de pedidos y fraude de despacho en plataformas de transporte con conductor, carga o entrega instantánea;
   - ubicación falsa y fraude de fichaje en software de asistencia empresarial;
   - trampas, bots o granjas de beneficios que perjudiquen la equidad de los juegos en línea;
   - eludir políticas regulatorias o infringir las condiciones de servicio (ToS) de terceros.
3. **Limitación de responsabilidad**: los autores y contribuidores no asumen responsabilidad alguna por disputas legales, sanciones administrativas, suspensiones de cuentas, pérdidas de datos o fallos de hardware sufridos por cualquier persona u organización directa o indirectamente por el uso o la difusión de este software. Descargar, clonar, compilar o ejecutar este software implica la aceptación de estas normas.

## Licencia y créditos

- Este proyecto es de código abierto bajo la licencia **[GPL-3.0-or-later](../../LICENSE)**.
- El protocolo de comunicación con el dispositivo se basa en [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5 (GPL-3.0-or-later).
- El análisis JSON utiliza [nlohmann/json](https://github.com/nlohmann/json) 3.12.0 (MIT, integrado en `third_party/`).
- Los datos de mapas usan datos terrestres 1:110m de [Natural Earth](https://www.naturalearthdata.com/) (dominio público).
- Para el resto de dependencias de terceros y los textos completos de las licencias, véase [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) y el directorio `licenses/` dentro del paquete de publicación.
- Meridian es una herramienta independiente de código abierto, no afiliada ni respaldada por Apple Inc.
