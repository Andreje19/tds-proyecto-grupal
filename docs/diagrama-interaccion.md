# Diagrama de interacción

## 1\. Introducción

Para la elaboración del diagrama de interacción hemos seleccionado la historia de usuario 01, **Registrar un gasto**, definida en el documento de \[historias de usuario](historias-usuario.md).

Hemos elegido esta funcionalidad por ser una de las principales operaciones de la aplicación y porque permite representar la interacción entre la interfaz gráfica, el controlador, el repositorio y el servicio de alertas.



## 2\. Diagrama de secuencia

!\\\[Diagrama de interacción del registro de un gasto](Imagenes/diagrama-interaccion.png)



## 3\. Participantes

* **Usuario:** introduce los datos del gasto y solicita su registro.
* **VistaRegistroGasto:** recoge los datos introducidos por el usuario y muestra el resultado de la operación.
* **ControladorGastos:** recibe la solicitud, valida los datos y coordina las operaciones necesarias para registrar el gasto.
* **Gasto:** representa el gasto creado a partir de los datos proporcionados.
* **RepositorioGastos:** se encarga de almacenar el gasto de forma persistente.
* **ServicioAlertas:** comprueba si se ha superado alguno de los límites de gasto establecidos.



## 4\. Descripción de la interacción

1. El usuario introduce la cantidad, la fecha y la categoría del gasto.
2. La vista recibe la solicitud de registro y la delega en el controlador.
3. El controlador valida los datos proporcionados.
4. Si los datos son válidos:

   * Se crea el objeto **Gasto**.
   * Se almacena mediante **RepositorioGastos**.
   * Se comprueban las alertas mediante **ServicioAlertas**.
   * Se informa al usuario de que el registro se ha realizado correctamente.
5. Si los datos no son válidos, se informa al usuario del error y no se registra el gasto.



## 5\. Decisiones de diseño

Hemos delegado la coordinación del registro en **ControladorGastos**, siguiendo el patrón Controlador de GRASP y evitando que la interfaz gráfica asuma responsabilidades propias de la lógica de negocio.

Al mismo tiempo, hemos utilizado el patrón Repositorio para desacoplar la gestión de gastos del mecanismo de persistencia.

Por último, hemos delegado la comprobación de las alertas en **ServicioAlertas**, favoreciendo la alta cohesión y evitando asignar responsabilidades adicionales al controlador.

