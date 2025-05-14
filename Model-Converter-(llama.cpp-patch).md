
# Llama.cpp Build Automation (`build_llama.py`)

## Overview
Automates the end-to-end process of building patched versions of llama.cpp with custom optimizations and deployment.

```bash
python build_llama.py [--clean] [--no-patch]
```

## Build Pipeline
```mermaid
graph LR
    A[Clean Repo] --> B[Apply Patches]
    B --> C[CMake Configure]
    C --> D[Make Build]
    D --> E[Copy Binaries]
    E --> F[Verify Build]
```

## Key Features
- **Patch Management**: Supports multiple patch application strategies
- **Build Optimization**: Configures for OpenBLAS and hardware acceleration
- **Atomic Operations**: Ensures clean builds every time
- **Binary Deployment**: Automatic copying to target directories

## Core Components

### 1. Path Configuration
```python
LLAMA_DIR = "llama.cpp"
BUILD_DIR = "llama.cpp/build"
BIN_DIR = "bin"
PATCHES = ["patches/custom_opt.patch"]
```

### 2. Command Definitions
| Command | Purpose |
|---------|---------|
| `CMAKE_CMD` | Configures with OpenBLAS support |
| `MAKE_CMD` | Parallel build with optimized flags |
| `COPY_CMD` | Deploy binaries to target location |

### 3. Critical Functions

#### `run_command()`
```python
def run_command(cmd: str, cwd: str = None) -> bool:
    """Executes shell command with full error handling"""
    try:
        subprocess.run(cmd, shell=True, check=True, cwd=cwd)
        return True
    except subprocess.CalledProcessError as e:
        logger.error(f"Command failed: {e.cmd}")
        return False
```

#### `apply_patch()`
```python
def apply_patch(patch_file: str) -> bool:
    """Attempts multiple patch strategies:
    1. System patch
    2. git apply
    3. 3-way merge
    """
```

#### `build_and_copy()`
```python
def build_and_copy(clean: bool = True) -> bool:
    """Orchestrates full build pipeline:
    1. Repository preparation
    2. Patch application
    3. CMake configuration
    4. Compilation
    5. Binary deployment
    """
```

## Build Options

| Flag | Description |
|------|-------------|
| `--clean` | Force clean rebuild (default: True) |
| `--no-patch` | Skip patch application |
| `--jobs N` | Set parallel make jobs |

## Error Recovery

| Error | Automatic Resolution |
|-------|----------------------|
| Patch failure | Attempts 3 fallback methods |
| Build failure | Cleans and retries once |
| CMake error | Verifies dependency installation |

## Dependencies

```requirements
cmake>=3.10
make>=4.0
patch>=2.7
git>=2.20
```

## Typical Workflow

1. **Preparation**:
   ```bash
   git clone https://github.com/ggerganov/llama.cpp
   ```

2. **Build**:
   ```bash
   python build_llama.py --jobs 8
   ```

3. **Verify**:
   ```bash
   ./bin/main -h
   ```

## Patch Management

### Creating Patches
```bash
git diff > patches/my_feature.patch
```

### Patch Validation
```python
# Checks patch compatibility before application
verify_patch(patch_file)
```

## Performance Tips

1. **Cache Builds**: Disable `--clean` for iterative development
2. **Parallelize**: Set `--jobs` to CPU core count
3. **Prebuilt Dependencies**: Install OpenBLAS system packages

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "CMake not found" | Install build-essential package |
| Patch rejects | Update base llama.cpp version |
| OpenBLAS errors | Set `-DLLAMA_BLAS=OFF` |
| CUDA failures | Verify nvcc version |

## Integration
- Called by `model_converter.py` for end-to-end pipelines
- Compatible with CI/CD systems
- Outputs versioned binaries for reproducibility
