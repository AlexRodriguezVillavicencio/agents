# OpenClaw — Delegación a Skills y Sub-Agentes

---

## 1. Visión General: El Modelo de Extensibilidad

OpenClaw tiene un sistema de extensibilidad en **tres capas**:

```
┌─────────────────────────────────────────────────────────┐
│                    AGENTE (LLM)                          │
│                                                         │
│  "¿Qué herramienta necesito para resolver esto?"        │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────▼───────────────────┐
        │         TOOL SYSTEM            │
        │   (src/agents/openclaw-tools.ts) │
        └────────────┬───────────────────┘
                     │
     ┌───────────────┼──────────────────┐
     │               │                  │
┌────▼─────┐  ┌──────▼──────┐  ┌───────▼──────┐
│ Built-in │  │   Skills    │  │   Plugins    │
│  Tools   │  │  (SKILL.md) │  │  (npm pkg)   │
│ (15+)    │  │  (55+)      │  │  (hooks)     │
└──────────┘  └─────────────┘  └──────────────┘
                     │
              ┌──────▼──────┐
              │  Sub-Agentes │
              │  (spawning)  │
              └─────────────┘
```

---

## 2. Tools Built-in del Sistema

**Ref**: `src/agents/openclaw-tools.ts` → `createOpenClawTools()`

```typescript
// Ref: src/agents/openclaw-tools.ts
createOpenClawTools(options) → AnyAgentTool[]
```

Lista completa de tools nativas del sistema:

| Tool | Descripción | Archivo |
|---|---|---|
| `browser` | Automatización web (navegar, screenshot, forms) | `src/browser/` |
| `canvas` | Renderizar UI en tiempo real en browser | `src/canvas-host/` |
| `nodes` | Sensores de dispositivos móviles (cámara, GPS) | `src/agents/openclaw-tools.ts` |
| `cron` | Crear/listar/eliminar jobs programados | `src/gateway/server-cron.ts` |
| `message` | Enviar mensajes a canales | `src/channels/` |
| `tts` | Text-to-speech en canal de audio | `src/agents/openclaw-tools.ts` |
| `gateway` | Configurar el gateway en tiempo de ejecución | `src/gateway/` |
| `agents.list` | Listar todos los agentes configurados | `src/agents/agent-scope.ts` |
| `sessions.list` | Listar sesiones activas | `src/config/sessions.ts` |
| `sessions.send` | Enviar mensaje a otra sesión | `src/agents/openclaw-tools.ts` |
| `sessions.spawn` | Crear un sub-agente | `src/agents/subagent-registry.ts` |
| `subagents` | Estado de sub-agentes en ejecución | `src/agents/subagent-registry.ts` |
| `session.status` | Obtener info de la sesión actual | `src/agents/openclaw-tools.ts` |
| `web.search` | Búsqueda web | `src/agents/openclaw-tools.ts` |
| `web.fetch` | Fetch de contenido de URL | `src/agents/openclaw-tools.ts` |
| `image` | Procesamiento de imágenes | `src/agents/openclaw-tools.ts` |
| *(Plugin Tools)* | Tools de plugins instalados | `src/plugins/tools.ts` |

---

## 3. Sistema de Skills

### 3.1. Qué es una Skill

**Ref**: `src/agents/skills/workspace.ts`

Una **skill** es un documento Markdown (SKILL.md) que contiene:
- **Descripción** de la capacidad (lo que el agente puede hacer)
- **Instrucciones** de cómo usar la skill
- **Frontmatter YAML** con metadatos y políticas
- Opcionalmente: referencia a herramientas externas o APIs

```markdown
---
name: github
description: Interactúa con repositorios de GitHub
invocationPolicy:
  mode: automatic
  requiredAuth: ["github-oauth"]
  allowedChannels: ["telegram", "slack"]
---

# GitHub Skill

Con esta skill puedes:
- Crear issues: "Crea un issue en mi-repo sobre el bug de login"
- Revisar PRs: "¿Qué PRs están pendientes de revisión?"
- ...

## Instrucciones de uso
[Instrucciones para el agente sobre cómo interactuar con la API de GitHub]
```

### 3.2. Frontmatter de Skill

**Ref**: `src/config/types.ts` → `ParsedSkillFrontmatter`

```typescript
// Ref: src/config/types.ts
ParsedSkillFrontmatter = {
  name?: string
  description?: string
  invocationPolicy?: {
    mode?: "automatic" | "manual"   // Auto-invocada vs. explícita por usuario
    requiredAuth?: string[]         // Perfiles de auth requeridos
    allowedChannels?: string[]      // Solo disponible en estos canales
  }
}
```

### 3.3. Fuentes de Skills

