# OpenClaw — Orquestación y Flujos Completos

---

## 1. Flujo 1: Mensaje Entrante por Canal (Completo)

**Refs**: `src/channels/` → `src/routing/session-key.ts` → `src/commands/agent.ts`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: MENSAJE ENTRANTE                            │
└──────────────────────────────────────────────────────────────────────┘

Usuario en Telegram envía: "¿Qué issues tengo pendientes en GitHub?"
       │
       ▼
[CANAL: Telegram]                     src/channels/telegram.ts
  parseChannelMessage()
  ├── sender: "+5491112345678"
  ├── content: "¿Qué issues tengo pendientes en GitHub?"
  └── attachments: []
       │
       ▼
[SECURITY: DM Policy]                 src/security/dm-policy-shared.ts
  resolvePairingPolicy()
  ├── ¿+5491112345678 está en allowlist?
  │     YES → continúa
  │     NO  → genera código pairing, notifica owner, STOP
       │
       ▼
[ROUTING: Session Key]                src/routing/session-key.ts
  buildAgentPeerSessionKey()
  └── "agent:main:telegram:direct:+5491112345678"
       │
       ▼
[AGENT SCOPE]                         src/agents/agent-scope.ts
  resolveSessionAgentId()
  └── agentId = "main"
       │
       ▼
[SESSION]                             src/config/sessions.ts
  resolveAndPersistSessionFile()
  ├── sessionId = "sess_abc123"
  ├── sessionFile = "~/.openclaw/agents/main/sessions/abc123.json"
  └── workspaceDir = "~/.openclaw/agents/main/workspace"
       │
       ▼
[MESSAGE QUEUE]                       src/agents/pi-embedded-runner.ts
  queueEmbeddedPiMessage(sessionKey, message)
  ├── Encola el mensaje en el lane de la sesión
  └── Si el agente está idle → lo despierta
       │
       ▼
[AGENT EXECUTION]                     src/commands/agent.ts
  runAgentAttempt()
  [ver Flujo 2 abajo]
       │
       ▼
[DELIVERY]
  deliverAgentCommandResult()
  ├── Parsea respuesta en bloques (texto, código, imágenes)
  ├── Aplica chunking policy (Telegram max 4096 chars)
  ├── Envía al canal de origen (Telegram)
  └── Persiste en session store
