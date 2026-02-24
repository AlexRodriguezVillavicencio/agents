# OpenClaw — Arquitectura General

---

## 1. Estructura del Monorepo

```
openclaw/
├── src/                          # Código fuente principal TypeScript (~30MB, 6619 archivos)
│   ├── agents/                   # Runtime de agentes y orquestación (432 archivos)
│   ├── gateway/                  # Control plane WebSocket
│   ├── commands/                 # Handlers de comandos CLI
│   ├── channels/                 # Integraciones de canales de mensajería (40+ archivos)
│   ├── config/                   # Gestión de configuración y validación de schema
│   ├── memory/                   # Búsqueda vectorial con embeddings
│   ├── security/                 # Auditoría y aplicación de políticas
│   ├── plugins/                  # Sistema de plugins y carga de extensiones
│   ├── cli/                      # Interfaz CLI
│   ├── acp/                      # Servidor Agent Communication Protocol
│   ├── browser/                  # Control de automatización de browser
│   ├── canvas-host/              # Host para Canvas UI en tiempo real
│   ├── infra/                    # Utilidades de infraestructura
│   ├── routing/                  # Parsing de session key y routing
│   ├── auto-reply/               # Sistema de auto-respuesta y templates
│   ├── skills/                   # Carga y gestión de skills
│   ├── providers/                # Integraciones con proveedores de modelos
│   └── [30+ subsistemas más]
├── extensions/                   # Plugins de canal (msteams, matrix, zalo, etc.)
├── skills/                       # Skills incluidas (55+ herramientas)
├── apps/                         # Apps nativas (macOS/iOS/Android)
├── docs/                         # Documentación Mintlify
├── package.json                  # Dependencias principales (Node 22+)
└── pnpm-workspace.yaml           # Config de workspace monorepo
```

---

## 2. Entry Points Principales

### Entry Point Primario: CLI
**Ref**: `src/index.ts`

Construye el programa CLI con `commander.js`.

**Funciones exportadas**:
- `buildProgram()` — Construye el programa CLI
- `loadConfig` — Carga la configuración
- `saveSessionStore` — Persiste el estado de sesiones
- `ensureBinary` — Verifica binarios requeridos

**Cadena de bootstrap**:
```typescript
// Ref: src/index.ts
loadDotEnv()                      // Carga archivos .env
normalizeEnv()                    // Normaliza variables de entorno
ensureOpenClawCliOnPath()         // Asegura CLI en PATH
assertSupportedRuntime()          // Verifica Node 22+
enableConsoleCapture()            // Captura logs estructurados
installUnhandledRejectionHandler() // Manejo global de errores
```

### Entry Point Secundario: Wrapper del Proceso
**Ref**: `src/entry.ts`

Wrapper de inicialización del proceso.

**Funciones clave**:
- `ensureExperimentalWarningSuppressed()` — Re-spawn si Node tiene warnings experimentales
- `parseCliProfileArgs()` — Parsea argumentos `--profile`
- `applyCliProfileEnv()` — Aplica overrides de entorno por perfil
- `normalizeWindowsArgv()` — Normalización de argumentos en Windows

### Ejecutable Directo
**Ref**: `openclaw.mjs`

Entry point ejecutable de Node.js para el comando `openclaw` instalado.

---

## 3. Formato de Session Keys

**Ref**: `src/routing/session-key.ts`

Las session keys son el mecanismo de identificación y routing central del sistema:

```
Formato: agent:<agentId>:<mainKey>[:<channel>:<accountId>:<peerKind>:<peerId>]

Ejemplos:
  agent:main:main                                    // Sesión por defecto CLI
  agent:main:telegram:direct:+5491112345678          // DM en Telegram
  agent:research:main                                // Agente secundario "research"
  agent:main:slack:team:canal-soporte:group:C0001   // Chat grupal en Slack
```

**Constantes por defecto**:
```typescript
// Ref: src/routing/session-key.ts
DEFAULT_AGENT_ID = "main"
DEFAULT_MAIN_KEY = "main"
DEFAULT_ACCOUNT_ID = "default"
```

**Función de construcción**:
```typescript
// Ref: src/routing/session-key.ts → buildAgentPeerSessionKey()
buildAgentPeerSessionKey({
  agentId: string,
  channel: string,             // "telegram", "slack", etc.
  accountId?: string,          // ID de cuenta/bot
  peerKind: "direct" | "group",
  peerId: string,              // ID de usuario o grupo
  dmScope: "main" | "per-peer" | ...
}) → string
```

---

## 4. Sistema de Configuración

### Tipo Principal
**Ref**: `src/config/types.ts` → `OpenClawConfig`

