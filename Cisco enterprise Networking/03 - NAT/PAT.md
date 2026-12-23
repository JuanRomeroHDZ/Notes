---
tipo: "PAT"
tema: Port Address Translation
estado: Completado
region: "Parietal"
---
# PAT
La PAT (también conocida como NAT con sobrecarga) es el método de configuración más común en empresas y hogares.

## Funcionamiento
A diferencia de la NAT, que mapea direcciones privadas a públicas, [PAT](PAT.md) realiza la traducción basándose en el tipo de petición de protocolos TCP, UDP, ICMP, etc., asignando números de puerto a las direcciones de salida.

Esto ayuda a gestionar la recepción de paquetes de regreso al Router, asegurando que se envíen con el número de puerto de origen correcto. [PAT](PAT.md) garantiza que no se asigne el mismo número de puerto a una misma dirección IP.
![Pasted image 20260412153407](images/Pasted%20image%2020260412153407.png)

## Next Available Port Logic
[PAT](PAT.md) intenta conservar el puerto de origen inicial. Sin embargo, si el puerto original ya está en uso, [PAT](PAT.md) asigna el primer número de puerto disponible dentro de los rangos apropiados:
* 0 - 511
* 512 - 1,023
* 1,024 - 65,535

Cuando no hay más puertos disponibles y existe más de una dirección externa en el conjunto, [PAT](PAT.md) avanza a la siguiente dirección para intentar asignar el puerto original. Este proceso continúa hasta agotar todos los puertos y direcciones IPv4 externas.

## Diferencias entre NAT y [PAT](PAT.md)
![Pasted image 20260412183540](images/Pasted%20image%2020260412183540.png)
![Pasted image 20260412183650](images/Pasted%20image%2020260412183650.png)
![Pasted image 20260412183704](images/Pasted%20image%2020260412183704.png)