# Despliegue EKS

Estos manifiestos despliegan SOS Mascotas Chile en el namespace `sos-mascotas`.

El workflow de GitHub Actions reemplaza los placeholders `IMAGE_*` por imagenes reales de Amazon ECR y crea el secret `sos-secrets` desde GitHub Secrets.

Validacion manual:

```bash
aws eks update-kubeconfig --region us-east-1 --name <cluster>
kubectl get pods -n sos-mascotas
kubectl get svc -n sos-mascotas
kubectl get hpa -n sos-mascotas
kubectl logs -n sos-mascotas deploy/gateway
```

El servicio publico es `frontend`:

```bash
kubectl get svc frontend -n sos-mascotas
```
