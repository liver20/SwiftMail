![Swift Mail](./swiftmail-icon-512.png)

# Swift Mail

**Cliente de correo Android rápido, privado y personalizable con Material 3 Expressive, Glass UI y modo AMOLED puro.**

Multi-cuenta · Microsoft Graph · Gmail OAuth2 · IMAP / POP3 / JMAP / EWS · IA multi-proveedor · Copia cifrada AES-256-GCM

---

## Características principales

### Cuentas y protocolos
- **Multi-protocolo real:** Gmail (OAuth 2.0 / contraseña de aplicación), Outlook / Hotmail / Live / Microsoft 365 vía **Microsoft Graph API v1.0** (sin depender de IMAP), Exchange (EWS), Fastmail (JMAP), Yahoo, IMAP y POP3.
- **Bandeja unificada y organización flexible:** barra lateral retráctil con 3 modos de vista, orden personalizado de cuentas, contadores estrictos de no leídos, carpetas personalizadas/ocultables y cambio rápido de cuenta desde la barra inferior.
- **Conversaciones y productividad:** agrupación por hilos, correos fijados arriba, posponer (*Snooze*), envío programado, deshacer envío, plantillas reutilizables y widgets nativos de pantalla de inicio.

### Lectura, búsqueda y redacción
- **Visor HTML seguro y legible:** adaptación automática al modo oscuro con interruptor de papel claro en 1 toque, impresión en blanco, resolución de imágenes incrustadas (`cid:`), vista previa/descarga de adjuntos y exportación `.eml`.
- **Buscador instantáneo local y en servidor:** búsqueda FTS4 local y búsqueda remota por asunto, remitente, texto completo o intervalo de fechas.
- **Editor de firmas HTML:** diseño visual con logotipos incrustados, plantillas y asignación independiente por cuenta.

### Privacidad, antispam y bajas
- **Privacidad activa:** bloqueo de imágenes remotas por defecto, eliminación de píxeles de rastreo y parámetros UTM/tracking en enlaces, avisos de enlaces sospechosos, soporte **OpenPGP**, bloqueo biométrico por huella y bloqueo de capturas de pantalla.
- **Antispam local:** verificación visual de SPF/DKIM/DMARC, sensibilidad ajustable y listas de remitentes, asuntos y dominios bloqueados o de confianza.
- **Anular suscripciones en 1 clic:** detección de boletines (RFC 2369 / RFC 8058) con baja directa y lista persistente sincronizada.
- **Reglas de correo automáticas:** mueve o clasifica correos entrantes según remitente o asunto.

### Inteligencia Artificial y Calendario
- **Asistente IA con tu propia API Key:** compatible con **Gemini, OpenAI (ChatGPT), Claude, DeepSeek, Groq, OpenRouter** o endpoint OpenAI personalizado para resumir correos, redactar respuestas y traducir correos HTML en 1 toque.
- **Calendario integrado:** detección y respuesta (RSVP) a invitaciones `.ics`, recordatorios nativos y sincronización con Google Calendar.

### Diseño y personalización
- **Material 3 Expressive + Glass UI:** colores dinámicos del fondo de pantalla (Android 12+), paletas personalizadas y modos **Sistema, Claro, Oscuro y AMOLED (`#000000`)**.
- **Control total de la interfaz:** 5 estilos de icono de app, tipografía y tamaño de lectura configurables, barra de etiquetas arriba o abajo, gestos de deslizamiento personalizables y buscador integrado en Configuración.

### Copias de seguridad cifradas y actualizaciones
- **Bóveda cifrada E2E (`AES-256-GCM` + `PBKDF2-HMAC-SHA256`):** respalda y restaura cuentas, firmas, reglas, antispam, bajas de suscripciones y ajustes en Google Drive (`appDataFolder`), nube Gmail y almacenamiento persistente del dispositivo, con detección automática al iniciar sesión.
- **Actualizaciones integradas (edición Direct):** comprobación automática al abrir la app con verificación de firma y resumen **SHA-256**.

---

## Requisitos
- **Android 8.0 (API 26)** o superior.
- Compilado con Kotlin, Jetpack Compose y Material 3 Expressive (target SDK 35).

## Privacidad
Swift Mail conecta directamente desde tu dispositivo con tus servidores de correo y tus propias claves de IA, sin servidores intermedios ni venta de datos. Consulta la política completa en [Política de privacidad](./docs/privacidad.html).
