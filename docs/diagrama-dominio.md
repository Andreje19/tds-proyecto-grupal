# Diagrama de clases del dominio
## 1. Introducción
Para la elaboración del diagrama de dominio hemos partido de los requisitos encontrados en el enunciado de la práctica y de las [historias de usuarios](historias-usuario.md)
que hemos definido en base a esos mismos requisitos. Durante el desarrollo del diagrama, tomamos como referencia el modelo de dominio de *AppMusic*, trabajado en las sesiones de prácticas.

Con el objetivo de facilitar la comprensión del diagrama, hemos representado únicamente los atributos, operaciones, servicios y repositorios que consideramos más relevantes.
Los detalles relativos a la interfaz gráfica, persistencia y los patrones de diseño se desarrollarán en sus correspondientes apartados de la documentación.

![Diagrama de clases de Gestión de Gastos](Imagenes/diagrama-dominio.png)

## 2. Decisiones de modelado
### a. Gestión de gastos y categorías
Hemos decidido utilizar una única clase `Gasto` para representar tanto los gastos personales como los compartidos, puesto que ambos comparten los mismos atributos y gran parte de sus operaciones.

Para diferenciarlos hemos establecido dos relaciones opcionales con las clases `CuentaCompartida` y `Participante`. En caso de tratarse de un gasto compartido,
deberá estar asociado obligatoriamente a una cuenta y a un pagador perteneciente a dicha cuenta. Si se trata de un gasto personal ambas relaciones permanecerán vacías.

Por otro lado

