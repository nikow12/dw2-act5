# Lumen Model Chat

Aplicación web desarrollada con Vue 3 y Vite para conversar con modelos de inteligencia artificial instalados localmente mediante Ollama.

## Requisitos

- Node.js 18 o superior.
- Ollama instalado y en ejecución.
- Un modelo local descargado, por ejemplo `qwen3:4b`.

## Instalación

```bash
npm install
```

## Configuración de Ollama

Inicia el servicio de Ollama:

```bash
ollama serve
```

Descarga un modelo si todavía no está instalado:

```bash
ollama pull qwen3:4b
```

La aplicación utiliza por defecto `http://127.0.0.1:11434`. Para cambiar la dirección, crea un archivo `.env` con:

```env
VITE_OLLAMA_URL=http://127.0.0.1:11434
```

Si el navegador bloquea la petición por CORS, configura Ollama para aceptar el origen local antes de iniciar el servicio.

## Ejecución

```bash
npm run dev
```

Para generar la versión de producción:

```bash
npm run build
```

## Funcionalidades

- Detección automática de Ollama mediante `/api/tags`.
- Selector de modelos instalados.
- Chat local mediante `/api/generate`.
- Indicador de carga y mensajes de error.
- Historial de conversaciones guardado en `localStorage`.
- Memoria limitada para reducir el tamaño del contexto.
- Limpieza manual de la memoria.
- Copia de respuestas.
- Formato Markdown básico para títulos, código y listas.
- Tema claro y oscuro.
- Diseño responsive para pantallas pequeñas.

## Decisiones de integración

Se utiliza el endpoint nativo `/api/generate` porque ofrece una respuesta estable con el modelo utilizado en este proyecto. Para Qwen3 se añade `/no_think` y se solicita una respuesta final en español sin mostrar razonamientos internos. Las respuestas se limitan a los últimos mensajes para evitar que el contexto crezca demasiado.

## Modificaciones visuales

La interfaz base se adaptó con una identidad propia llamada Lumen Model Chat. Se modificaron la paleta de colores, la tipografía, la disposición del panel lateral, el selector de modelos, el área de conversación y el compositor de mensajes. También se añadió soporte para tema claro y oscuro.

## Dificultades resueltas

- Diferencias entre las respuestas de `/api/chat` y `/api/generate`.
- Respuestas de Qwen3 que incluían razonamientos internos.
- Respuestas incompletas por exceso de contexto.
- Detección de modelos y manejo de Ollama no disponible.
- Compatibilidad visual del selector de modelos en los dos temas.
