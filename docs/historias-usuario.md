# Historias de usuario

## 1\. Gestión de gastos personales

### Historia 01. Registrar un gasto

**Como** usuario,

**quiero** registrar un gasto indicando su importe,
fecha y categoría,

**para** llevar un control de gastos personales.

#### Criterios de aceptación

* El importe debe ser superior a cero.
* La fecha debe ser válida.
* La categoría debe estar especificada y existir en el sistema.
* El gasto debe almacenarse de forma persistente.



### Historia 02. Modificar un gasto

**Como** usuario,

**quiero** modificar los datos de un gasto,

**para** corregir posibles errores.

#### Criterios de aceptación

* El usuario debe poder modificar el importe, la fecha y la categoría de un gasto existente.
* Los nuevos valores deben cumplir las mismas validaciones que en el registro de un gasto.
* Los cambios deben almacenarse de forma persistente.



### Historia 03. Eliminar un gasto

**Como** usuario,

**quiero** eliminar un gasto registrado,

**para** mantener un registro correcto de mis datos.

#### Criterios de aceptación

* El usuario debe poder seleccionar el gasto que se desea eliminar.
* El gasto eliminado debe desaparecer del listado de gastos.
* La eliminación de dicho gasto debe ser persistente.
* Los cálculos que se vean afectados deben actualizarse.



### Historia 04. Crear una categoría

**Como** usuario,

**quiero** crear nuevas categorías para los gastos,

**para** poder organizar los gastos según mis necesidades.

#### Criterios de aceptación

* El nombre de la categoría no puede estar vacío.
* No pueden existir dos categorías con el mismo nombre.
* La nueva categoría debe estar disponible al registrar o modificar gastos.
* La categoría debe almacenarse de forma persistente.



### Historia 05. Utilizar categorías existentes

**Como** usuario,

**quiero** disponer de categorías predefinidas y personalizadas,

**para** clasificar mis gastos fácilmente.

#### Criterios de aceptación

* El sistema debe ofrecer categorías predefinidas y mostrar junto a ellas las categorías personalizadas que haya creado el usuario.
* El usuario debe poder seleccionar cualquiera de las categorías al registrar o modificar un gasto.



## 2\. Consulta y visualización de gastos

### Historia 06. Consultar los gastos

**Como** usuario,

**quiero** consultar mis gastos en una tabla o listado,

**para** revisar mis gastos registrados.

#### Criterios de aceptación

* Deben mostrarse el importe, la fecha y la categoría de cada uno de los gastos.
* El listado debe reflejar las incorporaciones, modificaciones y eliminaciones realizadas sobre los gastos.
* Los gastos guardados deben seguir disponibles para su consulta al reiniciar la aplicación.



### Historia 07. Ver los gastos de forma gráfica

**Como** usuario,

**quiero** ver mis gastos mediante gráficos,

**para** comprender cómo se distribuyen entre las distintas categorías.

#### Criterios de aceptación

* El sistema debe mostrar al menos un tipo de gráfico de gastos, de barras o circular.
* El valor representado por cada categoría debe corresponder a la suma de los importes de sus gastos.
* Los gráficos deben respetar los filtros activos.



### Historia 08. Filtrar gastos por meses

**Como** usuario,

**quiero** filtrar los gastos por meses,

**para** consultar los gastos durante determinados meses.

#### Criterios de aceptación

* El usuario debe poder seleccionar uno o varios meses.
* Solo deben mostrarse los gastos correspondientes a los meses seleccionados.
* Los resultados deben actualizarse cuando se modifique el filtro.



### Historia 09. Filtrar gastos por intervalo de fechas

**Como** usuario,

**quiero** filtrar los gastos mediante un intervalo de fechas,

**para** consultar los gastos de un periodo cualquiera.

#### Criterios de aceptación

* El usuario debe poder indicar una fecha inicial y una fecha final para el intervalo.
* La fecha inicial no puede ser posterior a la final.
* Solo deben mostrarse los gastos comprendidos en el intervalo, incluyendo los extremos.



### Historia 10. Filtrar gastos por categoría

**Como** usuario,

