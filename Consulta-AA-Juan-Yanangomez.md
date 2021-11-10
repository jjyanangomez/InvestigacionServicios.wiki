Nombre: Juan José Yanangomez Salinas

Fecha: 03/11/2021

## ¿Qué es un estilo Arquitectónico?
En el desarrollo de software un estilo arquitectónico es un conjunto de decisiones de diseño arquitectural que son aplicables en un contexto de desarrollo específico, restringen las decisiones de diseño de un sistema a ese contexto y plantean como objetivo ciertas cualidades para el sistema resultante.
Establecen un vocabulario común, donde se dan nombres a los componentes y conectores, así como a los elementos de datos establecen un conjunto de reglas de configuración, como la topología del sistema Definen una semántica para las reglas de composición de los elementos Posibilitan el análisis de los sistemas construidos sobre el estilo.
### Tipos:
* Arquitectura Centrada en Datos: Un almacén de datos se encuentra en el centro de esta arquitectura, otro componente tiene acceso a él y cuentan con la opción de gestionar los datos de ese almacén. El software cliente tiene acceso a un almacén central, en algunos casos este es pasivo, el software cliente accede a los datos independientemente de cualquier cambio hecho en los datos o las acciones de otro software cliente.
* Arquitectura de Flujo de Datos: Es una arquitectura de computadores que contrasta directamente con la tradicional Arquitectura de von Neumann o de estructuras de control.
* Arquitectura de Llamada y retorno: Descomposición jerárquica en subrutinas (componentes) que solucionan una tarea o función definida. Los datos son pasados como parámetros y el manejador principal proporciona un ciclo de control sobre las subrutinas. Reflejan la estructura del lenguaje de programación.
* Arquitectura Orientada a Objetos: Los componentes de un sistema encapsulan los datos y las operaciones que se deben realizar para manipular los datos. La comunicación y la coordinación entre componentes se consiguen a través del paso de mensaje. La representación de los datos y sus operaciones primitivas asociadas son encapsuladas en un tipo de dato abstracto u objeto.
* Arquitectura Estratificada: Se crean diferentes capas y cada una realiza operaciones que progresivamente se aproximan más al cuadro de instrucciones de la máquina. En la capa externa, los componentes sirven a las operaciones de interfaz de usuario. En la capa interna, los componentes realizan operaciones de interfaz del sistema. Las capas intermedias proporcionan servicios de utilidad y funciones de software de aplicaciones.


## ¿Qué es Estilo basado en servicios?
### Topologia

La topología básica de la arquitectura basada en servicios sigue una estructura distribuida en capas macro que consta de una interfaz de usuario implementada por separado, servicios generales remotos implementados por separado y una base de datos monolítica.

Los servicios dentro de este estilo de arquitectura son típicamente "porciones de una aplicación" que son independientes y se despliegan por separado. Los servicios se implementan normalmente de la misma manera que lo haría cualquier aplicación monolítica (como un archivo EAR, un archivo WAR o un ensamblado).

Un aspecto importante de la arquitectura basada en servicios es que normalmente utiliza una base de datos compartida de forma centralizada. Esto permite que los servicios aprovechen las consultas SQL y las uniones de la misma manera que lo haría una arquitectura en capas monolítica tradicional. Debido a la pequeña cantidad de servicios (4 a 12), las conexiones de bases de datos no suelen ser un problema en la arquitectura basada en servicios. 
Sin embargo, los cambios en la base de datos pueden ser un problema.

### Variantes de Topologia

* La interfaz de usuario monolítica única
* Dominios de interfaz de usuario

### Diseño y granularidad del servicio

Los servicios de dominio en una arquitectura basada en servicios generalmente son de grano grueso, cada servicio de dominio generalmente se diseña utilizando un estilo de arquitectura en capas que consta de una capa de fachada API, una capa empresarial y una capa de persistencia.
Independientemente del diseño del servicio, un servicio de dominio debe contener algún tipo de fachada de acceso a la API con la que interactúa la interfaz de usuario para ejecutar algún tipo de funcionalidad comercial. La fachada de acceso a la API generalmente asume la responsabilidad de 
organizar la solicitud comercial desde la interfaz de usuario.

### Particionamiento de bases de datos

Los servicios dentro de una arquitectura basada en servicios generalmente comparten una única base de datos monolítica debido a la pequeña cantidad de servicios (4 a 12) dentro de un contexto de aplicación dado. Este acoplamiento de la base de datos puede presentar un problema con respecto a los cambios en el esquema de la tabla de la base de datos. Si no se realiza correctamente, un cambio de esquema de tabla puede afectar potencialmente a todos los servicios, lo que hace que los cambios de base de datos sean una tarea muy costosa en términos de esfuerzo y coordinación.

## ¿Qué es Estilo orientado a servicios?
La arquitectura orientada a los servicios o en sus siglas en inglés (SOA) es un tipo de diseño de software que permite reutilizar sus elementos gracias a las interfaces de servicios que se comunican a través de una red con un lenguaje común. La SOA integra los elementos del software que se implementan y se mantienen por separado, y permite que se comuniquen entre sí y trabajen en conjunto para formar aplicaciones de software en distintos sistemas.
Como Funciona: En este tipo de arquitectura, los servicios se comunican por medio de un sistema "sin conexión directa". Se trata de un método para interconectar los elementos en un sistema o una red, de manera que puedan transmitir información o coordinar un proceso empresarial, mientras se reduce la dependencia entre ellos. Como consecuencia, se crea una nueva aplicación.

Entre sus principales características destacan:

*  Su flexibilidad, que permite la reutilización.

*  Su versatilidad, que hace posible que los servicios puedan ser consumidos por los clientes en aplicaciones o procesos de negocio distintos.

*  Sus posibilidades, que optimizan el trabajo con datos y su coordinación.

## Microservicios
Los microservicios son un enfoque arquitectónico y organizativo para el desarrollo de software donde el software está compuesto por pequeños servicios independientes que se comunican a través de API bien definidas. Los propietarios de estos servicios son equipos pequeños independientes.
Este enfoque de desarrollo de software valora el nivel de detalle, la sencillez y la capacidad para compartir un proceso similar en varias aplicaciones. Es un elemento fundamental de la optimización del desarrollo de aplicaciones hacia un modelo nativo de la nube.
### Beneficios: 
-	Aplicaciones listas para comercializarse más rápidamente
-	Gran capacidad de expansión
-	Capacidad de recuperación
-	Facilidad de implementación
-	Accesibilidad
-	Aplicaciones más abiertas


## Bibliografias
* http://blog.osoft.es/index.php/2016/03/24/estilos-y-patrones-de-arquitecturas-de-software/
* https://www.redhat.com/es/topics/microservices/what-are-microservices
* https://www.javiergarzas.com/2015/06/microservicios.html
* https://blog.powerdata.es/el-valor-de-la-gestion-de-datos/bid/394442/qu-es-la-arquitectura-orientada-a-servicios-soa?fbclid=IwAR1JzdU11U6Psp0yoIW7B0u_BiodXaV3w52UwzpXQGpt2djBiL3PVGTCe-E
* https://www.ecured.cu/Estilos_arquitect%C3%B3nicos

