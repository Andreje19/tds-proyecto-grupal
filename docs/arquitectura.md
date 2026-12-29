# Arquitectura de la aplicación
## 1. Organización general
Para la gestión de gastos hemos elegido la arquitectura **Modelo-Vista-Controlador (MVC)** que trabajamos en las prácticas de la asignatura.

El usuario podrá registrar, modificar y eliminar gastos tanto desde la interfaz gráfica como desde la línea de comandos. Hemos decidido que ambas
utilicen el controlador `ControladorGastos` para aplicar las mismas reglas en las dos interfaces.

## 2. Reparto de responsabilidades
### a. Vista
Los controladores de las pantallas de *JavaFX* forman parte de la vista. Al pulsar el botón de guardar, el controlador de la pantalla recogerá los datos
del formulario y solicitará la operación a `ControladorGastos`. Desde la terminal, el intérprete de comandos hará la misma petición a partir de los
argumentos recibidos.

### b. Controlador de aplicación y servicios
`ControladorGastos` comprobará las precondiciones de cada operación y coordinará el trabajo del modelo, los servicios y los repositorios. Hemos delegado dos
responsabilidades en servicios específicos:

- `ImportacionGastos` → Leerá ficheros de distintos formatos y convertirá
sus datos a una representación común. Los gastos importados pasarán por
las mismas validaciones que los registrados a mano.

- `ServicioAlertas` → Comprobará las alertas al registrar o modificar
gastos, incluidos los importados. Consultará el total del periodo y,
si la alerta tiene una categoría asociada, solo contará los gastos de
esa categoría. Cuando se supere el límite, generará una notificación
que quedará almacenada en el historial.

### c. Modelo
Las entidades del [diagrama de dominio](diagrama-dominio.md) se encargarán de las reglas del negocio. Mientras que `CuentaCompartida` calcula los 
saldos a partir de los pagos y del reparto acordado, `Alerta` comprobará si el importe acumulado supera el límite.

### d. Persistencia
Para la persistencia, hemos optado por definir los repositorios como interfaces. Sus implementaciones se encargarán de consultar y actualizar la 
base de datos mediante *JDBC*.

Por ejemplo, `RepositorioGastos` permitirá almacenar y consultar gastos, mientras que `RepositorioCuentas` permitirá recuperar información
sobre las cuentas compartidas.

### e. Configuración
La clase `Configuracion`, implementada mediante el patrón *Singleton*, creará los repositorios y servicios y los pasará al constructor de
`ControladorGastos`. Esto nos permitirá probar el controlador con repositorios en memoria sin modificar su código ni conectarnos a la base de datos.

## 3. Decisiones de diseño

