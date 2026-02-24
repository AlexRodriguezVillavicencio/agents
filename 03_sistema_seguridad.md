# OpenClaw — Sistema de Seguridad

---

## 1. Visión General del Sistema de Seguridad

OpenClaw implementa seguridad en **múltiples capas**:

```
Capa 1: Control de Acceso (quién puede interactuar)
  └── Políticas DM, Pairing, Allowlists por canal

Capa 2: Auditoría del Sistema (qué tan segura es la config)
  └── SecurityAudit con checks de filesystem, permisos, exposición

Capa 3: Control de Herramientas (qué puede hacer el agente)
  └── Tool Policy: allowlist/denylist, aprobaciones humanas

Capa 4: Autenticación de Proveedores (cómo accede a LLMs)
  └── Auth Profiles con cooldown, rotación y failover

Capa 5: Sandboxing (ejecución aislada de skills)
  └── Docker-based sandbox para skills no confiables
```

---

## 2. Auditoría de Seguridad

**Ref**: `src/security/audit.ts` → `runSecurityAudit()`

```typescript
// Ref: src/security/audit.ts
async function runSecurityAudit(opts: SecurityAuditOptions) → SecurityAuditReport

// Resultado
SecurityAuditReport = {
  ts: number                         // Timestamp Unix
  summary: {
    critical: number                 // Hallazgos críticos
    warn: number                     // Advertencias
    info: number                     // Informativos
  }
  findings: SecurityAuditFinding[]
  deep?: {                           // Probe profundo opcional
    gateway?: {
      attempted: boolean
      url: string | null
      ok: boolean
      error: string | null
    }
  }
}

// Hallazgo individual
SecurityAuditFinding = {
  checkId: string                    // ID único del check (ej: "fs.state_dir.perms_world_writable")
  severity: "info" | "warn" | "critical"
  title: string
  detail: string
  remediation?: string              // Cómo corregirlo
}
```

---

## 3. Checks de Seguridad Implementados

**Ref**: `src/security/audit-extra.ts`

### 3.1. Permisos de Filesystem

**Ref**: `src/security/audit-extra.ts` → `collectIncludeFilePermFindings()`

```
checkId: "fs.state_dir.perms_world_writable"   → CRITICAL
  Directorio de estado (~/.openclaw/) con permisos world/group writable

checkId: "fs.config.perms"                       → WARN
  Archivo de config con permisos excesivos

checkId: "fs.symlink_detected"                   → WARN
  Links simbólicos en directorios críticos (riesgo de path traversal)
```

### 3.2. Seguridad del Gateway HTTP

**Ref**: `src/security/audit-extra.ts` → `collectGatewayHttpNoAuthFindings()`

```
checkId: "gateway.http.no_auth"                 → CRITICAL
  Endpoints HTTP expuestos sin autenticación

checkId: "gateway.session_key_override_risk"    → WARN
  Posibilidad de override de session keys sin auth
```

### 3.3. Seguridad de Canales

**Ref**: `src/security/audit-extra.ts` → `collectChannelSecurityFindings()`

```
Checks:
  - Políticas DM (pairing vs open vs closed)
  - Configuración de allowlists por canal
  - Riesgos específicos de cada canal
  - Tokens/credenciales en config en texto plano
```

### 3.4. Seguridad de Sandbox

**Ref**: `src/security/audit-extra.ts` → `collectSandboxDangerousConfigFindings()`

```
Checks:
  - Validación de labels de Docker
  - Configuración de aislamiento del sandbox
  - Volúmenes montados inseguros
  - Capacidades Docker peligrosas (NET_ADMIN, SYS_PTRACE, etc.)
```

### 3.5. Seguridad de Código (Skills y Plugins)

**Ref**: `src/security/audit-extra.ts`
- `collectInstalledSkillsCodeSafetyFindings()`
- `collectPluginsCodeSafetyFindings()`

```
Checks:
  - Escaneo de manifiestos de skills/plugins
  - Patrones peligrosos en código
  - Dependencias con vulnerabilidades conocidas
  - Permissions excesivos declarados en manifiestos
```

### 3.6. Higiene de Modelos

**Ref**: `src/security/audit-extra.ts` → `collectModelHygieneFindings()`

