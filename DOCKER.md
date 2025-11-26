# 🐳 Docker Deployment Guide

This guide explains how to run the AI Career Coach application using Docker and Docker Compose.

## 📋 Prerequisites

- **Docker Desktop** installed ([Download here](https://www.docker.com/products/docker-desktop/))
- **Docker Compose** (included with Docker Desktop)
- At least 8GB of available RAM (4GB for Ollama + 4GB for the app)
- 5GB of available disk space (3GB for Ollama model + 2GB for app)

## 🚀 Quick Start

### 1. Build and Run with Docker Compose

```powershell
# Navigate to project directory
cd "C:\Users\demey\Documents\2025-2026\Gen AI\Gen_AI_Career_coach"

# Build and start all services (this will take 5-10 minutes on first run)
docker compose up -d

# Watch the logs to see progress
docker compose logs -f
```

**What happens:**
1. ✅ Ollama service starts
2. ✅ Mistral model downloads (~4GB)
3. ✅ AI Career Coach app starts
4. ✅ Application ready at http://localhost:7860

### 2. Access the Application

Open your browser and navigate to:
```
http://localhost:7860
```

### 3. Stop the Application

```powershell
# Stop containers (keeps data)
docker compose down

# Stop and remove all data (WARNING: deletes Ollama model and ChromaDB)
docker compose down -v
```

## 🛠️ Docker Commands

### Build Only

```powershell
# Build the image
docker compose build

# Build with no cache (fresh build)
docker compose build --no-cache
```

### Run Commands

```powershell
# Start in foreground (see logs)
docker compose up

# Start in background
docker compose up -d

# Start specific service
docker compose up -d ollama
docker compose up -d ai-career-coach
```

### View Logs

```powershell
# View all logs
docker compose logs

# Follow logs in real-time
docker compose logs -f

# View logs for specific service
docker compose logs -f ai-career-coach
docker compose logs -f ollama

# View last 100 lines
docker compose logs --tail=100
```

### Container Management

```powershell
# List running containers
docker compose ps

# Restart services
docker compose restart

# Stop services
docker compose stop

# Remove stopped containers
docker compose rm

# Check health status
docker compose ps
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root to customize settings:

```env
# Application settings
GRADIO_SERVER_PORT=7860
PYTHONUNBUFFERED=1

# Ollama settings
OLLAMA_HOST=http://ollama:11434
```

### Change Ollama Model

Edit `docker-compose.yml` to use a different model:

```yaml
ollama-init:
  command:
    - -c
    - |
      echo "Pulling llama3.1 model..."
      ollama pull llama3.1
      echo "Model ready!"
```

Then update `Backend/utils/bullet_extractor.py`:

```python
response = ollama.generate(
    model="llama3.1",  # Change from "mistral"
    prompt=prompt
)
```

### Port Mapping

To change the exposed port, edit `docker-compose.yml`:

```yaml
services:
  ai-career-coach:
    ports:
      - "8080:7860"  # Change 8080 to your preferred port
```

### Volume Mounts

The following directories are persisted:
- `ollama-data` - Ollama models and cache (~4GB)
- `./Data/chromadb` - Vector database (ChromaDB)
- `./temp` - Temporary files and outputs
- `./Data` - Resume PDFs and job descriptions (read-only)

## 🐋 Manual Docker Commands (Without Compose)

If you prefer not to use Docker Compose:

### 1. Create Network

```powershell
docker network create career-coach-network
```

### 2. Start Ollama

```powershell
docker run -d `
  --name ollama-service `
  --network career-coach-network `
  -p 11434:11434 `
  -v ollama-data:/root/.ollama `
  ollama/ollama:latest

# Pull the model
docker exec -it ollama-service ollama pull mistral
```

### 3. Build and Run App

```powershell
# Build
docker build -t ai-career-coach .

# Run
docker run -d `
  --name ai-career-coach `
  --network career-coach-network `
  -p 7860:7860 `
  -e OLLAMA_HOST=http://ollama-service:11434 `
  -v "${PWD}/Data/chromadb:/app/Data/chromadb" `
  -v "${PWD}/temp:/app/temp" `
  -v "${PWD}/Data:/app/Data:ro" `
  ai-career-coach
```

### 4. Stop and Clean Up

```powershell
docker stop ai-career-coach ollama-service
docker rm ai-career-coach ollama-service
docker network rm career-coach-network
```

## 📊 Health Checks

The application includes health checks. View status:

```powershell
# Check all containers
docker compose ps

# Check specific container health
docker inspect --format='{{.State.Health.Status}}' ai-career-coach
docker inspect --format='{{.State.Health.Status}}' ollama-service

# View health check logs
docker inspect ai-career-coach | findstr Health
```

## 🔍 Troubleshooting

### Container Won't Start

```powershell
# Check logs for all services
docker compose logs

# Check specific service
docker compose logs ai-career-coach
docker compose logs ollama

# Check if port is already in use
netstat -ano | findstr :7860
netstat -ano | findstr :11434
```

### Ollama Model Not Found

```powershell
# Manually pull the model
docker compose exec ollama ollama pull mistral

# Verify model is available
docker compose exec ollama ollama list

# Restart the app
docker compose restart ai-career-coach
```

### Ollama Connection Failed

```powershell
# Check if Ollama is running
docker compose ps ollama

# Test connection from app container
docker compose exec ai-career-coach curl http://ollama:11434

# Check network connectivity
docker network inspect career-coach-network
```

### Out of Memory

Increase Docker Desktop memory allocation:
1. Open Docker Desktop
2. Settings → Resources → Memory
3. Increase to at least 8GB (recommended 12GB)
4. Click "Apply & Restart"

### ChromaDB Not Working

```powershell
# Remove the volume and restart
docker compose down
Remove-Item "Data\chromadb" -Recurse -Force
docker compose up -d

# Initialize ChromaDB manually
docker compose exec ai-career-coach python Rag/chroma_setup.py
```

### Slow Startup

First run takes 5-10 minutes to download Ollama model:

```powershell
# Monitor download progress
docker compose logs -f ollama-init

# Check Ollama service status
docker compose ps ollama
```

### Rebuild from Scratch

```powershell
# Remove everything and rebuild
docker compose down -v
docker compose build --no-cache
docker compose up -d

# Watch the startup process
docker compose logs -f
```

## 🚀 Production Deployment

### Optimize for Production

1. **Pre-pull Ollama model** to reduce startup time
2. **Use volume backups** for ChromaDB data
3. **Set resource limits** to prevent memory issues
4. **Enable GPU** if available for faster Ollama inference

### Resource Limits

Add to `docker-compose.yml`:

```yaml
services:
  ai-career-coach:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
        reservations:
          cpus: '1'
          memory: 2G
  
  ollama:
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 8G
        reservations:
          cpus: '2'
          memory: 4G
```

### GPU Support (for Ollama)

Uncomment the GPU section in `docker-compose.yml`:

```yaml
ollama:
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```

Requires NVIDIA GPU and [nvidia-docker](https://github.com/NVIDIA/nvidia-docker) installed.

## 📦 Image Management

### Tag and Push to Registry

```powershell
# Tag the image
docker tag ai-career-coach your-registry/ai-career-coach:latest

# Push to registry
docker push your-registry/ai-career-coach:latest
```

### Clean Up

```powershell
# Remove unused images
docker image prune -a

# Remove unused volumes
docker volume prune

# Complete cleanup (WARNING: removes everything)
docker system prune -a --volumes
```

## 🔐 Security Best Practices

1. **Don't expose unnecessary ports** - Only expose 7860 publicly
2. **Use secrets** for sensitive data
3. **Regular updates**:
   ```powershell
   docker compose pull
   docker compose up -d
   ```
4. **Scan for vulnerabilities**:
   ```powershell
   docker scan ai-career-coach
   ```

## 🌐 Accessing from Other Devices

To access from other devices on your network:

1. Find your local IP address:
   ```powershell
   ipconfig
   ```

2. Access from other devices:
   ```
   http://<YOUR-IP>:7860
   ```

3. Update Windows Firewall to allow port 7860:
   ```powershell
   New-NetFirewallRule -DisplayName "AI Career Coach" -Direction Inbound -LocalPort 7860 -Protocol TCP -Action Allow
   ```

## 📝 Verify Installation

After starting the containers, verify everything is working:

```powershell
# Check all services are running
docker compose ps

# Test Ollama
docker compose exec ollama ollama list

# Test app health
curl http://localhost:7860

# Check logs for errors
docker compose logs --tail=50
```

Expected output:
```
NAME                STATE     HEALTH         PORTS
ollama-service      running   healthy        0.0.0.0:11434->11434/tcp
ai-career-coach     running   healthy        0.0.0.0:7860->7860/tcp
ollama-init         exited(0)
```

## ⏱️ Startup Times

| Service | First Run | Subsequent Runs |
|---------|-----------|-----------------|
| Ollama | 3-5 min | 10-20 sec |
| Mistral Model Download | 5-8 min | N/A (cached) |
| AI Career Coach | 30-60 sec | 15-30 sec |
| **Total** | **8-15 min** | **30-60 sec** |

## ✅ Verification Checklist

After deployment, verify:

- [ ] All containers running: `docker compose ps`
- [ ] Ollama healthy: `docker compose exec ollama ollama list`
- [ ] Mistral model downloaded: Should see "mistral" in list
- [ ] Application accessible at http://localhost:7860
- [ ] Can upload PDF files
- [ ] ChromaDB data persists after restart: `docker compose restart`
- [ ] Logs show no errors: `docker compose logs`

## 🆘 Getting Help

### View Service Status

```powershell
# Detailed status
docker compose ps

# Inspect specific container
docker inspect ai-career-coach

# Network debugging
docker network inspect career-coach-network
```

### Common Error Messages

| Error | Solution |
|-------|----------|
| "connection refused" | Check Ollama is running: `docker compose ps ollama` |
| "model not found" | Run: `docker compose exec ollama ollama pull mistral` |
| "port already in use" | Change port in docker-compose.yml |
| "out of memory" | Increase Docker Desktop memory to 8GB+ |

## 📚 Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Ollama Documentation](https://github.com/ollama/ollama)
- [Gradio Docker Guide](https://www.gradio.app/guides/sharing-your-app#docker)
- [ChromaDB Documentation](https://docs.trychroma.com/)

---

**Need Help?** Check the logs with `docker compose logs -f` or create an issue in the repository.

**Pro Tip:** The first startup is slow due to model download. Subsequent starts are much faster!
