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


## ¿Qué es Estilo basado en componentes?
Una arquitectura basada en componentes describe una aproximación de ingeniería de software al diseño y desarrollo de un sistema. Esta arquitectura se enfoca en la descomposición del diseño en componentes funcionales o lógicos que expongan interfaces de comunicación bien definidas. Esto provee un nivel de abstracción mayor que los principios de orientación por objetos y no se enfoca en asuntos específicos de los objetos como los protocolos de comunicación y la forma como se comparte el estado.

El estilo de arquitectura basado en componentes tiene las siguientes características:

* Es un estilo de diseño para aplicaciones compuestas de componentes individuales.
* Pone énfasis en la descomposición del sistema en componentes lógicos o funcionales que tienen interfaces bien definidas.
* Define una aproximación de diseño que usa componentes discretos, los que se comunican a través de interfaces que contienen métodos, eventos y propiedades.
### Principios Fundamentales
* Reusable. Los componentes son usualmente diseñados para ser utilizados en escenarios diferentes por diferentes aplicaciones, sin embargo, algunos componentes pueden ser diseñados para tareas específicas.
* Sin contexto especifico. Los componentes son diseñados para operar en diferentes ambientes y contextos. Información específica como el estado de los datos deben ser pasadas al componente en vez de incluirlos o permitir al componente acceder a ellos.
* Extensible. Un componente puede ser extendido desde un componente existente para crear un nuevo comportamiento.
* Encapsulado. Los componentes exponen interfaces que permiten al programa usar su funcionalidad. Sin revelar detalles internos, detalles del proceso o estado.
* Independiente. Los Componentes están diseñados para tener una dependencia mínima de otros componentes. Por lo tanto los componentes pueden ser instalados en el ambiente adecuado sin afectar otros componentes o sistemas.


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
* https://sites.google.com/site/lawebdelsoftware/ingenieria-de-software-1/unidad-vi
* https://www.ecured.cu/Estilos_arquitect%C3%B3nicos