```typescript
// Ref: src/config/types.ts
OpenClawConfig = {
  agents?: {
    list?: AgentEntry[]            // Lista de agentes configurados
    defaults?: AgentDefaults       // Defaults compartidos entre agentes
  }

  // Canales (uno por tipo)
  telegram?: TelegramConfig
  whatsapp?: WhatsappConfig
  slack?: SlackConfig
  discord?: DiscordConfig
  signal?: SignalConfig
  imessage?: ImessageConfig
  googlechat?: GoogleChatConfig

  // Control plane
  gateway?: {
    mode: "local" | "remote"
    controlUi?: { enabled: boolean }
    http?: {
      endpoints?: {
        chatCompletions?: { enabled: boolean }   // Endpoint estilo OpenAI
        responses?: { enabled: boolean }
      }
    }
    auth?: GatewayAuthConfig
    tailscale?: GatewayTailscaleConfig
  }

  // Modelos LLM
  models?: {
    catalogue?: ModelCatalogEntry[]
    default?: string
  }

  // Sistema de memoria
  memorySearch?: MemorySearchConfig

  // Automatización
  hooks?: { global?: HookEntry[] }
  cron?: {
    jobs?: CronJobEntry[]
    webhooks?: WebhookEntry[]
  }

  // Seguridad
  approvals?: ApprovalConfig
  sandbox?: SandboxConfig

  // Skills y plugins
  skills?: { limits?: SkillsLimitConfig; env?: Record<string, unknown> }
  plugins?: { installs?: PluginInstallConfig[] }
}
```

### Carga de Configuración
**Ref**: `src/config/io.ts` → `loadConfig()`

```
Rutas de búsqueda (en orden):
1. Variable de entorno OPENCLAW_CONFIG
2. ~/.openclaw/config.json5  (default)
3. ~/.openclaw/config.yaml   (fallback)

Formatos soportados:
  - JSON5 (soporta comentarios y comas finales)
  - YAML
  - Auto-migración de formatos legacy
```

### Resolución de Configuración de Agente
**Ref**: `src/agents/agent-scope.ts`

```typescript
// Funciones clave del módulo
listAgentIds(config) → string[]
resolveDefaultAgentId(config) → string           // Retorna "main" por defecto
resolveSessionAgentId(params) → string           // Desde session key o explícito
resolveAgentConfig(config, agentId) → ResolvedAgentConfig
resolveAgentWorkspaceDir(config, agentId) → string
resolveAgentDir(config, agentId) → string
resolveAgentModelPrimary(config, agentId) → string | undefined
resolveAgentSkillsFilter(config, agentId) → string[] | undefined
```

**Estructura de configuración de un Agente individual**:
```typescript
// Ref: src/config/types.ts → Agent
Agent = {
  id?: string
  name?: string
  workspace?: string
  agentDir?: string
  model?: string | { primary: string; fallbacks?: string[] }
  skills?: string[]                        // Filtro de skills habilitadas
  memorySearch?: object
  humanDelay?: number                      // Delay antes de responder
  heartbeat?: object
  identity?: object                        // Persona/identidad
  groupChat?: object
  subagents?: object                       // Config de sub-agentes
  sandbox?: object                         // Sandboxing con Docker
  tools?: object                           // Overrides de política de tools
}
```

---

## 5. Gateway: Control Plane WebSocket

**Ref**: `src/gateway/server.impl.ts` → `startGatewayServer()`

```typescript
// Ref: src/gateway/server.impl.ts
startGatewayServer(port, opts) → GatewayServer

// Clase principal
class GatewayServer {
  close(opts) → Promise<void>
}
```

**Parámetros de opciones**:
```typescript
opts = {
  bind: "loopback" | "lan" | "tailnet" | "auto"
  host?: string
  controlUiEnabled?: boolean
  openAiChatCompletionsEnabled?: boolean    // Endpoint compatible OpenAI
  openResponsesEnabled?: boolean
  auth?: GatewayAuthConfig
  tailscale?: GatewayTailscaleConfig
}
```

**Cadena de inicialización del Gateway**:
```typescript
// Ref: src/gateway/server.impl.ts (líneas 186-250)
1. loadConfig()                            // Carga config inicial
2. autoMigrateLegacyConfig()              // Migra config antigua si aplica
3. loadGatewayPlugins()                   // Carga plugins instalados
4. createChannelManager()                 // Inicializa adaptadores de canales
5. buildGatewayCronService()              // Servicio de tareas programadas
6. setupWebSocketHandlers()              // Handlers WS para clientes
7. startBrowserControlServer()           // Servidor de browser automation
8. startGatewayDiscovery()              // Descubrimiento LAN
9. startGatewayTailscaleExposure()      // Exposición via Tailscale
10. emit("ready")                         // Gateway listo
```

**Subsistemas inicializados**:
```typescript
// Ref: src/gateway/server.impl.ts
- createChannelManager()           // src/channels/ — gestión de canales
- buildGatewayCronService()        // src/gateway/server-cron.ts
- startGatewayDiscovery()          // Descubrimiento en red local
- startGatewayTailscaleExposure()  // Tailscale Funnel/Serve
- loadGatewayModelCatalog()        // Catálogo de modelos disponibles
- createNodeSubscriptionManager()  // Tracking de nodos móviles
- startChannelHealthMonitor()      // Monitoreo de estado de canales
```

### Modos de Bind del Gateway

| Modo | Dirección | Uso |
|---|---|---|
| `loopback` | `127.0.0.1` | Solo local (máxima seguridad) |
| `lan` | `0.0.0.0` | Red local |
| `tailnet` | `100.64.0.0/10` | Red Tailscale |
| `auto` | loopback → LAN | Auto-detecta |

