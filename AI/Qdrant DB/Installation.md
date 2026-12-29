# Using Docker

## Install Docker Desktop

1. Open the official Docker Desktop website:
   https://www.docker.com/products/docker-desktop/
2. Download Docker Desktop for Windows.
3. Run the installer.

**Check Docker from PowerShell:**

```powershell
docker --version
docker info
```


## Download the Qdrant image

Open PowerShell or the VS Code terminal:

```powershell
docker pull qdrant/qdrant
```

This downloads the official Qdrant image. It does not start Qdrant yet.

## Create a persistent Docker volume

A Docker volume keeps Qdrant data separate from the container lifecycle.

```powershell
docker volume create qdrant_storage
```

## Start the Qdrant container

```powershell
docker run -d `
  --name qdrant `
  -p 6333:6333 `
  -p 6334:6334 `
  -v qdrant_storage:/qdrant/storage `
  qdrant/qdrant
```

PowerShell uses the backtick (`` ` ``) for line continuation. Alternatively, run the command on one line:

```powershell
docker run -d --name qdrant -p 6333:6333 -p 6334:6334 -v qdrant_storage:/qdrant/storage qdrant/qdrant
```

## What the options mean:

| Option | Meaning |
|---|---|
| `-d` | Run in the background |
| `--name qdrant` | Give the container a name |
| `-p 6333:6333` | Map host HTTP port to container HTTP port |
| `-p 6334:6334` | Map host gRPC port to container gRPC port |
| `-v qdrant_storage:/qdrant/storage` | Persist Qdrant data in a Docker-managed volume |
| `qdrant/qdrant` | Official Qdrant image |

## Verify that Qdrant is running

```powershell
docker ps
```

You should see a container named `qdrant`.

Check its logs:

```powershell
docker logs qdrant
```

Open these URLs in your browser:

- REST API: http://localhost:6333
- Dashboard: http://localhost:6333/dashboard

You can also test the API from PowerShell:

```powershell
Invoke-RestMethod http://localhost:6333
```

## Stop, start, and remove the container

Stop Qdrant:

```powershell
docker stop qdrant
```

Start it again:

```powershell
docker start qdrant
```

Restart it:

```powershell
docker restart qdrant
```

Remove the container:

```powershell
docker rm -f qdrant
```

**Data warning:** Removing the container does not remove the named volume. Your data remains in `qdrant_storage` unless you explicitly remove the volume.

Remove the volume only if you intentionally want to delete the stored Qdrant data:

```powershell
docker volume rm qdrant_storage
```

---


# Without Docker (native executable)

## Download the Qdrant executable

1. Open the official Qdrant GitHub releases page:
   https://github.com/qdrant/qdrant/releases
2. Open the latest stable release.
3. Find the asset that matches your operating system and CPU architecture.
4. For a typical 64-bit Windows PC, choose the Windows x86-64 executable/archive if that asset is provided by the release.
5. Extract the download if it is an archive.

## Create a folder for Qdrant

For example:

```text
C:\Qdrant
```

Keep the executable and its data in separate folders:

```text
C:\Qdrant
    qdrant.exe
    storage\
```

The exact executable filename may depend on the release asset. If it has a different name, use that name in the command below.

## Open PowerShell in the Qdrant folder

```powershell
cd C:\Qdrant
```

## Run Qdrant

For a Windows executable named `qdrant.exe`:

```powershell
.\qdrant.exe
```

Qdrant will print startup logs in the terminal. Keep this terminal open while you use Qdrant.

If the executable is not named `qdrant.exe`, run the actual filename you downloaded.

## Verify Qdrant

Open:

```text
http://localhost:6333
```

Dashboard:

```text
http://localhost:6333/dashboard
```

Or run:

```powershell
Invoke-RestMethod http://localhost:6333
```

## Stop Qdrant

Press:

```text
Ctrl + C
```

in the terminal where Qdrant is running.

## Keep data in a known location

Qdrant's storage location is controlled by its configuration. For repeatable local development, configure a persistent storage directory and confirm the active configuration before relying on it.

Do not assume that deleting or moving the executable also moves or deletes the database data. Back up the configured storage directory before upgrades or changes.

> Note: Qdrant's official installation guide documents running a binary and building from source. Check the current GitHub release assets for the exact Windows binary available for your release. If a suitable Windows executable is not published, use Docker/WSL or build from source using the official instructions.

---

