
# Model Catalog Editot

## System Overview

A complete solution for managing machine learning model metadata with:
- **Redis-backed storage** for high-performance access
- **Flask web interface** for user-friendly management
- **CLI tools** for automated operations

![System Architecture](https://i.imgur.com/fake-architecture.png) *(placeholder for actual diagram)*

## Core Components

### 1. Redis Utilities (`redis_utils.py`)
- Atomic catalog operations
- Backup/restore functionality
- Bulk import capabilities
- CLI interface for scripting

### 2. Flask Web Application
- Responsive web interface
- Secure configuration management
- Full CRUD operations
- Advanced search capabilities

### 3. HTML Frontend
- 8 template pages + base layout
- Bootstrap-powered responsive design
- Intuitive navigation workflow

## Feature Matrix

| Feature | CLI | Web UI | API |
|---------|-----|--------|-----|
| Add Model | ✅ | ✅ | ❌ |
| Edit Model | ✅ | ✅ | ❌ |
| Search Models | ❌ | ✅ | ❌ |
| Bulk Import | ✅ | ✅ | ❌ |
| Export Catalog | ✅ | ✅ | ❌ |
| Backup/Restore | ✅ | ✅ | ❌ |
| Connection Config | ✅ | ✅ | ❌ |

## Workflow Diagram

```mermaid
graph TD
    A[User] -->|Web Browser| B(Flask App)
    B --> C{Action Type}
    C -->|CRUD| D[Redis Utilities]
    C -->|Config| E[Settings File]
    D --> F[(Redis DB)]
    A -->|CLI| G[redis_utils.py]
    G --> D
```

## Getting Started

### Prerequisites
- Python 3.8+
- Redis server
- Required packages:
  ```bash
  pip install flask redis python-dotenv
  ```

### Installation
1. Clone repository
2. Configure Redis connection:
   ```python
   # In config.json
   {
     "host": "localhost",
     "port": 6379,
     "ssl": true,
     "password" : ""
   }
   ```
3. Launch application:
   ```bash
   python app.py  # Web interface
   python redis_utils.py --help  # CLI options
   ```

## Usage Examples

**Web Interface:**
1. Access `http://localhost:5000`
2. Navigate using top menu
3. Manage models through intuitive UI

**CLI Operations:**
```bash
# Add new model
python redis_utils.py add_model --id model_123 --info '{"status":"pending"}'

# Export catalog
python redis_utils.py backup_to_file --path backup.json
```

## Maintenance

### Backup Strategy
- Daily automated backups (recommended)
- Manual backups before major changes
- Store backups in version control

### Monitoring
- Redis memory usage
- Connection health checks
- Error log review

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Connection refused | Verify Redis is running and credentials |
| Invalid model data | Check JSON formatting in imports |
| Missing templates | Ensure all HTML files are in templates/ |

## Roadmap
- [ ] Add user authentication
- [ ] Implement API endpoints
- [ ] Add audit logging
- [ ] Develop advanced search filters