**Ref**: `src/agents/skills/workspace.ts` → `buildWorkspaceSkillSnapshot()`

```typescript
// Ref: src/agents/skills/workspace.ts
async function buildWorkspaceSkillSnapshot(params: {
  config?: OpenClawConfig
  agentId: string
  eligibility?: SkillEligibilityContext
  skillFilter?: string[]
}) → SkillSnapshot
```

**Orden de carga** (mayor prioridad primero):

```
1. Skills Bundled
   Ubicación: skills/ (en el repo)
   Ejemplos: github, calendar, web-search, jira, confluence,
             arxiv, gmail, gdrive, notion, linear, asana...
   (55+ skills incluidas)

2. Skills de Workspace del Usuario
   Ubicación: ~/.openclaw/workspace/skills/
   Permite agregar skills personalizadas sin instalar nada

3. Skills de Plugins
   Instaladas via: openclaw skill install <URL>
   Ubicación: ~/.openclaw/plugins/<plugin-name>/skills/

4. Skills Remotas
   Desde un registry remoto configurado
   Descargadas y cacheadas localmente
```

### 3.4. Pipeline de Carga de Skills

```typescript
// Ref: src/agents/skills/workspace.ts
1. loadAllSkillsFromSources()
     │
     ▼
2. shouldIncludeSkill()           // Filtros de disponibilidad y auth
     ├── ¿Está habilitada en config?
     ├── ¿Tiene los auth profiles requeridos?
     └── ¿Es compatible con el canal actual?
     │
     ▼
3. applySkillFilter()             // Filtro explícito de agente
     // Si agent.skills = ["github", "jira"], solo incluye esas
     │
     ▼
4. compactPaths()                 // Acorta rutas /home/alice → ~/
     │
     ▼
5. deduplicateSkills()            // Elimina duplicados por nombre
     │
     ▼
6. limitSkills()                  // Respeta límites de configuración
     │
     ▼
7. buildSystemPromptSection()     // Genera sección del system prompt
```

### 3.5. Límites del Sistema de Skills

**Ref**: `src/agents/agent-scope.ts`

```typescript
// Ref: src/agents/agent-scope.ts
DEFAULT_MAX_SKILLS_IN_PROMPT = 150         // Máx skills en el prompt
DEFAULT_MAX_SKILLS_PROMPT_CHARS = 30_000   // Máx chars de skills en prompt
DEFAULT_MAX_SKILL_FILE_BYTES = 256_000     // Máx tamaño de un SKILL.md (256KB)
DEFAULT_MAX_CANDIDATES_PER_ROOT = 300      // Máx candidatos por directorio
```

### 3.6. Cómo el Agente "Usa" una Skill

Las skills no son código ejecutable: son **instrucciones en lenguaje natural** que se inyectan en el system prompt del agente.

```
System Prompt del Agente:
  "Eres un asistente personal. Tienes las siguientes capacidades:

  ## GitHub Skill
  Con esta skill puedes crear issues, revisar PRs, etc.
  Para crear un issue en 'mi-repo': POST /repos/{owner}/mi-repo/issues
  ...

  ## Calendar Skill
  Puedes ver y crear eventos en Google Calendar.
  Para ver eventos de hoy: GET /calendars/primary/events?timeMin=...
  ..."

El agente LLM lee esto y sabe:
  - Qué puede hacer
  - Cómo hacerlo (qué APIs llamar, qué tools usar)
  - Cuándo usarlo (en qué contexto)
```

---

## 4. Sistema de Plugins

### 4.1. Qué es un Plugin

**Ref**: `src/plugins/loader.ts`

Un **plugin** es un paquete npm con un archivo `plugin.json` que puede:
- Agregar nuevas **tools** (código ejecutable)
- Agregar nuevas **skills** (instrucciones Markdown)
- Agregar nuevos **canales** de mensajería
- Registrar **hooks** en el ciclo de vida del gateway

### 4.2. Ciclo de Vida de un Plugin

**Ref**: `src/plugins/loader.ts` → `class PluginRegistry`

```typescript
// Ref: src/plugins/loader.ts
class PluginRegistry {
  discover()          // Escanea el sistema buscando plugins
  validate()          // Valida schema con Zod
  load()              // Importa los módulos del plugin
  enable(pluginId)    // Activa el plugin
  disable(pluginId)   // Desactiva sin desinstalar
  install(spec)       // Instala desde registry o URL
  uninstall(pluginId) // Elimina completamente
}
```

### 4.3. Hooks del Gateway (Lifecycle Hooks)

**Ref**: `src/plugins/hook-runner-global.ts`

Los plugins se enganchan al ciclo de vida del sistema:

