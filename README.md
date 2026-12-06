# K3s MCP Server & FastAPI MySQL Stack

Deploy a self-hosted **MCP (Model Context Protocol) Server** and **FastAPI** service backed by **MySQL** on a **K3s** cluster, secured with **SOPS + age** secret encryption in Git, **K3s secrets encryption at rest**, a local container registry, and **Cloudflare Tunnel** exposure for Claude AI.

---

## Prerequisites

* **Linux / Ubuntu Server** with **K3s** (`kubectl` configured)
* **Docker** (`sudo apt update && sudo apt install -y docker.io`)
* **`git`**, **`curl`**, and **`cloudflared`**
* **`sops`** (`v3.13.3` or later) and **`age`**
* **`sqlite3`** *(optional — for verifying encrypted secrets in K3s `state.db`)*

---

## Architecture & Deployment Order

Follow this deployment order so encryption, namespaces, configuration, and container images are ready before workloads start:

1. **Enable K3s secrets encryption at rest** (`/etc/rancher/k3s/config.yaml` + key rotation).
2. **Encrypt & apply secrets (`SOPS + age`)**, then **deploy the Namespace and ConfigMap first** (`mcp-project-ns.yaml`, `configmap.yaml`).
3. **Set up the local K3s registry (`registry.yaml`)**, manually clone `pyApiForMysqlQuery` & `mcpServer`, and build/push their Docker images.
4. **Apply all remaining Kubernetes YAML manifests together** (`mysql-pvc.yaml`, `mysql-service.yaml`, `mysql.yaml`, `fastApi.yaml`, `mcp-server.yaml`).
5. **Start Cloudflare Tunnel (`cloudflared`)** and **test with Claude AI**.

---

## Step 1: Enable K3s Secrets Encryption at Rest

Enable at-rest encryption in K3s so `Secret` objects stored in `/var/lib/rancher/k3s/server/db/state.db` are encrypted:

```bash
sudo mkdir -p /etc/rancher/k3s
sudo tee /etc/rancher/k3s/config.yaml <<'EOF'
secrets-encryption: true
EOF

sudo systemctl restart k3s
sudo k3s secrets-encrypt rotate-keys
sudo k3s secrets-encrypt status
```

**Verify:** Confirm `Encryption Status: Enabled` and `Current Rotation Stage: reencrypt_finished`. *(Optional)* Inspect raw entries in `state.db` with `sqlite3`:

```bash
sudo sqlite3 /var/lib/rancher/k3s/server/db/state.db \
  "SELECT name, HEX(SUBSTR(value, 1, 32)) FROM kine WHERE name LIKE '/registry/secrets/k3s-mcp-lab/%';"
```

---

## Step 2: Encrypt Secrets & Deploy Namespace + ConfigMap First

### 2.1 Install `age` and `sops` & Generate Keypair

```bash
sudo apt update && sudo apt install -y age

SOPS_VERSION="v3.13.3"
curl -LO "[https://github.com/getsops/sops/releases/download/$](https://github.com/getsops/sops/releases/download/$){SOPS_VERSION}/sops-${SOPS_VERSION}.linux.amd64"
sudo install -m 755 "sops-${SOPS_VERSION}.linux.amd64" /usr/local/bin/sops
rm -f "sops-${SOPS_VERSION}.linux.amd64"

mkdir -p ~/.config/sops/age
age-keygen -o ~/.config/sops/age/keys.txt
chmod 600 ~/.config/sops/age/keys.txt
```

Copy the printed `age1...` public key and create `.sops.yaml` in the repository root:

```bash
cat <<'EOF' > .sops.yaml
creation_rules:
  - path_regex: secrets/.*\.enc\.yaml$
    age: <YOUR_AGE_PUBLIC_KEY>
    encrypted_regex: '^(data|stringData)$'
EOF
```

### 2.2 Set Your Own MySQL Root Password & Encrypt Secrets

Create `secrets/secrets.enc.yaml` with your own credentials and encrypt it in place:

```bash
mkdir -p secrets
cat <<'EOF' > secrets/secrets.enc.yaml
apiVersion: v1
kind: Secret
metadata:
  name: stack-secrets
  namespace: k3s-mcp-lab
type: Opaque
stringData:
  MYSQL_ROOT_PASSWORD: "your-strong-mysql-root-password"
  MYSQL_DATABASE: "git_reporting"
  GIT_TOKEN: "your-git-token"
  CLOUDFLARED_TOKEN: "your-cloudflare-tunnel-token"
EOF

sops --encrypt --in-place secrets/secrets.enc.yaml
```