```

---

## 2. Flujo 2: Ejecución del Agente (Completo)

**Refs**: `src/commands/agent.ts` → `src/agents/pi-embedded-runner.ts`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: EJECUCIÓN DEL AGENTE                        │
└──────────────────────────────────────────────────────────────────────┘

Input: { sessionKey, body, agentId, model, ... }
       │
       ▼
[CONFIG]                              src/agents/agent-scope.ts
  resolveAgentConfig()
  ├── model: "claude-opus-4"
  ├── skills: ["github", "calendar"]
  ├── memorySearch: { enabled: true }
  └── sandbox: { enabled: false }
       │
       ▼
[MEMORY: Pre-carga]                   src/memory/manager.ts
  MemoryIndexManager.get()
  └── warmSession(sessionKey)
      ├── Sincroniza memoria si onSessionStart: true
      └── Pre-carga embeddings en caché
       │
       ▼
[SKILLS LOADING]                      src/agents/skills/workspace.ts
  buildWorkspaceSkillSnapshot()
  ├── Carga skills bundled (55+)
  ├── Carga skills de ~/.openclaw/workspace/skills/
  ├── Carga skills de plugins instalados
  ├── Aplica filtro: skills: ["github", "calendar"]
  └── Resultado: 2 skills listas para el prompt
       │
       ▼
[TOOLS FACTORY]                       src/agents/openclaw-tools.ts
  createOpenClawTools()
  ├── browser, canvas, nodes, cron
  ├── message, tts, gateway
  ├── agents.list, sessions.list, sessions.send
  ├── sessions.spawn, subagents, session.status
  ├── web.search, web.fetch, image
  └── [Plugin tools]
       │
       ▼
[TOOL POLICY]                         src/agents/tool-policy.ts
  applyToolPolicy()
  ├── Aplica gateAllowlist (si está configurada)
  ├── Aplica gateDenylist (elimina tools prohibidas)
  └── Marca tools que necesitan aprobación
       │
       ▼
[SYSTEM PROMPT BUILD]
  Construye system prompt:
  ├── Identidad/persona del agente
  ├── Fecha/hora actual
  ├── Workspace directory
  ├── Sección de skills (instrucciones en lenguaje natural)
  └── Instrucciones de uso de tools
       │
       ▼
[RUNTIME ROUTING]                     src/commands/agent.ts
  isCliProvider(provider, config)?
  ├── YES → runCliAgent()            // Claude CLI externo, etc.
  └── NO  → runEmbeddedPiAgent()    // Pi Coding Agent embebido
       │
       ▼ (ruta Pi Agent)
[PI AGENT EXECUTION]                  src/agents/pi-embedded-runner.ts
  runEmbeddedPiAgent({
    sessionKey,
    body,
    systemPrompt,
    tools,
    model: "claude-opus-4",
    thinkLevel: "medium",
    timeoutMs: 300000
  })
       │
       ▼
[LLM LOOP]
  ┌─────────────────────────────────────────────────────┐
  │  Iteración 1:                                       │
  │    LLM recibe: mensaje + system prompt + tools      │
  │    LLM decide: "Voy a buscar en memoria primero"    │
  │    LLM llama: memory.search("issues GitHub")        │
  │    Sistema ejecuta tool                             │
  │    LLM recibe: resultado de memoria                 │
  │                                                     │
  │  Iteración 2:                                       │
  │    LLM decide: "Ahora uso la skill GitHub"          │
  │    LLM llama: web.fetch("https://api.github.com/...") │
  │    Sistema verifica: ¿requiere aprobación? NO       │
  │    Sistema ejecuta tool                             │
  │    LLM recibe: lista de issues                      │
  │                                                     │
  │  Iteración 3:                                       │
  │    LLM genera respuesta final                       │
  │    "Tienes 3 issues pendientes: #42, #47, #51..."  │
  └─────────────────────────────────────────────────────┘
       │
       ▼
[UPDATE SESSION]
  ├── Guarda historial en session store
  ├── Actualiza transcripciones (para memoria)
  └── Si historial muy largo → compactEmbeddedPiSession()
```

---

## 3. Flujo 3: Búsqueda y Uso de Memoria

**Refs**: `src/memory/manager.ts` → `src/agents/memory-search.ts`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: BÚSQUEDA EN MEMORIA                         │
└──────────────────────────────────────────────────────────────────────┘

Query del agente: "¿Qué sabe el sistema de Juan García?"
       │
       ▼
[EMBEDDING]                           src/memory/embeddings.ts
  generateEmbedding("¿Qué sabe el sistema de Juan García?")
  └── Vector de 1536 dimensiones (OpenAI text-embedding-3-small)
       │
       ▼
[BÚSQUEDA PARALELA]
  ┌──────────────────────────┐  ┌──────────────────────────┐
  │   VECTOR SEARCH          │  │   BM25 SEARCH            │
  │   chunks_vec             │  │   chunks_fts             │
  │                          │  │                          │
  │   Cosine similarity      │  │   Keyword matching       │
  │   con embedding query    │  │   con tokens del query   │
  │                          │  │                          │
  │   Resultados:            │  │   Resultados:            │
  │   [A: 0.89, C: 0.84,    │  │   [A: 15.2, B: 12.1,   │
  │    E: 0.79]              │  │    D: 9.8]               │
  └──────────┬───────────────┘  └──────────┬───────────────┘
             │                             │
             └─────────────┬───────────────┘
                           │
                           ▼
[MERGE Y RANKING]
  ├── hybrid_score = 0.7 * vec_score + 0.3 * bm25_score
  ├── Aplica temporal decay (chunks recientes > antiguos)
  ├── Ordena por hybrid_score
  └── Retorna top 10 chunks
       │
       ▼