```typescript
// Ref: src/plugins/hook-runner-global.ts
Hooks disponibles:
  "gateway:ready"          // Después de que el gateway inicializa
  "gateway:stop"           // Antes de que el gateway se detenga
  "gateway:config:changed" // Cuando cambia el archivo de configuración
  "channel:init"           // Cuando un canal se inicializa
  "tool:invoke"            // Cuando se invoca una herramienta
  "message:inbound"        // Cuando llega un mensaje
  "message:outbound"       // Cuando se envía un mensaje
  "session:start"          // Cuando inicia una sesión
  "session:end"            // Cuando termina una sesión
```

### 4.4. Plugin Tools

**Ref**: `src/plugins/tools.ts` → `resolvePluginTools()`

```typescript
// Ref: src/plugins/tools.ts
resolvePluginTools(params: {
  context: {
    config: OpenClawConfig
    workspaceDir: string
    agentId: string
    sessionKey?: string
  }
  existingToolNames: Set<string>   // Para evitar duplicados
  toolAllowlist?: string[]         // Restringir a estas tools
}) → AnyAgentTool[]
```

---

## 5. Sub-Agentes: Delegación Dinámica

### 5.1. Concepto

**Ref**: `src/agents/subagent-registry.ts`

Un **sub-agente** es una instancia nueva del agente que:
- Se ejecuta en su **propia sesión** (contexto aislado)
- Puede tener un **agentId diferente** (especialización)
- Es **iniciada por el agente padre** via la tool `sessions.spawn`
- Al completar, **reporta al padre** el resultado

```
Agente Principal (agentId: "main")
     │
     │ sessions.spawn({ agentId: "research", message: "Investiga X" })
     │
     ▼
Sub-Agente (agentId: "research", sessionKey: "agent:research:spawn:abc123")
     │
     │ Ejecuta investigación...
     │ Genera reporte
     │
     ▼
Completion → anuncia al padre
     │
     ▼
Agente Principal recibe resultado y continúa
```

### 5.2. Tool: sessions.spawn

**Ref**: `src/agents/openclaw-tools.ts` + `src/agents/subagent-registry.ts`

```typescript
// Parámetros de la tool sessions.spawn
sessions.spawn({
  agentId?: string              // Qué agente spawner (default: mismo agente)
  sessionKey?: string           // Session key del padre (para linkear)
  message?: string              // Mensaje inicial para el sub-agente
  channel?: string              // Canal donde reportar resultado
  threadId?: string | number    // Thread/topic en canal grupal
}) → Promise<SessionKey>        // Retorna la session key del hijo
```

### 5.3. Registro de Sub-Agentes

**Ref**: `src/agents/subagent-registry.ts` → `SubagentRunRecord`

```typescript
// Ref: src/agents/subagent-registry.ts
type SubagentRunRecord = {
  runId: string                      // ID único de esta ejecución
  childSessionKey: string            // Session key del sub-agente
  requesterSessionKey: string        // Session key del agente padre
  createdAt: number                  // Timestamp de creación
  endedAt?: number                   // Timestamp de finalización
  outcome?: SubagentRunOutcome       // Resultado de la ejecución
  announceRetryCount?: number        // Reintentos de entrega del resultado
}
```

### 5.4. Ciclo de Vida Completo de un Sub-Agente

**Ref**: `src/agents/subagent-registry.ts` + `src/agents/subagent-announce.ts`

```
1. Padre llama sessions.spawn()
        │
        ▼
2. createNewSession()            // Nueva sesión con session key única
        │
        ▼
3. initSubagentRegistry()        // Registra en SubagentRunRecord
        │
        ▼
4. runEmbeddedPiAgent()          // Ejecuta el sub-agente
        │
     [Ejecución...]
        │
        ▼
5. resolveLifecycleOutcomeFromRunOutcome()
        ├── reason: "complete"   → terminó normalmente
        ├── reason: "error"      → falló
        └── reason: "killed"     → fue terminado
        │
        ▼
6. emitSubagentEndedHookOnce()   // Emite hook "session:end"
        │
        ▼
7. announceToParent()            // Envía resultado al padre
        │                        // (con reintentos si falla)
        ▼
8. scheduleCleanup()             // Limpieza diferida del registro
```

### 5.5. Resultado del Sub-Agente

**Ref**: `src/agents/subagent-registry.ts` → `SubagentLifecycleEndedOutcome`

```typescript
// Ref: src/agents/subagent-registry.ts
type SubagentLifecycleEndedReason =
  | "complete"                   // Terminó exitosamente
  | "error"                      // Falló con error
  | "killed"                     // Fue terminado externamente

type SubagentLifecycleEndedOutcome = {
  reason: SubagentLifecycleEndedReason
  output?: string                // Salida del sub-agente
  error?: string                 // Mensaje de error si aplica
}
```

