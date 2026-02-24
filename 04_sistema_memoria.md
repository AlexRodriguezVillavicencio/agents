# OpenClaw — Sistema de Memoria

---

## 1. Visión General

OpenClaw implementa un sistema de memoria **híbrido** que combina:

- **Búsqueda vectorial** (embeddings semánticos) para recuperar por similitud de significado
- **BM25** (full-text search) para recuperar por coincidencia exacta de keywords
- **Base de datos SQLite** con extensión `sqlite-vec` para almacenamiento local eficiente
- **File watcher** para sincronización automática cuando cambian los archivos de memoria

```
Sistema de Memoria OpenClaw:
                                     ┌─────────────────────────────┐
  Archivos de memoria                │     MemoryIndexManager       │
  ~/.openclaw/agents/               │                              │
  <agentId>/memory/                 │  ┌──────────┐ ┌──────────┐  │
  *.md, *.txt, *.json     ─────────►│  │  SQLite  │ │Embeddings│  │
                                    │  │  sqlite  │ │ Provider │  │
  Session transcripts               │  │  -vec    │ │          │  │
  ~/.openclaw/agents/               │  └────┬─────┘ └────┬─────┘  │
  <agentId>/transcripts/ ──────────►│       │            │        │
                                    │  ┌────▼────────────▼──────┐  │
  Remote sources                    │  │   Vector Table          │  │
  (HTTP endpoints)      ──────────►│  │   (chunks_vec)          │  │
                                    │  ├────────────────────────┤  │
                                    │  │   Full-Text Table       │  │
  Custom directories                │  │   (chunks_fts)          │  │
  { path: "~/docs" }    ──────────►│  ├────────────────────────┤  │
                                    │  │   Embedding Cache       │  │
                                    │  │   (embedding_cache)     │  │
                                    │  └────────────────────────┘  │
                                    └─────────────────────────────┘
```

---

## 2. Clase Principal: MemoryIndexManager

**Ref**: `src/memory/manager.ts` → `class MemoryIndexManager`

```typescript
// Ref: src/memory/manager.ts
class MemoryIndexManager
  extends MemoryManagerEmbeddingOps
  implements MemorySearchManager
```

### Inicialización (Factory Pattern)

```typescript
// Ref: src/memory/manager.ts → MemoryIndexManager.get()
static async get(params: {
  cfg: OpenClawConfig
  agentId: string
  purpose?: "default" | "status"     // "status" = modo solo lectura
}) → MemoryIndexManager | null

// Retorna null si memory search está deshabilitado en config
```

El patrón `static get()` actúa como factory + singleton por agente. Evita múltiples instancias concurrentes para el mismo agente.

---

## 3. Tablas SQLite

**Ref**: `src/memory/manager.ts` → constantes de tabla

```typescript
// Ref: src/memory/manager.ts
VECTOR_TABLE = "chunks_vec"              // Embeddings vectoriales (sqlite-vec)
FTS_TABLE = "chunks_fts"                 // Full-text search (FTS5)
EMBEDDING_CACHE_TABLE = "embedding_cache"  // Cache de embeddings computados
```

### Estructura de chunks

Cada documento se divide en **chunks** (fragmentos) antes de indexar:

```
Documento (ej: memoria-cliente.md 5KB)
     │
     ▼
Chunker (por párrafo / por ventana deslizante)
     │
     ├── Chunk 1: "El cliente Juan prefiere respuestas cortas..."
     ├── Chunk 2: "Historial de compras: iPhone 14, MacBook Pro..."
     └── Chunk 3: "Notas: siempre verificar con el equipo de soporte..."
     │
     ▼
Por cada chunk:
  1. Genera embedding (vector numérico)
  2. Inserta en chunks_vec (búsqueda vectorial)
  3. Inserta en chunks_fts (búsqueda FTS5)
```

---

## 4. Proveedores de Embeddings

**Ref**: `src/memory/embeddings.ts`

```typescript
// Ref: src/config/types.ts → MemorySearchConfig.provider
provider: "openai" | "gemini" | "voyage" | "mistral" | "local"
```

| Proveedor | Modelo Default | Uso |
|---|---|---|
| `openai` | `text-embedding-3-small` | Alta calidad, online |
| `gemini` | `text-embedding-004` | Online, alternativa |
| `voyage` | `voyage-3-lite` | Especializado en RAG |
| `mistral` | `mistral-embed` | Online, económico |
| `local` | modelo local configurable | Offline, privacidad |

---

## 5. Configuración Completa del Sistema de Memoria

**Ref**: `src/memory/manager.ts` + `src/config/types.ts` → `MemorySearchConfig`

