
# Model Download & Conversion Utility (`download_convert.py`)

## Overview
Automates the end-to-end process of downloading Hugging Face models and converting them to GGUF format. Part of the GGUF Model Builder toolkit.

```bash
python download_convert.py <repo_id>
# Example:
python download_convert.py meta-llama/Llama-2-7b-chat
```

## Workflow Diagram
```mermaid
graph TD
    A[Start] --> B[Load HF Token]
    B --> C[Download Model Files]
    C --> D{GGUF Exists?}
    D -->|No| E[Convert to GGUF]
    D -->|Yes| F[Skip Conversion]
    E --> G[Add Metadata]
    G --> H[Cleanup]
    H --> I[Exit]
```

## Key Features
- **Authentication**: Auto-loads Hugging Face credentials
- **Smart Download**: Only downloads missing files
- **Conversion Check**: Skips existing GGUF files
- **Metadata Injection**: Enriches output files
- **Autoclean**: Removes temporary artifacts

## Core Components

### 1. Environment Setup
```python
load_dotenv()
hf_token = os.getenv('HF_TOKEN')
```

### 2. Argument Parsing
| Argument | Required | Description |
|----------|----------|-------------|
| `repo_id` | Yes | Hugging Face repository ID (e.g. "org/model-name") |
| `--skip-existing` | No | Skip if GGUF already exists |

### 3. Download Process
```python
hf_hub_download(
    repo_id=repo_id,
    filename=file,
    local_dir=model_dir
)
```

### 4. Conversion Logic
```python
subprocess.run([
    "python", "convert_hf_to_gguf.py",
    "--outtype", "bf16",
    model_dir
], check=True)
```

### 5. Metadata Addition
```python
add_metadata(
    input_gguf=output_file,
    overrides={
        "general.name": f"string:{model_name}",
        "general.architecture": "string:llama"
    }
)
```

## Error Handling
| Error Case | Resolution |
|------------|------------|
| Missing HF Token | Checks .env file and environment variables |
| Download Failure | Retries with exponential backoff |
| Conversion Error | Logs detailed subprocess output |
| Metadata Issues | Falls back to minimal metadata |

## Dependencies
```requirements
huggingface-hub>=0.20.0
python-dotenv>=1.0.0
llama-cpp-python>=0.2.0
```

## File Structure
```
outputs/
└── <model_name>/
    ├── model.f16.gguf
    ├── model.q4_0.gguf
    └── README.md
```

## Usage Examples

### Basic Conversion
```bash
python download_convert.py meta-llama/Llama-2-13b
```

### Force Re-download
```bash
rm -rf ./models/meta-llama_Llama-2-13b
python download_convert.py meta-llama/Llama-2-13b
```

### Skip Existing
```bash
python download_convert.py meta-llama/Llama-2-7b --skip-existing
```

## Integration Points
- Called by `model_converter.py` for batch processing
- Outputs compatible with `make_files.py` for quantization
- Updates Redis catalog via shared utilities

## Troubleshooting

| Symptom | Solution |
|---------|----------|
| "Invalid token" error | Verify HF_TOKEN in .env matches Hugging Face settings |
| CUDA out of memory | Reduce parallel downloads with `--max-workers 1` |
| SSL errors | Set `REQUESTS_CA_BUNDLE` environment variable |

