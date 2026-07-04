## Step 3: Scan Project & Cleanup

### 1. Generate token

Di UI SonarQube: avatar kanan atas → **My Account** → **Security** → **Generate Tokens** → beri nama `k8s-lab-token` → **Generate**. Copy token-nya.

```
export SONAR_TOKEN=PASTE_TOKEN_DISINI{{exec}}
```

### 2. Siapkan sample project

```
mkdir -p ~/sample-project && cd ~/sample-project{{exec}}
```

```
cat > app.py << 'EOF'
import subprocess

PASSWORD = "admin123"  # hardcoded credential


def run_command(cmd):
    result = subprocess.run(cmd, shell=True, capture_output=True)
    return result.stdout


def divide(a, b):
    return a / b


def unused_function():
    x = 1
    y = 2
    z = x + y
EOF{{exec}}
```

```
cat > sonar-project.properties << 'EOF'
sonar.projectKey=sample-project-k8s
sonar.projectName=Sample Project K8s
sonar.sources=.
sonar.host.url=http://localhost:30900
sonar.sourceEncoding=UTF-8
EOF{{exec}}
```

### 3. Jalankan scan dari dalam cluster (Kubernetes Job)

Karena SonarQube di-expose lewat NodePort di node yang sama, kita bisa scan langsung dari terminal host memakai scanner container:

```
docker run --rm \
  --network=host \
  -e SONAR_HOST_URL="http://localhost:30900" \
  -e SONAR_TOKEN="$SONAR_TOKEN" \
  -v "$(pwd):/usr/src" \
  sonarsource/sonar-scanner-cli{{exec}}
```

> Kalau di environment kamu tidak ada Docker di host (murni kubectl-only), scan bisa dijalankan sebagai `kubectl run` Job yang mount source code via ConfigMap/PVC — tapi untuk lab ini cara di atas paling cepat.

### 4. Cek hasil scan

Buka tab **SonarQube** → project **Sample Project K8s** → lihat Bugs, Vulnerabilities, Code Smells, dan status Quality Gate.

### 5. Cleanup

```
kubectl delete namespace sonarqube{{exec}}
```

Ini akan menghapus semua resource (Deployment, Service, PVC) sekaligus.

Selesai! Lanjut ke halaman finish untuk ringkasan perbandingan dengan versi Docker Compose.
