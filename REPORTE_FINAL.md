# ANALISIS Y DISEÑO DE ALGORITMOS
Solucion de taller práctico enfocado en el análisis y diseño de algoritmos fundamentales.

El trabajo incluye implementaciones en PSeInt y modelado en Flowgorithm, acompañados de un análisis comparativo entre diferentes enfoques algorítmicos.


# Resumen Ejecutivo.
En este taller se trabajaron conceptos clave del analisis y diseño de algoritmos,especialmente la búsqueda binaria,la busqueda lineal y el uso de 
estructuras de datos como las colas FIFO.Utilizando herramientas como PSeInt y Flowgorithm,no solo se pudo programar los algoritmos,sino también analizar su comportamiento y eficiencia.

# Actividad1_Búsqueda Binaria.

# RESULTADOS.
<img width="1366" height="768" alt="Captura de pantalla 2026-04-24 182050" src="https://github.com/user-attachments/assets/fb01923f-e425-431f-910a-c0d2aa1f5d41" />

Esta operación fue exitosa porque el algoritmo encuentra el dato rápidamente porque reduce el problema a la mitad en cada paso.

<img width="1366" height="768" alt="Captura de pantalla 2026-04-24 182050 2" src="https://github.com/user-attachments/assets/12844d02-664e-49ec-b4d8-986fcbbb947a" />
En este proceso se puede entender que el algoritmo determina que el valor no existe, después de varias comparaciones.

# FUNCIONAMIENTO
Su funcionamiento se basa en dividir rapidamente un arreglo ordenado en dos mitades para localizar un valor.

# COMPLEJIDAD: O(log n)
Metrica Valor ¿cuantas comparaciones se hacen al buscar 6081 en ambos algoritmos?.

# LINEAL
Tamaño del arreglo (n) 7 Iteraciones máximas esperadas ceil(log<sub>2</sub> 8)= 8 Iteraciones reales (32) complejidad Big O O(log n) 
comparaciones vs búsqueda Lineal Binaria -3 vs lineal: -8.

 
# Actividad2_Análisis con Flowgorithm.
 
 
# Diagrama
Este diagrama representa un algoritmo de búsqueda lineal,el cual recorre un arreglo de datos con el fin de encontrar un valor específico.


<img width="470" height="561" alt="Captura de pantalla 2026-04-24 190419 DIAGRAMA" src="https://github.com/user-attachments/assets/30ec6090-a592-405c-911c-a5e2570b80be" />

El diagrama presenta un error en su ejecución: El error es una "variable sin inicializar: falso".

# Actividad3_ cola fifo

<img width="1354" height="721" alt="Captura de pantalla 2026-04-24 224957 FIFO" src="https://github.com/user-attachments/assets/36ea61ee-93d7-40cb-b878-2678daac4a7c" />

de este proceso se puede entender que cada entrada tiene una probabilidad de aparecer segun el criterio de busqueda, no obstante como en
todo complejo proceso si se ingresa una opcion o valor invalido este lanzara un error y se dejara de ejecutar.

# Actividad4_comparativa
<img width="1366" height="768" alt="Captura de pantalla 2026-04-25 005058 com" src="https://github.com/user-attachments/assets/0cc6a362-164e-4f23-bf3e-bd4cea580ec2" />

# Preguntas de Reflexión Final
# NIVEL1_Comprension


1.¿Cuál es la diferencia fundamental entre búsqueda lineal y binaria?

su diferencia fundamental es que la búsqueda lineal revisa los elementos uno por uno,hasta encontrar el volor.Encambio la búsqueda binaria 
es más rápida por que divide el arreglo en mitades,pero solo funciona si los arreglos estan ordenados.

2.¿Por qué un vector debe estar ordenado para usar búsqueda binaria?

El orden es necesario por que le da "sentido" a las comparaciones y permite dividir el problema en mitades.

3.¿Qué significa FIFO y cómo lo experimentas en tu vida cotidiana?

FIFO es como una fila normal,donde se respeta el orden de llegada.En mi vida cotidiana lo experimento cuando voy a una tienda: la primera 
persona en llegar es la primera en ser atendida.
# NIVEL2_Aplicación


4.Si tuvieras una base de datos de 1 millón de registros, ¿cuál algoritmo recomendarías? ¿Por qué?

Yo recomendaria búsqueda binaria porque es mucho mas eficiente para grandes cantidades de datos.

5.Diseña un escenario donde una cola FIFO sería inapropiada. ¿Qué estructura usarías?

Un caso donde una cola FIFO, seria inapropiada es en un sistema de atencion de emergencia en un hospital.Si FIFO se usara en este caso,
se atenderia primero aquien llego primero,pero eso no tendria sentido ya que pueden haber pacientes que lleguen depues con casos mucho
mas graves.

6.¿Puede fallar la búsqueda binaria en algún caso? Describir.

La búsqueda binaria si puede fallar en algunos casos.

El caso principal es cuando el arreglo no esta ordenado.La busqueda binaria asume que los datos estan en orden para poder decidir si va de una
mitad u otra.Si no lo estan,puede descartar la parte dode realmente esta el dato y dar un resultado incorrecto.


