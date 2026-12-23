---
tipo: "Access Control List"
tema: Sintaxis de ACL estandar y extendida IPv4
estado: Completado
region: "Parietal"
---
# Standard ACL Syntax
## Numbered Standard ACL
En general, para crear una ACL estándar numerada se emplea el siguiente comando:
`Router(config)# access-list access-list-number {deny | permit | remark text} source [source-wildcard] [log]`

## Named Standard ACL
En cuanto a la función, solo mejora la versatilidad ya que es más fácil identificarla de esta manera.

# Standard ACL Application
Una vez se tenga la ACL configurada correctamente, se emplearía el siguiente comando dentro de la configuración de una Interface previamente seleccionada:

## Eliminación de ACL
Para eliminar una ACL de una Interface, primero introduzca el comando de configuración `no ip access-group interface`. Sin embargo, la ACL seguirá configurada en el Router. Para eliminar la ACL del router, use el comando de configuración global `no access-list`.

## Escenario: PC1 a Internet
Si suponemos que solo PC1 tiene permitido salir a internet, para habilitar esta opción o directiva se podría aplicar una ACE de una ACL estándar saliente en S0/1/0.

Como se ve, el comando `show access-list` no muestra las notas o instrucciones de `remark`. Se muestra en el archivo de configuración en ejecución. Aunque el `remark` no es necesario u obligatorio para poder habilitar una ACL, es considerada una buena práctica.

## Escenario: LAN2 a Internet
Otro escenario sería que la red LAN2 también debe ser permitida a internet. Para habilitar esta directiva, se tiene que agregar una segunda ACE a la ACL 10.

Aplicación de la ACL 10 a la interfaz de salida, la cual en este caso sería la interfaz Serial0/1/0:

Usamos el comando `show running-config` para revisar las ACL y las filtramos para que nos las muestre de la siguiente manera:

De igual manera, para verificar si una Interface tiene una ACL aplicada podemos emplear el comando `show ip interface` de la siguiente manera:

# Named Standard ACL Application

En este caso, PC1 tiene permitido salir a internet. Para habilitar esta ACE en la ACL que llamaremos "PERMIT-ACCESS", la cual se aplicaría en la S0/1/0:

En este caso solo se permite el tráfico de salida al host que termina en .10 (solo ese host de toda la LAN1) y, como nueva directiva o ACE, permitiremos toda la red de LAN2 de la siguiente manera:
