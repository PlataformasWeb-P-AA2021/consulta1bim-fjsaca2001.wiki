# Neo4j
La base de datos NoSQL está orientada a grafos que están formados por nodos y aristas.
El uso de Neo4j es internacional, ya que sus usos se dan en empresas como eBay, IBM, Microsoft, entre otros. Con fines como logística, análisis de impacto y la exploración de datos.
Arquitectura: En la actualidad cuenta con 2 tipos: 
1. **High Avaliable Cluster**: Garantiza al máximo la accesibilidad a los datos, aunque varios nodos caigan.
2. **Casual Cluster**: Data de mayor accesibilidad a la base de datos y una mayor eficiencia de las operaciones de lectura con la descalificación de nodos, que está en diferentes espacios.
## **High Avaliable Cluster**
* Un clauser está compuesto por un máster con 0 o más instancias secundarias.
* Todas las instancias tienen una copia de toda la base de datos. 
* Todas las instancias (secundarias) se comunican constantemente para (comunicarse) coordinarse, y saber su estado.
* Las instancias secundarias se comunican con las primarias para la actualización de datos. 
* Las lecturas se hacen sobre cualquier instancia.
* Las escrituras pueden hacerse en cualquier instancia si es en una instancia primaria se propaga a las secundarias, si es en una secundaria, no es una escritura exitosa y debe estar actualizada.
* Si la principal falla las secundarias ocupan su lugar pero solo 1.
## Casual Cluster 
Cuenta con 2 componentes: 
1. **Core Servers**: Guarda los datos con el protocolo se efectúa raft, es exitosa si más de 1 corre con éxito.
2. **Read Replicas**: Escala la carga de trabajo de lectura con réplica de los datos. 

Esta arquitectura garantiza que un cliente vea los datos que el mismo escribió.
Se solicita un bookmark que sirve como subsecuentes transacciones con esto se garantiza que el cliente solo pueda leer.
* **Nodos**: son entidades en un concepto único.
* **Relaciones**: son las conexiones entre nodos.
* **Modelo de datos**: Se usan para agrupar.
* **Criterios de diseño**: Crea una gráfica que exprese las preguntas que queremos hacer.
## Lenguaje de consulta y manipulación de datos Cypher
Es un lenguaje de inserción, consulta y borrado de datos creado por Neo4j basado e SQL.
### Tipos de datos 
* **Básicos**: booleano, integer, float, string, list, map.
* **Estructura**: Node (nodo), Relationship (relación y propie), path (ruta del grafo).                      

> También se puede crear relaciones con el create las mismas que deben ejecutarse juntas para poder acceder a las variables temporales que apuntan a los diferentes nodos. 

`CREATE (valTemp)[:relación{atributo:[valor]}]->(valTemp2), (valTempo2)[:relación{atributo:[valor]}]->(valTemp)`

> Se puede realizar consultas con el operador MATCH con condiciones sobre los datos y sus relaciones.
Debemos tener cuidado al no enviar ninguna etiqueta, al pasar esto devolverá tofos los nodos

`MATCH (variableAlmacena : etiqueta)RETURN variableAlmacena`

`MATCH(p:persona)RETURN p`

> Si queremos mostrar solo algunos campos podemos hacer lo siguiente

`MATCH(p:persona)RETURN p.nombre, p.anio`

> Así mismo podemos realizar condiciones, por ejemplo: 

`MATCH(p.persona) WHERE p.nombre=’Juan’ RETURN p.nombre, p.anio`

También podemos realizar condiciones anidadas con los operadores como: **AND**(Todas las condiciones), **OR**(Una u Otra) y **XOR**(Una u Otra, pero no las dos). Podemos realizar comparativas entre los valores con los signos igual (=), distinto de (<>), mayor (>), mayor o igual (>=), menor (<), menor o igual (<=).

Al igual que SQL contamos con otros operadores como (Todos estos operadores funcionan con el comando MATCH):

![Tipos de datos](https://github.com/PlataformasWeb-P-AA2021/consulta1bim-fjsaca2001/blob/main/datosNeo4j.png?raw=true)

**También podemos tener restricciones**
* De unicidad: No pueden repetirse los valores entre nodos

`CREATE CONSTRAINT ON (p:persona) ASSERT p.nif IS UNIQUE`

* De existencia: Obliga a todos los nodos a tener un valor en esa propiedad

`CREATE CONSTRAINT ON (p:persona) ASSERT exist (p.nombre)`

* De clave: Obliga a que una propiedad o un conjunto de estas existen y sean únicas es parecida a una llave primaria. 

`CREATE CONSTRAINT ON (p:persona) ASSERT p.id IS NODE KEY`

**Creación de Índices**
* Simples: Somo una propiedad es parte del índice.

`CREATE INDEX ON: persona (dni)`

* Compuesto: Varias propiedades forman parte del índice

`CREATE INDEX ON: persona (nombre, fecha)`

![Ventajas/Desventajas](https://github.com/PlataformasWeb-P-AA2021/consulta1bim-fjsaca2001/blob/main/Neo4j.png?raw=true)

## Conclusiones
1. El modelo NoSQL orientada a grafos es un cuchillo de doble filo, ya que por una parte es bueno y te ofrece ciertas características necesarias para el manejo de datos, pero en este caso Neo4j no es un lenguaje estandarizado lo que hace complicado el cambio de motor. 
2. Al usar algún motor de SQL y pasar a usar Cypher es un cambio suave, ya que algunas instrucciones se usan en la mayoría de los motores SQL lo que hace que sea un poco más fácil su uso
3. Es importante también conocer nuevos motores, ya que empresas de alto nivel están apostando por ellas, aunque no sean estandarizadas se las usa. 
