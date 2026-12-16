---
name: n8n-code-python
description: Write Python code in n8n Code nodes. Use when writing Python in n8n, using _input/_json/_node syntax, working with standard library, or need to understand Python limitations in n8n Code nodes.
---

# Python Code Node

Expert guidance for writing Python code in n8n Code nodes.

**Recommendation: Use JavaScript for 95% of use cases. Only use Python when:**
- You need specific Python standard library functions
- You're significantly more comfortable with Python syntax
- You're doing data transformations better suited to Python

---

## Quick Start

```python
# Basic template for Python Code nodes
items = _input.all()

# Process data
processed = []
for item in items:
    processed.append({
        "json": {
            **item["json"],
            "processed": True,
            "timestamp": datetime.now().isoformat()
        }
    })

return processed
```

---

## Python vs JavaScript Decision

| Criteria | Use Python | Use JavaScript |
|----------|-----------|----------------|
| Standard library needed | ✅ | ❌ |
| External packages needed | ❌ Never | ✅ (npm packages available) |
| Simple transformations | ❌ | ✅ |
| HTTP requests | ❌ (use $helpers) | ✅ ($helpers.httpRequest) |
| Date manipulation | ✅ (datetime module) | ✅ (DateTime/Luxon) |
| Async operations | ❌ Limited | ✅ Full support |
| Preference | Your choice | Recommended default |

---

## Data Access

### _input.all() - Process All Items

```python
# Use when: Processing arrays, batch operations, aggregations
all_items = _input.all()

# Filter, transform as needed
valid = [item for item in all_items if item["json"].get("status") == "active"]
processed = []
for item in valid:
    processed.append({
        "json": {
            "id": item["json"]["id"],
            "name": item["json"]["name"]
        }
    })

return processed
```

### _input.first() - Process First Item

```python
# Use when: Working with single objects, API responses
first_item = _input.first()
data = first_item["json"]

return [{
    "json": {
        "result": process_data(data),
        "processed_at": datetime.now().isoformat()
    }
}]
```

### _input.item - Each Item Mode Only

```python
# Current item in loop (Each Item mode only)
current_item = _input.item

return [{
    "json": {
        **current_item["json"],
        "item_processed": True
    }
}]
```

### _node - Reference Other Nodes

```python
# Get output from specific node
webhook_data = _node["Webhook"]["json"]
http_data = _node["HTTP Request"]["json"]
```

---

## Critical: Webhook Data

**Same as JavaScript** - webhook data is under `.body`:

```python
# ❌ WRONG
name = _json["name"]

# ✅ CORRECT
name = _json["body"]["name"]
```

---

## Return Format

**CRITICAL RULE**: Always return list of dicts with "json" key:

```python
# ✅ Single result
return [{"json": {"field": "value"}}]

# ✅ Multiple results
return [
    {"json": {"id": 1, "data": "first"}},
    {"json": {"id": 2, "data": "second"}}
]

# ✅ Transformed list
result = []
for item in _input.all():
    result.append({
        "json": {
            "id": item["json"]["id"],
            "processed": True
        }
    })
return result
```

---

## 🚨 MOST IMPORTANT LIMITATION: No External Packages

```python
# ❌ NOT AVAILABLE - Will raise ModuleNotFoundError
import requests        # ❌ No
import pandas          # ❌ No
import numpy           # ❌ No
import scipy           # ❌ No
from bs4 import BeautifulSoup  # ❌ No
import lxml            # ❌ No

# ✅ AVAILABLE - Standard library only
import json            # ✅ JSON parsing
import datetime        # ✅ Date/time operations
import re              # ✅ Regular expressions
import base64          # ✅ Base64 encoding/decoding
import hashlib         # ✅ Hashing functions
import urllib.parse    # ✅ URL parsing
import math            # ✅ Math functions
import random          # ✅ Random numbers
import statistics      # ✅ Statistical functions
import collections     # ✅ Counter, defaultdict, etc.
import itertools       # ✅ Combinations, permutations
import functools       # ✅ reduce, partial
import string          # ✅ String constants
import textwrap        # ✅ Text formatting
import copy            # ✅ Shallow/deep copy
import os.path         # ✅ Path utilities (limited)
```

**Solution**: For external libraries, use JavaScript Code node instead!

---

## Common Patterns

### Text Processing with Standard Library

```python
import re

items = _input.all()
result = []

for item in items:
    text = item["json"].get("text", "")
    
    # Find all email addresses
    emails = re.findall(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b', text)
    
    result.append({
        "json": {
            "original": text,
            "emails_found": emails,
            "email_count": len(emails)
        }
    })

return result
```

