
# Configuración

## Configuración Inicial

Después de instalar el operador KVMX, es necesario realizar algunas configuraciones iniciales para integrarlo correctamente en tu clúster de Kubernetes.

### Configuración del Operador

El operador KVMX puede ser configurado utilizando ConfigMaps y Secrets de Kubernetes. Asegúrate de revisar los archivos de configuración en el directorio `config/` del repositorio clonado para ajustar los parámetros según tus necesidades.

### Configuración de Red

Para permitir que las VMs gestionadas por KVMX se comuniquen entre sí y con otros Pods en el clúster, puedes configurar la red de Kubernetes para que soporte el tráfico entre namespaces. Esto puede incluir la configuración de CNI plugins que soporten dicha conectividad.

### Ejemplo de Configuración

Puedes desplegar un ejemplo de configuración utilizando el siguiente comando:

```bash
kubectl apply -f config/examples/example-config.yaml
```

Este archivo de ejemplo configura los parámetros básicos necesarios para que KVMX opere dentro de un clúster Kubernetes.
