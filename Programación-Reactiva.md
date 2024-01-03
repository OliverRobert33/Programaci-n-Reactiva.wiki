##  ¿Qué es la programación reactiva?

La programación reactiva es un paradigma de programación que se centra en el manejo de flujos de datos asíncronos y en la propagación eficiente de cambios. En lugar de adoptar un enfoque donde un componente debe preguntar repetidamente si ha ocurrido un cambio, la programación reactiva se basa en la idea de que los cambios en los datos deben notificar automáticamente a los interesados.

**Por ejemplo:**

Imagina que sigues un canal de YouTube como usuario. En este escenario, el canal de YouTube actúa como un "Observable". Este Observable tiene la capacidad de cambiar su estado (por ejemplo, cuando se carga un nuevo video). Ahora, en lugar de que tú, como usuario, verifiques continuamente si hay nuevo contenido, puedes utilizar la programación reactiva.

* **Observable (Canal de YouTube):** Este es el objeto que tiene cambios que te interesan, como la subida de un nuevo video.

* **Función de Suscripción (Notificación):** En la programación reactiva, te suscribes al Observable. La suscripción es como decir: "Quiero que me avises cada vez que haya un nuevo video".

* **Observador (Usuario):** Tú eres el observador. Al suscribirte, te conviertes en alguien que está atento a los cambios en el Observable. Cuando el canal de YouTube (Observable) sube un nuevo video, se notifica automáticamente a todos los observadores (suscriptores).

![1](https://github.com/OliverRobert33/Investigacion-Programaciion-Funcional/assets/115806636/5faf233b-356f-44ce-8c4a-c1bb539b4931)


## Manifiesto Reactivo

![image](https://github.com/OliverRobert33/Programaci-n-Reactiva/assets/115806636/4e151e31-62a5-42e5-b0ec-e507e05126fb)

El manifiesto reactivo consta de 4 principios:

1. **Responsivos:** 

El sistema responde a tiempo en la medida de lo posible. La responsividad es la piedra angular de la usabilidad y la utilidad, pero más que esto, responsividad significa que los problemas pueden ser detectados rápidamente y tratados efectivamente. Esto nos dice que es sistema debe responder de manera rápida y eficiente las peticiones de los usuarios.

2. **Resilientes:** 

La resiliencia se refiere a la capacidad del sistema para recuperarse rápida y eficientemente de fallos y continuar funcionando de manera responsiva. Para lograrlo, los sistemas reactivos incorporan estrategias como:

![image](https://github.com/OliverRobert33/Programaci-n-Reactiva/assets/115806636/fc46a578-e38f-4b78-b756-08fab32f865f)

3. **Elásticos:** 

Se refiere a la habilidad del sistema reactivo para escalar hacia arriba y hacia abajo de manera adaptativa para acomodar variaciones en la demanda y carga de trabajo entrante. En lugar de aprovisionar infraestructura para la máxima carga posible, los sistemas reactivos pueden automatizar el escalado horizontal de los recursos informáticos asignados dinámicamente basado en el tráfico y requerimientos observados en tiempo real. Por ejemplo, se pueden añadir o remover instancias de procesamiento en la nube, balancear cargas entre nodos o reasignar recursos para entregar el throughput necesario para responder de manera elástica ante los cambios en los patrones de tráfico sin comprometer la responsividad.

4. **Orientados a Mensajes:** 

Los Sistemas Reactivos se basan en arquitecturas orientadas a mensajes asíncronos para integrar sus componentes. En lugar de llamar directamente de un componente a otro o compartir estado, se intercambian mensajes de forma no bloqueante. Esto provee:

* **Bajo acoplamiento:** Los componentes son débilmente dependientes entre sí al interactuar sólo a través de mensajes.
* **Aislamiento:** El transporte de mensajes define fronteras claras entre componentes, encapsulándolos.
* **Ubicación transparente:** Los componentes pueden ser redistribuidos sin impactar la lógica de mensajería.

   También facilita:

* **Delegación de fallos:** Errores pueden ser comunicados mediante mensajes.
* **Elasticidad:** Mediante modelado y monitoreo de colas de mensajes y aplicación de contrapresión cuando sea necesario.
* **No bloqueante:** Sólo se consumen recursos mientras se procesan mensajes, reduciendo sobreutilización.

## Patrón Observable

Es un patrón que consiste en un componente que normalmente denominamos observable, que contiene un flujo de información al que podemos suscribirnos de tal forma que cada vez que esa información se modifica, todos esos observers que se ha suscrito al observable serán informados para actualizar lo que corresponda o para realizar la acción que necesiten con esa nueva información.

## Patrón Observer

Es el componente que está observando esas modificaciones, se suscribirá al observable para que cada vez que se modifique ese valor, reciba una información y ejecute una función que ya sea actualizar alguna información en pantalla o modificar otro dato que tengas dentro de tu aplicación que esta basado en la información de ese flujo de datos.

## Ventajas / Desventajas

## Frameworks reactivos ⇒ En diferentes lenguajes

![image](https://github.com/OliverRobert33/Programaci-n-Reactiva/assets/115806636/611c056a-75ea-45b6-a83f-31456bf1bc7d)

## Operadores
#### Operadores de creación

Un ejemplo sencillo en donde se use Programación Reactiva.## ## ## ## ## 


https://www.youtube.com/watch?v=tUB3rNsMYAk&pp=ygUoUHJvZ3JhbWNpb24gcmVhY3RpdmEgbWFuaWZpZXN0byByZWFjdGl2bw%3D%3D

https://www.reactivemanifesto.org/es

https://www.youtube.com/watch?v=WvGIHxUYIgA&t=768s

