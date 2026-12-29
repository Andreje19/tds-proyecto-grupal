# Arquitectura de la aplicación
## 1. Organización general
Para la gestión de gastos hemos elegido la arquitectura **Modelo-Vista-Controlador (MVC)** que trabajamos en las prácticas de la asignatura.

El usuario podrá registrar, modificar y eliminar gastos tanto desde la interfaz gráfica como desde la línea de comandos. Hemos decidido que ambas
utilizaran el controlador `ControladorGastos` para aplicar las mismas reglas en las dos interfaces.

## 2. Reparto de responsabilidades
### a. Vista
Los controladores de las pantallas de *JavaFX* forman parte de la vista. Al pulsar el botón de guardar, el controlador de la pantalla recogerá los datos
del formulario y solicitará la operación a `ControladorGastos`. Desde la terminal, el intérprete de comandos hará la misma petición a partir de los
argumentos recibidos.

### b. Controlador de aplicación y servicios
`ControladorGastos` comprobará las precondiciones de cada operación y coordinará el trabajo del modelo, los servicios y los repositorios. Hemos delegado dos
responsabilidades en servicios específicos:

- `ImportacionGastos` --> Leerá ficheros de distintos formatos 