```
Checks:
  - Validación contra allowlist de modelos
  - Detección de flags de modelos peligrosos
  - Modelos no verificados o deprecados
```

### 3.7. Matriz de Exposición

**Ref**: `src/security/audit-extra.ts` → `collectExposureMatrixFindings()`

```
Checks:
  - Exposición via Tailscale Funnel (internet público)
  - Riesgos de túnel SSH
  - Puertos abiertos en red local
  - Servicios expuestos sin auth
```

---

## 4. Política DM (Control de Acceso a Mensajes)

**Ref**: `src/security/dm-policy-shared.ts`

### Modos disponibles

```typescript
type DmPolicy = "pairing" | "open" | "closed"
```

| Modo | Comportamiento | Riesgo |
|---|---|---|
| `pairing` (default) | Desconocidos reciben código; owner aprueba | Bajo |
| `open` | Acepta todos (requiere `allowFrom: ["*"]`) | Alto |
| `closed` | No acepta DMs | Ninguno |

### Flujo de Pairing

```
1. Mensaje de usuario desconocido llega al canal
        │
        ▼
2. Sistema detecta: no está en allowlist
        │
        ▼
3. Genera código de pairing único (YYYY-XXXX)
        │
        ▼
4. Envía código al usuario: "Para interactuar, el owner debe aprobar. Código: 7842-KXMQ"
        │
        ▼
5. Owner recibe notificación: "Nuevo usuario quiere hacer pairing en Telegram: +54911..."
        │
        ▼
6. Owner ejecuta: openclaw pairing approve telegram 7842-KXMQ
        │
        ▼
7. Usuario agregado a allowlist permanente
```

---

## 5. Tool Policy (Control de Herramientas del Agente)

**Ref**: `src/agents/tool-policy.ts`

```typescript
// Ref: src/agents/tool-policy.ts
type ToolPolicy = {
  gateAllowlist?: string[]          // Solo estas tools permitidas
  gateDenylist?: string[]           // Estas tools bloqueadas siempre
  dmPolicy?: "open" | "pairing" | "closed"
  approvalRequired?: {
    tools?: string[]               // Tools que necesitan aprobación humana
    timeout?: number               // Timeout en ms para aprobar
  }
}
```

### Herramientas Peligrosas (Bloqueadas por Defecto via Gateway HTTP)

**Ref**: `src/security/dangerous-tools.ts` → `DEFAULT_GATEWAY_HTTP_TOOL_DENY`

```typescript
// Ref: src/security/dangerous-tools.ts
DEFAULT_GATEWAY_HTTP_TOOL_DENY = [
  "bash.exec",           // Ejecución de comandos shell
  "bash.background",     // Ejecución shell en background
  "sessions.send",       // Enviar mensajes a otras sesiones
  "subagents.spawn"      // Crear sub-agentes
]
```

Estas herramientas están **bloqueadas por defecto** cuando el agente es invocado vía endpoint HTTP del gateway (para prevenir que clientes externos las usen sin autorización explícita).

### Flujo de Aprobación de Herramienta

```
Agente solicita ejecutar "bash.exec"
     │
     ├─► ¿En gateAllowlist?     → Ejecuta directamente
     │
     ├─► ¿En gateDenylist?      → Rechaza (Error: herramienta bloqueada)
     │
     └─► ¿Requiere aprobación?
              │
              ▼
         Notificación al owner
         (canal configurado):
         "El agente quiere ejecutar:
          bash.exec 'rm -rf /tmp/test'
          [Aprobar] [Rechazar]"
              │
              ├─► Owner aprueba (antes de timeout)  → Ejecuta
              └─► Timeout / Rechaza                 → Cancela
```

---

## 6. Sistema de Autenticación

**Ref**: `src/agents/auth-profiles.ts`

```typescript
// Ref: src/agents/auth-profiles.ts → AuthProfile
AuthProfile = {
  id: string                         // ID del perfil (ej: "openai-prod")
  provider: string                   // "openai", "anthropic", "google"
  type: "api_key" | "oauth"
  token?: string                     // API key/token (encriptado en disco)
  refreshToken?: string              // OAuth refresh token
  expiresAt?: number                 // Expiración del token
  cooldown?: { until: number }      // Cooldown activo hasta timestamp
  lastUsed?: number                  // Última vez usado exitosamente
  lastFailure?: number               // Último fallo
}

// Almacenamiento: ~/.openclaw/auth/<provider>/<profile-id>.json
// Los archivos están ENCRIPTADOS en disco
```