**quiero** filtrar mis gastos por una o varias categorías,

**para** consultar los gastos relacionados con determinadas categorías.

#### Criterios de aceptación

* El usuario debe poder seleccionar una o varias categorías.
* Solo deben mostrarse los gastos pertenecientes a alguna de las categorías seleccionadas.
* Los resultados deben actualizarse cuando se modifique el filtro.



### Historia 11. Combinar filtros

**Como** usuario,

**quiero** combinar diferentes filtros de gastos,

**para** realizar consultas más específicas.

#### Criterios de aceptación

* Debe ser posible combinar filtros por mes, intervalos de fechas y categorías.
* Los gastos obtenidos deben satisfacer todos los tipos de filtro activos.
* Los resultados del filtrado deben aplicarse tanto al listado como a los gráficos.
* El usuario debe poder desactivar los filtros aplicados.



## 3\. Alertas y notificaciones

### Historia 12. Configurar una alerta general

**Como** usuario,

**quiero** establecer un límite de gasto semanal o mensual,

**para** controlar mis gastos totales.

#### Criterios de aceptación

* El usuario debe poder establecer un importe límite.
* El importe límite debe ser superior a cero.
* Debe poder seleccionarse una periodicidad semanal o mensual.
* La alerta debe tener en cuenta todos los gastos incluidos en su ámbito de aplicación.
* La configuración de la alerta debe almacenarse de forma persistente.



### Historia 13. Configurar una alerta por categoría

**Como** usuario,

**quiero** establecer un límite de gastos asociado a una categoría,

**para** controlar mis gastos de una categoría determinada.

#### Criterios de aceptación

* El usuario debe poder seleccionar una categoría existente.
* Debe poder establecer un importe límite positivo.
* Debe poder seleccionarse una periodicidad semanal o mensual.
* Únicamente deben contabilizarse los gastos pertenecientes a la categoría seleccionada.
* La configuración de la alerta debe almacenarse de forma persistente.



### Historia 14. Recibir una notificación

**Como** usuario,

**quiero** recibir una notificación cuando supere un límite de gasto establecido,

**para** saber cuándo estoy excediendo mi presupuesto.

#### Criterios de aceptación

* El sistema debe comprobar las alertas aplicables al incorporar o modificar gastos, incluidos los importados.
* Debe calcularse el importe acumulado durante el periodo correspondiente.
* Si el importe acumulado supera el límite establecido, debe generarse una notificación.
* El usuario debe poder leer la notificación generada.
* La notificación debe almacenarse de forma persistente.



### Historia 15. Consultar el historial de notificaciones

**Como** usuario,

**quiero** consultar las notificaciones generadas anteriormente,

**para** revisar cuándo he superado mis límites de gasto.

#### Criterios de aceptación

* El usuario debe poder consultar un historial de notificaciones.
* Deben mostrarse la fecha de generación y la alerta que originó cada notificación.
* Las notificaciones deben seguir disponibles después de haber sido leídas y al volver a abrir la aplicación.



## 4\. Cuentas de gastos compartidas

### Historia 16. Crear una cuenta compartida equitativa

**Como** usuario,

**quiero** crear una cuenta compartida con varias personas,

**para** repartir equitativamente los gastos comunes.

#### Criterios de aceptación

* El usuario debe poder indicar el nombre de la cuenta y los nombres de sus participantes.
* La cuenta compartida debe estar formada por al menos dos participantes.
* El reparto debe ser equitativo por defecto. Todos los participantes deben asumir la misma proporción de cada gasto.
* El saldo inicial de cada participante debe ser cero.
* La lista de participantes no debe poder modificarse después de crear la cuenta.
* La cuenta debe almacenarse de forma persistente.



### Historia 17. Crear una cuenta compartida proporcional

**Como** usuario,

**quiero** establecer el porcentaje de gasto que debe asumir cada participante de una cuenta compartida,

**para** repartir los gastos según las proporciones acordadas.

#### Criterios de aceptación

