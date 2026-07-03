# Despliegue AWS EKS

## Servicios

- Frontend React/Vite servido por Nginx.
- API Gateway Spring Cloud Gateway.
- Backend de usuarios/autenticacion.
- Report service.
- PostgreSQL como base relacional del entorno desplegado.

## GitHub Secrets requeridos

Crear estos secrets en `Settings > Secrets and variables > Actions`:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_SESSION_TOKEN
AWS_REGION=us-east-1
EKS_CLUSTER_NAME
POSTGRES_PASSWORD
JWT_SECRET
```

En AWS Academy, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y `AWS_SESSION_TOKEN` se renuevan cada vez que reinicia el Learner Lab.

## Flujo CI/CD

El workflow `.github/workflows/deploy-eks.yml` ejecuta:

1. Tests de backend, report-service, gateway y frontend.
2. Build de imagenes Docker por componente.
3. Publicacion de imagenes en Amazon ECR con tags `latest` y SHA del commit.
4. Creacion/actualizacion de secretos de runtime en EKS.
5. Render de manifiestos Kubernetes con las imagenes de ECR.
6. Deploy con `kubectl apply`.
7. Verificacion con `kubectl rollout status`, pods, services y HPA.

## Comandos utiles

```bash
aws eks update-kubeconfig --region us-east-1 --name <cluster>
kubectl get pods -n sos-mascotas
kubectl get svc -n sos-mascotas
kubectl get hpa -n sos-mascotas
kubectl logs -n sos-mascotas deploy/gateway
```

La URL publica se obtiene desde:

```bash
kubectl get svc frontend -n sos-mascotas
```

## Evidencias para el informe

- Repositorios ECR con las cuatro imagenes.
- Ejecucion verde del workflow.
- Logs de GitHub Actions.
- `kubectl get pods`, `kubectl get svc`, `kubectl get hpa`.
- DNS del LoadBalancer del frontend funcionando.
- Logs y metricas de CloudWatch del cluster EKS.
