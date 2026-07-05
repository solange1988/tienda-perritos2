# 🐶 Tienda de Perritos — CI/CD con GitHub Actions y AWS EKS

**Proyecto:** Evaluación Final Transversal — ISY1101 Introducción a Herramientas DevOps  
**Estudiante:** Solange Valladares  
**Institución:** DuocUC  
**Año:** 2025  

---

## 📋 Descripción del Proyecto

Plataforma de tienda de alimentos para perritos compuesta por tres componentes:

- **Frontend:** Aplicación web con HTML, CSS y JavaScript servida con Nginx
- **Backend:** API REST con Node.js y Express
- **Base de datos:** MySQL con datos iniciales cargados automáticamente

Todo el ciclo de integración y entrega continua (CI/CD) está automatizado con **GitHub Actions**, desplegando en un clúster **Amazon EKS**.

---

## 🏗️ Arquitectura

```
Usuario
   │
   ▼
[Frontend - Nginx] ──► [Backend - Node.js] ──► [MySQL DB]
   (puerto 80)              (puerto 3001)         (puerto 3306)
       │                        │
       └────────────────────────┘
              AWS EKS Cluster
         (namespace: tienda)
              │
         Amazon ECR
    (registro de imágenes)
              │
       GitHub Actions
        (pipeline CI/CD)
```

**Servicios AWS utilizados:**
- **Amazon EKS** — Orquestación de contenedores (Kubernetes)
- **Amazon ECR** — Registro privado de imágenes Docker
- **VPC + Subnets** — Red aislada para el clúster
- **IAM** — Control de acceso con mínimo privilegio
- **AWS CloudWatch** — Monitoreo de logs y métricas

---

## 📁 Estructura del Repositorio

```
tienda-perritos/
├── .github/
│   └── workflows/
│       └── deploy-eks.yml       # Pipeline CI/CD GitHub Actions
├── frontend/
│   ├── Dockerfile               # Imagen Nginx multietapa
│   ├── .dockerignore
│   ├── index.html               # Interfaz de la tienda
│   ├── app.js                   # Lógica del frontend
│   └── default.conf             # Configuración Nginx
├── backend/
│   ├── Dockerfile               # Imagen Node.js
│   ├── .dockerignore
│   ├── server.js                # API REST
│   └── package.json
├── db/
│   ├── Dockerfile               # Imagen MySQL
│   └── init.sql                 # Script de inicialización
├── k8s/
│   ├── namespace.yaml           # Namespace: tienda
│   ├── mysql-secret.yaml        # Secret con credenciales DB
│   ├── mysql-deployment.yaml    # Despliegue MySQL
│   ├── mysql-service.yaml       # Servicio MySQL (ClusterIP)
│   ├── backend-deployment.yaml  # Despliegue Backend
│   ├── backend-service.yaml     # Servicio Backend
│   ├── backend-hpa.yaml         # HPA Backend (autoescalado)
│   ├── frontend-deployment.yaml # Despliegue Frontend
│   ├── frontend-service.yaml    # Servicio Frontend (LoadBalancer)
│   └── frontend-hpa.yaml        # HPA Frontend (autoescalado)
├── docker-compose.yml           # Orquestación local
└── README.md
```

---

## 🐳 Contenedores y Ejecución Local

### Requisitos
- Docker Desktop instalado
- Docker Compose instalado

### Levantar el entorno local

```bash
# Clonar el repositorio
git clone https://github.com/solange1988/tienda-perritos.git
cd tienda-perritos

# Levantar todos los servicios
docker-compose up --build

# Acceder a la aplicación
# Frontend: http://localhost
# Backend API: http://localhost:3001/api/productos
```

### Detener el entorno

```bash
docker-compose down -v
```

---

## 🔄 Pipeline CI/CD (GitHub Actions)

El pipeline se activa automáticamente con cada `push` a la rama `main`.

**Etapas del pipeline:**

| Etapa | Descripción |
|---|---|
| 1. Checkout | Descarga el código del repositorio |
| 2. Configurar AWS | Autentica con credenciales desde GitHub Secrets |
| 3. Login ECR | Inicia sesión en Amazon ECR |
| 4. Build & Push | Construye y publica imágenes (frontend, backend, db) |
| 5. Instalar kubectl | Configura herramienta de Kubernetes |
| 6. Configurar kubeconfig | Conecta al clúster EKS |
| 7. Aplicar manifests | Despliega namespace, DB y servicios |
| 8. Actualizar Backend | Actualiza imagen en EKS con rolling update |
| 9. Actualizar Frontend | Actualiza imagen en EKS con rolling update |
| 10. Aplicar HPA | Configura autoescalado horizontal |
| 11. Ver estado | Muestra pods, servicios y HPA activos |

---

## 🔐 Secrets configurados en GitHub

| Secret | Descripción |
|---|---|
| `AWS_ACCESS_KEY_ID` | Clave de acceso AWS |
| `AWS_SECRET_ACCESS_KEY` | Clave secreta AWS |
| `AWS_SESSION_TOKEN` | Token de sesión AWS |
| `AWS_REGION` | Región AWS (ej: us-east-1) |
| `EKS_CLUSTER_NAME` | Nombre del clúster EKS |
| `EKS_NAMESPACE` | Namespace de Kubernetes (tienda) |

---

## ☁️ Infraestructura en AWS

- **VPC** con subnets públicas y privadas
- **Clúster EKS** con nodos tipo SPOT (t3.large) para optimizar costos
- **Amazon ECR** con repositorios para frontend, backend y db
- **LoadBalancer** expuesto para el frontend (acceso público)
- **HPA** configurado para autoescalado según uso de CPU

---

## 📊 Observabilidad

- **Logs del pipeline:** disponibles en la pestaña Actions de GitHub
- **Métricas del clúster:** disponibles en AWS CloudWatch
- **Health checks:** configurados en los deployments de Kubernetes (`/api/health`)

---

## 🌿 Ramas del repositorio

| Rama | Propósito |
|---|---|
| `main` | Rama principal — activa el pipeline de despliegue |

