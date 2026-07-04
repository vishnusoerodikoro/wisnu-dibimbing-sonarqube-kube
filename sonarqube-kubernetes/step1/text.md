## Step 1: Deploy SonarQube ke Kubernetes

Cluster Kubernetes single-node sudah tersedia untuk kamu. Cek dulu node-nya sudah `Ready`:

```
kubectl get nodes{{exec}}
```

### 1. Buat manifest `sonarqube.yaml`

Manifest ini berisi Namespace, PersistentVolumeClaim, Deployment (dengan initContainer untuk set `vm.max_map_count`), dan Service NodePort.

```
cat > sonarqube.yaml << 'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: sonarqube
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: sonarqube-data
  namespace: sonarqube
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sonarqube
  namespace: sonarqube
  labels:
    app: sonarqube
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: sonarqube
  template:
    metadata:
      labels:
        app: sonarqube
    spec:
      initContainers:
        - name: init-sysctl
          image: busybox:1.36
          command:
            - sh
            - -c
            - sysctl -w vm.max_map_count=262144 || true
          securityContext:
            privileged: true
      containers:
        - name: sonarqube
          image: sonarqube:10.5-community
          ports:
            - containerPort: 9000
          env:
            - name: SONAR_ES_BOOTSTRAP_CHECKS_DISABLE
              value: "true"
          resources:
            requests:
              memory: "1Gi"
              cpu: "500m"
            limits:
              memory: "2Gi"
              cpu: "1"
          readinessProbe:
            httpGet:
              path: /api/system/status
              port: 9000
            initialDelaySeconds: 60
            periodSeconds: 10
            failureThreshold: 10
          livenessProbe:
            httpGet:
              path: /api/system/status
              port: 9000
            initialDelaySeconds: 90
            periodSeconds: 20
            failureThreshold: 5
          volumeMounts:
            - name: sonarqube-data
              mountPath: /opt/sonarqube/data
      volumes:
        - name: sonarqube-data
          persistentVolumeClaim:
            claimName: sonarqube-data
---
apiVersion: v1
kind: Service
metadata:
  name: sonarqube
  namespace: sonarqube
spec:
  type: NodePort
  selector:
    app: sonarqube
  ports:
    - port: 9000
      targetPort: 9000
      nodePort: 30900
EOF{{exec}}
```

> Catatan: kita disable bootstrap checks Elasticsearch (`SONAR_ES_BOOTSTRAP_CHECKS_DISABLE`) dan pakai embedded database bawaan (bukan PostgreSQL terpisah) supaya startup lebih ringan untuk lab ini. Untuk production, selalu gunakan PostgreSQL eksternal.

### 2. Apply manifest

```
kubectl apply -f sonarqube.yaml{{exec}}
```

### 3. Pantau progress pod

```
kubectl get pods -n sonarqube -w{{exec}}
```

Tunggu sampai status `Running` dan `READY 1/1` (bisa 1-2 menit). Tekan `Ctrl+C` untuk keluar dari watch mode.

Kalau mau lihat log startup:

```
kubectl logs -n sonarqube -l app=sonarqube -f{{exec}}
```

Tunggu sampai muncul `SonarQube is operational`, lalu `Ctrl+C`.
