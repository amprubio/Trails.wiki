Todos los comportamientos heredan de BehaviourNode para una implementación uniforme.
Las clases padres de comportamientos son a efectos prácticos clases virtuales, no se puede crear una Acción, de debe crear un componente que herede de Acción como puede ser el Wait.

## BehaviourNode:
Ofrece la funcionalidad común a todos los comportamientos.
Ayuda a su representación y ejecución.

### Status: Failure, Success, Running y None 
Sirven para que el editor maneje la ejecución de los nodos.
### mUniqueID_, mName_, mPos_ 
Contiene información sobre el nodo, su representación e indentificación.
### mComment_ 
Contiene información del comportamiento que se mostrará al pasar el ratón sobre él.

Los behaviourNodes están compuestos de métodos virtuales que implementarán los componentes y que controlan los estados del nodo.
OnStart, OnReset, Run, OnEnter y OnExit.

![image](https://user-images.githubusercontent.com/18735746/122268633-9998ff80-cedc-11eb-842e-444b58e8bcf0.png)


## Action - Comportamientos simples.
### Wait
Usa un temporizador interno para controlar el tiempo que se ha ejecutado y mientras este no llegue a 0 el nodo devolverá Running (Se ejecutará el nodo), Cuando se agota cambiará el estado a Success permitiendo continuar con los comportamientos que los sigan.

## Composites - Acciones compuestas
### Parallel
Permite la ejecución de multiples acciones simultáneas.
### RandomSelector
Elige entre varias acciones para ejecutarla.
### Selector
Ejecuta una u otra accion basandose en una condición.
### Sequence
Ejecuta acciones en secuencia (Una detrás de otra esperando a su acción anterior).


## Constraints - Condiciones para una acción
### AlwaysFailure
### AlwaysSuccess
### BlackboardConstraint


## Decorators - Comportamientos que modifican la acción
### NodeGroup
### RepeatForever
Repite el mismo comportamiendo indefinidamente
### Repeater
Repite un comportamiento hasta que se cumple una condición
