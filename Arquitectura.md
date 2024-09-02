# Arquitectura

## Visión General

El proyecto **KVMX (Kubernetes Virtualization Manager eXtension)** se basa en la integración de KVM (Kernel-based Virtual Machine) con Kubernetes, permitiendo la gestión de máquinas virtuales (VMs) junto a los contenedores dentro de un clúster Kubernetes. La arquitectura de KVMX está diseñada para ofrecer una solución robusta, escalable y eficiente que unifica la administración de VMs y contenedores bajo una sola plataforma.

## Componentes Principales

### 1. Operador KVMX
El operador es el núcleo de KVMX, actuando como el intermediario entre Kubernetes y KVM. Se encarga de la creación, gestión y eliminación de las VMs a través de CRDs (Custom Resource Definitions) y APIs nativas de Kubernetes.

- **Controlador de VMs**: Este componente maneja el ciclo de vida de las VMs, desde su creación hasta su eliminación. Monitorea los recursos definidos en Kubernetes y se asegura de que el estado de las VMs coincida con las especificaciones del usuario.
- **Controlador de Redes**: Gestiona la integración de las VMs con la red de Kubernetes, permitiendo la conectividad entre VMs y Pods, así como el uso de namespaces para el aislamiento.
- **Controlador de Almacenamiento**: Proporciona y gestiona volúmenes persistentes para las VMs, utilizando las capacidades de almacenamiento de Kubernetes.

### 2. KVM (Kernel-based Virtual Machine)
KVM es el hipervisor que permite la virtualización completa de hardware en sistemas Linux. Es el encargado de ejecutar las VMs utilizando las capacidades de virtualización del hardware subyacente.

- **QEMU**: Actúa como el emulador de hardware que KVM utiliza para crear y gestionar las VMs. Proporciona una interfaz de máquina virtual completa para los sistemas operativos invitados.
- **Libvirt**: Una API y demonio de gestión que simplifica la interacción con KVM y QEMU, permitiendo la creación y administración de VMs.

### 3. Integración con Kubernetes
KVMX se integra profundamente con el ecosistema de Kubernetes, utilizando sus capacidades para gestionar recursos de manera eficiente.

- **Custom Resource Definitions (CRDs)**: KVMX extiende el esquema de Kubernetes mediante CRDs que definen los recursos y configuraciones específicas de las VMs.
- **Namespaces**: Los namespaces de Kubernetes se utilizan para aislar las VMs, de forma similar a como se aíslan los Pods, permitiendo un control granular sobre el acceso y la gestión de recursos.
- **CNI (Container Network Interface)**: Se usa para proporcionar capacidades de red a las VMs, lo que permite su conectividad dentro del clúster de Kubernetes.

## Flujo de Trabajo

1. **Definición de Recursos**: Los usuarios definen las especificaciones de las VMs mediante manifestos de Kubernetes que incluyen CRDs personalizadas.
2. **Creación de VMs**: El operador KVMX interpreta los manifestos y utiliza KVM a través de Libvirt y QEMU para crear las VMs.
3. **Gestión y Orquestación**: Las VMs se integran en el clúster de Kubernetes, donde pueden ser gestionadas junto con los Pods mediante los recursos nativos de Kubernetes como Deployments, Services y ConfigMaps.
4. **Escalabilidad**: KVMX permite escalar VMs y Pods de manera dinámica, aprovechando los controladores de Kubernetes para mantener el estado deseado del clúster.

## Beneficios de la Arquitectura

- **Unificación de Infraestructura**: Permite la gestión simultánea de VMs y contenedores bajo un único plano de control.
- **Eficiencia Operativa**: Reduce la complejidad de la infraestructura al utilizar Kubernetes para la orquestación de VMs.
- **Flexibilidad**: Facilita la coexistencia de aplicaciones tradicionales basadas en VMs y aplicaciones modernas basadas en contenedores en un mismo clúster.

Esta arquitectura está diseñada para aprovechar lo mejor de ambos mundos, combinando la robustez y escalabilidad de Kubernetes con el rendimiento y la flexibilidad de KVM.

---

Para más detalles técnicos y ejemplos de implementación, consulta la sección de [Instalación](https://github.com/SystemSAAS/KVManager-K8s/wiki/Instalación) y [Configuración](https://github.com/SystemSAAS/KVManager-K8s/wiki/Configuración).