### Salud de Autenticación

**Ref**: `src/agents/auth-health.ts` → `probeAuthProfiles()`

```typescript
// Ref: src/agents/auth-health.ts
probeAuthProfiles({ config }) → AuthHealthReport

AuthHealthReport = {
  profiles: {
    [profileId]: {
      ok: boolean
      error?: string
      rttMs?: number               // Latencia del probe
    }
  }
  primaryProvider?: string
  recommendations: string[]        // Sugerencias de corrección
}
```

### Rotación con Cooldown

**Ref**: `src/agents/model-fallback.ts` → `runWithModelFallback()`

```
Si un provider falla N veces consecutivas:
  1. Se aplica cooldown: { until: timestamp }
  2. El sistema NO intenta ese provider hasta que expire el cooldown
  3. Rota al siguiente provider disponible en la cadena de fallback
  4. Persiste el estado de cooldown en disco
```

---

## 7. Sandbox Docker para Skills

**Ref**: `src/config/types.ts` → `SandboxConfig`

```typescript
// Ref: src/config/types.ts
SandboxConfig = {
  enabled: boolean
  docker?: {
    image: string                  // Imagen Docker para skills
    labels?: Record<string, string>
    mounts?: MountConfig[]        // Volúmenes montados
    networkMode?: "none" | "host" | "bridge"
    capabilities?: {
      add?: string[]              // Capacidades a agregar (peligroso)
      drop?: string[]             // Capacidades a quitar (seguro)
    }
  }
}
```

**Checks de seguridad del sandbox**:
```
Capacidades Docker peligrosas detectadas por el audit:
  - NET_ADMIN        → Puede modificar red del host
  - SYS_PTRACE       → Puede inspeccionar procesos del host
  - SYS_ADMIN        → Casi equivalente a root en host
  - MKNOD            → Puede crear device files

networkMode: "host"  → El contenedor comparte red con el host (WARN)
```

---

## 8. Exposición via Tailscale

**Ref**: `src/gateway/server.impl.ts` → `startGatewayTailscaleExposure()`

```typescript
// Ref: src/config/types.ts → GatewayTailscaleConfig
GatewayTailscaleConfig = {
  funnel?: {
    enabled: boolean               // Exponer a internet público via Tailscale Funnel
    port?: number
  }
  serve?: {
    enabled: boolean               // Exponer en la tailnet privada
    port?: number
  }
}
```

**Riesgo**: `funnel.enabled = true` expone el gateway a **internet público**. El audit lo detecta como hallazgo crítico si no hay auth configurada.

---

## 9. Resumen de Superficies de Ataque y Mitigaciones

| Superficie | Riesgo | Mitigación |
|---|---|---|
| Gateway HTTP expuesto sin auth | Acceso no autorizado al agente | `gateway.auth` + bind loopback |
| DM policy "open" | Cualquiera puede interactuar | Usar "pairing" (default) |
| Tool "bash.exec" sin aprobación | RCE por el agente | `approvals.tools: ["bash.exec"]` |
| Token de API en config en texto | Robo de credenciales | Usar `auth-profiles` encriptados |
| Tailscale Funnel sin auth | Exposición pública del gateway | Agregar `gateway.auth` |
| Skills de terceros con código malicioso | Compromiso del sistema | Sandbox Docker + code safety audit |
| Permiso world-writable en `~/.openclaw/` | Escalada de privilegios | `chmod 700 ~/.openclaw` |
| Sub-agentes sin límite de profundidad | Loops infinitos, DoS | `subagents.maxDepth: 10` |

---

## 10. Comando de Diagnóstico

```bash
# Ejecuta el audit de seguridad completo
openclaw doctor

# Muestra:
# ✅ INFO: Estado del directorio de configuración
# ⚠️  WARN: Gateway HTTP sin auth en modo LAN
# 🔴 CRITICAL: Directorio ~/.openclaw con permisos world-writable
#
# Remediaciones sugeridas para cada hallazgo
```
