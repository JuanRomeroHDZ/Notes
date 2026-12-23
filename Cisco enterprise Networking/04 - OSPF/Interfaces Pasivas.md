---
tipo: "OSPF"
tema: Interfaces Pasivas
estado: Completado
region: "Parietal"
---
# Passive Interface
De manera predeterminada, [OSPF](OSPF.md) intenta enviar mensajes Hello por todas las interfaces habilitadas. Esto genera tráfico innecesario y representa un riesgo de seguridad en segmentos donde no hay otros routers.

## Funcionamiento
La configuración de una interfaz pasiva (`passive-interface`) cumple una función dual crucial:
1.  **Evita la transmisión:** Impide que el router envíe paquetes de enrutamiento (Hello Packets) a través de la interfaz.
2.  **Mantiene el anuncio:** La red conectada a esa interfaz sigue siendo anunciada a los demás vecinos [OSPF](OSPF.md) conocidos.

## Configuración
Se utiliza frecuentemente en interfaces de usuario (LAN) o en interfaces de loopback.

| Comando                                               | Descripción                                                                                                          |
| :---------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- |
| `Router(config-router)# passive-interface [interfaz]` | Habilita la interfaz en modo pasivo.                                                                                 |
| `Router(config-router)# passive-interface default`    | Configura todas las interfaces como pasivas (requiere usar `no passive-interface` en las que sí deben enviar Hello). |

## Verificación
Para confirmar qué interfaces están operando como pasivas, se utiliza el comando `show ip protocols`.

> Nota: En una red con alta seguridad, se recomienda establecer `passive-interface default` y activar manualmente solo las interfaces donde realmente existen otros routers OSPF.