## Justificación técnica

Elegi el modo Red interna porque permite establecer una comunicacion entre maquinas virtuales que pertenecen a la misma red, aisladas del anfitrion permitiendo trabajar de forma segura reduciendo riesgo de afectar otros dispositivos. 
No utilice el modo Puente (Bridged) porque conecta la VM a la red Wifi y aumenta el riesgo de que algun atacante nos encuentre por la red. 