```typescript
// Ref: src/config/types.ts → MemorySearchConfig
MemorySearchConfig = {
  enabled: boolean                   // Habilita/deshabilita el sistema

  provider: "openai" | "gemini" | "voyage" | "mistral" | "local"
  model?: string                     // Modelo específico del proveedor

  sources: MemorySource[]            // Fuentes a indexar (ver sección 6)

  cache: {
    enabled: boolean
    maxEntries?: number              // Máx entradas en embedding_cache
  }

  store: {
    vector: {
      enabled: boolean
      dimensions?: number            // Dimensiones del vector (auto-detectado)
      similarity?: "cosine" | "l2"
    }
    bm25: {
      enabled: boolean               // Full-text search como fallback/complemento
    }
  }

  query: {
    hybrid: {
      enabled: boolean               // Combinación vectorial + BM25
      vectorWeight?: number          // Peso del resultado vectorial (0-1)
      bm25Weight?: number           // Peso del BM25 (0-1)
    }
  }

  sync: {
    enabled: boolean
    onSessionStart?: boolean         // Re-sincronizar al inicio de sesión
    interval?: number               // Intervalo de sync en milisegundos
  }
}
```

---

## 6. Fuentes de Memoria

**Ref**: `src/memory/manager.ts` → resolución de fuentes

```typescript
// Ref: src/config/types.ts → MemorySource
type MemorySource =
  | "memory"                         // ~/.openclaw/agents/<agentId>/memory/
  | "sessions"                       // ~/.openclaw/agents/<agentId>/transcripts/
  | { path: string }                // Directorio personalizado
  | { remoteUrl: string }           // Endpoint HTTP remoto
```

### Fuente "memory" (Built-in)

```
Ruta: ~/.openclaw/agents/<agentId>/memory/

Formatos indexados:
  *.md     → Archivos Markdown (notas, instrucciones, contexto)
  *.txt    → Texto plano
  *.json   → Documentos JSON estructurados

Uso típico:
  memory/cliente-info.md      → "Nombre: Juan, empresa: Acme Corp..."
  memory/preferencias.md      → "Prefiere respuestas en español..."
  memory/productos.md         → "Catálogo de productos disponibles..."
```

### Fuente "sessions" (Transcripciones)

```
Ruta: ~/.openclaw/agents/<agentId>/transcripts/

Indexa el historial completo de conversaciones.
Permite que el agente recuerde conversaciones anteriores
incluso cuando el contexto del LLM se reinicia.
```

### Fuente Directorio Personalizado

```typescript
// Ref: src/config/types.ts
{ path: "~/Documents/empresa/base-conocimiento" }
// Indexa cualquier directorio del sistema de archivos
```

### Fuente HTTP Remota

```typescript
// Ref: src/config/types.ts
{ remoteUrl: "https://api.empresa.com/knowledge-base" }
// El endpoint debe retornar documentos en formato JSON
```

---

## 7. API de Búsqueda

**Ref**: `src/memory/manager.ts` → `MemoryIndexManager.search()`

```typescript
// Ref: src/memory/manager.ts
async search(params: {
  query: string                    // Texto de búsqueda en lenguaje natural
  limit?: number                   // Máximo resultados (default: 10)
  windowMs?: number               // Solo chunks de los últimos N ms
}) → MemorySearchResult[]

// Resultado
MemorySearchResult = {
  chunk: string                    // Texto del fragmento recuperado
  score: number                    // Relevancia (0-1)
  source: string                   // Archivo/fuente de origen
  metadata?: {
    created?: number
    modified?: number
    sessionKey?: string           // Si viene de transcripciones
  }
}
```

### Búsqueda Híbrida (Vectorial + BM25)

```
Query: "preferencias del cliente Juan"

Paso 1: Búsqueda Vectorial
  → Genera embedding del query
  → Busca en chunks_vec por similitud coseno
  → Resultados: [chunk-A (0.87), chunk-C (0.82), chunk-F (0.79)]

Paso 2: BM25 Full-Text Search
  → Tokeniza el query
  → Busca en chunks_fts con BM25
  → Resultados: [chunk-A (12.3), chunk-B (9.1), chunk-D (7.8)]

Paso 3: Merge y Re-ranking
  → Combina scores: vector_weight * vec_score + bm25_weight * bm25_score
  → Aplica decaimiento temporal (windowMs)
  → Ordena por score final
  → Retorna top N resultados
```

---

## 8. Integración con el Agente

**Ref**: `src/agents/memory-search.ts`

La memoria se integra en el flujo del agente en **dos momentos**:

### 8.1. Al inicio de sesión (warmSession)