---

## 6. Agent Runtime

### Comando Principal de Agente
**Ref**: `src/commands/agent.ts` → `runAgentCommand()` y `runAgentAttempt()`

**Parámetros de ejecución**:
```typescript
// Ref: src/commands/agent.ts → runAgentAttempt()
{
  sessionKey?: string
  sessionId: string
  sessionAgentId: string
  sessionFile: string
  workspaceDir: string
  body: string                    // Mensaje/prompt del usuario
  resolvedThinkLevel: ThinkLevel  // none | low | medium | high | xhigh
  timeoutMs: number
  images?: MediaFile[]
  providerOverride: string
  modelOverride: string
  opts: AgentCommandOpts
  runContext: object
  onAgentEvent: (evt) => void
}
```

**Lógica de routing del runtime**:
```typescript
// Ref: src/commands/agent.ts → runAgentAttempt()
if (isCliProvider(provider, config)) {
  return runCliAgent(...)          // Agente externo (ej: Claude CLI)
} else {
  return runEmbeddedPiAgent(...)   // Pi Coding Agent embebido en proceso
}
```

### Pi Embedded Runner
**Ref**: `src/agents/pi-embedded-runner.ts`

El núcleo de ejecución del agente. Usa el paquete npm `@mariozechner/pi-coding-agent`.

**API pública**:
```typescript
// Ref: src/agents/pi-embedded-runner.ts
runEmbeddedPiAgent(params)               // Ejecuta agente con prompt
abortEmbeddedPiRun()                     // Aborta ejecución en curso
isEmbeddedPiRunActive()                  // Verifica si hay ejecución activa
queueEmbeddedPiMessage(sessionKey, msg)  // Encola mensaje a sesión
waitForEmbeddedPiRunEnd()                // Espera fin de ejecución
compactEmbeddedPiSession()               // Compacta historial de sesión
```

---

## 7. Gestión de Sesiones

**Ref**: `src/config/sessions.ts`

```typescript
// Formato del store de sesiones
// Almacenado en: ~/.openclaw/sessions/sessions.json
SessionStore = Record<string, SessionEntry>

SessionEntry = {
  sessionId: string
  agentId: string
  mainKey: string
  created: number
  model?: string
  authProfileOverride?: string
  // ... más campos
}
```

**Rutas de almacenamiento**:
```
~/.openclaw/sessions/sessions.json          // Store principal
~/.openclaw/agents/<agentId>/sessions/      // Sesiones por agente
~/.openclaw/agents/<agentId>/transcripts/   // Historial de conversaciones
~/.openclaw/auth/<provider>/<profile>.json  // Perfiles de auth (encriptados)
```

**Funciones de gestión**:
```typescript
// Ref: src/config/sessions.ts
resolveAndPersistSessionFile(params: {
  sessionKey: string
  sessionId?: string
}) → Promise<SessionEntry & { storePath: string }>

updateSessionStore(
  storePath: string,
  updateFn: (store) => void
) → Promise<void>
```

---

## 8. Sistema de Comandos CLI

**Ref**: `src/commands/` + `src/index.ts` → `buildProgram()`

| Comando | Descripción |
|---|---|
| `openclaw gateway [--port PORT] [--bind ADDR]` | Inicia control plane |
| `openclaw agent [--message MSG]` | Ejecuta agente |
| `openclaw message send --to PEER --message MSG` | Envía mensaje |
| `openclaw pairing approve CHANNEL CODE` | Aprueba pairing |
| `openclaw config set KEY VALUE` | Configura opción |
| `openclaw doctor` | Diagnostica configuración |
| `openclaw onboard` | Wizard de setup inicial |
| `openclaw update [--channel CHANNEL]` | Auto-actualización |
| `openclaw skill install SKILL_URL` | Instala skill |

---

## 9. Agent Communication Protocol (ACP)

**Ref**: `src/acp/server.ts`

Puente entre agentes IA externos (como Claude Code) y el Gateway de OpenClaw.

```typescript
// Ref: src/acp/server.ts
class AcpGatewayAgent {
  async handleRequest(request: AcpRequest) → AcpResponse
}

export async function serveAcpGateway(opts: AcpServerOptions)
```

**Flujo ACP**:
```
Cliente ACP externo (ej: Claude Code)
  ↓ stdio
AcpGatewayAgent (src/acp/server.ts)
  ↓ WebSocket
OpenClaw Gateway (src/gateway/server.impl.ts)
```

**Mapeo de sesiones**:
```typescript
// Ref: src/acp/session-mapper.ts → mapAcpSessionToGateway()
mapAcpSessionToGateway(
  acpSessionId: string,
  gatewaySessionKey: string
) → void
```

---

## 10. Modos de Despliegue

| Método | Descripción |
|---|---|
| **npm** | `npm install -g openclaw@latest` |
| **Nix** | Config declarativa con nix-openclaw |
| **Docker** | Docker Compose con múltiples contenedores |
| **macOS App** | App nativa en barra de menú |
| **iOS/Android** | Nodos nativos para sensores |