[CHUNKS RETORNADOS]
  [
    {
      chunk: "Juan García - Cliente desde 2023. Email: juan@empresa.com.
              Prefiere facturas en PDF. Empresa: Acme Corp.",
      score: 0.94,
      source: "~/.openclaw/agents/main/memory/clientes.md"
    },
    {
      chunk: "Conversación 2025-12-15: Juan preguntó por descuentos
              para renovación anual. Se le ofreció 15% off.",
      score: 0.87,
      source: "transcripts/agent:main:telegram:direct:+123.jsonl"
    }
  ]
       │
       ▼
[INTEGRACIÓN EN CONTEXTO DEL LLM]
  El agente recibe los chunks y los incluye en su razonamiento:
  "Encontré información sobre Juan García:
   - Es cliente desde 2023
   - Prefiere facturas en PDF
   - Consultó sobre descuentos en diciembre
   Respondo con esta información..."
```

---

## 4. Flujo 4: Spawning de Sub-Agente

**Refs**: `src/agents/subagent-registry.ts` → `src/agents/subagent-announce.ts`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: SPAWN DE SUB-AGENTE                         │
└──────────────────────────────────────────────────────────────────────┘

Agente Principal ("main") decide delegar una tarea:
       │
       ▼
[TOOL CALL]                           src/agents/openclaw-tools.ts
  sessions.spawn({
    agentId: "research",
    message: "Investiga las últimas tendencias en TypeScript 2026",
    channel: "telegram",
    sessionKey: "agent:main:telegram:direct:+5491112345678"
  })
       │
       ▼
[NUEVA SESIÓN]                        src/config/sessions.ts
  createNewSession()
  ├── childSessionKey = "agent:research:spawn:abc789"
  ├── Persiste en session store
  └── Workspace: ~/.openclaw/agents/research/workspace/
       │
       ▼
[REGISTRO]                            src/agents/subagent-registry.ts
  initSubagentRegistry()
  └── SubagentRunRecord = {
        runId: "run_xyz",
        childSessionKey: "agent:research:spawn:abc789",
        requesterSessionKey: "agent:main:telegram:direct:+5491112345678",
        createdAt: 1708789200000,
        endedAt: undefined,
        outcome: undefined,
        announceRetryCount: 0
      }
       │
       ▼
[EJECUCIÓN SUB-AGENTE]               src/agents/pi-embedded-runner.ts
  runEmbeddedPiAgent({
    agentId: "research",
    sessionKey: "agent:research:spawn:abc789",
    body: "Investiga las últimas tendencias en TypeScript 2026",
    ...
  })
       │
  [Sub-agente ejecutándose en paralelo...]
       │
       ▼
[COMPLETADO]
  resolveLifecycleOutcomeFromRunOutcome()
  └── outcome = {
        reason: "complete",
        output: "## TypeScript 2026: Tendencias\n1. Decorators estables...\n2. ..."
      }
       │
       ▼
[ANNOUNCE AL PADRE]                   src/agents/subagent-announce.ts
  announceToParent()
  ├── Envía resultado al agente padre via sessions.send
  ├── Si falla → retry (announceRetryCount++)
  └── Timeout de 120s para anuncio
       │
       ▼
[AGENTE PRINCIPAL recibe]
  "El sub-agente 'research' completó su tarea:
   ## TypeScript 2026: Tendencias
   1. Decorators estables..."
       │
       ▼
[AGENTE PRINCIPAL continúa]
  Usa el resultado para responder al usuario
       │
       ▼
[CLEANUP]                             src/agents/subagent-registry.ts
  scheduleCleanup(runId)
  ├── Borra SubagentRunRecord (deferred)
  └── Opcionalmente archiva sesión del sub-agente
```

---

## 5. Flujo 5: Pairing de Nuevo Usuario

**Refs**: `src/security/dm-policy-shared.ts` → `src/commands/`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: PAIRING DE NUEVO USUARIO                    │
└──────────────────────────────────────────────────────────────────────┘

Nuevo usuario "+5491199999999" envía DM en Telegram:
  "Hola, ¿puedes ayudarme?"
       │
       ▼
[CANAL]
  parseChannelMessage()
  └── sender: "+5491199999999" (desconocido)
       │
       ▼
