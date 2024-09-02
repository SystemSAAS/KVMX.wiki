
# Guía de Usuario

## Cómo Usar el Operador KVMX

Esta guía de usuario te enseñará cómo utilizar el operador **KVMX** para gestionar máquinas virtuales dentro de Kubernetes.

### 1. Crear una Máquina Virtual

Para crear una nueva máquina virtual, debes definir un Custom Resource (CR) de tipo `VirtualMachine`. Un ejemplo de definición de una VM puede ser el siguiente:

```yaml
apiVersion: kvmx.k8s.io/v1alpha1
kind: VirtualMachine
metadata:
  name: mi-vm
  namespace: kvmx-system
spec:
  cpu: 2
  memory: 4Gi
  disk:
    size: 10Gi
  networkInterface:
    - name: default
      bridge: vmbr0
```

Aplica este manifiesto usando:

```bash
kubectl apply -f mi-vm.yaml
```

### 2. Monitorear el Estado de la VM

Puedes verificar el estado de las VMs desplegadas con:

```bash
kubectl get vms -n kvmx-system
```

Esto te mostrará el estado actual de cada VM gestionada por KVMX.

### 3. Detener y Eliminar VMs

Para detener una VM, puedes usar el siguiente comando:

```bash
kubectl delete vm mi-vm -n kvmx-system
```

Esto detendrá y eliminará la VM especificada.

### 4. Logs y Solución de Problemas

Puedes acceder a los logs del operador para diagnosticar problemas:

```bash
kubectl logs -l app=kvmx-operator -n kvmx-system
```

Revisa los logs para obtener información detallada sobre cualquier error o problema.
