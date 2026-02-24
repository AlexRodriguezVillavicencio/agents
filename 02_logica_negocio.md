# OpenClaw — Lógica de Negocio

---

## 1. Concepto Central: El Gateway como "Sistema Nervioso"

OpenClaw no es un chatbot: es un **sistema de routing inteligente** que conecta múltiples canales de mensajería con múltiples agentes IA. La lógica de negocio gira en torno a:

1. **Recibir** mensajes de cualquier canal
2. **Identificar** a qué agente y sesión pertenecen
3. **Ejecutar** el agente con las herramientas correctas
4. **Devolver** la respuesta al canal de origen

---

## 2. Modelo Multi-Agente

El sistema permite configurar múltiples agentes con identidades, herramientas y workspaces distintos.

**Ref**: `src/config/types.ts` → `OpenClawConfig.agents`

```
Config:
  agents:
    list:
      - id: "main"
        name: "Asistente Principal"
        model: "claude-opus-4"
        skills: ["github", "calendar", "web-search"]

      - id: "research"
        name: "Agente de Investigación"
        model: "claude-sonnet-4"
        skills: ["web-search", "arxiv"]
        workspace: "~/research"

      - id: "soporte"
        name: "Agente de Soporte"
        model: "gpt-4o"
        skills: ["jira", "confluence"]
```

**Resolución del agente desde session key**:
```typescript
// Ref: src/agents/agent-scope.ts → resolveSessionAgentId()
// La session key "agent:research:telegram:direct:+123" → agentId = "research"
resolveSessionAgentId(params) → string
```

---

## 3. Canales de Mensajería Soportados

**Ref**: `src/channels/` (40+ archivos)

| Canal | Librería | Tipo |
|---|---|---|
| WhatsApp | Baileys | Built-in |
| Telegram | grammY | Built-in |
| Slack | Bolt.js | Built-in |
| Discord | discord.js | Built-in |
| Google Chat | Chat API | Built-in |
| Signal | signal-cli | Built-in |
| iMessage | macOS native | Built-in |
| BlueBubbles | Proxy | Built-in |
| WebChat | Browser UI | Built-in |
| Microsoft Teams | — | Extension |
| Matrix | — | Extension |
| Zalo | — | Extension |

**Channel Manager**:
**Ref**: `src/gateway/server-channels.ts` → `createChannelManager()`

```typescript
// Ref: src/gateway/server-channels.ts
createChannelManager({
  config: OpenClawConfig,
  gateway: GatewayServer,
  onEvent: (evt) => void
}) → ChannelManager

// API del Channel Manager
ChannelManager = {
  connect(channelId: ChannelId) → Promise<void>     // Conecta canal
  disconnect(channelId: ChannelId) → Promise<void>  // Desconecta canal
  send(message: OutboundMessage) → Promise<void>    // Envía mensaje
  getStatus(channelId: ChannelId) → ChannelStatus  // Estado del canal
}
```

---

## 4. Flujo de Mensaje Entrante (Inbound)

**Ref**: `src/channels/` → `src/commands/agent.ts`

```
Mensaje llega por Telegram/Slack/WhatsApp/etc.
     │
     ▼
parseChannelMessage()
     ├── Extrae: sender, contenido, adjuntos
     └── Normalización específica por canal
     │
     ▼
resolvePairingPolicy()              ← src/security/dm-policy-shared.ts
     ├── Check allowlist del canal
     ├── Valida política DM (pairing/open/closed)
     └── Si desconocido: solicita código de pairing
     │
     ▼
resolveSessionAgentId()             ← src/agents/agent-scope.ts
     ├── Identifica agentId desde session key
     └── Construye sessionKey completo
     │
     ▼
queueEmbeddedPiMessage(sessionKey, message)
     ├── Agrega a cola de mensajes de la sesión
     └── Despierta al agente si está idle
     │
     ▼
runAgentAttempt()                   ← src/commands/agent.ts
     │
     ▼
deliverResponse()
     ├── Parsea respuesta en bloques
     ├── Aplica política de entrega
     └── Envía al canal de origen
```

---

## 5. Flujo de Ejecución del Agente

**Ref**: `src/commands/agent.ts` → `runAgentAttempt()`

```
Entrada: { sessionKey, body, model, skills, ... }
     │
     ▼
loadConfig()
     │
     ▼
resolveSessionAgentId()
     │
     ▼
ensureAgentWorkspace()
     │
     ▼
buildWorkspaceSkillSnapshot()      ← src/agents/skills/workspace.ts
     ├── Carga skills bundled
     ├── Carga skills de workspace
     ├── Carga skills de plugins
     └── Aplica filtros y límites
     │
     ▼
createOpenClawTools()              ← src/agents/openclaw-tools.ts
     ├── Browser Control
     ├── Canvas
     ├── Memory Search
     ├── Sessions/Subagents
     ├── Web Search/Fetch
     ├── Image
     ├── Cron
     ├── TTS
     └── Plugin Tools
     │
     ▼
Routing del Runtime:
     ├── isCliProvider()? → runCliAgent()       // Agente externo (Claude CLI)
     └── Else → runEmbeddedPiAgent()            // Pi Coding Agent embebido
     │
     ▼
Streaming de tool calls y resultados
     │
     ▼
updateSessionHistory()
     │
     ▼
deliverAgentCommandResult()
     ├── Parse respuesta → bloques
     ├── Aplica chunking policy
     ├── Envía a canal configurado
     └── Persiste en session store
```

---

## 6. Sistema de Sesiones como Unidad de Contexto

Cada sesión es un **contexto aislado** de conversación. El sistema separa contextos por:

- **Agente**: Cada agente tiene sus propias sesiones
- **Canal**: El mismo agente en Telegram vs Slack tiene sesiones separadas
- **Par**: El mismo canal puede aislar por usuario/grupo (`dmScope`)

