# F1 2020 Race Engineer — Spec de proyecto

## 1. Objetivo

App de escritorio para mejorar el rendimiento en F1 2020, inspirada en apps tipo "AI Race Engineer" pero autoalojada y adaptada a un PC con recursos limitados (almacenamiento reducido, gráficos integrados). Se construye por fases, empezando simple y sumando capas.

## 2. Diagnóstico de conectividad (ya resuelto)

- Se intentó usar una app de terceros tipo "AI Race Engineer" — no lograba conectarse a la telemetría del juego.
- Se descartó que fuera un problema de red propio: un listener UDP crudo en Python (`socket.bind(("0.0.0.0", 20777))`) confirmó que F1 2020 sí transmite correctamente los paquetes por el puerto 20777 en loopback (127.0.0.1).
- Conclusión: el fallo era específico de esa app, no del entorno. Vía libre para construir sobre UDP directo.
- Causas de conexión fallida a tener en cuenta si vuelve a pasar (con otras herramientas, otros dispositivos, etc.): firewall de Windows sin permiso público/privado, perfil de red "Público" en vez de "Privado", dos apps escuchando el mismo puerto a la vez (Windows no lo permite), VPN activa, o herramientas de optimización de red de terceros.

## 3. Enfoque: desarrollo por fases

### Fase 1 — Dashboard de telemetría en vivo
Objetivo: validar el parser y tener algo usable desde el día uno. Muestra velocidad, RPM, marcha, temperatura/presión de neumáticos, combustible, delta de vuelta y daño. Sin IA todavía.

### Fase 2 — Optimizador de setups con IA
Motor de reglas que cruza el estilo de manejo detectado en telemetría (ángulo de dirección vs. g-lateral para sub/sobreviraje, temperatura de neumáticos por eje) con los setups guardados por circuito. Claude API genera la recomendación.

**Formato de salida obligatorio para cualquier recomendación de setup** (instrucción estándar ya definida):
- Todos los valores de configuración completos.
- Delta/incremento recomendado para ajuste en vivo: reparto de frenos en pasos de ±2%, diferencial en saltos de 10–20+ puntos.
- Curvas/sectores específicos donde conviene subir o bajar cada ajuste.

### Fase 3 — Ingeniero por voz en tiempo real
STT + Claude API + TTS. Fase más pesada en recursos; usar Claude en la nube (ya hay API key) en vez de un LLM local para no cargar la GPU integrada.

## 4. Arquitectura técnica

**Núcleo común (se construye una sola vez):**
- Listener/parser UDP sobre el puerto 20777, decodificando los paquetes de F1 2020 (telemetría, setup, daño, sesión, vueltas, clasificación).
- SQLite local para loguear cada vuelta/sesión.
- Backend en Node.js/TypeScript que expone los datos vía WebSocket/SSE.
- Frontend: servidor local + pestaña de navegador con React (se descarta Electron por el peso en un PC con gráficos integrados).

**Fase 2 en adelante:** capa de IA sobre Claude API, consumiendo los datos ya logueados en SQLite.

## 5. Base de código elegida: racehub-io/f1-telemetry-client

- TypeScript/Node — mismo stack que el cliente web de Claude API ya desarrollado, sin curva de aprendizaje extra.
- Decodifica todos los tipos de paquete de F1 2020 (no un subconjunto), con API basada en eventos (`client.on(PACKETS.carTelemetry, ...)`).
- MIT License, 170 estrellas / 40 forks en GitHub.
- Mantenimiento bajo pero aceptable: el formato de paquetes de F1 2020 está congelado hace años, así que no depende de actualizaciones activas. Alcance chico y auditable si hay que corregir algo.
- Repo clonado localmente para poder modificarlo directamente (no se usa como dependencia npm de solo lectura).

## 6. Estado actual

- Carpeta de trabajo: `F1 manager` (Escritorio, Windows).
- Diagnóstico de red: hecho y confirmado (`listener.py`).
- Repo `f1-telemetry-client` clonado dentro de la carpeta de trabajo.
- Pendiente: correr el playground del repo para confirmar la decodificación de los paquetes reales del juego.

## 7. Próximos pasos

1. Correr `npm install` + `npm run start` en el repo clonado y confirmar que decodifica bien la telemetría de una vuelta real.
2. Escribir un script mínimo propio que imprima solo el paquete `carTelemetry` (velocidad, RPM, marcha) como primer punto de apoyo.
3. Definir el esquema de SQLite para loguear sesiones/vueltas.
4. Construir la UI de la Fase 1 (dashboard en vivo).
