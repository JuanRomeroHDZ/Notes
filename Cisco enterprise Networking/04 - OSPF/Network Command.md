---
tipo: "OSPF"
tema: OSPF Network Command
estado: Completado
region: "Parietal"
---
# OSPF Network Command
Un tipo de red que emplea [OSPF](OSPF.md) es la red punto a punto. El comando `network` permite especificar qué interfaces pertenecen a una red [OSPF](OSPF.md) al buscar coincidencias en sus direcciones IP. Todas las interfaces donde coincida la configuración podrán enviar y recibir paquetes [OSPF](OSPF.md).

## OSPF Network Syntax
La sintaxis básica para habilitar [OSPF](OSPF.md) mediante el comando global es:
`Router(config-router)# network network-address wildcard-mask area area-id`

| Componente        | Descripción                                                                           |
| :---------------- | :------------------------------------------------------------------------------------ |
| `network-address` | La dirección de red o subred donde se habilitará [OSPF](OSPF.md).                            |
| `wildcard-mask`   | Máscara que determina los bits que deben coincidir (inversa de la máscara de subred). |
| `area-id`         | Identificador del área [OSPF](OSPF.md).                                       |

> Nota: El valor de `area-id` es el identificador del área. Todos los routers que pertenezcan a la misma red [OSPF](OSPF.md) deben tener asignado el mismo valor de área en las interfaces correspondientes.

## Buenas Prácticas
Se recomienda como buena práctica utilizar el área 0 con OSPFv2. Esto facilita que la red se modifique en el futuro al habilitar OSPF multiarea.

## Método Alternativo
También se puede configurar [OSPF](OSPF.md) directamente en la interfaz física o lógica para evitar el uso del comando `network`:
`Router(config-if)# ip ospf [process-id] area [area-id]`