# 3. Connect Python to Qdrant

Installing the Qdrant server and installing the Python client are two different things.

- Qdrant server: stores vectors and serves search requests.
- `qdrant-client`: Python library that sends requests to the Qdrant server.

Activate your project's virtual environment, then install the client:

```powershell
pip install qdrant-client
```

Create a file named `test_qdrant.py`:

```python
from qdrant_client import QdrantClient

client = QdrantClient(url="http://localhost:6333")

# Check whether the server is reachable
print(client.get_collections())
```

Run it:

```powershell
python test_qdrant.py
```

If the connection works, Python will print the collection list (it may be empty).

## Create a test collection

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")

collection_name = "rag_documents"

if not client.collection_exists(collection_name):
    client.create_collection(
        collection_name=collection_name,
        vectors_config=models.VectorParams(
            size=768,
            distance=models.Distance.COSINE
        )
    )

print(client.get_collection(collection_name))
```

**Important:** `size=768` is only an example. The vector size must match the output dimension of your embedding model. Check your embedding model's actual output dimension before creating the collection.

For example, if your embedding model returns 768 numbers, use `size=768`. If it returns a different number, use that number instead.

---

# 4. Docker vs Without Docker

| Topic | Docker | Native executable |
|---|---|---|
| Installation | Install Docker Desktop, then pull image | Download compatible Qdrant binary |
| Startup | `docker start qdrant` | Run the executable again |
| Isolation | Runs inside a container | Runs directly on the operating system |
| Data | Use a Docker volume or mounted storage | Use configured local storage |
| Cleanup | Manage container and volume separately | Manage executable and data folders |
| Good for | Repeatable development environments | Simple native testing, where supported |

## Which option should I use?

For a local RAG learning project, Docker is generally the easiest and most repeatable option. It also keeps the Qdrant server separate from your Python application.

Use the native executable if you specifically want to avoid Docker and a compatible binary is available for your operating system.

---

# 5. Common errors and solutions

## Error: Connection refused

Possible causes:

- Qdrant is not running.
- Docker Desktop is not running.
- The container stopped.
- Port `6333` is not published or is being used by another process.

Check Docker:

```powershell
docker ps -a
docker logs qdrant
```

Check whether something is listening on port 6333:

```powershell
netstat -ano | findstr :6333
```

## Error: Container name already in use

A container named `qdrant` already exists.

Start the existing container:

```powershell
docker start qdrant
```

Or remove it and recreate it:

```powershell
docker rm -f qdrant
```

Then run the `docker run` command again.

## Error: Port is already allocated

Another process is already using port `6333`.

Find the process:

```powershell
netstat -ano | findstr :6333
```

You can either stop the process using that port or map a different host port, for example:

```powershell
docker run -d --name qdrant -p 6336:6333 -p 6334:6334 -v qdrant_storage:/qdrant/storage qdrant/qdrant
```

If you use host port `6336`, connect your client to:

```text
http://localhost:6336
```

## Error: Python cannot connect

Confirm that the server is running and that the URL and port are correct:

```python
client = QdrantClient(url="http://localhost:6333")
```

Remember: `pip install qdrant-client` installs the Python client library. It does not start the Qdrant server.

---

# 6. Important security note

A default local Qdrant instance may have no authentication or encryption configured. Do not expose its ports publicly or make it accessible to untrusted networks without configuring appropriate security controls.

Qdrant's Windows/WSL storage guidance also warns about possible filesystem problems with mounted folders. For Docker Desktop on Windows, a Docker-managed named volume is a practical starting point for local development. Keep backups of important data.

---

# 7. Official references

- Qdrant installation guide: https://qdrant.tech/documentation/installation/
- Qdrant local quickstart: https://qdrant.tech/documentation/quickstart/
- Qdrant GitHub releases: https://github.com/qdrant/qdrant/releases
- Docker Desktop for Windows: https://www.docker.com/products/docker-desktop/
- Python Qdrant client: https://github.com/qdrant/qdrant-client

---

## Quick checklist

- [ ] Docker Desktop installed and running (Docker option)
- [ ] Qdrant image downloaded (Docker option)
- [ ] Qdrant container running, or native executable running
- [ ] `http://localhost:6333` opens
- [ ] `http://localhost:6333/dashboard` opens
- [ ] Python `qdrant-client` installed
- [ ] Python can connect to Qdrant
- [ ] Collection created with the correct embedding dimension
