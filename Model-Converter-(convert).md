
# Model Converter System (`model_converter.py`)

## Overview
The Model Converter is the central orchestration system for automating the end-to-end conversion pipeline of machine learning models from Hugging Face Hub into GGUF format. It integrates with Redis for catalog management and handles all stages from discovery to deployment.

![Conversion Pipeline](https://i.imgur.com/fake-pipeline.png) *(conversion workflow diagram placeholder)*

## Core Architecture

### ModelConverter Class
```python
class ModelConverter:
    def __init__(self, hf_token=None, redis_host='localhost', ...):
        # Initializes authentication, disk thresholds, and operational parameters
```

### Key Functionality Areas
1. **Authentication & Initialization**
   - Hugging Face Hub credentials
   - Redis connection setup
   - Operational thresholds (disk space, model size limits)

2. **Resource Management**
   - Disk space estimation and cleanup
   - Cache management
   - Parallel processing controls

3. **Catalog Integration**
   - Redis CRUD operations
   - Metadata synchronization
   - Status tracking (converted/pending/failed)

4. **Conversion Pipeline**
   - Model download
   - Format conversion
   - Quantization
   - Hub upload

## Key Methods

### Disk Management
| Method | Description |
|--------|-------------|
| `calculate_required_space()` | Estimates space needed for conversion |
| `aggressive_cache_cleanup()` | Frees disk space by removing cache files |
| `check_disk_space()` | Verifies sufficient space before conversion |

### Model Processing
| Method | Description |
|--------|-------------|
| `convert_model()` | Main conversion orchestrator |
| `run_script()` | Executes external scripts with real-time output |
| `estimate_parameters()` | Calculates model size from config |

### Catalog Operations
| Method | Description |
|--------|-------------|
| `update_catalog()` | Syncs model metadata to Redis |
| `get_unconverted_models()` | Filters models needing processing |
| `mark_model_status()` | Updates conversion state |

## Conversion Pipeline
```mermaid
sequenceDiagram
    participant M as ModelConverter
    participant R as Redis
    participant H as HuggingFace
    
    M->>R: Get unconverted models
    R-->>M: Model list
    loop For each model
        M->>M: Check disk space
        M->>H: Download model
        M->>M: Convert to GGUF
        M->>H: Upload quantized files
        M->>R: Update catalog status
    end
```

## Configuration
Environment variables required:
```ini
HF_TOKEN=your_huggingface_token
REDIS_HOST=redis-server
REDIS_PORT=6379
MIN_DISK_GB=200
MAX_PARAMS=100B
```

## Error Handling
The system implements:
- Retry mechanisms for failed conversions
- Automatic cache clearing when space is low
- Status tracking for troubleshooting
- Exclusion lists for problematic models

## Usage Examples

### Command Line
```bash
python model_converter.py --daemon  # Run as continuous service
python model_converter.py --single model_name  # Process specific model
```

### Integration
```python
converter = ModelConverter()
converter.convert_model("meta-llama/Llama-2-7b")
```

## Monitoring
Key metrics to track:
- `models_processed`: Count of successful conversions
- `disk_usage`: Available space during operations
- `conversion_time`: Performance metrics per model
- `failure_rate`: Error statistics

## Maintenance

### Recommended Practices
- Regularly review Redis catalog for stale entries
- Monitor disk space on conversion nodes
- Update exclusion lists as needed
- Rotate logs for long-running daemons

## Troubleshooting

| Symptom | Solution |
|---------|----------|
| Stuck conversions | Check `tmp/` directory for locks |
| Redis connection failures | Verify credentials and network ACLs |
| Hugging Face timeouts | Implement retry logic in calling code |
| Disk space errors | Increase cleanup aggressiveness |

## Related Components
- `download_convert.py`: Handles model downloads
- `make_files.py`: Manages quantization
- `upload-files.py`: Handles Hub uploads
- `redis_utils.py`: Catalog management

---

> **Note**: For production deployments, consider implementing:
> - Health checks
> - Alerting on failures
> - Conversion prioritization logic
> - Cluster support for parallel processing
