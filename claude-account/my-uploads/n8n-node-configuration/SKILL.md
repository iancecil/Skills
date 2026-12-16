---
name: n8n-node-configuration
description: Operation-aware node configuration guidance. Use when configuring nodes, understanding property dependencies, determining required fields, choosing between get_node detail levels, or learning common configuration patterns by node type.
---

# n8n Node Configuration

Expert guidance for configuring n8n nodes with operation-aware progressive disclosure.

**Key insight**: Most configurations only need essentials, not full schema!

---

## Configuration Philosophy

### Progressive Disclosure

Start minimal, add complexity only when needed:

```
1. Get essentials (operations list) → ~5KB
2. Pick operation
3. Get operation-specific properties → targeted info
4. Validate configuration → iterative fixes
5. Move to next node
```

### Operation-Aware Configuration

**Critical Rule**: Node properties depend on selected operation!

```javascript
// Slack node - different required fields per operation
{
  resource: "channel",
  operation: "create",
  // Required: name
  // Optional: isPrivate, description
}

{
  resource: "message",
  operation: "post",
  // Required: channel, text
  // Optional: username, iconUrl, attachments
}
```

---

## How to Configure Any Node

### Step-by-Step Process

```
Step 1: Search for node
search_nodes({query: "slack"})
→ Returns: nodes-base.slack

Step 2: Get essential operations
get_node_essentials({nodeType: "nodes-base.slack"})
→ Returns: resources, operations, key properties

Step 3: Choose resource + operation
{resource: "message", operation: "post"}

Step 4: Validate minimal config
validate_node({
  nodeType: "nodes-base.slack",
  config: {resource: "message", operation: "post"},
  mode: "minimal"
})
→ Returns: what's required

Step 5: Build complete config
Add required fields based on validation

Step 6: Validate full config
validate_node({
  nodeType: "nodes-base.slack",
  config: completeConfig,
  profile: "runtime"
})

Step 7: Fix errors, repeat Step 6
```

---

## get_node Detail Levels

Choose the right detail level:

| Level | Size | Use When |
|-------|------|----------|
| `minimal` | ~1KB | Just checking if node exists |
| `standard` (default) | ~5KB | Most configuration tasks |
| `full` | 100KB+ | Debugging complex issues only |

```javascript
// Standard (recommended)
get_node({
  nodeType: "nodes-base.slack",
  detail: "standard"
})
// → Operations list, key properties, examples

// Full (avoid unless necessary)
get_node({
  nodeType: "nodes-base.slack",
  detail: "full"
})
// → Everything, but 100KB+ and 20% failure rate!
```

---

## Property Dependencies

Properties often have conditions:

```javascript
// Example: "channel" field only appears when operation = "post"
{
  displayOptions: {
    show: {
      operation: ["post", "update"]  // Show only for these operations
    }
  }
}
```

### Using get_property_dependencies

```javascript
// Find what properties are required for an operation
get_property_dependencies({
  nodeType: "nodes-base.slack",
  propertyName: "channel"
})
// → Shows when channel is required, what it depends on
```

---

## Common Node Patterns

### HTTP Request Node

```javascript
// GET request
{
  method: "GET",
  url: "https://api.example.com/data",
  sendHeaders: true,
  headerParameters: {
    parameters: [{
      name: "Authorization",
      value: "Bearer {{$json.token}}"
    }]
  }
}

// POST request with JSON body
{
  method: "POST",
  url: "https://api.example.com/items",
  sendBody: true,
  contentType: "json",
  jsonBody: "={\"name\": \"{{$json.name}}\"}"
}
```

### Webhook Node

```javascript
{
  path: "my-endpoint",          // URL path (static only!)
  httpMethod: "POST",           // HTTP method
  responseMode: "lastNode",     // When to respond
  // Remember: user data is under $json.body !
}
```

### Slack Node

```javascript
// Post message
{
  resource: "message",
  operation: "post",
  channel: "#general",
  text: "Hello {{$json.body.name}}!"
}

// Create channel
{
  resource: "channel",
  operation: "create",
  name: "my-channel",           // lowercase, no spaces!
  isPrivate: false
}
```