[DM POLICY CHECK]                     src/security/dm-policy-shared.ts
  resolvePairingPolicy({ dmPolicy: "pairing" })
  ├── ¿"+5491199999999" en allowlist? → NO
  └── Activar flujo de pairing
       │
       ▼
[GENERAR CÓDIGO]
  pairingCode = "7842-KXMQ"
  ├── Código único, válido por N minutos
  └── Vinculado a: canal=telegram, peerId="+5491199999999"
       │
       ▼
[NOTIFICAR USUARIO DESCONOCIDO]
  → Telegram → "+5491199999999":
    "Para interactuar con este asistente, necesitas ser autorizado.
     Comparte este código con el dueño: 7842-KXMQ"
       │
       ▼
[NOTIFICAR OWNER]
  → Telegram → "+5491112345678" (owner):
    "⚠️ Nuevo usuario quiere hacer pairing:
     Canal: Telegram
     Usuario: +5491199999999
     Código: 7842-KXMQ
     Para aprobar: openclaw pairing approve telegram 7842-KXMQ"
       │
       ▼
[OWNER APRUEBA]
  $ openclaw pairing approve telegram 7842-KXMQ
  ├── Valida código
  ├── Agrega "+5491199999999" a allowlist de Telegram
  └── Persiste en config
       │
       ▼
[USUARIO AUTORIZADO]
  → Telegram → "+5491199999999":
    "¡Fuiste autorizado! Ahora puedes interactuar con el asistente."
       │
       ▼
Próximos mensajes de "+5491199999999" se procesan normalmente
```

---

## 6. Flujo 6: Aprobación de Herramienta Peligrosa

**Refs**: `src/agents/tool-policy.ts` → `src/config/types.ts`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: APROBACIÓN DE HERRAMIENTA                   │
└──────────────────────────────────────────────────────────────────────┘

Agente quiere ejecutar "bash.exec" con: "rm -rf /tmp/proyecto_viejo"
       │
       ▼
[TOOL POLICY CHECK]                   src/agents/tool-policy.ts
  checkToolPolicy("bash.exec")
  ├── ¿En gateAllowlist? → NO (no hay allowlist configurada)
  ├── ¿En gateDenylist?  → NO
  └── ¿En approvalRequired.tools? → YES ("bash.exec" requiere aprobación)
       │
       ▼
[SOLICITAR APROBACIÓN]
  → Canal configurado → Owner:
    "🔐 El agente solicita ejecutar una herramienta:
     Tool: bash.exec
     Comando: rm -rf /tmp/proyecto_viejo
     Sesión: agent:main:main

     ¿Apruebas esta acción?
     [✅ Aprobar] [❌ Rechazar]"
       │
       ▼
       ├── Owner aprueba (antes de 120 segundos):
       │     → bash.exec ejecuta "rm -rf /tmp/proyecto_viejo"
       │     → Agente recibe resultado y continúa
       │
       └── Timeout / Owner rechaza:
             → Tool cancelada
             → Agente recibe: "Herramienta rechazada por el usuario"
             → Agente busca alternativa o informa al usuario
```

---

## 7. Flujo 7: Failover de Modelo LLM

**Refs**: `src/agents/model-fallback.ts` → `src/agents/auth-profiles.ts`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: FAILOVER DE MODELO                          │
└──────────────────────────────────────────────────────────────────────┘

Config: model: { primary: "claude-opus-4", fallbacks: ["claude-sonnet-4", "gpt-4o"] }
       │
       ▼
[INTENTO 1: Modelo Primario]          src/agents/model-fallback.ts
  runWithModelFallback()
  ├── Provider: "anthropic", Model: "claude-opus-4"
  └── FALLA: Rate limit o error de API
       │
       ▼
[AUTH HEALTH CHECK]                   src/agents/auth-health.ts
  ├── "anthropic" → cooldown activado (rate limit)
  └── Busca siguiente proveedor disponible
       │
       ▼
[INTENTO 2: Primer Fallback]
  ├── Provider: "anthropic", Model: "claude-sonnet-4"
  └── FALLA: Mismo proveedor en cooldown
       │
       ▼
