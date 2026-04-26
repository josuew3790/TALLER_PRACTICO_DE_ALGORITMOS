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
Este diagrama representa un algoritmo de búsqueda lineal,el cual recorre un arreglo de datos con el fin de encontrar un valor específico.no bstante se pueden llegar a presentar errores de sintaxys en la matriz a la hora de ejecutar, pero al momento de organizarlo en las aplicaciones este se puede modificar.


<img width="470" height="561" alt="Captura de pantalla 2026-04-24 190419 DIAGRAMA" src="https://github.com/user-attachments/assets/30ec6090-a592-405c-911c-a5e2570b80be" />


# Actividad3_ cola fifo

<img width="1354" height="721" alt="Captura de pantalla 2026-04-24 224957 FIFO" src="https://github.com/user-attachments/assets/36ea61ee-93d7-40cb-b878-2678daac4a7c" />

de este proceso se puede entender que cada entrada tiene una probabilidad de aparecer segun el criterio de busqueda, no obstante como en
todo complejo proceso si se ingresa una opcion o valor invalido este lanzara un error y se dejara de ejecutar.

# Actividad4_comparativa

**si es verdadero se presentara el siguiente resultado**

<img width="1366" height="768" alt="Captura de pantalla 2026-04-25 005058 com" src="https://github.com/user-attachments/assets/0cc6a362-164e-4f23-bf3e-bd4cea580ec2" />

**si es falso se presentara el siguiente resultado**

<img width="887" height="486" alt="Captura de pantalla 2026-04-25 191940 error" src="https://github.com/user-attachments/assets/1bd36a9b-7407-4812-8ff5-a382bb4ac3ce" />

# Declaracion 

La mejora se amplifica exponencialmente con datasets más grandes, cuando el algoritmo tiene mas informacion este se vuelve mas complejo pero la informacion es mas amplia, pero se pueden presentar otros errores,recomendacion aplicar la misma estructura para cada nueva indormacion sin modificar los codigos.

# Conclusiones y Aprendizajes

Segun cada proceso empleado y ejecutado cada variable y estructura tiene sus pros y sus contras, cada una debe aplicarse para casos concrentos, la busqueda lineal es perfecta para infomacion ordenada pero la binaria es mejor para informacion mucho mas amplia, ademas, si empleamos los esquemas de flowgorithm podemos tener una previa de como se veria nuestro algoritmos antes de estructurarlo en pseint u otros programas, entender que cada proceso y cada formula se puede utilizar para diferentes operaciones pero mezclarlas puede ser contraproducente pues cada una consta de una funcion concreta, entender esta parte es fundamental pues entre cada mezcla de codigos resulta en un proceso y dicho proceso cumple con una funcion segun el proposito.

