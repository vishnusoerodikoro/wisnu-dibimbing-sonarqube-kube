## SonarQube di Kubernetes — Manifest YAML Version

Di lab ini kita akan deploy SonarQube Community Edition ke cluster Kubernetes (sudah disediakan Killercoda) menggunakan manifest YAML biasa — tanpa Helm, biar konsepnya kelihatan jelas: Deployment, Service, PVC, dan ConfigMap.

Untuk mempercepat startup di lab (durasi terbatas ±2 jam), kita pakai:
- **Embedded H2 database** (bukan PostgreSQL terpisah) — cocok untuk demo/lab, bukan untuk production
- **emptyDir/PVC kecil** untuk data SonarQube
- **NodePort** untuk expose service

Kamu akan belajar:

1. Menulis & apply Deployment + Service + PVC untuk SonarQube
2. Konfigurasi resource limit & init container (untuk `vm.max_map_count`)
3. Verifikasi pod healthy dan akses dashboard
4. Menjalankan scan project dari dalam cluster

Klik **Start** untuk mulai.

> **Catatan:** Setup H2 embedded ini hanya untuk keperluan lab/demo. Untuk production, selalu gunakan PostgreSQL eksternal sesuai rekomendasi resmi SonarSource.
