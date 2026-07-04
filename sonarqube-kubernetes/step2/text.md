## Step 2: Expose & Verifikasi

### 1. Cek resource yang sudah dibuat

```
kubectl get all -n sonarqube{{exec}}
```

Kamu akan lihat: 1 Deployment, 1 Pod, 1 Service (NodePort 30900), dan 1 PVC.

### 2. Cek PVC sudah Bound

```
kubectl get pvc -n sonarqube{{exec}}
```

Status harus `Bound`. Kalau `Pending`, cek StorageClass default cluster:

```
kubectl get storageclass{{exec}}
```

### 3. Akses SonarQube

Buka tab **SonarQube** di dashboard (NodePort 30900). Login default: `admin` / `admin`, lalu kamu akan diminta ganti password.

### 4. Describe pod kalau ada masalah

Kalau pod stuck di `Pending` atau `CrashLoopBackOff`, debug dengan:

```
kubectl describe pod -n sonarqube -l app=sonarqube{{exec}}
```

```
kubectl logs -n sonarqube -l app=sonarqube --previous{{exec}}
```

Masalah paling umum di lab ini:
- **CrashLoop karena vm.max_map_count** → cek initContainer jalan dengan benar (`kubectl logs -n sonarqube -l app=sonarqube -c init-sysctl`)
- **Pending karena resource request kebesaran** → turunkan `resources.requests` di manifest kalau node lab kamu kecil
