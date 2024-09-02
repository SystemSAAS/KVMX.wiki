
# Instalación

## Requisitos Previos

Antes de comenzar con la instalación del operador **KVMX**, asegúrate de cumplir con los siguientes requisitos:

- Un clúster de Kubernetes operativo (versión 1.19 o superior).
- Acceso de administrador al clúster de Kubernetes.
- Un nodo o conjunto de nodos con soporte para KVM.
- Instalar `kubectl` configurado para interactuar con tu clúster de Kubernetes.
- Conexión a Internet para descargar las imágenes y dependencias necesarias.

## Pasos de Instalación

### 1. Clonar el Repositorio

Primero, clona el repositorio del proyecto en tu máquina local:

```bash
git clone https://github.com/SystemSAAS/KVManager-K8s.git
cd KVManager-K8s
```

### 2. Desplegar CRDs

KVMX utiliza Custom Resource Definitions (CRDs) para gestionar VMs en Kubernetes. Despliega las CRDs necesarias ejecutando el siguiente comando:

```bash
kubectl apply -f config/crd/bases/
```

### 3. Instalar el Operador

Finalmente, despliega el operador KVMX en tu clúster de Kubernetes usando el siguiente comando:

```bash
kubectl apply -f config/deploy/
```

### 4. Verificar la Instalación

Puedes verificar que el operador está corriendo correctamente con el siguiente comando:

```bash
kubectl get pods -n kvmx-system
```

Si ves que todos los pods están en estado `Running`, la instalación ha sido exitosa.