```typescript
// Ref: src/memory/manager.ts → warmSession()
async warmSession(sessionKey?: string) → void

// Se ejecuta cuando el agente inicia una nueva sesión
// Pre-indexa transcripciones de la sesión anterior
// Pre-carga embeddings en caché
```

### 8.2. Durante la ejecución (búsqueda activa)

El agente puede buscar en memoria durante su ejecución como parte de su razonamiento:

```
Agente recibe: "¿Cuál es el plan de pagos de Juan García?"

Agente internamente:
  1. Decide que necesita información del cliente
  2. Ejecuta memory.search("Juan García plan de pagos")
  3. Recibe los chunks más relevantes
  4. Incluye esos chunks en su contexto
  5. Genera respuesta con información específica
```

---

## 9. Sincronización y File Watching

**Ref**: `src/memory/manager.ts` → `sync()` y `warmSession()`

```typescript
// Sync completo de todas las fuentes
// Ref: src/memory/manager.ts
async sync(opts?: {
  force?: boolean                  // Forzar re-index aunque no haya cambios
  sources?: MemorySource[]        // Solo sincronizar estas fuentes
}) → void

// Modos de sincronización según config:
sync: {
  enabled: true,
  onSessionStart: true,           // Sync automático al iniciar sesión
  interval: 300000                // Sync cada 5 minutos en background
}
```

El **file watcher** detecta cambios en los archivos de memoria en tiempo real:

```
Evento: archivo "~/memory/clientes.md" modificado
    │
    ▼
File Watcher detecta cambio
    │
    ▼
Extrae chunks afectados
    │
    ▼
Recalcula embeddings (o usa caché si el texto no cambió)
    │
    ▼
Actualiza chunks_vec y chunks_fts en SQLite
    │
    ▼
Próxima búsqueda incluye contenido actualizado
```

---

## 10. Cache de Embeddings

**Ref**: `src/memory/manager.ts` → tabla `embedding_cache`

Calcular embeddings es **costoso** (tiempo + dinero si es un proveedor externo). La caché guarda embeddings ya calculados:

```
Cache Key: hash(texto_del_chunk + modelo_de_embedding)
Cache Value: vector numérico

Si el texto de un chunk no cambia:
  → Reutiliza el embedding cacheado
  → No llama al proveedor externo
  → Sync es instantáneo

Expiración:
  → maxEntries controla el tamaño de la caché
  → LRU (Least Recently Used) cuando se llena
```

---

## 11. Compactación de Sesión

**Ref**: `src/agents/pi-embedded-runner.ts` → `compactEmbeddedPiSession()`

Cuando el historial de sesión es muy largo, el sistema puede compactarlo:

```typescript
// Ref: src/agents/pi-embedded-runner.ts
compactEmbeddedPiSession() → Promise<void>

// La compactación:
// 1. Toma el historial completo
// 2. El LLM genera un resumen comprimido
// 3. El resumen reemplaza los mensajes antiguos
// 4. El contexto efectivo se reduce
// 5. Los mensajes originales se guardan en transcripciones
//    (disponibles para memoria a largo plazo)
```

---

## 12. Caso de Uso: Memoria a Largo Plazo

El sistema de memoria permite que el agente **recuerde información más allá del contexto del LLM**:

```
Sin memoria:
  Conversación del lunes:
    Usuario: "Mi cliente Juan prefiere facturas en PDF"
    Agente: "Entendido, guardaré eso"

  Conversación del viernes (nueva sesión):
    Usuario: "Enviá la factura a Juan"
    Agente: "¿En qué formato prefiere las facturas Juan?" ← Olvidó

Con memoria:
  Lunes → Agente guarda nota en ~/.openclaw/agents/main/memory/clientes.md:
    "Juan García: prefiere facturas en PDF, email: juan@empresa.com"

  Viernes → Nueva sesión, agente busca "Juan facturas":
    → Recupera el chunk con las preferencias
    → Responde directamente con el formato correcto
```

---

## 13. Arquitectura de Directorios de Memoria

```
~/.openclaw/
└── agents/
    └── <agentId>/
        ├── memory/                   ← Fuente "memory"
        │   ├── clientes.md
        │   ├── productos.md
        │   └── notas-personales.md
        ├── transcripts/             ← Fuente "sessions"
        │   ├── agent:main:main.jsonl
        │   └── agent:main:telegram:direct:+123.jsonl
        └── .memory-index/           ← Base de datos SQLite
            ├── memory.db            ← chunks_vec + chunks_fts + cache
            └── memory.db-wal        ← Write-Ahead Log de SQLite
```
