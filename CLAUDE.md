# CLAUDE.md · ollin-runtime

Ollin Runtime es el motor que ejecuta los programas PLC. Es una biblioteca sin hardware; cada host (firmware, simulador, vPLC) le da E/S, reloj y almacenamiento.

## Alcance de este repositorio

- **Sí:** núcleo del runtime (`no_std` + `alloc`): carga y verificación de módulos según la ABI, planificador de tareas cíclicas, imagen de E/S, forzado y modificación, watchdog, retain, instantáneas para monitoreo; traits de HAL (E/S, reloj, almacenamiento); adaptadores de motor WASM (wasmi para MCU; wasmtime para vPLC); binario del **vPLC**.
- **No:** drivers de hardware concretos (están en `ollin-plc`), el protocolo (`ollin-link`), el compilador (`ollin-studio`).

## Especificaciones que implementa

| Especificación | Papel |
|---|---|
| [0003 ABI](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0003-runtime-abi.md) | **Host** de referencia: ejecuta lo que genera el compilador |
| [0002 Descriptores](https://github.com/alexrdrzn/ollin/blob/main/docs/specs/0002-device-descriptor.md) | Lee recursos y límites del dispositivo; aquí vive el descriptor del vPLC |
| [0004 ollin-link](https://github.com/alexrdrzn/ollin-link/blob/main/docs/specs/0004-ollin-link.md) | El vPLC aloja el servidor |

## Restricciones de diseño

- El núcleo debe compilar en `no_std` + `alloc` para Xtensa (ESP32-S3) y también para `wasm32` (simulador en el navegador).
- Determinismo: durante una tarea no hay E/S, reloj ni red; todo sale de la memoria preparada antes (0003 §1).
- La decisión D04 (WASM + wasmi en MCU) es **provisional** hasta que la Prueba A (en `ollin-plc`) la confirme.

## Ecosistema Ollin

Ollin es una plataforma abierta para programar PLCs: IDE, runtime, simulador, vPLC, HMI y hardware modular. Está repartida en varios repositorios:

| Repositorio | Contenido |
|---|---|
| [`ollin`](https://github.com/alexrdrzn/ollin) | **Fuente de verdad**: visión, roadmap, decisiones, matriz de compatibilidad y especificaciones compartidas |
| [`ollin-studio`](https://github.com/alexrdrzn/ollin-studio) | IDE (Tauri, escritorio y web): editores PLC (LD, FBD, SFC, ST), HMI, variadores y servos; compilador; simulador; MCP |
| [`ollin-link`](https://github.com/alexrdrzn/ollin-link) | Protocolo entre clientes (Studio, HMI, MCP) y dispositivos (PLC, vPLC, simulador): especificación y librería |
| [`ollin-runtime`](https://github.com/alexrdrzn/ollin-runtime) | Motor de ejecución WASM, ciclo de scan, forzado y watchdog; sin hardware. Incluye el vPLC |
| [`ollin-plc`](https://github.com/alexrdrzn/ollin-plc) | Firmware del PLC (ESP32-S3), OllinBus del lado CPU, hardware y descriptores de las CPUs Oubliq |
| [`ollin-module-sdk`](https://github.com/alexrdrzn/ollin-module-sdk) | SDK de módulos de expansión, OllinBus del lado módulo, firmwares de ejemplo, herramienta de conformidad |

## Reglas para trabajar en el ecosistema

1. **`ollin` es la fuente de verdad.** Antes de implementar algo que toque un contrato entre repositorios (formato de proyecto, descriptores, ABI, ollin-link, OllinBus), lee la especificación vigente en [`ollin/docs/specs`](https://github.com/alexrdrzn/ollin/tree/main/docs/specs). Si la sesión no tiene `ollin` conectado y hace falta, conéctalo en modo solo lectura en vez de suponer.
2. **Primero la especificación, después el código.** Si un cambio altera un contrato, primero se actualiza la especificación (en `ollin` o en el repositorio dueño de esa especificación) y se registra la decisión en `ollin/docs/decisions.md`.
3. **No duplicar documentación entre repositorios.** Se enlaza a la especificación; no se copia.
4. **Idioma:** documentación y especificaciones en español; código, identificadores, nombres de crates y mensajes de commit en inglés.
5. **Licencia:** MIT/Apache-2.0. No agregar dependencias GPL o AGPL.
6. **Ramas:** el trabajo va en ramas y se integra a `main` por pull request.
