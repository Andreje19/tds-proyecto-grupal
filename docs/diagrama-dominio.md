# Diagrama de clases del dominio
## 1. Introducción
Para la elaboración del diagrama de dominio hemos partido de los requisitos encontrados en el enunciado de la práctica y de las [historias de usuario](historias-usuario.md)
que hemos definido a partir de esos mismos requisitos. Durante el desarrollo del diagrama, tomamos como referencia el modelo de dominio de *AppMusic*, trabajado en las sesiones de prácticas.

Con el objetivo de facilitar la comprensión del diagrama, hemos representado únicamente los atributos, operaciones, servicios y repositorios que consideramos más relevantes.
Los detalles relativos a la interfaz gráfica, la persistencia y los patrones de diseño se desarrollarán en sus correspondientes apartados de la documentación.

![Diagrama de clases de Gestión de Gastos](Imagenes/diagrama-dominio.png)

## 2. Decisiones de modelado
### a. Gestión de gastos y categorías
Hemos decidido utilizar una única clase `Gasto` para representar tanto los gastos personales como los compartidos, puesto que ambos comparten los mismos atributos y gran parte de sus operaciones.

Para diferenciarlos, hemos establecido dos relaciones opcionales con las clases `CuentaCompartida` y `Participante`. En caso de tratarse de un gasto compartido,
deberá estar asociado obligatoriamente a una cuenta y a un pagador perteneciente a dicha cuenta. Si se trata de un gasto personal, ambas relaciones permanecerán vacías.

Por otro lado, hemos representado las categorías mediante una clase independiente, lo que nos permite reutilizarlas en diferentes gastos y distinguir las categorías predefinidas de
aquellas creadas por el usuario.

### b. Cuentas compartidas
Cada cuenta compartida estará formada por al menos dos participantes, que no podrán añadirse ni eliminarse una vez creada la cuenta.

Hemos utilizado una **relación de composición** entre `CuentaCompartida` y `Participante`, ya que cada participante pertenece a una única cuenta y su existencia
depende de esta. De esta forma, una persona podrá participar en diferentes cuentas con saldos independientes.

Para representar los diferentes tipos de reparto hemos utilizado el atributo `tipoReparto` de la clase `CuentaCompartida` y el atributo opcional `porcentaje` de la
clase `Participante`. Por defecto, el reparto será equitativo, pero en caso de establecerse un reparto proporcional, los porcentajes deberán ser mayores o iguales a cero y sumar exactamente el `100%`.

Por último, hemos decidido representar el saldo como un atributo derivado, puesto que puede calcularse a partir de los gastos registrados y la parte que le 
corresponde asumir a cada participante. Siguiendo el patrón *Experto* de GRASP, hemos asignado esta responsabilidad a `CuentaCompartida`, ya que dispone de la 
información necesaria para realizar dicho cálculo.

### c. Filtrado de gastos
Para el filtrado de gastos, hemos decidido agrupar en una misma clase, `FiltroGastos`, los diferentes criterios de filtrado que se especifican en el enunciado, 
ya que estos podrán utilizarse tanto individualmente como de forma conjunta.
En el caso de los meses y las categorías, hemos establecido una multiplicidad de `0..*`, ya que el usuario podrá seleccionar ninguna, una o varias opciones a aplicar.

En cuanto a las fechas de inicio y fin, ambas tendrán una multiplicidad de `0..1`, puesto que únicamente serán necesarias cuando el usuario quiera filtrar los
gastos por un intervalo de fechas concreto.

### d. Alertas y notificaciones
Para representar los límites de gasto y los avisos generados al superarlos, hemos utilizado las clases `Alerta` y `Notificacion`, respectivamente. De esta forma, una
misma alerta podrá generar varias notificaciones, que quedarán almacenadas para que el usuario pueda consultarlas posteriormente. Además, para poder configurar 
tanto alertas generales como específicas de una categoría, hemos usado una asociación opcional entre `Alerta` y `Categoria`.

La diferencia entre una alerta semanal y una mensual reside en el intervalo de fechas que se tendrá en cuenta a la hora de calcular el gasto acumulado. Por ese
motivo, decidimos aplicar el patrón *Estrategia* mediante la interfaz `EstrategiaPeriodo`, que implementarán las clases `PeriodoSemanal` y `PeriodoMensual`.

### e. Controlador, servicios y repositorios
Puesto que el usuario podrá registrar, modificar y eliminar gastos tanto desde la interfaz gráfica como desde la línea de comandos, hemos decidido utilizar un
mismo controlador, `ControladorGastos`, para ambas interfaces. De esta forma, evitamos implementar las operaciones por duplicado.

Para que el controlador no tenga que asumir demasiadas responsabilidades, hemos definido las clases `ImportacionGastos` y `ServicioAlertas`, que se encargarán de la importación de gastos desde ficheros
externos y de la gestión de alertas, respectivamente.

Por último, hemos optado por utilizar el patrón *Repositorio* para separar la lógica de negocio del acceso a la base de datos. Para simplificar el 
diagrama, hemos incluido solamente los dos repositorios principales de la aplicación, `RepositorioGastos` y `RepositorioCuentas`.