### IF Node

```javascript
{
  conditions: {
    options: {
      leftValue: "",
      caseSensitive: true,
      typeValidation: "strict"
    },
    conditions: [
      {
        id: "condition-1",
        leftValue: "={{$json.status}}",
        rightValue: "active",
        operator: {
          type: "string",
          operation: "equals"   // Binary operator - NO singleValue!
        }
      }
    ],
    combinator: "and"
  }
}
```

### Switch Node

```javascript
{
  mode: "rules",
  options: {},
  rules: {
    rules: [
      {
        id: "rule-1",
        value: "={{$json.type}}",
        outputKey: "type-A",
        conditions: {
          conditions: [{
            leftValue: "={{$json.type}}",
            rightValue: "typeA",
            operator: {type: "string", operation: "equals"}
          }],
          combinator: "and"
        }
      }
    ]
  }
}
```

### Code Node

```javascript
{
  mode: "runOnceForAllItems",  // or "runOnceForEachItem"
  jsCode: `
    const items = $input.all();
    return items.map(item => ({
      json: {
        ...item.json,
        processed: true
      }
    }));
  `
}
```

---

## AI Node Configuration

AI nodes use **special connection types**:

```javascript
// AI Agent node
{
  // options depend on prompting style
  promptType: "define",
  text: "={{$json.message}}",
  hasOutputParser: false
}

// OpenAI Chat Model (connects to AI Agent via ai_languageModel)
{
  model: "gpt-4o",
  options: {
    temperature: 0.7,
    maxTokens: 2000
  }
}

// Window Buffer Memory (connects via ai_memory)
{
  contextWindowLength: 10,
  sessionKey: "={{$json.sessionId}}"
}
```

---

## Operator Reference

### Binary Operators (DO NOT add singleValue)

- `equals`, `notEquals`
- `contains`, `notContains`
- `startsWith`, `endsWith`
- `regex`, `notRegex`
- `gt`, `gte`, `lt`, `lte`

```javascript
// ✅ Correct binary operator
{
  leftValue: "={{$json.email}}",
  rightValue: "test@example.com",
  operator: {
    type: "string",
    operation: "equals"
    // NO singleValue here!
  }
}
```

### Unary Operators (ADD singleValue: true)

- `isEmpty`, `isNotEmpty`
- `isNull`, `isNotNull`
- `isTrue`, `isFalse`

```javascript
// ✅ Correct unary operator
{
  leftValue: "={{$json.email}}",
  operator: {
    type: "string",
    operation: "isEmpty",
    singleValue: true  // Required for unary!
  }
}
```

---

## Anti-Patterns to Avoid

### ❌ One-Shot Complex Configuration

```javascript
// Don't try to configure everything at once!
// Start minimal, validate, expand
```

### ❌ Using get_node Detail "full" Unnecessarily

```javascript
// ❌ Overkill for most tasks
get_node({nodeType: "nodes-base.slack", detail: "full"})

// ✅ Better
get_node({nodeType: "nodes-base.slack"})  // Standard is default
```

### ❌ Ignoring Operation Dependencies

```javascript
// ❌ Wrong: Required field for wrong operation
{
  resource: "channel",
  operation: "create",
  channel: "#general"  // "channel" is for message operations!
}

// ✅ Correct
{
  resource: "channel",
  operation: "create",
  name: "my-channel"  // "name" is required for channel create
}
```

---

## Summary

**8-Step Configuration Process**:
1. search_nodes → find node type
2. get_node_essentials → get operations list
3. Choose resource + operation
4. validate_node (minimal) → find required fields
5. Add required fields
6. validate_node (runtime) → full validation
7. Fix errors
8. Repeat 6-7 until clean

**Key Principles**:
- Start with standard detail level (not full!)
- Operations determine required properties
- Use progressive disclosure
- Auto-sanitization fixes operator structures

---

**Related Skills**:
- n8n MCP Tools Expert - Tool selection for node discovery
- n8n Validation Expert - Interpret and fix validation errors
- n8n Expression Syntax - Write correct expressions in fields
- n8n Workflow Patterns - Common node combinations
