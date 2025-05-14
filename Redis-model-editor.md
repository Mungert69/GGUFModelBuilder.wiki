Here's the formatted Markdown version of your `redis_utils.py` overview for GitHub Wiki:

```markdown
# Redis Model Catalog Utility (`redis_utils.py`)

## Overview
This file provides a comprehensive utility for managing a model catalog stored in a Redis database. It encapsulates all Redis operations related to storing, updating, retrieving, and managing metadata for machine learning models. The file is designed to be both a reusable Python module and a command-line interface (CLI) tool for direct catalog manipulation.

### Key Responsibilities
- Connecting to a Redis instance with configurable parameters
- Managing a catalog of models (stored as JSON objects in a Redis hash)
- Providing atomic operations for model management
- Supporting backup/restore to/from JSON files
- Offering a CLI for common catalog operations

## Key Components

### `RedisModelCatalog` Class
**Purpose**: Central abstraction for all Redis catalog operations.

**Initialization**:
```python
def __init__(self, host='localhost', port=6379, ssl=False, ...)
```
Configures Redis connection with SSL support and connection options.

**Core Methods**:

| Method | Description |
|--------|-------------|
| `load_catalog()` | Loads entire model catalog from Redis |
| `get_model(model_id)` | Retrieves single model's metadata |
| `add_model(model_id, model_info)` | Atomically adds new model if it doesn't exist |
| `update_model_field(...)` | Atomically updates field with optional condition |
| `delete_model(model_id)` | Removes model from catalog |
| `increment_counter(...)` | Atomically increments counter field |
| `backup_to_file(file_path)` | Exports catalog to JSON file |
| `initialize_from_file(file_path)` | Loads catalog data from JSON file |
| `import_models_from_list(...)` | Bulk imports/updates models with defaults |

**Concurrency Handling**:
- Uses Redis pipelines and WATCH/MULTI/EXEC pattern
- Ensures atomicity and safe concurrent updates

**Error Handling**:
- Retries operations on transient Redis errors
- Comprehensive error logging

### Singleton Pattern
```python
model_catalog = None

def init_redis_catalog(host='localhost', port=6379, ...):
    global model_catalog
    model_catalog = RedisModelCatalog(host, port, ...)
```
Manages a global instance of `RedisModelCatalog` for application-wide use.

### Command-Line Interface (CLI)
**Features**:
- `argparse`-based interface for direct catalog operations
- Reads Redis connection params from environment variables (supports `.env`)

**Supported Commands**:
```
add_model        Add new model to catalog
get_model        Retrieve model metadata
load_catalog     List all models
update_model_field  Update specific model field
increment_counter   Increment counter field
backup_to_file   Export catalog to JSON
initialize_from_file  Import catalog from JSON
import_models_from_list  Bulk import models
```

## Design Patterns and Practices

### Atomic Operations
- All catalog modifications use Redis transactions
- Prevents race conditions in concurrent environments

### Data Handling
- Model metadata stored as JSON strings
- Flexible schema evolution supported

### Extensibility
- Class and CLI designed for easy extension
- New operations can be added without breaking changes

### Robustness Features
- Retry logic for transient failures
- Comprehensive error logging
- Input validation for reliability
```