### 2.3 Deploy Namespace, Encrypted Secret, and ConfigMap First

Apply `mcp-project-ns.yaml`, decrypt and apply `secrets/secrets.enc.yaml`, and apply `configmap.yaml`:

```bash
kubectl apply -f mcp-project-ns.yaml
sops --decrypt secrets/secrets.enc.yaml | kubectl apply -n k3s-mcp-lab -f -
kubectl apply -f configmap.yaml
```

**Verify:** Run `kubectl get secret,configmap -n k3s-mcp-lab` and confirm your Secret and ConfigMap exist.

---

## Step 3: Set Up Local Registry & Build App Images(mcpServer and FastAPI images will store in this registry)

### 3.1 Deploy Local Registry & Configure K3s

Apply `registry.yaml` and configure K3s `containerd` to allow HTTP pulls from `localhost:30500`:

```bash
kubectl apply -f registry.yaml
```
# below instruction will direct k3s cluster to take images from new registry
```bash
sudo tee /etc/rancher/k3s/registries.yaml <<'EOF'
mirrors:
  "localhost:30500":
    endpoint:
      - "http://localhost:30500"
EOF

sudo systemctl restart k3s
```

### 3.2 Manually Clone Repositories, Build, and Push Images

```bash
git clone [https://github.com/kaveegayan/pyApiForMysqlQuery.git](https://github.com/kaveegayan/pyApiForMysqlQuery.git)
git clone [https://github.com/kaveegayan/mcpServer.git](https://github.com/kaveegayan/mcpServer.git)

docker build -t localhost:30500/fastapi-api:0.1 ./pyApiForMysqlQuery
docker push localhost:30500/fastapi-api:0.1

docker build -t localhost:30500/mcp-server:0.1 ./mcpServer
docker push localhost:30500/mcp-server:0.1
```

**Verify:** Run `curl -s http://localhost:30500/v2/_catalog` and confirm both `fastapi-api` and `mcp-server` are listed.

---

## Step 4: Apply All Remaining Kubernetes Manifests

Deploy storage, MySQL, FastAPI, and the MCP Server in one batch:

```bash
kubectl apply -f mysql.yaml \
  -f fastApi.yaml \
  -f mcp-server.yaml
```

**Verify:** Check that all Pods are `Running` and test FastAPI and the MCP endpoint inside the cluster with `curl`:

```bash
kubectl get pods,svc,pvc -n k3s-mcp-lab

# Test FastAPI
kubectl run curl-test --rm -it --image=curlimages/curl -n k3s-mcp-lab -- \
  curl -i -s http://fastapi-service:8000/users/1

# Test MCP Server
kubectl run curl-test --rm -it --image=curlimages/curl -n k3s-mcp-lab -- \
  curl -i http://mcp-service:8001/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
```

---

## Step 5: Start Cloudflare Tunnel & Test with Claude AI

### 5.1 Install & Start `cloudflared`

```bash
curl -L -o cloudflared.deb [https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb](https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb)
sudo dpkg -i cloudflared.deb && rm -f cloudflared.deb

cloudflared tunnel --url http://localhost:30001
```

**Verify:** Wait for `"Registered tunnel connection"` in the output and copy the generated `https://<random-subdomain>.trycloudflare.com` URL.

### 5.2 Connect & Test in Claude AI

1. Open **Claude AI** and go to **Settings → Connectors → Add custom connector**.
2. Enter your tunnel URL with `/mcp` appended:
   ```text
   https://<random-subdomain>[.trycloudflare.com/mcp](https://.trycloudflare.com/mcp)
   ```
3. Start a new chat and test your tool:
   > *"Use the users-api tool to get user 1."*

**Verify:** Claude calls your MCP tool, queries FastAPI → MySQL on K3s, and returns the user record.

---

## Troubleshooting

* **`init.sql` did not create tables:** MySQL runs `/docker-entrypoint-initdb.d/init.sql` only when initializing an empty PVC on first boot. Delete the deployment and PVC (`kubectl delete -f mysql.yaml`) before re-applying if you need a fresh initialization.
* **`ImagePullBackOff` on `localhost:30500`:** Confirm `/etc/rancher/k3s/registries.yaml` exists and run `sudo systemctl restart k3s`.