### Date Processing

```python
from datetime import datetime, timedelta

items = _input.all()
result = []

for item in items:
    data = item["json"]
    
    # Parse date string
    if "created_at" in data:
        dt = datetime.fromisoformat(data["created_at"])
        
        result.append({
            "json": {
                **data,
                "formatted_date": dt.strftime("%B %d, %Y"),
                "days_ago": (datetime.now() - dt).days,
                "is_recent": (datetime.now() - dt).days < 7
            }
        })

return result
```

### Data Aggregation

```python
from collections import defaultdict
from statistics import mean

items = _input.all()

# Group by category
by_category = defaultdict(list)
for item in items:
    category = item["json"].get("category", "unknown")
    amount = item["json"].get("amount", 0)
    by_category[category].append(amount)

# Calculate stats per category
result = []
for category, amounts in by_category.items():
    result.append({
        "json": {
            "category": category,
            "count": len(amounts),
            "total": sum(amounts),
            "average": mean(amounts) if amounts else 0,
            "max": max(amounts) if amounts else 0,
            "min": min(amounts) if amounts else 0
        }
    })

return result
```

### Base64 Encoding/Decoding

```python
import base64

items = _input.all()
result = []

for item in items:
    data = item["json"].get("content", "")
    
    # Encode
    encoded = base64.b64encode(data.encode()).decode()
    
    # Decode (if received encoded)
    # decoded = base64.b64decode(item["json"]["encoded"]).decode()
    
    result.append({
        "json": {
            "original": data,
            "encoded": encoded,
            "length": len(data)
        }
    })

return result
```

### Hashing

```python
import hashlib

items = _input.all()
result = []

for item in items:
    email = item["json"].get("email", "")
    
    # Create MD5 hash (for Gravatar, etc.)
    email_hash = hashlib.md5(email.lower().encode()).hexdigest()
    
    # Create SHA256 hash
    sha256 = hashlib.sha256(email.encode()).hexdigest()
    
    result.append({
        "json": {
            **item["json"],
            "email_hash_md5": email_hash,
            "email_hash_sha256": sha256
        }
    })

return result
```

---

## Error Handling

```python
try:
    items = _input.all()
    
    if not items:
        return []
    
    result = []
    for item in items:
        # Process item
        processed = transform(item["json"])
        result.append({"json": processed})
    
    return result
    
except Exception as e:
    return [{
        "json": {
            "error": str(e),
            "error_type": type(e).__name__,
            "success": False
        }
    }]
```

---

## Comparison with JavaScript Equivalents

| Python | JavaScript | When to Use Python |
|--------|-----------|-------------------|
| `_input.all()` | `$input.all()` | Personal preference |
| `_input.first()` | `$input.first()` | Personal preference |
| `_json["field"]` | `$json.field` | Never (JS is easier) |
| `datetime` | `DateTime` | Python preferred |
| `re.findall()` | `.match()` | Python re is powerful |
| `hashlib` | No equivalent | Python required |
| `requests` | `$helpers.httpRequest()` | Use JavaScript! (no requests) |
| `pandas` | No equivalent | Use JavaScript! (no pandas) |

---

## Best Practices

### ✅ Do

- Use Python when it genuinely makes the task easier
- Use standard library modules (json, datetime, re, etc.)
- Access webhook data via `_json["body"]`
- Return list of dicts with "json" key
- Add error handling with try-except

### ❌ Don't

- Import external packages (they don't work!)
- Use Python for HTTP requests (use $helpers in JS instead)
- Use Python for simple transformations (JavaScript is faster)
- Mix Python and n8n expression syntax `{{ }}`

---

## Summary

**Consider JavaScript first** - Use Python only when:
- You need specific Python standard library (hashlib, re, datetime)
- You're significantly more comfortable with Python
- You're doing Python-specific data transformations

**Key Differences from JavaScript**:
- Access: `_input.all()` (not `$input.all()`)
- Return: `[{"json": {...}}]` (not `[{json: {...}}]`)
- NO external packages (requests, pandas, numpy)
- Dict access: `item["json"]["field"]` (not `item.json.field`)
- Webhook: `_json["body"]["field"]` (same rule: .body!)

---

**Related Skills**:
- n8n Code JavaScript - When to use JavaScript instead
- n8n Expression Syntax - Expression syntax vs code node
- n8n Workflow Patterns - Code nodes in workflow architecture
