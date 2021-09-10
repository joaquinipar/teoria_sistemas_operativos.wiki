# Material Planificación

1. Cuestionario Teorico


***

**Los planificadores de largo y mediano plazo pueden afectar el orden de los procesos:**
Seleccione una:
1. En la lista de procesos nuevos.
1. En lista de procesos listos para ejecutar.
1. En la lista de procesos suspendidos.


<details> 
  <summary> Respuesta </summary>
<p>El planificador de largo plazo, al momento de admitir un proceso nuevo, puede afectar el orden de los procesos de Listos.</p>
<p>El planificador de medio plazo, puede afectar el orden de los procesos listos cuando un proceso es pasado de disco a
memoria.</p>
<p>La respuesta correcta es: En lista de procesos listos para ejecutar.</p>
</details>


***

**El planificador de corto plazo es invocado cuando:**
Seleccione una:
1. Se realiza una llamada al sistema o una interrupción.
2. Se realiza una llamada al sistema y una interrupción.
3. Ninguna de las anteriores.



<details> 
  <summary> Respuesta </summary>

Cuando un proceso realiza una llamada al sistema, podría cambiar su estado a Bloqueado.<br />
Una interrupción puede provocar que un proceso se desbloquee y quede en estado Listo o que cambie de estado Ejecutando a Listo.<br />
La respuesta correcta es: Se realiza una llamada al sistema o una interrupción.<br />

</details>


***

El Response Time es un criterio de planificación:
Seleccione una:
1. Orientado al usuario.
2. Orientado al sistema.
3. Ninguna de las anteriores.


<details> 
  <summary> Respuesta </summary>
Es el tiempo que el usuario espera desde que realiza una operación hasta recibe alguna respuesta del sistema.<br />
La respuesta correcta es: Orientado al usuario.<br />
</details>

***

Al utilizar el algoritmo Round Robin, el quantum:
Seleccione una:
1. Ninguna de las anteriores.
2. Debería ser lo más grande posible.
3. Debería ser lo más chico posible.


<details> 
  <summary> Respuesta </summary>
Si el quantum es muy grande, el algoritmo degenera en FIFO. Si el quantum es muy chico, el algoritmo se vuelve más justo porque los procesos avanzan de manera más pareja, pero genera mucho Overhead por todas las intervencionesnecesarias del sistema operativo.<br />
La respuesta correcta es: Ninguna de las anteriores.<br />
</details>


***

La interrupción de Clock permite:
Seleccione una:
1. Ninguna de las anteriores. 
2. Que el procesador realice un cambio de proceso.
3. Que un proceso pueda realizar una llamada al sistema.
<details> 
  <summary> Respuesta </summary>

La interrupción de Clock permite que el SO, tome el control del procesador para que realice alguna tarea. Esa tarea puede ser realizar un cambio de proceso, o no. El procesador no realiza cambios de proceso.<br />
La respuesta correcta es: Ninguna de las anteriores.<br />
</details>


***

Para algoritmos que usan la próxima ráfaga de CPU, como el SJF:
Seleccione una:
1. Generalmente se pueden implementar «de una», porque los procesos proveen esa información.
2. Ninguna de las anteriores.
3. Generalmente solo se pueden implementar con un estimador de ráfagas.

<details> 
  <summary> Respuesta </summary>
El SO no conoce de antemano cuál será el tiempo de cada ráfaga. Por lo tanto es necesario estimarla.<br />
La respuesta correcta es: Generalmente solo se pueden implementar con un estimador de ráfagas.<br />
</details>



***

Starvation (inanición) es una problemática que:
Seleccione una:
1. Podría nunca ocurrir, independientemente del algoritmo utilizado.
2. Ocurrirá siempre que se utilizen algoritmos como SJF.
3. Ninguna de las anteriores.


<details> 
  <summary> Respuesta </summary>
Algunos algoritmos no sufren inanición. Otros algoritmos PODRÍAN sufrirla, pero tienen que darse ciertas condiciones.<br />
Por ejemplo SJF puede sufrir inanición, pero si todas las ráfagas de los procesos son iguales, entonces no habrá inanición.<br />
La respuesta correcta es: Podría nunca ocurrir, independientemente del algoritmo utilizado.<br />
</details>


***

En un algoritmo multinivel realimentado (Feedback Multinivel):
Seleccione una:
1. La prioridad de los procesos es dinámica.
2. Ninguna de las anteriores.
3. La prioridad de los procesos es estática.


<details> 
  <summary> Respuesta </summary>
Cuando se utiliza "feedback multinivel", durante el ciclo de vida de un proceso, este puede moverse entre las diferentes listas de "ready" que pueden tener diferentes prioridades entre sí. El sistema operativo seleccionará los procesos de la lista más prioritaria. En caso que esta última lista este vacía, se continúa por la siguiente en orden de prioridad.<br />
La respuesta correcta es: La prioridad de los procesos es dinámica.<br />
</details>


***

**En un SO con RR y procesos «CPU Bound» (Limitados por CPU) «I/O Bound» (Limitados por E/S), se verían perjudicados:**
Seleccione una:
1. Ninguna de las anteriores.
2. Los procesos I/O Bound.
3. Los procesos CPU Bound.


<details> 
  <summary> Respuesta </summary>
Los I/O Bound (o Limitados por E/S) serán perjudicados porque sus ráfagas de CPU son cortas. Por lo tanto, no suelen aprovechar todo el quantum asignado. Además estarán compitiendo por el uso del procesador, con otros procesos que podrían estar aprovechando más tiempo el procesador.
Para atenuar este problema está el algoritmo Virtual Round Robin.
La respuesta correcta es: Los procesos I/O Bound.
</details>


***

Dado el siguiente diagrama de una traza de ejecución de 3 procesos y un dispositivo de E/S (se desprecia el tiempo
consumido por el Sistema Operativo), determine:

![](https://github.com/joaquinipar/teoria_sistemas_operativos/blob/recursos/traza_de_ejecucion_cuestionario.png?raw=true)


Seleccione una o más de una:
1. El algoritmo utilizado puede ser HRRN.
2. El algoritmo utilizado puede ser SJF sin Desalojo.
3. En los instantes 5 y 9 se produjeron interrupciones.
4. En los instantes 1, 2 y 4 se produjeron llamadas al sistema.
5. El algoritmo utilizado puede ser por prioridades, siendo P3 de prioridad alta, P1 de prioridad media) y P2 de
prioridad baja.
6. El algoritmo utilizado puede ser FIFO.


<details> 
  <summary> Respuesta </summary>
Si fuese HRRN, en el instante 2 debería empezar a ejecutar el proceso 2 por tener una mayor tasa de respuesta. Tasa de respuesta = (w+s)/s<br />

w: tiempo esperado en ready.<br />

s: Ráfaga siguiente.<br />

Si fuese por las Prioridades mencionadas, en el instante 4, debería empezar a ejecutar el proceso 1 por tener prioridad más alta que el proceso 2.<br />

Las respuestas correctas son: El algoritmo utilizado puede ser SJF sin Desalojo., En los instantes 1, 2 y 4 se produjeron
llamadas al sistema., En los instantes 5 y 9 se produjeron interrupciones
</details>









