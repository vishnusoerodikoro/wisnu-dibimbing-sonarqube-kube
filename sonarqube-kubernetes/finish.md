## Selesai! 🎉

Kamu sudah berhasil:

- Deploy SonarQube ke Kubernetes pakai manifest YAML biasa
- Mengerti peran Deployment, Service, PVC, initContainer, dan ConfigMap dalam deployment SonarQube
- Expose service via NodePort dan menjalankan scan project

### Perbedaan dengan versi Docker Compose

| Aspek | Docker Compose | Kubernetes |
|---|---|---|
| Orkestrasi | Single host | Multi-node capable |
| Restart policy | `restart: unless-stopped` | `Deployment` + liveness/readiness probe |
| Storage | Docker volume | PersistentVolumeClaim |
| Networking | Docker bridge network | Service (ClusterIP/NodePort) |
| Scaling | Manual, terbatas 1 host | Bisa horizontal (dengan catatan: SonarQube app tidak stateless, tetap 1 replica) |

### Next steps

- Coba ganti H2 embedded dengan PostgreSQL StatefulSet terpisah untuk setup yang lebih production-like
- Eksplorasi Helm chart resmi SonarQube untuk deployment yang lebih maintainable
- Tambahkan Ingress + TLS untuk expose yang lebih proper dibanding NodePort

Terima kasih sudah mengikuti lab ini!
