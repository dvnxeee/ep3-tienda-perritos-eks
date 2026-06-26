# EP3 Tienda Perritos EKS

## Descripción del proyecto

Este proyecto corresponde al despliegue de una aplicación web contenerizada llamada **Tienda Perritos**, compuesta por un frontend, un backend y una base de datos MySQL. La aplicación fue desplegada en **AWS EKS** utilizando imágenes Docker almacenadas en **Amazon ECR** y un pipeline de **GitHub Actions** para automatizar el proceso de construcción, publicación y despliegue.

## Arquitectura general

La solución implementada utiliza una arquitectura basada en contenedores y Kubernetes:

* **Frontend:** aplicación web expuesta públicamente mediante un servicio `LoadBalancer`.
* **Backend:** API desplegada como servicio interno dentro del clúster.
* **Base de datos:** MySQL desplegado dentro del clúster y accedido por el backend.
* **Amazon ECR:** almacenamiento de imágenes Docker.
* **Amazon EKS:** orquestación de los contenedores.
* **GitHub Actions:** automatización del flujo CI/CD.
* **HPA:** escalamiento automático horizontal para frontend y backend.

## Tecnologías utilizadas

* Docker
* Kubernetes
* AWS EKS
* Amazon ECR
* GitHub Actions
* MySQL
* Node.js / Express
* Nginx
* kubectl
* AWS CloudShell

## Estructura del proyecto

```text
.
├── .github/workflows
│   └── deploy-eks.yml
├── backend
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── db
│   ├── Dockerfile
│   └── init.sql
├── frontend
│   ├── Dockerfile
│   ├── app.js
│   ├── default.conf
│   └── index.html
└── k8s
    ├── namespace.yaml
    ├── mysql-secret.yaml
    ├── mysql-deployment.yaml
    ├── mysql-service.yaml
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── backend-hpa.yaml
    ├── frontend-deployment.yaml
    ├── frontend-service.yaml
    └── frontend-hpa.yaml
```

## Flujo CI/CD

El workflow `deploy-eks.yml` automatiza el proceso de despliegue mediante los siguientes pasos:

1. Obtiene el código desde el repositorio.
2. Configura credenciales de AWS mediante GitHub Secrets.
3. Inicia sesión en Amazon ECR.
4. Construye las imágenes Docker del frontend, backend y base de datos.
5. Publica las imágenes en Amazon ECR.
6. Actualiza el contexto de Kubernetes para conectarse al clúster EKS.
7. Aplica los manifiestos Kubernetes.
8. Actualiza los deployments con las imágenes más recientes.
9. Verifica el estado del despliegue.

## Repositorios ECR utilizados

Las imágenes Docker se almacenan en los siguientes repositorios de Amazon ECR:

```text
tienda-frontend
tienda-backend
tienda-db
```

## Secrets requeridos en GitHub Actions

Para que el pipeline funcione correctamente, se deben configurar los siguientes secrets en GitHub:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_SESSION_TOKEN
AWS_REGION
EKS_CLUSTER_NAME
EKS_NAMESPACE
```

Valores utilizados en el proyecto:

```text
AWS_REGION=us-east-1
EKS_CLUSTER_NAME=tienda-perritos-cluster
EKS_NAMESPACE=tienda
```

Las credenciales de AWS no deben escribirse directamente en el código ni en el repositorio.

## Recursos Kubernetes desplegados

El proyecto despliega los siguientes recursos en Kubernetes:

* Namespace `tienda`
* Deployment y Service para MySQL
* Deployment y Service para Backend
* Deployment y Service tipo `LoadBalancer` para Frontend
* HPA para Backend
* HPA para Frontend
* Secret para credenciales de MySQL

## Comandos de validación

Para conectarse al clúster EKS desde AWS CloudShell:

```bash
aws eks update-kubeconfig --region us-east-1 --name tienda-perritos-cluster
```

Para verificar los nodos:

```bash
kubectl get nodes
```

Para verificar los pods:

```bash
kubectl get pods -n tienda
```

Para verificar los servicios:

```bash
kubectl get svc -n tienda
```

Para verificar los deployments:

```bash
kubectl get deployments -n tienda
```

Para verificar el autoscaling:

```bash
kubectl get hpa -n tienda
```

Para revisar logs del backend:

```bash
kubectl logs deployment/tienda-backend -n tienda --tail=30
```

Para revisar logs del frontend:

```bash
kubectl logs deployment/tienda-frontend -n tienda --tail=30
```

## Acceso a la aplicación

La aplicación se accede mediante la URL pública generada por el servicio `LoadBalancer` del frontend.

Para obtener la URL:

```bash
kubectl get svc -n tienda
```

Luego se debe copiar el valor de `EXTERNAL-IP` del servicio:

```text
tienda-frontend
```

Y abrirlo en el navegador utilizando `http://`.

## Autoscaling

Se configuró Horizontal Pod Autoscaler para frontend y backend:

* Backend: umbral de CPU de 70%.
* Frontend: umbral de CPU de 60%.

Esto permite que Kubernetes aumente o reduzca la cantidad de réplicas según el consumo de recursos.

## Validación funcional

La aplicación fue validada desde el navegador mediante la URL pública del LoadBalancer. Se comprobó que los productos se cargan correctamente y que es posible interactuar con la aplicación, validando la comunicación entre frontend, backend y base de datos MySQL.

## Limpieza de recursos

Al finalizar la evaluación, se recomienda eliminar los recursos creados en AWS para evitar consumo innecesario del laboratorio:

```bash
kubectl delete namespace tienda
```

Luego, desde la consola de AWS, eliminar:

* LoadBalancer asociado al servicio frontend, si no se elimina automáticamente.
* Grupo de nodos EKS.
* Clúster EKS.
* NAT Gateway.
* VPC creada para el proyecto.
* Repositorios ECR, si ya no serán utilizados.