### 5.6. Límites de Profundidad

Para evitar loops infinitos donde un sub-agente spawna otro sub-agente indefinidamente:

```typescript
// Ref: src/config/types.ts → Agent.subagents
subagents: {
  maxDepth: 10    // Profundidad máxima de anidamiento (default: 10)
}

// Árbol de profundidad:
// main (depth: 0)
//   └── research (depth: 1)
//         └── fact-checker (depth: 2)
//               └── ... hasta depth: 10
```

---

## 6. Herramienta sessions.send: Mensajería Inter-Agente

**Ref**: `src/agents/openclaw-tools.ts` → tool `sessions.send`

A diferencia de `sessions.spawn` (que crea un agente nuevo), `sessions.send` envía un mensaje a una **sesión existente**:

```typescript
sessions.send({
  sessionKey: "agent:research:main",
  message: "Ya terminé la primera parte. ¿Puedes revisar el análisis?"
})
```

**Diferencias**:
| | `sessions.spawn` | `sessions.send` |
|---|---|---|
| **Crea sesión nueva** | Sí | No |
| **Espera resultado** | Sí (async) | No (fire & forget) |
| **Caso de uso** | Tarea delegada | Notificación |

---

## 7. Tool Policy: Control de Acceso a Tools

**Ref**: `src/agents/tool-policy.ts`

```typescript
// Ref: src/agents/tool-policy.ts
type ToolPolicy = {
  gateAllowlist?: string[]      // SOLO estas tools permitidas (whitelist)
  gateDenylist?: string[]       // Estas tools NUNCA (blacklist)
  approvalRequired?: {
    tools?: string[]            // Estas tools necesitan OK humano antes
    timeout?: number            // Timeout para el OK (ms)
  }
}
```

**Ejemplo de configuración por agente**:

```yaml
agents:
  list:
    - id: "soporte"
      tools:
        gateAllowlist:           # Solo puede usar estas tools
          - "web.search"
          - "web.fetch"
          - "message"
        gateDenylist:            # Nunca puede usar estas
          - "bash.exec"
          - "sessions.spawn"

    - id: "dev"
      tools:
        approvalRequired:        # Pide OK humano antes de ejecutar
          tools: ["bash.exec"]
          timeout: 120000        # 2 minutos para aprobar
```

---

## 8. Herramienta web.search y web.fetch

**Ref**: `src/agents/openclaw-tools.ts`

El agente puede buscar en internet y obtener contenido de URLs:

```typescript
// web.search
web.search({
  query: "últimas noticias sobre OpenAI",
  numResults?: number
}) → SearchResult[]

// web.fetch
web.fetch({
  url: "https://example.com/api/data",
  method?: "GET" | "POST",
  headers?: Record<string, string>,
  body?: string
}) → FetchResult
```

---

## 9. Extensión de Canales via Plugins

**Ref**: `src/extensions/` (msteams, matrix, zalo)

Los canales de mensajería también son extensibles via el sistema de plugins:

```
extensions/
├── msteams/          # Microsoft Teams
│   └── plugin.json
├── matrix/           # Matrix Protocol
│   └── plugin.json
└── zalo/             # Zalo (Vietnam)
    └── plugin.json
```

Un plugin de canal debe implementar:
- Conectarse al servicio
- Parsear mensajes entrantes al formato interno
- Enviar mensajes en el formato del canal
- Manejar reconnect/backoff

---

## 10. Ejemplo de Flujo Completo: Agente con Skills + Sub-Agentes

```
Usuario → Telegram: "Hace un análisis completo del repo github.com/empresa/backend
                     y creame un issue con los hallazgos"

Agente Principal (main):
  1. Lee el mensaje
  2. Revisa skills disponibles: github ✓, web.fetch ✓
  3. Decide: necesito delegar el análisis a un sub-agente especialista

  → sessions.spawn({
       agentId: "dev",
       message: "Analiza el código de github.com/empresa/backend.
                Enfócate en: seguridad, performance, y deuda técnica.
                Retorna un informe estructurado."
     })

Sub-Agente (dev):
  1. Usa skill "github" para clonar/leer el repo
  2. Usa web.fetch para obtener archivos
  3. Analiza con su modelo especializado
  4. Genera informe markdown
  5. Completa y reporta al padre

Agente Principal recibe informe:
  6. Usa skill "github" para crear el issue con el informe
  7. github.createIssue({
       repo: "empresa/backend",
       title: "Análisis automático: Hallazgos de seguridad y performance",
       body: informe_del_subagente
     })
  8. Responde al usuario: "Creé el issue #47 con el análisis completo"
```
