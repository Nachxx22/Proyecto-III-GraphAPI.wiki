## Listas simplemente enlazadas

Se utilizan para guardar lo _edges_ y _nodos_ del grafo y poder utilizarlos posteriormente, estos en su respectivo orden, dependiendo de como se vayan a utilizar en el futuro.

## Patrón de diseño Builder

Para la creación del grafo se utilizó este patrón, al recibir todos los nodos y los edges se crea un grafo, con un id especifico y único se crea en grafo. Por medio de otras clases se emplea la tarea de elimiar, actualizar y crear ya sea _nodos_ o _edges_.