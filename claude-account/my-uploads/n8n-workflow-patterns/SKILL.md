---
name: n8n-workflow-patterns
description: Proven workflow architectural patterns from real n8n workflows. Use when building new workflows, designing workflow structure, choosing workflow patterns, planning workflow architecture, or asking about webhook processing, HTTP API integration, database operations, AI agent workflows, or scheduled tasks.
---

# n8n Workflow Patterns

Proven architectural patterns for building n8n workflows.

---

## 5 Core Patterns

Based on analysis of 2,653+ real n8n templates, these are the fundamental workflow patterns:

1. **Webhook Processing** - Receive and respond to HTTP requests
2. **HTTP API Integration** - Call external APIs and process responses
3. **Database Operations** - Sync, query, and update databases
4. **AI Agent Workflow** - LLM-powered automation with tools
5. **Scheduled Tasks** - Time-triggered batch operations

---

## Pattern 1: Webhook Processing

**Use when**: Receiving form submissions, webhooks from external services, real-time triggers

### Basic Structure

```
Webhook → Process → Respond
```

### Node Chain Examples

```
1. Webhook (path: "form-submit", POST)
2. Set (map form fields)
3. Slack (post message to #notifications)
```

```
1. Webhook (path: "payment-webhook", POST)
2. IF (check payment status)
   ├─ TRUE → Database (record payment)
   └─ FALSE → Slack (alert on failure)
3. Respond to Webhook (200 OK)
```

### Key Configuration

```javascript
// Webhook node
{
  path: "my-webhook",       // URL path
  httpMethod: "POST",       // GET, POST, PUT, DELETE
  responseMode: "lastNode"  // or "onReceived"
}

// Always access webhook data via .body!
// ✅ {{$json.body.name}}
// ❌ {{$json.name}}
```

### Common Mistakes

- ❌ Accessing `$json.name` directly → ✅ Use `$json.body.name`
- ❌ Forgetting Respond to Webhook → Caller times out
- ❌ Using expressions in webhook path → Static paths only

---

## Pattern 2: HTTP API Integration

**Use when**: Fetching data from APIs, calling external services, data enrichment

### Basic Structure

```
Trigger → HTTP Request → Process → Output
```

### Node Chain Examples

```
1. Schedule (daily at 9 AM)
2. HTTP Request (fetch analytics)
3. Code (aggregate data)
4. Email (send formatted report)
5. Error Trigger → Slack (notify on failure)
```

```
1. Webhook (receive item ID)
2. HTTP Request (GET item details from API)
3. Set (extract relevant fields)
4. HTTP Request (POST to second API)
5. Respond to Webhook (return result)
```

### Key Configuration

```javascript
// HTTP Request node
{
  method: "GET",
  url: "https://api.example.com/data",
  authentication: "genericCredentialType",
  sendHeaders: true,
  headerParameters: {
    parameters: [{
      name: "Authorization",
      value: "Bearer {{$json.token}}"
    }]
  }
}
```

### Error Handling Pattern

```
HTTP Request → IF (check statusCode)
├─ 200 → Continue processing
└─ Error → Error node → Slack alert
```

---

## Pattern 3: Database Operations

**Use when**: Syncing data between systems, ETL pipelines, data backup

### Basic Structure

```
Schedule → Source DB → Transform → Target DB
```

### Node Chain Examples

```
1. Schedule (every 15 minutes)
2. Postgres (query new records)
3. IF (check if records exist)
4. MySQL (insert records)
5. Postgres (update sync timestamp)
```

```
1. Webhook (receive data)
2. Postgres (check if exists)
3. IF (exists?)
   ├─ TRUE → Postgres (UPDATE)
   └─ FALSE → Postgres (INSERT)
4. Respond to Webhook
```

### Key Configuration

```javascript
// Postgres node
{
  operation: "executeQuery",
  query: "SELECT * FROM users WHERE created_at > $1",
  additionalFields: {
    queryParams: "={{$json.lastSyncTime}}"
  }
}
```

---

## Pattern 4: AI Agent Workflow

**Use when**: LLM-powered automation, chatbots, intelligent data processing

### Basic Structure

```
Trigger → AI Agent ← [Model + Tools + Memory]
```

### Node Chain Examples

```
1. Webhook (receive chat message)
2. AI Agent
   ├─ OpenAI Chat Model (ai_languageModel)
   ├─ HTTP Request Tool (ai_tool)
   ├─ Database Tool (ai_tool)
   └─ Window Buffer Memory (ai_memory)
3. Respond to Webhook (return AI response)
```

### Critical: AI Connection Types

AI nodes use **special connection types** (not regular "main"):

