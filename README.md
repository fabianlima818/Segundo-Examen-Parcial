# Examen Parcial - Estructuras de Datos

## Información del Estudiante
- **Nombre:** Fabián André Lima
- **Carné:** 202500252
- **Curso:** Estructuras de Datos
- **Catedrático:** Ing. Brandon Chitay

## Descripción del Proyecto
Este proyecto implementa una **Lista Doblemente Enlazada Circular** en Java. Cada nodo almacena un dato entero y mantiene una referencia al nodo anterior y al nodo siguiente. Al ser circular, el último nodo apunta nuevamente al primero y el primero apunta al último.

Operaciones implementadas:
- Insertar al inicio
- Insertar al final
- Eliminar al inicio
- Eliminar al final
- Buscar elemento
- Recorrer e imprimir la lista
- Menú interactivo en consola

## Video Explicativo
https://youtu.be/2E70FgZdEi4?si=KvWqZ98Qj6ivjpwi
(*El video sí está publicado, cualquier inconveniente por favor hacermelo saber*)

## Instrucciones de Compilación y Ejecución
```bash
javac Nodo.java ListaDobleCircular.java Main.java
java Main
```

## Resultados
Ejemplo de ejecución:

```text
========================================
 LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 1
Ingrese el valor a insertar al inicio: 10
Elemento insertado al inicio correctamente.
Lista: 10 <-> (circular -> 10)

Seleccione una opción: 2
Ingrese el valor a insertar al final: 20
Elemento insertado al final correctamente.
Lista: 10 <-> 20 <-> (circular -> 10)

Seleccione una opción: 1
Ingrese el valor a insertar al inicio: 5
Elemento insertado al inicio correctamente.
Lista: 5 <-> 10 <-> 20 <-> (circular -> 5)

Seleccione una opción: 5
Ingrese el valor a buscar: 10
Resultado: elemento encontrado.

Seleccione una opción: 4
Elemento eliminado al final correctamente.
Lista: 5 <-> 10 <-> (circular -> 5)

Seleccione una opción: 3
Elemento eliminado al inicio correctamente.
Lista: 10 <-> (circular -> 10)

Seleccione una opción: 6
Lista: 10 <-> (circular -> 10)
```


## Estructura del Proyecto
| Archivo | Descripción |
|---------|-------------|
| `Nodo.java` | Define la estructura de cada nodo de la lista |
| `ListaDobleCircular.java` | Implementa todas las operaciones de la lista doblemente enlazada circular |
| `Main.java` | Contiene el menú interactivo y la ejecución principal del programa |
| `README.md` | Documentación requerida para el repositorio |