[INTENTO 3: Segundo Fallback]
  ├── Provider: "openai", Model: "gpt-4o"
  └── ÉXITO: Respuesta recibida
       │
       ▼
[COOLDOWN REGISTRO]                   src/agents/auth-profiles.ts
  AuthProfile["anthropic"] = {
    cooldown: { until: now + 60000 }  // 60 segundos de cooldown
    lastFailure: now
  }
  └── Persiste en disco
       │
       ▼
Agente responde usando GPT-4o como fallback
```

---

## 8. Flujo 8: Sincronización de Memoria

**Refs**: `src/memory/manager.ts` → `buildGatewayCronService()`

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO: SINCRONIZACIÓN DE MEMORIA                   │
└──────────────────────────────────────────────────────────────────────┘

Trigger: Archivo "~/.openclaw/agents/main/memory/clientes.md" modificado
       │
       ▼
[FILE WATCHER]                        src/memory/manager.ts
  Detecta cambio en filesystem
  └── Evento: { path: "clientes.md", event: "change" }
       │
       ▼
[DIFF DETECTION]
  ├── Lee contenido nuevo del archivo
  ├── Compara con chunks indexados previamente
  └── Identifica chunks nuevos/modificados/eliminados
       │
       ▼
[CHUNKS NUEVOS/MODIFICADOS]
  Para cada chunk afectado:
  │
  ├── [CHECK CACHE]                   src/memory/manager.ts → embedding_cache
  │     ├── hash(texto) en caché? → Reutiliza embedding existente
  │     └── No en caché? → Genera embedding nuevo
  │
  └── [GENERAR EMBEDDING]             src/memory/embeddings.ts
        ├── Llama a proveedor (OpenAI, Gemini, etc.)
        └── Guarda en embedding_cache
       │
       ▼
[ACTUALIZAR SQLITE]
  ├── Elimina chunks obsoletos de chunks_vec y chunks_fts
  ├── Inserta/actualiza chunks nuevos en chunks_vec
  └── Inserta/actualiza chunks nuevos en chunks_fts
       │
       ▼
Próxima búsqueda refleja el contenido actualizado
```

---

## 9. Diagrama de Componentes Completo

```
                        ┌─────────────────────────────────────────────┐
                        │              GATEWAY CONTROL PLANE           │
                        │         ws://127.0.0.1:18789                 │
                        │         src/gateway/server.impl.ts           │
                        └──────┬──────────────────────────────────────┘
                               │
              ┌────────────────┼────────────────────────────┐
              │                │                            │
    ┌─────────▼─────────┐ ┌───▼──────────────┐ ┌──────────▼────────┐
    │  Channel Manager   │ │  Cron Service    │ │  Plugin Registry  │
    │  src/gateway/      │ │  src/gateway/    │ │  src/plugins/     │
    │  server-channels.ts│ │  server-cron.ts  │ │  loader.ts        │
    └─────────┬─────────┘ └──────────────────┘ └──────────┬────────┘
              │                                            │
    ┌─────────▼──────────────────────────────────────────▼────────┐
    │                                                               │
    │  WhatsApp  Telegram  Slack  Discord  Signal  iMessage  +más  │
    │  src/channels/ (40+ archivos)                                 │
    │                                                               │
    └─────────┬────────────────────────────────────────────────────┘
              │ mensaje entrante
              ▼
    ┌─────────────────────────────────────────────────────────────┐
    │                    AGENT ORCHESTRATOR                        │
    │                   src/commands/agent.ts                      │
    │                                                             │
    │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
    │  │ Agent Scope  │  │   Session    │  │  Tool Policy     │  │
    │  │ agent-scope  │  │   sessions   │  │  tool-policy     │  │
    │  │     .ts      │  │     .ts      │  │     .ts          │  │
    │  └──────────────┘  └──────────────┘  └──────────────────┘  │
    └──────────────────────────┬──────────────────────────────────┘
                               │
    ┌──────────────────────────▼──────────────────────────────────┐
    │                    AGENT RUNTIME (Pi Agent)                  │
    │                 src/agents/pi-embedded-runner.ts             │
    │                                                             │
    │  ┌──────────────────────────────────────────────────────┐   │
    │  │                    LLM (claude-opus-4, etc.)          │   │
    │  │  Razonamiento → Tool calls → Respuesta final         │   │
    │  └──────────────────────────────────────────────────────┘   │
    │                                                             │
    │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
    │  │   Skills    │  │   Memory    │  │   Sub-Agents     │   │
    │  │ (Prompt)    │  │  (SQLite)   │  │  (spawning)      │   │
    │  │ skills/     │  │ memory/     │  │  subagent-       │   │
    │  │ workspace.ts│  │ manager.ts  │  │  registry.ts     │   │
    │  └─────────────┘  └─────────────┘  └──────────────────┘   │
    │                                                             │
    │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
    │  │   Browser   │  │   Canvas    │  │   Nodes/Mobile   │   │
    │  │  Automation │  │   UI Host   │  │   Sensors        │   │
    │  │  src/browser│  │ canvas-host │  │  openclaw-tools  │   │
    │  └─────────────┘  └─────────────┘  └──────────────────┘   │
    └──────────────────────────┬──────────────────────────────────┘
                               │
    ┌──────────────────────────▼──────────────────────────────────┐
    │                    SECURITY LAYER                            │
    │                                                             │
    │  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
    │  │  DM Policy  │  │  Tool Gate  │  │  Auth Profiles   │   │
    │  │ dm-policy   │  │ tool-policy │  │  auth-profiles   │   │
    │  │ -shared.ts  │  │    .ts      │  │     .ts          │   │
    │  └─────────────┘  └─────────────┘  └──────────────────┘   │
    │                                                             │
    │  ┌───────────────────────────────────────────────────────┐  │
    │  │             Security Audit                             │  │
    │  │          src/security/audit.ts                        │  │
    │  └───────────────────────────────────────────────────────┘  │
    └──────────────────────────────────────────────────────────────┘
```

