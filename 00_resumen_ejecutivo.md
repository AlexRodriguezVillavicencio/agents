# OpenClaw — Resumen Ejecutivo

> **Versión analizada**: 2026.2.24
> **Stack**: TypeScript/ESM, Node.js 22+, monorepo con pnpm workspaces
> **Propósito**: Plataforma de asistente IA personal multi-canal con agentes orquestados, sistema de habilidades (skills) plug-and-play y control plane vía WebSocket.

---

## ¿Qué es OpenClaw?

OpenClaw es un **sistema de agentes IA distribuido** que actúa como gateway central entre el usuario y múltiples canales de mensajería (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, etc.). El sistema orquesta modelos de lenguaje (LLMs) con herramientas extensibles ("skills") y puede delegar tareas a sub-agentes especializados.

**Metáfora de negocio**: Es como un "sistema nervioso central" para IA personal que:
1. Escucha mensajes de 13+ canales simultáneamente
2. Enruta cada mensaje al agente correcto según la sesión
3. El agente decide qué habilidades/herramientas usar
4. Puede spawner sub-agentes para tareas paralelas
5. Devuelve la respuesta por el canal de origen

---

## Componentes Principales

| Componente | Responsabilidad | Archivo Clave |
|---|---|---|
| **Gateway** | Control plane WebSocket, orquesta todo | `src/gateway/server.impl.ts` |
| **Agent Runtime** | Ejecuta el LLM + tools | `src/agents/pi-embedded-runner.ts` |
| **Skills** | Capacidades plug-and-play | `src/agents/skills/workspace.ts` |
| **Memory** | Búsqueda vectorial + BM25 | `src/memory/manager.ts` |
| **Channels** | Adaptadores de mensajería | `src/channels/` |
| **Security** | Auditoría y políticas | `src/security/audit.ts` |
| **Plugins** | Extensiones del sistema | `src/plugins/loader.ts` |
| **Subagents** | Orquestación multi-agente | `src/agents/subagent-registry.ts` |

---

## Flujo de Alto Nivel

```
Usuario (Telegram / WhatsApp / CLI / etc.)
         │
         ▼
   ┌─────────────────────────────┐
   │    GATEWAY (WebSocket)       │   ← src/gateway/server.impl.ts
   │    ws://127.0.0.1:18789      │
   └──────────┬──────────────────┘
              │
         ┌────▼──────┐
         │  Channel   │   ← src/channels/
         │  Manager   │
         └────┬───────┘
              │ resolveSessionKey
         ┌────▼───────────────────┐
         │  Agent Scope Resolver  │   ← src/agents/agent-scope.ts
         │  agentId + sessionKey  │
         └────┬───────────────────┘
              │
     ┌────────▼──────────────────────────────┐
     │         AGENT RUNTIME                  │
     │  ┌────────────┐  ┌──────────────────┐  │
     │  │  Pi Agent  │  │  Skills Loader   │  │
     │  │ (Embedded) │  │  (Workspace)     │  │
     │  └────────────┘  └──────────────────┘  │
     │  ┌────────────┐  ┌──────────────────┐  │
     │  │   Memory   │  │   Tool Policy    │  │
     │  │  (SQLite)  │  │  (Approve/Deny)  │  │
     │  └────────────┘  └──────────────────┘  │
     └────────────────────────────────────────┘
              │
         ┌────▼──────────────┐
         │  Sub-Agents        │   ← src/agents/subagent-registry.ts
         │  (si se necesitan) │
         └────────────────────┘
              │
         ┌────▼──────────────┐
         │  Response          │
         │  (canal original)  │
         └────────────────────┘
```

---

## Números Clave del Sistema

| Métrica | Valor |
|---|---|
| Canales soportados | 13+ |
| Skills máximas en prompt | 150 |
| Chars máximos de skills en prompt | 30.000 |
| Tamaño máximo por skill | 256 KB |
| Timeout por defecto agente | 300 seg |
| Puerto Gateway (default) | 18789 |
| Profundidad máxima subagentes | 10 |

---

## Documentos Detallados

- [01_arquitectura_general.md](01_arquitectura_general.md) — Estructura de archivos, entry points, configuración
- [02_logica_negocio.md](02_logica_negocio.md) — Flujos de negocio, sesiones, canales, comandos
- [03_sistema_seguridad.md](03_sistema_seguridad.md) — Auditoría, políticas DM, herramientas peligrosas, auth
- [04_sistema_memoria.md](04_sistema_memoria.md) — Vector + BM25, embeddings, fuentes, sincronización
- [05_delegacion_skills_agentes.md](05_delegacion_skills_agentes.md) — Skills, plugins, tools, subagentes
- [06_orquestacion_y_flujos.md](06_orquestacion_y_flujos.md) — Flujos completos paso a paso