* El usuario debe poder indicar el porcentaje de cada participante al crear la cuenta.
* Los porcentajes no pueden ser negativos y su suma debe ser igual al 100 %.
* El saldo inicial de cada participante debe ser cero.
* La lista de participantes no debe poder modificarse después de crear la cuenta.
* La cuenta y los porcentajes deben almacenarse de forma persistente.



### Historia 18. Gestionar gastos de una cuenta compartida

**Como** usuario,

**quiero** registrar, modificar y eliminar gastos de una cuenta compartida,

**para** mantener un registro actualizado de los gastos comunes.

#### Criterios de aceptación

* Cada gasto compartido debe estar asociado a una cuenta.
* Para cada gasto debe indicarse su importe, fecha, categoría y quién lo ha pagado.
* La persona que ha pagado el gasto debe pertenecer a la cuenta.
* El gasto debe repartirse según las proporciones establecidas en la cuenta.
* Los saldos deben actualizarse al registrar, modificar o eliminar un gasto.
* Los cambios deben almacenarse de forma persistente.



### Historia 19. Consultar los saldos de una cuenta compartida

**Como** usuario,

**quiero** consultar el saldo pendiente de cada participante,

**para** saber cuánto debe pagar o recibir cada persona.

#### Criterios de aceptación

* El usuario debe poder seleccionar una cuenta compartida y consultar el saldo de cada participante.
* Un saldo positivo indica dinero pendiente de recibir, un saldo negativo indica dinero pendiente de pagar y un saldo igual a cero indica que no hay importe pendiente.
* Los saldos deben reflejar la diferencia entre lo pagado y la parte del gasto que corresponde a cada participante, tanto en el reparto equitativo como en el proporcional.
* La suma de los saldos de todos los participantes debe ser igual a cero.



## 5\. Importación de datos

### Historia 20. Importar gastos desde un fichero externo

**Como** usuario,

**quiero** importar gastos desde un fichero externo,

**para** incorporarlos sin introducirlos manualmente.

#### Criterios de aceptación

* El usuario debe poder seleccionar un fichero para importar.
* El sistema debe admitir el CSV de ejemplo proporcionado por el profesorado.
* El sistema debe distinguir los gastos personales de los compartidos e identificar la cuenta y el pagador cuando corresponda.
* El sistema debe detectar e informar de los datos incorrectos que impidan la importación.
* El sistema debe estar preparado para incorporar nuevos formatos de importación sin modificar la lógica general de gestión de datos.
* Los gastos importados deben almacenarse de forma persistente y estar disponibles para su consulta.



## 6\. Interfaz de línea de comandos

### Historia 21. Registrar un gasto desde la terminal

**Como** usuario,

**quiero** registrar un gasto mediante la línea de comandos,

**para** añadir gastos sin abrir la interfaz gráfica.

#### Criterios de aceptación

* El usuario debe poder indicar el importe, la fecha y la categoría mediante un comando.
* Deben aplicarse las mismas validaciones que en la interfaz gráfica.
* El sistema debe informar del resultado de la operación.
* El gasto debe almacenarse de forma persistente y poder consultarse desde la interfaz gráfica.



### Historia 22. Modificar un gasto desde la terminal

**Como** usuario,

**quiero** modificar un gasto mediante la línea de comandos,

**para** corregir sus datos sin abrir la interfaz gráfica.

#### Criterios de aceptación

* El usuario debe poder identificar el gasto y modificar su importe, su fecha y su categoría mediante un comando.
* Deben aplicarse las mismas validaciones que en la interfaz gráfica.
* El sistema debe informar del resultado de la operación.
* Los cambios deben almacenarse de forma persistente y reflejarse en la interfaz gráfica.



### Historia 23. Eliminar un gasto desde la terminal

**Como** usuario,

**quiero** eliminar un gasto mediante la línea de comandos,

**para** retirar un registro incorrecto sin abrir la interfaz gráfica.

#### Criterios de aceptación

* El usuario debe poder identificar mediante un comando el gasto que desea eliminar.
* El sistema debe informar del resultado de la operación.
* La eliminación debe almacenarse de forma persistente.
* El gasto eliminado debe dejar de aparecer en las consultas de la aplicación.