**Ref**: `src/routing/session-key.ts`

```
Niveles de aislamiento (dmScope):
  "main"     → Todos los DMs van a la misma sesión del agente
  "per-peer" → Cada usuario tiene su propia sesión
  "per-channel-per-peer" → Aislamiento máximo
```

---

## 7. Política de Pairing (Incorporación de Nuevos Usuarios)

**Ref**: `src/security/dm-policy-shared.ts`

El sistema tiene un mecanismo de "pairing" para controlar quién puede interactuar con los agentes:

```
Modos de política DM:
  "pairing" (default):
    → Remitentes desconocidos reciben un código de pairing
    → El usuario autorizado aprueba o rechaza
    → Comando: openclaw pairing approve CHANNEL CODE

  "open":
    → Acepta DMs de cualquiera (requiere allowFrom: ["*"])
    → Riesgo alto: cualquiera puede interactuar

  "closed":
    → No se aceptan DMs
    → Útil para agentes solo de salida
```

---

## 8. Failover de Modelos LLM

**Ref**: `src/agents/model-fallback.ts` → `runWithModelFallback()`

El sistema soporta múltiples proveedores con failover automático:

```typescript
// Ref: src/agents/model-fallback.ts
runWithModelFallback({
  primaryModel: string,
  fallbackModels?: string[],
  providers: AuthProfile[],
  runAttempt: (provider, model) => Promise<Result>
}) → Result

// Comportamiento:
// 1. Intenta modelo primario con auth primario
// 2. Si falla → primer fallback
// 3. Rota por cadena de fallbacks
// 4. Si todo falla → emite cooldown
```

**Config de modelo en agente**:
```typescript
// Ref: src/config/types.ts → Agent.model
model: "claude-opus-4"
// O con fallbacks:
model: {
  primary: "claude-opus-4",
  fallbacks: ["claude-sonnet-4", "gpt-4o"]
}
```

---

## 9. Nivel de "Pensamiento" del Agente (ThinkLevel)

**Ref**: `src/commands/agent.ts`

El sistema permite configurar cuánto "razonamiento" usa el agente:

```typescript
type ThinkLevel = "none" | "low" | "medium" | "high" | "xhigh"

// Controla el uso de "extended thinking" en modelos que lo soportan
// Mayor nivel → más tokens de razonamiento → respuestas más elaboradas
// pero más costosas y lentas
```

---

## 10. Cron Jobs y Webhooks

**Ref**: `src/gateway/server-cron.ts` → `buildGatewayCronService()`

El sistema tiene automatización programada:

```typescript
// Ref: src/config/types.ts → OpenClawConfig.cron
cron: {
  jobs: [
    {
      schedule: "0 9 * * 1-5",           // CRON expression
      agentId: "main",
      message: "Buenos días! Resumen del día...",
      sessionKey: "agent:main:telegram:direct:+123"
    }
  ],
  webhooks: [
    {
      path: "/webhook/alertas",
      agentId: "soporte",
      template: "Nueva alerta: {{body.message}}"
    }
  ]
}
```

---

## 11. Auto-Reply y Templates

**Ref**: `src/auto-reply/`

Sistema de respuestas automáticas sin necesidad de ejecutar el agente LLM:

```
Casos de uso:
  - Respuesta inmediata mientras el agente procesa
  - Respuestas predefinidas a comandos simples
  - Templates con variables dinámicas ({{nombre}}, {{fecha}})
  - Mensajes de bienvenida en canales grupales
```

---

## 12. Aprobaciones de Herramientas

**Ref**: `src/agents/tool-policy.ts`

Ciertas operaciones requieren aprobación humana antes de ejecutarse:

```typescript
// Ref: src/config/types.ts → ApprovalConfig
approvals: {
  tools: ["bash.exec", "subagents.spawn", "sessions.send"],
  timeout: 60000  // 60 segundos para aprobar
}
```

**Flujo de aprobación**:
```
Agente quiere ejecutar herramienta "bash.exec"
     │
     ▼
¿Está en gateAllowlist?  → Ejecuta directo
     │ No
     ▼
¿Está en gateDenylist?   → Rechaza
     │ No
     ▼
¿Requiere aprobación?    → Envía solicitud al usuario
     │                      (vía canal configurado)
     ▼
Usuario aprueba/rechaza (timeout: 60s)
     │
     ▼
Ejecuta o cancela herramienta
```

---

## 13. Canvas: UI en Tiempo Real

**Ref**: `src/canvas-host/`

El agente puede renderizar interfaces visuales en tiempo real (en el browser del usuario):

```
Casos de uso:
  - Dashboards generados por el agente
  - Formularios interactivos
  - Visualizaciones de datos
  - Interfaces personalizadas por tarea
```

El tool `canvas` del agente puede enviar HTML/React/componentes que se renderizan en el browser del usuario conectado al gateway.

---

## 14. Browser Automation

**Ref**: `src/browser/`

El agente puede controlar un browser para tareas web:

```
Capacidades:
  - Navegar URLs
  - Llenar formularios
  - Extraer contenido de páginas
  - Hacer capturas de pantalla
  - Ejecutar JavaScript en páginas

Tool: browser control (src/agents/openclaw-tools.ts)
```

---

## 15. Nodos Móviles (iOS/Android)

**Ref**: `src/agents/openclaw-tools.ts` → tool "Nodes"

Los dispositivos móviles pueden actuar como "nodos" del sistema, proveyendo:

```
Sensores disponibles vía tool "nodes":
  - Cámara (foto/video)
  - Ubicación GPS
  - Notificaciones del sistema
  - Microfono
  - Acelerómetro
```

El agente puede solicitar datos del sensor desde el dispositivo móvil del usuario.
