Step 1: Install Docker Desktop
Download Docker Desktop:
Download Docker Desktop for WindowsInstall it and restart your computer if required.

Open PowerShell and verify:
docker --version


Check whether Docker is running:
docker info


Step 2: Download the Qdrant image
Run:
docker pull qdrant/qdrant


This downloads the official Qdrant image from Docker Hub.
Step 3: Run Qdrant
Run:
docker run -d `
  --name qdrant `
  -p 6333:6333 `
  -p 6334:6334 `
  -v qdrant_storage:/qdrant/storage `
  qdrant/qdrant


Understanding the command:
Command	Purpose
-d	Runs container in background
--name qdrant	Assigns container name
-p 6333:6333	Maps REST API port
-p 6334:6334	Maps gRPC port
-v	Creates persistent storage
qdrant/qdrant	Official Docker image
Important: The named Docker volume qdrant_storage preserves your Qdrant data when the container is stopped or recreated.
Step 4: Verify Qdrant
Check running containers:
docker ps


Open these URLs:
Qdrant REST API

http://localhost:6333Qdrant Dashboard

http://localhost:6333/dashboard
You should see Qdrant's response containing its version information.
Step 5: Useful Docker commands
# Stop Qdrant
docker stop qdrant

# Start Qdrant again
docker start qdrant

# Restart Qdrant
docker restart qdrant

# View logs
docker logs qdrant

# Remove container
docker rm -f qdrant


Removing the container does not automatically remove the named volume.