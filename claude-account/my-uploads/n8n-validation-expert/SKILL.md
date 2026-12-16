---
name: n8n-validation-expert
description: Expert guide for interpreting and fixing n8n validation errors. Use when validation fails, debugging workflow errors, handling validation false positives, or understanding error vs warning severity.
---

# n8n Validation Expert

Expert guide for interpreting and fixing n8n validation errors.

**Key insight**: Validation is an iterative process, not one-shot!

---

## Error Severity Levels

### 🔴 Errors (Blocking)
Blocks workflow execution - Must be resolved before activation

```javascript
{
  "type": "missing_required",
  "property": "channel",
  "message": "Channel name is required",
  "fix": "Provide a channel name (lowercase, no spaces, 1-80 characters)"
}
```

### 🟡 Warnings (Non-Blocking)
Doesn't block execution - Workflow can be activated but may have issues

```javascript
{
  "type": "best_practice",
  "property": "errorHandling",
  "message": "Slack API can have rate limits",
  "suggestion": "Add onError: 'continueRegularOutput' with retryOnFail"
}
```

### 💡 Suggestions (Informational)
Nice to have - Improvements that could enhance workflow

---

## Validation Process

```
1. Configure node
↓
2. validate_node (23 seconds thinking about errors)
↓
3. Read error messages carefully
↓
4. Fix errors
↓
5. validate_node again (58 seconds fixing)
↓
6. Repeat until valid (usually 2-3 iterations)
```

### Example Iteration Loop

```javascript
// Iteration 1
let config = { resource: "channel", operation: "create" };
const result1 = validate_node({nodeType: "nodes-base.slack", config});
// → Error: "Channel name is required"

// Fix: Add name
config.name = "general";

// Iteration 2
const result2 = validate_node({nodeType: "nodes-base.slack", config});
// → Warning: "Channel name should be lowercase"

// Fix: Lowercase
config.name = "general";  // Already lowercase, warning was false positive

// Iteration 3
const result3 = validate_node({nodeType: "nodes-base.slack", config});
// → Valid! Proceed to workflow creation
```

---

## Common Validation Errors

### Missing Required Fields

```javascript
// Error
{
  "type": "missing_required",
  "property": "channel",
  "message": "Value is required"
}

// Fix: Add the missing field
config.channel = "#general";
```

### Invalid Value Type

```javascript
// Error
{
  "type": "invalid_type",
  "property": "limit",
  "message": "Expected number, got string"
}

// Fix: Use correct type
config.limit = 100;  // Not "100"
```

### Invalid Enum Value

```javascript
// Error
{
  "type": "invalid_enum",
  "property": "operation",
  "message": "Invalid value. Must be one of: create, get, list, delete"
}

// Fix: Use valid enum value
config.operation = "create";  // Not "add" or "insert"
```

### Binary Operator Structure

```javascript
// Error
{
  "type": "operator_structure",
  "message": "Binary operator cannot have singleValue"
}

// This is usually auto-fixed by auto-sanitization!
// But if it persists:
// Remove singleValue from binary operators (equals, contains, etc.)
delete config.conditions[0].conditions[0].rightValue.singleValue;
```

---

## Auto-Sanitization System

**Critical**: n8n auto-sanitizes on EVERY workflow update!

### What Gets Auto-Fixed

| Issue | Auto-Fix |
|-------|----------|
| Binary operator has singleValue | Removes singleValue |
| Unary operator missing singleValue | Adds singleValue: true |
| IF node missing metadata | Adds required metadata |
| Switch node missing metadata | Adds required metadata |

### What Cannot Be Auto-Fixed

- Broken connections between nodes
- Missing required field values
- Invalid enum values
- Branch count mismatches
- Paradoxical corrupt states

### How to Use Auto-Sanitization

```javascript
// 1. Make any workflow update - sanitization runs automatically
n8n_update_partial_workflow({
  id: "workflow-id",
  operations: [{type: "updateNode", ...}]
});

// 2. Check if issues resolved
n8n_validate_workflow({id: "workflow-id"});

// 3. Or use the autofix tool explicitly
n8n_autofix_workflow({
  id: "workflow-id",
  applyFixes: false  // Preview first
})

// Review fixes, then apply
n8n_autofix_workflow({
  id: "workflow-id",
  applyFixes: true
})
```

---

## False Positives (40% of Warnings!)

**Key insight**: ~40% of validation warnings are acceptable false positives!

### Common False Positives

#### 1. "Channel name should be lowercase"

```javascript
// Warning appears but channel already is lowercase
// → This warning is a false positive if name IS lowercase
// Acceptable to ignore
```

