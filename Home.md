## Respuestas de los puntos 5 y 6 del tp03-2022

### 5)- ¿Qué es una wiki?¿Para que suele usarse?

La Wiki de GitHub nos da la opción de consultar el histórico de cambios en la Wiki de nuestro repositorio, en **Wiki History** podremos ver la lista de las acciones realizadas en las páginas de nuestra Wiki, comparar versiones y recuperar cambios.

GitHub nos permite clonar la Wiki de nuestro repositorio en nuestro repositorio local. Esto nos permitirá trabajar sin conexión con todos los archivos. En conclusión es una alternativa más para centralizar y compartir la documentación (o parte de ella) de nuestros proyectos.

### 6)- cuál es la diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?

La **memoria dinámica** y **memoria estática** es un espacio de memoria reservado para _x_ variable dinámica, **Dinámica** se refiere a que en el transcurso de la ejecución del programa esta memoria puede ir cambiando; **_por ejemplo_** incrementando, como un arreglo, tienes tu arreglo, y en tiempo de ejecución lo llenas. En cambio **Estática** donde esta no se puede cambiar durante el tiempo de ejecución; **_por ejemplo_** una variable asignada a una constante.

>**Algunas características de memoria dinámica y estática son:**
    
**_Memoria Dinámica:_**
1. Define el tamaño del espacio de memoria necesario para el programa en tiempo de ejecución.
2. El tamaño de los elementos pueden cambiar durante la ejecución del programa.
3. Esta se almacena en un espacio de memoria llamado **heap** que se localiza en la región de memoria que esta encima del **stack**.
4. Luego de utilizar esta memoria debe ser liberada, en el lenguaje **C** utilizaremos la función **free()**.

**_Memoria Estática:_**
1. Define la cantidad de memoria necesaria para un programa durante el tiempo de compilación.
2. El tamaño no puede cambiar durante el tiempo de ejecución del programa.
3. La memoria estática se libera cuando el programa finaliza su ejecución.