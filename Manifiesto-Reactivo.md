
# Manifiesto Reactivo
![image](https://github.com/OliverRobert33/Programaci-n-Reactiva/assets/115806636/4e151e31-62a5-42e5-b0ec-e507e05126fb)

El manifiesto reactivo consta de 4 principios:

## 1. **Responsivos:** 

El sistema responde a tiempo en la medida de lo posible. La responsividad es la piedra angular de la usabilidad y la utilidad, pero más que esto, responsividad significa que los problemas pueden ser detectados rápidamente y tratados efectivamente. Esto nos dice que es sistema debe responder de manera rápida y eficiente las peticiones de los usuarios.

## 2. **Resilientes:** 

La resiliencia se refiere a la capacidad del sistema para recuperarse rápida y eficientemente de fallos y continuar funcionando de manera responsiva. Para lograrlo, los sistemas reactivos incorporan estrategias como:

![image](https://github.com/OliverRobert33/Programaci-n-Reactiva/assets/115806636/fc46a578-e38f-4b78-b756-08fab32f865f)

## 3. **Elásticos:** 
# Manifiesto Reactivo
Se refiere a la habilidad del sistema reactivo para escalar hacia arriba y hacia abajo de manera adaptativa para acomodar variaciones en la demanda y carga de trabajo entrante. En lugar de aprovisionar infraestructura para la máxima carga posible, los sistemas reactivos pueden automatizar el escalado horizontal de los recursos informáticos asignados dinámicamente basado en el tráfico y requerimientos observados en tiempo real. Por ejemplo, se pueden añadir o remover instancias de procesamiento en la nube, balancear cargas entre nodos o reasignar recursos para entregar el throughput necesario para responder de manera elástica ante los cambios en los patrones de tráfico sin comprometer la responsividad.

## 4. **Orientados a Mensajes:** 

Los Sistemas Reactivos se basan en arquitecturas orientadas a mensajes asíncronos para integrar sus componentes. En lugar de llamar directamente de un componente a otro o compartir estado, se intercambian mensajes de forma no bloqueante. Esto provee:

* **Bajo acoplamiento:** Los componentes son débilmente dependientes entre sí al interactuar sólo a través de mensajes.
* **Aislamiento:** El transporte de mensajes define fronteras claras entre componentes, encapsulándolos.
* **Ubicación transparente:** Los componentes pueden ser redistribuidos sin impactar la lógica de mensajería.

   También facilita:

* **Delegación de fallos:** Errores pueden ser comunicados mediante mensajes.
* **Elasticidad:** Mediante modelado y monitoreo de colas de mensajes y aplicación de contrapresión cuando sea necesario.
* **No bloqueante:** Sólo se consumen recursos mientras se procesan mensajes, reduciendo sobreutilización.
