# Deispa Planner

App para planificar y costear proyectos: carta Gantt por fases, hitos, ruta crítica, recursos, costos y flujo de caja. Funciona en Mac y en Windows.

## Descargar

Entra a **[Releases → última versión](https://github.com/GoAgentic-AI/Deispa_Planner_Descargas/releases/latest)** y, en "Assets", baja el instalador de tu equipo:

| Equipo | Archivo |
| --- | --- |
| Mac (chip Apple o Intel) | `Deispa_Planner-X.Y.Z-mac-universal.dmg` |
| Windows 10 u 11 (64 bits) | `Deispa_Planner-X.Y.Z-win-x64.exe` |

No necesitas bajar "Source code": GitHub lo agrega automáticamente y solo contiene este documento.

## Instalar en Mac

1. Abre el archivo `.dmg` y arrastra **Deispa Planner** a la carpeta **Aplicaciones**.
2. Abre la app desde Aplicaciones. La primera vez macOS avisa que no puede verificar al desarrollador.
3. Ve a **Ajustes del Sistema → Privacidad y seguridad**, baja hasta el aviso de Deispa Planner y pulsa **Abrir igualmente**. Confirma con tu contraseña.

Esto se hace solo una vez.

## Instalar en Windows

1. Abre el archivo `.exe`.
2. Si aparece **"Windows protegió su PC"**, pulsa **Más información** y luego **Ejecutar de todas formas**.
3. Sigue el instalador. Queda un acceso directo en el escritorio y en el menú Inicio.

Los avisos aparecen porque el instalador todavía no tiene firma digital. La app es la misma.

## Primeros pasos

- **Archivo → Nuevo proyecto** para empezar, o **Archivo → Abrir…** para abrir una carta Gantt.
- Cada proyecto se guarda como un archivo `.json` donde tú elijas (Ctrl+S en Windows, ⌘S en Mac). Puedes guardarlo en la carpeta de cada cliente y compartirlo.
- **Archivo → Exportar tareas a Excel (.csv)** para llevar las tareas a una planilla.

## Control por voz (opcional)

Puedes dar órdenes por voz o escritas ("mueve la fase 2 una semana", "¿cuánto cuesta el proyecto?"). Se configura en **Voz → Configuración de voz e inteligencia…** y requiere claves de API propias, que se guardan solo en tu equipo:

- **Inteligencia** (elige una): Claude de Anthropic ([platform.claude.com](https://platform.claude.com)), OpenAI o Google Gemini.
- **Voz** (opcional): ElevenLabs, para dictar y escuchar las respuestas. También puedes usar el dictado del sistema (Windows + H en Windows, la tecla de dictado en Mac).

Cada proveedor cobra por uso a tu cuenta. La primera vez que uses el micrófono, el sistema te pedirá permiso.

## Actualizaciones

Cuando haya una versión nueva, aparece en la misma página de Releases. Baja el instalador nuevo e instálalo encima; tus proyectos `.json` no se tocan.