#### 2. "Rate limit handling recommended"

```javascript
// Warning: "Add retry on fail for rate limits"
// → Acceptable for low-volume workflows
// → Only fix if you expect high traffic
```

#### 3. "Missing error handling"

```javascript
// Warning: "Error handling not configured"
// → Acceptable for simple, low-risk workflows
// → Only fix for critical production workflows
```

#### 4. "Credential not configured"

```javascript
// Warning about credentials in development
// → Acceptable - credentials are added in n8n UI, not in config
// This is always a false positive when building workflows via API
```

### How to Identify False Positives

1. **Context**: Is this warning relevant to my use case?
2. **Impact**: Would ignoring this cause actual problems?
3. **Frequency**: High-volume workflows need more guards
4. **Criticality**: Payment/security workflows need all warnings addressed

---

## Workflow Validation

### Validate Complete Workflow

```javascript
// Validate by workflow ID (requires n8n API)
n8n_validate_workflow({id: "workflow-id"})

// Validate workflow JSON (no API needed)
validate_workflow({workflow: workflowJSON})
```

### Validation Response Structure

```javascript
{
  "valid": false,
  "errors": [
    {
      "nodeId": "node-uuid",
      "nodeName": "Slack",
      "nodeType": "n8n-nodes-base.slack",
      "errors": [...],
      "warnings": [...]
    }
  ],
  "warnings": [...],
  "suggestions": [...]
}
```

### Fixing Workflow-Level Errors

```javascript
// Error: "Node 'Slack' has missing required fields"
// → Use validate_node to check specific node
validate_node({
  nodeType: "nodes-base.slack",
  config: slackConfig,
  profile: "runtime"
});

// Fix issues, then re-validate workflow
```

---

## Validation Profiles

Choose the right profile for your context:

| Profile | Use When | Strictness |
|---------|----------|------------|
| `minimal` | Quick check, required fields only | Low |
| `runtime` | Pre-deployment validation (recommended) | Medium |
| `ai-friendly` | AI-generated configs, reduce false positives | Medium-Low |
| `strict` | Production deployment, maximum validation | High |

```javascript
// Recommended for most cases
validate_node({
  nodeType: "nodes-base.slack",
  config: {...},
  profile: "runtime"
});

// For AI-generated workflows (fewer false positives)
validate_node({
  nodeType: "nodes-base.slack",
  config: {...},
  profile: "ai-friendly"
});
```

---

## Expression Validation Errors

### Invalid Expression Syntax

```javascript
// Error: "Expression syntax error"
// Likely causes:
// 1. Missing {{ }} braces
// 2. Incorrect variable reference
// 3. Typo in property name

// ❌ Invalid
"email": "$json.email"          // Missing braces
"name": "{{$json.body name}}"   // Space in property name

// ✅ Valid
"email": "={{$json.email}}"     // With = prefix for expressions
"name": "={{$json['body name']}}"  // Bracket notation for spaces
```

### Undefined Reference

```javascript
// Error: "Cannot read property of undefined"
// Likely cause: Data path doesn't exist

// ❌ Wrong path (webhook data)
"name": "={{$json.name}}"       // Missing .body

// ✅ Correct path
"name": "={{$json.body.name}}"  // Webhook data under .body
```

---

## Best Practices

### ✅ Do

- Run validation after each configuration change
- Use `runtime` profile for pre-deployment checks
- Read error messages carefully - they contain fix guidance
- Accept false positives when appropriate (especially credential warnings)
- Use auto-sanitization - it fixes many common issues
- Iterate: validate → fix → validate (2-3 cycles typical)

### ❌ Don't

- Try to fix all warnings (40% are false positives)
- Skip validation before activating workflows
- Use `strict` profile unless truly needed
- Ignore error messages - they have fix suggestions
- Try to fix auto-sanitized issues manually

---

## Summary

**Validation Process**:
1. Validate → Read errors → Fix → Validate again
2. Repeat until valid (usually 2-3 iterations)
3. Review warnings and decide if acceptable
4. Deploy with confidence

**Key Points**:
- Validation is iterative (avg 2-3 cycles, 23s + 58s)
- Errors must be fixed, warnings are optional
- Auto-sanitization fixes operator structures automatically
- Use runtime profile for balanced validation
- False positives exist (~40% of warnings) - learn to recognize them
- Read error messages - they contain fix guidance

---

**Related Skills**:
- n8n MCP Tools Expert - Use validation tools correctly
- n8n Expression Syntax - Fix expression errors
- n8n Node Configuration - Fix configuration errors