---

## 10. Tabla de Tiempos y Límites del Sistema

| Operación | Límite/Default | Referencia |
|---|---|---|
| Timeout de ejecución del agente | 300 segundos | `src/commands/agent.ts` |
| Timeout de aprobación de tool | 120 segundos | `src/config/types.ts → ApprovalConfig` |
| Timeout de anuncio de sub-agente | 120 segundos | `src/agents/subagent-announce.ts` |
| Health check del gateway | 5 segundos | `src/gateway/server.impl.ts` |
| Skills máximas en prompt | 150 | `src/agents/agent-scope.ts` |
| Chars máximos de skills en prompt | 30.000 | `src/agents/agent-scope.ts` |
| Tamaño máximo de SKILL.md | 256 KB | `src/agents/agent-scope.ts` |
| Candidatos máximos por directorio | 300 | `src/agents/agent-scope.ts` |
| Profundidad máxima de sub-agentes | 10 | `src/config/types.ts → SandboxConfig` |
| Puerto default del gateway | 18789 | `src/gateway/server.impl.ts` |
| Concurrencia de plugins | 4 | `src/plugins/loader.ts` |

---

## 11. Puntos de Extensibilidad para Sistema Plug & Play

> **Relevante para tu sistema de agentes**: Estos son los puntos donde OpenClaw admite extensiones sin modificar el core.

| Punto de extensión | Mecanismo | Cómo agregar |
|---|---|---|
| Nuevas capacidades del agente | **Skills** (SKILL.md) | Colocar en `~/.openclaw/workspace/skills/` |
| Nuevas herramientas ejecutables | **Plugin Tools** | npm package con `plugin.json` |
| Nuevos canales de mensajería | **Plugin de Canal** | Extension en `extensions/` |
| Hooks en el ciclo de vida | **Plugin Hooks** | `gateway:ready`, `message:inbound`, etc. |
| Nuevos agentes especializados | **Config multi-agente** | `agents.list` en config |
| Nuevas fuentes de memoria | **Memory Sources** | `{ path: "..." }` o `{ remoteUrl: "..." }` |
| Nuevos proveedores de modelos | **Auth Profiles** | Nuevo entry en `models.catalogue` |
| Nuevos proveedores de embeddings | **Embedding Provider** | `memorySearch.provider` en config |
