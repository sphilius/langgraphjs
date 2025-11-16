# LangGraphJS Development Guide for AI Assistants

**Version:** 0.3.1
**Last Updated:** November 16, 2025
**Purpose:** Comprehensive guide for AI assistants working on LangGraphJS codebase

---

## Table of Contents
1. [Quick Start](#quick-start)
2. [Repository Overview](#repository-overview)
3. [Build & Test Commands](#build--test-commands)
4. [Code Style Guidelines](#code-style-guidelines)
5. [Library Architecture](#library-architecture)
6. [Codebase Structure](#codebase-structure)
7. [Development Workflows](#development-workflows)
8. [Testing Guidelines](#testing-guidelines)
9. [Key Conventions](#key-conventions)
10. [Common Patterns](#common-patterns)
11. [Troubleshooting](#troubleshooting)

---

## Quick Start

### Setup
```bash
# Install dependencies
yarn install

# Build all packages
yarn build

# Run tests
yarn test

# Run linter
yarn lint

# Format code
yarn format
```

### Project Context
- **Framework:** Low-level agent orchestration framework for TypeScript/JavaScript
- **Users:** Replit, Uber, LinkedIn, GitLab, Klarna, Elastic, and more
- **Inspired by:** Google Pregel, Apache Beam, NetworkX
- **Package Manager:** Yarn 3.5.1 (workspaces)
- **Build System:** Turbo (canary) for monorepo orchestration
- **Module Format:** ESM (NodeNext) with dual ESM/CJS exports

---

## Repository Overview

### What is LangGraphJS?
LangGraphJS is a production-ready orchestration framework for building controllable AI agents with:
- Fine-grained control through customizable architectures
- Long-term memory via persistent checkpointing
- Human-in-the-loop capabilities
- First-class streaming support
- Multi-agent coordination patterns

### Monorepo Packages (9 total)

1. **@langchain/langgraph** (v0.3.1) - Core framework
2. **@langchain/langgraph-checkpoint** (v0.0.18) - Base checkpoint interfaces
3. **@langchain/langgraph-checkpoint-sqlite** - SQLite persistence
4. **@langchain/langgraph-checkpoint-postgres** - PostgreSQL persistence
5. **@langchain/langgraph-checkpoint-mongodb** - MongoDB persistence
6. **@langchain/langgraph-checkpoint-validation** - Checkpoint testing suite
7. **@langchain/langgraph-supervisor** (v0.0.13) - Supervisor pattern
8. **@langchain/langgraph-swarm** (v0.0.4) - Swarm pattern
9. **@langchain/langgraph-cua** (v0.0.6) - Computer Use Agent

### Key Dependencies
- **@langchain/core** - Core LangChain abstractions (peer dependency)
- **uuid** - Unique identifier generation
- **zod** - Runtime type validation and schema
- **zod-to-json-schema** - Zod to JSON Schema conversion (optional peer)

---

## Build & Test Commands

### Build Commands
```bash
# Build all packages (from root)
yarn build

# Build specific package (from root)
yarn turbo:command build --filter=@langchain/langgraph

# Build from package directory
cd libs/langgraph
yarn build

# Clean build artifacts
yarn clean
```

### Test Commands
```bash
# Run all unit tests
yarn test

# Run single test file
yarn test:single /path/to/yourtest.test.ts

# Run tests in watch mode (from package dir)
cd libs/langgraph
yarn test:watch

# Run integration tests (requires Docker)
yarn test:int

# Start integration test dependencies
yarn test:int:deps

# Stop integration test dependencies
yarn test:int:deps:down

# Run browser tests (from langgraph package)
yarn test:browser
```

### Lint & Format Commands
```bash
# Lint all packages
yarn lint

# Lint with auto-fix
yarn lint:fix

# Check circular dependencies (runs as part of lint)
yarn lint:dpdm

# Format all code
yarn format

# Check formatting without fixing
yarn format:check
```

### Other Commands
```bash
# Release a package (from root)
yarn release @langchain/langgraph

# Release with dependency bumps
yarn release @langchain/langgraph --bump-deps

# Release with beta tag
yarn release @langchain/langgraph --tag beta

# Run notebook
python _scripts/run_notebook.py

# Test exports in Docker
yarn test:exports:docker
```

---

## Code Style Guidelines

### TypeScript Configuration
- **Target:** ES2021
- **Module:** NodeNext (ESM)
- **Strict Mode:** Enabled
- **Node Version:** >= 18
- **TypeScript Versions:** 4.9.5+ or 5.4.5+

### Formatting Standards
- **Indentation:** 2 spaces (no tabs)
- **Line Width:** 80 characters
- **Quotes:** Double quotes
- **Semicolons:** Required
- **Trailing Commas:** ES5 style
- **Tool:** Prettier 2.8.3+

### Naming Conventions
- **Variables/Functions:** camelCase
  ```typescript
  const userName = "alice";
  function getUserData() { }
  ```

- **Classes/Interfaces/Types:** PascalCase
  ```typescript
  class StateGraph { }
  interface GraphConfig { }
  type NodeType = string;
  ```

- **Constants:** UPPER_SNAKE_CASE
  ```typescript
  const MAX_RETRIES = 3;
  const DEFAULT_TIMEOUT = 5000;
  ```

- **Private Properties:** camelCase with # prefix or leading underscore
  ```typescript
  class Pregel {
    #channels: Map<string, BaseChannel>;
    private _config: Config;
  }
  ```

- **Files:** lowercase with hyphens or underscores
  - Source: `state_graph.ts`, `pregel-executor.ts`
  - Tests: `graph.test.ts`, `pregel.int.test.ts`

### File Organization
- **Source Files:** `libs/<package>/src/`
- **Test Files:** `libs/<package>/src/tests/` or colocated with source
- **Integration Tests:** Use `.int.test.ts` suffix
- **Unit Tests:** Use `.test.ts` suffix
- **Type Definitions:** Use `.d.ts` for ambient declarations

### Import Conventions
```typescript
// 1. External dependencies (alphabetical)
import { RunnableConfig } from "@langchain/core/runnables";
import { z } from "zod";

// 2. Internal modules (relative paths with extensions)
import { BaseChannel } from "./channels/base.js";
import { Pregel } from "./pregel/index.js";

// 3. Types (if not inline)
import type { GraphState } from "./graph/types.js";

// Always use .js extension for imports (TypeScript convention for ESM)
```

### Error Handling
- **Custom Errors:** Extend `BaseLangGraphError`
- **Location:** `src/errors.ts`
- **Examples:** `GraphValueError`, `GraphRecursionError`, `NodeInterrupt`

```typescript
import { BaseLangGraphError } from "./errors.js";

export class CustomError extends BaseLangGraphError {
  constructor(message: string) {
    super(message);
    this.name = "CustomError";
  }
}
```

### Documentation
- **JSDoc Comments:** Required for public APIs
- **Example:**
  ```typescript
  /**
   * Creates a new StateGraph with the given state schema.
   *
   * @param schema - Zod schema or Annotation defining state structure
   * @returns A new StateGraph instance
   *
   * @example
   * ```typescript
   * const graph = new StateGraph(MyStateSchema);
   * graph.addNode("node1", myFunction);
   * ```
   */
  ```

---

## Library Architecture

### Four-Layer System Architecture

```
┌─────────────────────────────────────────────────┐
│         Graph Layer (High-level APIs)           │
│   graph.ts, state.ts, annotation.ts             │
│   Entry point for users                         │
├─────────────────────────────────────────────────┤
│       Pregel Layer (Execution Engine)           │
│   pregel/index.ts, algo.ts, loop.ts             │
│   Core orchestration logic                      │
├─────────────────────────────────────────────────┤
│      Checkpointer Layer (Persistence)           │
│   checkpoint packages (memory, sql, nosql)      │
│   State persistence & time-travel               │
├─────────────────────────────────────────────────┤
│       Channels Layer (State Management)         │
│   channels/*.ts (base, last_value, topic)       │
│   Primitive communication layer                 │
└─────────────────────────────────────────────────┘
```

### Layer Responsibilities

#### 1. Channels Layer (`src/channels/`)
**Purpose:** State communication and management primitives

**Key Files:**
- `base.ts` (6KB) - BaseChannel interface and abstract class
- `last_value.ts` - Stores and returns the last written value
- `topic.ts` - Broadcast channel for multiple subscribers
- `binop.ts` - Binary operation aggregation (e.g., sum, product)
- `dynamic_barrier_value.ts` - Dynamic barrier synchronization
- `named_barrier_value.ts` - Named barrier patterns
- `any_value.ts` - Accept any value type
- `ephemeral_value.ts` - Non-persistent temporary values

**Key Concepts:**
- Channels are how nodes communicate in Pregel
- Each channel stores a current value
- Channels implement: `update()`, `checkpoint()`, `empty()` (restore)
- Nodes subscribe to channels (dependencies) and write to channels (outputs)

#### 2. Checkpointer Layer (`libs/checkpoint/`)
**Purpose:** Persistence, serialization, and state snapshots

**Key Files:**
- `src/base.ts` - BaseCheckpointSaver interface
- `src/memory.ts` - In-memory implementation
- `src/serde/` - Serialization/deserialization
- `src/store/` - Data store abstractions
- `src/cache/` - Caching layer

**Implementations:**
- Memory (`checkpoint/src/memory.ts`)
- SQLite (`checkpoint-sqlite/`)
- PostgreSQL (`checkpoint-postgres/`)
- MongoDB (`checkpoint-mongodb/`)

**Key Concepts:**
- Enables persistence across graph executions
- Supports time-travel debugging
- Thread-based state isolation
- Configurable via `thread_id` in config

#### 3. Pregel Layer (`src/pregel/`)
**Purpose:** Message passing execution engine

**Key Files:**
- `index.ts` (69KB) - Main Pregel class, primary execution logic
- `algo.ts` (34KB) - Core algorithm implementation
- `loop.ts` (33KB) - Main execution loop
- `runner.ts` (16KB) - Node execution runner
- `io.ts` - Input/output handling
- `read.ts` - Graph state reading
- `write.ts` - Graph state writing
- `stream.ts` - Streaming support
- `retry.ts` - Retry logic
- `validate.ts` - Graph validation
- `call.ts` - Node invocation
- `debug.ts` - Debug utilities
- `remote.ts` - Remote execution support

**Key Concepts:**
- Inspired by Google's Pregel paper
- Superstep-based computation
- Nodes subscribe to channels and write to channels
- `_transform()` method contains core execution logic
- Supports interrupts, streaming, and checkpointing

#### 4. Graph Layer (`src/graph/`)
**Purpose:** High-level user-facing APIs

**Key Files:**
- `graph.ts` (32KB) - Base Graph class
- `state.ts` (36KB) - StateGraph implementation (most commonly used)
- `annotation.ts` (5KB) - State annotation utilities
- `messages_annotation.ts` (2KB) - Message-based state helpers
- `zod/` - Zod schema integration for type-safe state

**Key Concepts:**
- StateGraph is the main entry point for users
- Nodes are functions that transform state
- Edges define control flow (unconditional, conditional)
- Compile() converts Graph → Pregel for execution

### Dependency Flow
```
User Code
    ↓
StateGraph (defines nodes, edges, state)
    ↓
Graph.compile()
    ↓
Pregel (execution engine)
    ↓
Channels (state communication)
    ↓
Checkpointer (persistence)
```

### Data Flow During Execution
```
1. User calls graph.invoke(input)
2. Input written to input channels
3. Pregel identifies nodes whose channels changed
4. Nodes execute in parallel where possible
5. Node outputs written to output channels
6. Checkpointer saves state snapshot
7. Loop continues until output channel reached
8. Return final output
```

---

## Codebase Structure

### Root Directory Structure
```
langgraphjs/
├── libs/                      # Monorepo packages
├── examples/                  # Example implementations
├── docs/                      # MkDocs documentation
├── environment_tests/         # Export compatibility tests
├── scripts/                   # Build and release scripts
├── _scripts/                  # Utility scripts
├── .github/workflows/         # CI/CD pipelines
├── .yarn/                     # Yarn 3 files
├── .vscode/                   # VS Code settings
├── .devcontainer/             # Dev container config
├── package.json               # Root workspace config
├── tsconfig.json              # Base TypeScript config
├── turbo.json                 # Turbo build config
├── deno.json                  # Deno runtime config
├── yarn.lock                  # Dependency lock file
├── CLAUDE.md                  # This file
├── UPDATES.md                 # Status report
├── README.md                  # Main documentation
└── CONTRIBUTING.md            # Contributor guide
```

### Main Package Structure (`libs/langgraph/`)
```
libs/langgraph/
├── src/
│   ├── channels/              # Channel implementations
│   ├── pregel/                # Execution engine
│   ├── graph/                 # High-level APIs
│   │   └── zod/              # Zod integration
│   ├── prebuilt/              # Prebuilt agents
│   ├── setup/                 # Initialization
│   ├── managed/               # Managed state
│   ├── func/                  # Functional utilities
│   ├── tests/                 # Test files
│   │   ├── python_port/      # Python parity tests
│   │   └── prebuilt/         # Prebuilt tests
│   ├── index.ts               # Main entry point
│   ├── web.ts                 # Web runtime
│   ├── remote.ts              # Remote execution
│   ├── constants.ts           # Configuration
│   ├── errors.ts              # Error classes
│   ├── utils.ts               # Utilities
│   └── interrupt.ts           # Interrupt handling
├── dist/                      # Build output (ignored)
├── package.json               # Package config
├── tsconfig.json              # TypeScript config
├── turbo.json                 # Turbo config
├── vitest.config.ts           # Vitest config
├── .eslintrc.cjs              # ESLint config
├── .prettierrc                # Prettier config
└── README.md                  # Package README
```

### Key File Locations

#### Core Framework Files
| File | Location | Purpose | Size |
|------|----------|---------|------|
| Main Pregel | `src/pregel/index.ts` | Core execution engine | 69KB |
| Pregel Algorithm | `src/pregel/algo.ts` | Algorithm implementation | 34KB |
| Pregel Loop | `src/pregel/loop.ts` | Execution loop | 33KB |
| StateGraph | `src/graph/state.ts` | User-facing API | 36KB |
| Base Graph | `src/graph/graph.ts` | Graph base class | 32KB |
| ReAct Agent | `src/prebuilt/react_agent_executor.ts` | Prebuilt ReAct agent | 24KB |
| Constants | `src/constants.ts` | Configuration | 15KB |

#### Channel Files
| File | Purpose |
|------|---------|
| `src/channels/base.ts` | BaseChannel abstract class |
| `src/channels/last_value.ts` | Last value storage |
| `src/channels/topic.ts` | Broadcast/pub-sub |
| `src/channels/binop.ts` | Binary operations |
| `src/channels/dynamic_barrier_value.ts` | Dynamic barriers |
| `src/channels/named_barrier_value.ts` | Named barriers |

#### Test Files
| Pattern | Location | Purpose |
|---------|----------|---------|
| `*.test.ts` | `src/tests/` | Unit tests |
| `*.int.test.ts` | `src/tests/` | Integration tests |
| `python_port/*.test.ts` | `src/tests/python_port/` | Python parity |

---

## Development Workflows

### Adding a New Feature

1. **Discuss in Issues**
   - For new abstractions, open an issue first
   - Ensure Python/JS API parity where applicable
   - Get maintainer feedback before implementation

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/my-new-feature
   ```

3. **Implement Feature**
   - Follow code style guidelines
   - Match patterns of existing code
   - Add JSDoc comments
   - Consider performance implications

4. **Add Tests**
   - Unit tests (`.test.ts`) for logic
   - Integration tests (`.int.test.ts`) for external APIs
   - Aim for comprehensive coverage
   ```typescript
   // Example test structure
   describe("MyFeature", () => {
     it("should handle basic case", () => {
       // Arrange
       const input = { };

       // Act
       const result = myFeature(input);

       // Assert
       expect(result).toBe(expected);
     });
   });
   ```

5. **Run Quality Checks**
   ```bash
   yarn build
   yarn lint
   yarn format
   yarn test
   ```

6. **Update Documentation**
   - Add JSDoc comments
   - Update README if needed
   - Add examples if applicable

7. **Submit Pull Request**
   - Clear description of changes
   - Link related issues
   - Include tests
   - Pass CI checks

### Adding a New Node Type

**Example: Adding a custom prebuilt node**

1. **Create file:** `src/prebuilt/my_node.ts`
2. **Implement node:**
   ```typescript
   import { RunnableLike } from "@langchain/core/runnables";
   import { StateGraph } from "../graph/state.js";

   export function createMyNode<T>(config: MyNodeConfig): RunnableLike {
     return async (state: T) => {
       // Node logic here
       return updatedState;
     };
   }
   ```

3. **Add tests:** `src/tests/prebuilt/my_node.test.ts`
4. **Export:** Add to `src/prebuilt/index.ts`
5. **Document:** Add JSDoc and examples

### Adding a New Checkpoint Backend

1. **Create package:** `libs/checkpoint-<backend>/`
2. **Implement BaseCheckpointSaver:**
   ```typescript
   import { BaseCheckpointSaver } from "@langchain/langgraph-checkpoint";

   export class MyCheckpointSaver extends BaseCheckpointSaver {
     async getTuple(config: RunnableConfig): Promise<CheckpointTuple> {
       // Implementation
     }

     async *list(config: RunnableConfig): AsyncIterableIterator<CheckpointTuple> {
       // Implementation
     }

     async put(config: RunnableConfig, checkpoint: Checkpoint): Promise<RunnableConfig> {
       // Implementation
     }
   }
   ```

3. **Add integration tests**
4. **Add to checkpoint-validation** test suite
5. **Update documentation**

### Adding an Entrypoint

To add a new subpath import (e.g., `@langchain/langgraph/myfeature`):

1. **Edit:** `libs/langgraph/scripts/create-entrypoints.js`
   ```javascript
   const entrypoints = {
     // ...existing
     myfeature: "myfeature/index",
   };
   ```

2. **Create:** `src/myfeature/index.ts` with exports
3. **Build:** Run `yarn build` to generate entrypoint files
4. **Test:** Verify imports work correctly

### Release Process

**Standard Release:**
```bash
# From root
yarn release @langchain/langgraph
```

**With Dependency Bumps:**
```bash
yarn release @langchain/langgraph --bump-deps
```

**Beta Release:**
```bash
yarn release @langchain/langgraph --tag beta
```

**Process:**
1. Script auto-bumps version
2. Creates release branch
3. Pushes to GitHub
4. Prompts for NPM OTP
5. Publishes to NPM
6. Creates git tag

---

## Testing Guidelines

### Test Organization

**Unit Tests (`*.test.ts`)**
- Test isolated logic
- No external API calls
- Fast execution
- Located in `src/tests/` or colocated

**Integration Tests (`*.int.test.ts`)**
- Test external integrations
- Database connections
- API calls
- Requires setup (Docker, env vars)

### Test Frameworks

**Vitest** (Main langgraph package)
```typescript
import { describe, it, expect } from "vitest";

describe("Feature", () => {
  it("should work", () => {
    expect(true).toBe(true);
  });
});
```

**Jest** (Specialized packages)
```typescript
describe("Feature", () => {
  it("should work", () => {
    expect(true).toBe(true);
  });
});
```

### Running Tests

```bash
# All unit tests
yarn test

# Single test file
yarn test:single src/tests/graph.test.ts

# Watch mode
yarn test:watch

# Integration tests (requires Docker)
yarn test:int:deps        # Start dependencies
yarn test:int             # Run tests
yarn test:int:deps:down   # Stop dependencies

# Browser tests
yarn test:browser
```

### Integration Test Setup

**Prerequisites:**
1. Docker installed
2. Create `.env` file (see `.env.example`)

**Services:**
- PostgreSQL (port 5432)
- SQLite (file-based)
- MongoDB (port 27017)

**Start services:**
```bash
yarn test:int:deps
```

**Stop services:**
```bash
yarn test:int:deps:down
```

### Test Patterns

**Testing StateGraph:**
```typescript
import { StateGraph } from "../graph/state.js";
import { Annotation } from "../graph/annotation.js";

it("should execute nodes in order", async () => {
  // Define state
  const State = Annotation.Root({
    messages: Annotation<string[]>({
      reducer: (a, b) => a.concat(b),
    }),
  });

  // Create graph
  const graph = new StateGraph(State)
    .addNode("node1", async (state) => ({
      messages: ["node1"],
    }))
    .addNode("node2", async (state) => ({
      messages: ["node2"],
    }))
    .addEdge("__start__", "node1")
    .addEdge("node1", "node2")
    .addEdge("node2", "__end__")
    .compile();

  // Execute
  const result = await graph.invoke({ messages: [] });

  // Assert
  expect(result.messages).toEqual(["node1", "node2"]);
});
```

**Testing Checkpointers:**
```typescript
it("should persist state", async () => {
  const checkpointer = new MemorySaver();

  const graph = new StateGraph(State)
    .addNode("node", async (state) => ({ count: state.count + 1 }))
    .compile({ checkpointer });

  // First invocation
  await graph.invoke(
    { count: 0 },
    { configurable: { thread_id: "1" } }
  );

  // Second invocation - should resume from checkpoint
  const result = await graph.invoke(
    { count: 0 },
    { configurable: { thread_id: "1" } }
  );

  expect(result.count).toBe(2);
});
```

---

## Key Conventions

### Pregel Concepts (For Contributors Only)

These concepts are NOT documented in user-facing docs but are essential for contributors:

1. **Pregel Graphs**
   - Take `input` and `output` parameters (start/end points)
   - Take mapping of nodes: `{nodeName: node}`
   - Each node subscribes to one or more channels
   - Each node writes to one or more channels

2. **Node Execution**
   - When a channel's value changes, subscribed nodes execute
   - Nodes don't store their own values
   - Values are stored in channels
   - Nodes can run in parallel if no dependencies

3. **Example:**
   ```typescript
   const addOne = (x: number): number => x + 1;
   const chain = Channel.subscribeTo("input")
     .pipe(addOne)
     .pipe(Channel.writeTo("output"));

   const app = new Pregel({
     nodes: { nodeOne: chain },
     input: ["input"],
     output: ["output"],
   });

   await app.invoke({ input: 2 }); // Returns { output: 3 }
   ```

4. **Checkpointing Flow**
   - `thread_id` uniquely identifies execution thread
   - State is saved after each superstep
   - Can resume from any checkpoint
   - Enables time-travel debugging

### Channel Concepts

1. **Channel Lifecycle**
   ```typescript
   // 1. Create channel
   const channel = new LastValue<number>();

   // 2. Update value
   channel.update([5]);

   // 3. Get value
   const value = channel.get();

   // 4. Checkpoint (snapshot)
   const checkpoint = channel.checkpoint();

   // 5. Restore from checkpoint
   const restored = new LastValue<number>();
   restored.fromCheckpoint(checkpoint);
   ```

2. **Channel Types by Use Case**
   - **LastValue:** Single value storage (most common)
   - **Topic:** Broadcasting to multiple nodes
   - **BinaryOp:** Aggregating values (sum, product, etc.)
   - **Barrier:** Synchronization primitives
   - **Ephemeral:** Temporary non-persisted values

### StateGraph vs Graph

**StateGraph** (Recommended for most use cases)
- Shared state across all nodes
- State is automatically passed to nodes
- Nodes return partial state updates
- State merging handled automatically

**Graph** (Lower-level)
- No shared state
- More manual control
- Direct channel manipulation
- Used internally by StateGraph

### Streaming Modes

```typescript
// Stream values (final output of each node)
for await (const chunk of graph.stream(input, {
  streamMode: "values"
})) {
  console.log(chunk);
}

// Stream updates (just the updates)
for await (const chunk of graph.stream(input, {
  streamMode: "updates"
})) {
  console.log(chunk);
}

// Stream debug info
for await (const chunk of graph.stream(input, {
  streamMode: "debug"
})) {
  console.log(chunk);
}
```

### Configuration

**RunnableConfig** is used throughout:
```typescript
const config: RunnableConfig = {
  // Thread ID for checkpointing
  configurable: {
    thread_id: "user-123",
  },

  // Callbacks for tracing
  callbacks: [...],

  // Metadata
  metadata: {
    user_id: "123",
  },

  // Tags for categorization
  tags: ["production"],
};

await graph.invoke(input, config);
```

---

## Common Patterns

### Pattern 1: Simple Agent

```typescript
import { StateGraph, Annotation } from "@langchain/langgraph";
import { ChatAnthropic } from "@langchain/anthropic";

// Define state
const State = Annotation.Root({
  messages: Annotation<string[]>({
    reducer: (a, b) => a.concat(b),
  }),
});

// Create graph
const graph = new StateGraph(State)
  .addNode("agent", async (state) => {
    const llm = new ChatAnthropic({ model: "claude-3-5-sonnet-latest" });
    const response = await llm.invoke(state.messages);
    return { messages: [response] };
  })
  .addEdge("__start__", "agent")
  .addEdge("agent", "__end__")
  .compile();

// Run
const result = await graph.invoke({
  messages: ["Hello!"],
});
```

### Pattern 2: ReAct Agent (Using Prebuilt)

```typescript
import { createReactAgent } from "@langchain/langgraph/prebuilt";
import { ChatAnthropic } from "@langchain/anthropic";
import { tool } from "@langchain/core/tools";
import { z } from "zod";

// Define tool
const searchTool = tool(
  async ({ query }) => {
    return `Results for: ${query}`;
  },
  {
    name: "search",
    description: "Search the web",
    schema: z.object({
      query: z.string(),
    }),
  }
);

// Create agent
const agent = createReactAgent({
  llm: new ChatAnthropic({ model: "claude-3-5-sonnet-latest" }),
  tools: [searchTool],
});

// Run
const result = await agent.invoke({
  messages: [{ role: "user", content: "Search for LangGraph" }],
});
```

### Pattern 3: Conditional Edges

```typescript
const graph = new StateGraph(State)
  .addNode("analyze", analyzeNode)
  .addNode("process_a", processANode)
  .addNode("process_b", processBNode)
  .addEdge("__start__", "analyze")
  .addConditionalEdges(
    "analyze",
    // Router function
    (state) => {
      if (state.type === "A") return "process_a";
      return "process_b";
    },
    // Mapping
    {
      process_a: "process_a",
      process_b: "process_b",
    }
  )
  .addEdge("process_a", "__end__")
  .addEdge("process_b", "__end__")
  .compile();
```

### Pattern 4: Human-in-the-Loop

```typescript
import { interrupt } from "@langchain/langgraph";

const graph = new StateGraph(State)
  .addNode("process", async (state) => {
    // Do some processing
    const result = await someProcessing(state);

    // Interrupt for approval
    const approved = await interrupt({
      message: "Approve this action?",
      data: result,
    });

    if (approved) {
      return { status: "approved", result };
    }
    return { status: "rejected" };
  })
  .compile({ checkpointer: new MemorySaver() });

// First invocation - will interrupt
const result = await graph.invoke(input, {
  configurable: { thread_id: "1" },
});

// Resume with approval
const final = await graph.invoke(
  { approved: true },
  { configurable: { thread_id: "1" } }
);
```

### Pattern 5: Persistent Memory

```typescript
import { MemorySaver } from "@langchain/langgraph-checkpoint";

const checkpointer = new MemorySaver();

const graph = new StateGraph(State)
  .addNode("chat", chatNode)
  .compile({ checkpointer });

// Conversation 1
await graph.invoke(
  { messages: ["Hi!"] },
  { configurable: { thread_id: "user-123" } }
);

// Conversation 2 (remembers previous)
await graph.invoke(
  { messages: ["What did I say before?"] },
  { configurable: { thread_id: "user-123" } }
);
```

---

## Troubleshooting

### Build Issues

**Problem:** `Cannot find module` errors
```bash
# Solution: Clean and rebuild
yarn clean
yarn install
yarn build
```

**Problem:** TypeScript version mismatch
```bash
# Check version
yarn tsc --version

# Install correct version
yarn add -D typescript@5.4.5
```

### Test Issues

**Problem:** Integration tests failing
```bash
# Ensure Docker is running
docker ps

# Restart dependencies
yarn test:int:deps:down
yarn test:int:deps
yarn test:int
```

**Problem:** Tests timing out
```typescript
// Increase timeout in test
it("long test", async () => {
  // ...test
}, 30000); // 30 seconds
```

### Linting Issues

**Problem:** Circular dependency detected
```bash
# Find circular dependencies
yarn lint:dpdm

# Review and refactor to break cycles
```

**Problem:** Import order incorrect
```bash
# Auto-fix with ESLint
yarn lint:fix
```

### Common Errors

**Error:** `GraphValueError: Cannot execute graph without input`
- **Cause:** Graph.invoke() called without required input
- **Solution:** Provide input matching graph schema

**Error:** `GraphRecursionError: Recursion limit reached`
- **Cause:** Graph has infinite loop
- **Solution:** Add proper termination conditions

**Error:** `NodeInterrupt` thrown
- **Cause:** Node called interrupt() for human-in-the-loop
- **Solution:** This is expected behavior, resume with additional input

---

## Additional Resources

### Documentation
- **Main Docs:** https://langchain-ai.github.io/langgraphjs/
- **API Reference:** https://langchain-ai.github.io/langgraphjs/reference/
- **Tutorials:** https://langchain-ai.github.io/langgraphjs/tutorials/
- **How-to Guides:** https://langchain-ai.github.io/langgraphjs/how-tos/

### Learning
- **LangChain Academy:** https://academy.langchain.com/courses/intro-to-langgraph
- **Examples:** `/examples` directory in repo
- **Templates:** https://langchain-ai.github.io/langgraphjs/concepts/template_applications/

### Community
- **GitHub Issues:** https://github.com/langchain-ai/langgraphjs/issues
- **Discussions:** GitHub Discussions
- **Twitter:** Follow LangChain updates

### Related Projects
- **LangGraph Python:** https://github.com/langchain-ai/langgraph
- **LangChain JS:** https://github.com/langchain-ai/langchainjs
- **LangSmith:** https://www.langchain.com/langsmith
- **LangGraph Platform:** https://langchain-ai.github.io/langgraphjs/concepts/langgraph_platform/

---

## Contributing Checklist

Before submitting a PR, ensure:

- [ ] Code follows style guidelines (Prettier, ESLint)
- [ ] TypeScript strict mode passes
- [ ] Tests added for new features
- [ ] All tests pass (`yarn test`)
- [ ] Integration tests pass if applicable (`yarn test:int`)
- [ ] Linting passes (`yarn lint`)
- [ ] Formatting is correct (`yarn format:check`)
- [ ] Build succeeds (`yarn build`)
- [ ] Documentation updated (JSDoc, README, etc.)
- [ ] Examples added if applicable
- [ ] CONTRIBUTING.md guidelines followed
- [ ] Discussed in issue if new abstraction
- [ ] Python/JS API parity considered
- [ ] No circular dependencies introduced

---

## Quick Reference

### Key Classes & Functions

| Name | Location | Purpose |
|------|----------|---------|
| `StateGraph` | `src/graph/state.ts` | Main user-facing API |
| `Graph` | `src/graph/graph.ts` | Lower-level graph API |
| `Pregel` | `src/pregel/index.ts` | Execution engine |
| `Annotation` | `src/graph/annotation.ts` | State schema helper |
| `createReactAgent` | `src/prebuilt/react_agent_executor.ts` | ReAct agent builder |
| `MemorySaver` | `@langchain/langgraph-checkpoint` | In-memory checkpointer |
| `interrupt` | `src/interrupt.ts` | Pause for human input |

### Common Imports

```typescript
// Core
import { StateGraph, Annotation } from "@langchain/langgraph";
import { createReactAgent } from "@langchain/langgraph/prebuilt";

// Checkpointing
import { MemorySaver } from "@langchain/langgraph-checkpoint";
import { SqliteSaver } from "@langchain/langgraph-checkpoint-sqlite";

// Utilities
import { interrupt } from "@langchain/langgraph";

// LangChain
import { ChatAnthropic } from "@langchain/anthropic";
import { tool } from "@langchain/core/tools";

// Zod
import { z } from "zod";
```

---

**End of Guide**

For questions or issues with this guide, please open an issue or consult CONTRIBUTING.md.
