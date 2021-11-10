# Estilo Arquitectónico
Un estilo de arquitectura refiere a las decisiones de diseño que serán aplicadas en el desarrollo de un proyecto, estas decisiones sirven con restricciones de desarrollo planteando así los objetivos y cualidades del sistema final.  
Describe los componentes que se necesitan en el sistema, así también se detalla como es la comunicación entre cada uno de los componentes, esto da como resultado un modelo guía para los desarrolladores.  
Establecen un conjunto de reglas de configuración, como la topología del sistema Definen una semántica para las reglas de composición de los elementos Posibilitan el análisis de los sistemas construidos sobre el estilo.
* **Influenciados por los Lenguajes de Programación**
  * Programación estructurada
  * Orientado a Objetos
* Capas
  * Máquinas Virtuales
  * Cliente Servidor
  * n-Tier
* Peer-to-Peer
* Flujo de Datos
  * Batch
  * Pipes and Filters
* Memoria Compartida
  * Blackboard
  * Rule Based
* Interprete
* Invocación Implícita
  * Event-based
  * Publisher-suscriber
## Estilo Basado en componentes
Un estilo basado en componentes se enfoca en la descomposición del diseño en componentes funcionales o lógicos que expongan interfaces de comunicación bien definidas. Esto provee un nivel de abstracción mayor que los principios de orientación por objetos y no se enfoca en asuntos específicos de los objetos como los protocolos de comunicación y la forma como se comparte el estado.  
Una arquitectura de componentes es una arquitectura basada en componentes sustituibles, como se describe en Concepto: Componente. Como las arquitecturas de componentes se basan en componentes modulares, sustituibles e independientes, facilitan la gestión de la complejidad y potencian la reutilización.
### Características
* Es un estilo de diseño para aplicaciones compuestas de componentes individuales.
* Pone énfasis en la descomposición del sistema en componentes lógicos o funcionales que tienen interfaces bien definidas.
* Define una aproximación de diseño que usa componentes discretos, los que se comunican a través de interfaces que contienen métodos, eventos y propiedades.
## Estilo orientada a servicios
Es un tipo de diseño de software que permite reutilizar sus elementos gracias a las interfaces de servicios que se comunican a través de una red con un lenguaje común.  
SOA integra los elementos del software que se implementan y se mantienen por separado, y permite que se comuniquen entre sí y trabajen en conjunto para formar aplicaciones de software en distintos sistemas.
### Servicio
Un servicio es una unidad autónoma de una o más funciones del software diseñada para realizar una tarea específica, como recuperar cierta información o ejecutar una operación. Contiene las integraciones de datos y código que se necesitan para llevar a cabo una función empresarial completa y diferenciada.
## Microservicio
Los microservicios son un enfoque arquitectónico y organizativo para el desarrollo de software donde el software está compuesto por pequeños servicios independientes que se comunican a través de API bien definidas. Los propietarios de estos servicios son equipos pequeños independientes.

Las arquitecturas de microservicios hacen que las aplicaciones sean más fáciles de escalar y más rápidas de desarrollar. Esto permite la innovación y acelera el tiempo de comercialización de las nuevas características.
### Características 
* Autónomos: Cada servicio componente en una arquitectura de microservicios se puede desarrollar, implementar, operar y escalar sin afectar el funcionamiento de otros servicios. Los servicios no necesitan compartir ninguno de sus códigos o implementaciones con otros servicios. 
* Especializados: Cada servicio está diseñado para un conjunto de capacidades y se enfoca en resolver un problema específico. Si los desarrolladores aportan más código a un servicio a lo largo del tiempo y el servicio se vuelve complejo, se puede dividir en servicios más pequeños.
## Fuentes
* https://www.redhat.com/es/topics/cloud-native-apps/what-is-service-oriented-architecture
* https://aws.amazon.com/es/microservices/
* https://cgrw01.cgr.go.cr/rup/RUP.es/SmallProjects/core.base_rup/guidances/supportingmaterials/use_component_architectures_CBC2F6B5.html
* http://blog.osoft.es/index.php/2016/03/24/estilos-y-patrones-de-arquitecturas-de-software/