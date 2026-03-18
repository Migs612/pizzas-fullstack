# Pizzas-Fullstack: Plataforma Fullstack para Gestión y Venta de Pizzas

## Descripción Técnica

Pizzas-Fullstack es una aplicación web fullstack orientada a la simulación de un flujo e-commerce de restauración. La solución integra un frontend SPA en React y un backend API REST en Node.js/Express, con persistencia en MySQL. El sistema contempla autenticación, catálogo de productos, direcciones de entrega, métodos de pago y gestión de pedidos.

El proyecto está diseñado con enfoque cloud-native para facilitar su ejecución en entornos locales y su evolución hacia despliegues productivos con contenedores, orquestación y aprovisionamiento de infraestructura como código.

## Arquitectura Cloud

La arquitectura propuesta sigue un patrón de servicios desacoplados:

- Contenedorización con Docker para empaquetar frontend y backend en una imagen de aplicación y base de datos en un contenedor dedicado.
- Orquestación con Kubernetes para escalar y gestionar los componentes (Deployments, Services, ConfigMaps y Secrets).
- Comunicación interna entre servicios mediante red virtual y descubrimiento por nombre de servicio.
- Persistencia de datos desacoplada mediante volúmenes para el motor de base de datos.

Componentes principales:

- Frontend: React (Vite), servido como contenido estático desde el backend en modo contenedor.
- Backend: Node.js + Express, exponiendo endpoints REST bajo `/api/*`.
- Base de datos: MySQL 8 con esquema e inicialización automática vía script SQL.

## Infraestructura

La estrategia de infraestructura para entorno cloud está orientada a Terraform en AWS:

- Terraform como herramienta de IaC para definición declarativa y versionada de recursos.
- AWS como proveedor objetivo para redes, cómputo y servicios gestionados.
- Estructura recomendada por capas: red (VPC/subredes), cómputo (EKS/ECS o nodos EC2), datos (RDS), seguridad (IAM, Security Groups) y observabilidad (CloudWatch).
- Integración con pipelines CI/CD para aplicar planes de Terraform de forma controlada por entorno (dev, qa, prod).

Nota de estado: actualmente el repositorio contiene la capa aplicativa y de contenedores. La capa Terraform/AWS se define como siguiente fase de infraestructura.

## Despliegue Local

### Opción A: Docker Compose

Requisitos:

- Docker Desktop o Docker Engine + Docker Compose v2.

Comandos:

```bash
docker compose up --build
```

Accesos:

- Aplicación: `http://localhost:3001`
- API Health: `http://localhost:3001/api/health`
- MySQL expuesto localmente en puerto `3307`.

Parada del entorno:

```bash
docker compose down
```

Reinicio con limpieza de volúmenes:

```bash
docker compose down -v
docker compose up --build
```

### Opción B: Kubernetes (minikube/kind)

Requisitos:

- `kubectl`
- `minikube` o `kind`
- Docker disponible localmente

Flujo recomendado:

```bash
# 1) Construir imagen de aplicación
docker build -t pizzas-fullstack:local .

# 2) Cargar imagen en el clúster local
# Para kind:
kind load docker-image pizzas-fullstack:local
# Para minikube:
minikube image load pizzas-fullstack:local

# 3) Aplicar manifiestos (namespace, db, app, services)
kubectl apply -f k8s/

# 4) Verificar estado
kubectl get pods -A
kubectl get svc -A
```

Exposición local del servicio:

```bash
kubectl port-forward svc/pizzas-app 3001:3001
```

Nota: en caso de no disponer aún de manifiestos Kubernetes en el repositorio, se recomienda crearlos en una carpeta `k8s/` como siguiente paso.

## Stack Tecnológico

- Frontend: React 19, React Router, Axios, TailwindCSS, Framer Motion, Vite.
- Backend: Node.js 20, Express, JWT, bcryptjs, CORS.
- Base de datos: MySQL 8 (compatible con migración futura a PostgreSQL ajustando driver, queries y capa de conexión).
- Contenedores y orquestación: Docker, Docker Compose, Kubernetes.
- Infraestructura como código: Terraform (objetivo AWS).

## Estado Actual de Componentes

| Componente | Estado | Detalle |
|---|---|---|
| Frontend | Operativo | SPA en React con build Vite integrado en la imagen de aplicación. |
| Backend | Operativo | API REST en Express con módulos de auth, productos, pedidos, direcciones y pagos. |
| Infra | Parcial | Docker y Docker Compose implementados; Terraform en AWS y manifiestos Kubernetes pendientes de formalización en el repositorio. |

## Consideraciones para Entorno Empresarial

- Externalizar configuración sensible con variables de entorno y Secrets.
- Incorporar observabilidad (logs, métricas, alertas) desde el primer entorno compartido.
- Definir estrategia de versionado de imágenes y despliegue por ambientes.
- Añadir pruebas automáticas y validaciones de seguridad en pipeline CI/CD.
