## Bitácora
By Valeria Morales 

_**5/11/2019**_ 

Se llevo a cabo la primera reunion grupal donde se discutieron las tareas principales del proyecto y se realizo la division de algunas labores iniciales, entre estas: generar el html, implementación de grafos, enviar la información al grafo, entre otras. Ese mismo día se implementaron las funciones principales del grafo, como por ejemplo: la clase Graph, GraphNode y Edge. 

_**6/11/2019**_
Se inició la investigación sobre servidores y aplicaciones que serán necesarias para el desarrollo del proyecto, además se optimizaron algunas funciones del grafo.


_**13/11/2019**_ 

Se realizo la segunda reunion grupal donde se logro implementar el uso de llaves generadas de manera random mediante una variable UUID para reconocer y posteriormente realizar la búsqueda de nodos y edges con su respectivo índice. Además de esto se comenzó a desarrollar la función para eliminar nodos. Para la búsqueda de nodos y edges se creo un nuevo método en la clase graph que reciba una llave y recorra el los nodos o edges del grafo, los cuales se encuentran en listas enlazadas hasta encontrar el objeto de igual identificación. 

_**14/11/2019**_
	Se corrigieron algunos bugs en el código del grafo relacionados al retorno de respuestas. De la misma manera se verificó que el grafo guardara los valores de los nodos y de los edges, así como sus respectivos atributos


_**20/11/2019**_  

Se actualizo la función para eliminar nodos donde se consiguió que se eliminara el respectivo nodo del grafo y así mismo los edges que tienen relación al nodo eliminado, ya sea como origen o como destino. 

_**21/11/2019**_  

Se llevo a cabo la tercera reunion de equipo, en esta ocasión se tenia como objetivo unificar el trabajo realizado en JSON con la programación de los grafos en Java. Conjunto a esto se requería realizar arreglos de determinados bugs relacionados a la implementación de JSON. En relación a los grafos se incorporo una función que recolecte listas de tipo JSONArray y los convierta en nuevos elementos de un grafo, ya sean nodos o edges. Tambien se hicieron avances en la documentación JavaDocs.

_**22/11/2019**_

Hubo una última reunion del equipo de trabajo en la cual se discutió acerca de las partes faltantes del proyecto. En este caso se busco avanzar en la interfaz de los grafos y en la solución de bugs en el servidor. Durante la reunion también se realizo el anexo de la investigación y se continuo trabajando en los grafos. Posteriormente se buscó finalizar con la documentación y tratar de solucionar los errores al ingresar información desde el servidor a Java. 