```javascript
// Connect language model to agent
{
  type: "addConnection",
  source: "OpenAI Chat Model",
  target: "AI Agent",
  sourcePort: "main",
  targetPort: "ai_languageModel"  // Special port!
}

// Connect tool to agent
{
  type: "addConnection",
  source: "HTTP Request",
  target: "AI Agent",
  sourcePort: "main",
  targetPort: "ai_tool"  // Special port!
}

// Connect memory to agent
{
  type: "addConnection",
  source: "Window Buffer Memory",
  target: "AI Agent",
  sourcePort: "main",
  targetPort: "ai_memory"  // Special port!
}
```

### Available AI Connection Types

- `ai_languageModel` - LLM (required)
- `ai_tool` - Tool/function (optional, multiple allowed)
- `ai_memory` - Memory (optional)
- `ai_outputParser` - Output parser (optional)
- `ai_embedding` - Embedding model (optional)
- `ai_vectorStore` - Vector store (optional)
- `ai_document` - Document loader (optional)
- `ai_textSplitter` - Text splitter (optional)

---

## Pattern 5: Scheduled Tasks

**Use when**: Reports, data syncs, maintenance, batch processing

### Basic Structure

```
Schedule → Fetch → Process → Store/Notify
```

### Node Chain Examples

```
1. Schedule (daily at 9 AM)
2. HTTP Request (fetch analytics)
3. Code (aggregate data)
4. Email (send formatted report)
5. Error Trigger → Slack (notify on failure)
```

```
1. Schedule (weekly Monday 8 AM)
2. Postgres (query weekly data)
3. Code (calculate KPIs)
4. Google Sheets (update dashboard)
5. Slack (post summary)
```

### Key Configuration

```javascript
// Schedule Trigger node
{
  rule: {
    interval: [{
      field: "cronExpression",
      expression: "0 9 * * 1-5"  // Mon-Fri at 9am
    }]
  }
}
```

---

## Error Handling Patterns

### Pattern: Error Trigger + Notification

```
Main Workflow:
  [your workflow nodes]

Error Handler (separate workflow):
  Error Trigger → Slack (post error details)
                → Email (alert team)
```

### Pattern: IF Node for Status Checks

```
HTTP Request → IF (statusCode = 200)
├─ TRUE → Process response
└─ FALSE → Slack (alert) → Stop
```

### Pattern: Try-Catch in Code Node

```javascript
// In Code node
try {
  const result = await $helpers.httpRequest({url: '...'});
  return [{json: {success: true, data: result}}];
} catch (error) {
  return [{json: {success: false, error: error.message}}];
}
```

---

## Workflow Architecture Rules

### 1. One Trigger Per Workflow

```
✅ One trigger → multiple processing paths
❌ Multiple triggers in one workflow
```

### 2. Connect All Paths

```
IF Node has 2 outputs (true/false)
Switch Node has N outputs (one per case)

// Always connect ALL outputs!
✅ TRUE → Handler A
✅ FALSE → Handler B

// Don't leave paths disconnected
❌ TRUE → Handler A
❌ FALSE → (disconnected)
```

### 3. Add Error Handling

```
// Set Error Workflow in workflow settings
// Connect Error Trigger in separate workflow
```

### 4. Use Respond to Webhook

```
// All webhook workflows MUST respond!
Webhook → Processing → Respond to Webhook
```

---

## Template Discovery

Use n8n-mcp tools to find real examples:

```javascript
// Find webhook patterns
search_templates({query: "webhook processing"})
search_templates({searchMode: "by_task", task: "webhook_processing"})

// Find AI agent templates
search_templates({query: "AI agent"})
search_templates({searchMode: "by_task", task: "ai_automation"})

// Find database sync templates
search_templates({query: "database sync"})
search_templates({searchMode: "by_task", task: "data_sync"})

// Get specific template
get_template({templateId: 2947, mode: "structure"})
```

---

## Summary

**5 Core Patterns**:
1. **Webhook** - Receive → Process → Respond
2. **HTTP API** - Trigger → Fetch → Process → Output
3. **Database** - Schedule → Query → Transform → Write
4. **AI Agent** - Trigger → Agent[Model+Tools+Memory] → Output
5. **Scheduled** - Schedule → Fetch → Process → Store/Notify

**Key Rules**:
- Webhook data is under `.body`
- AI nodes use special connection types (ai_languageModel, ai_tool, etc.)
- Always connect ALL IF/Switch outputs
- Always add Respond to Webhook for webhook triggers
- Use Error Trigger workflow for error handling

---

**Related Skills**:
- n8n MCP Tools Expert - Search for nodes and templates
- n8n Expression Syntax - Write expressions in workflow fields
- n8n Validation Expert - Validate workflow configuration
- n8n Node Configuration - Configure individual nodes
