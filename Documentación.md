* Sebastián Josue Alba Vives
* Romario Ramírez Ramírez
* Steven Badilla Soto
* Michael Shakime Richard Sparks


## Propuesta de arquitectura

Tomando como base los principios DDD se decidió diseñar una arquitectura que cumpliera con los requisitos solicitados, por otro lado se decidió utilizar el patrón de arquitectura de microservicios Api Rest-based approach porque permite interactuar con una computadora o un sistema para obtener datos o ejecutar una función, de manera que el sistema comprenda la solicitud y la cumpla. Por otro lado, es fácil de integrar, el uso de estándares facilita la integración que tiene que ver con REST sobre HTTP, la escalabilidad es otra característica pues la comunicación sin estado y un repositorio replicado proporcionan un alto nivel de escalabilidad. Mencionar también la independencia, que gracias a la separación entre el cliente y el servidor, el protocolo REST permite el desarrollo autónomo en varias secciones de un proyecto y permite probar en una variedad de contextos a lo largo del desarrollo. Adicionalmente se tiene una interfaz consistente en todas las API y además cada componente habilitado para REST no tiene acceso a otros componentes que no sean el que está comunicando. 

La captura del modelo del dominio, se conversó con personas que estaban enterados del área en el cual se estaba solucionando el problema, entre ellos la profesora Alejandra, para así lograr tener un lenguaje omnipresente del dominio y tener las bases para los modelos. 

Por otro lado, las clases, métodos y variables fueron nombradas con terminología del dominio, para así tener un modelo del dominio en el código, algunos ejemplos son los siguientes:

![WhatsApp Image 2022-11-15 at 12 25 24 PM](https://user-images.githubusercontent.com/37353257/202044567-5cc89726-8e96-4998-9823-b06a3052001e.jpeg)
![WhatsApp Image 2022-11-15 at 12 26 42 PM](https://user-images.githubusercontent.com/37353257/202044568-f4fc4863-eb9b-424e-886c-68f8a70084fd.jpeg)


Adicionalmente, se procuró separar la solución del dominio y la implementación técnica, de manera que cada clase tuviera una única responsabilidad y enfoque y así los subdominios no dependan de manera innecesaria de las demás estructuras, por ejemplo cada componente tiene su propio servicio, un servicio para el frontend (ambas web) y para el API y la base de datos se encuentran en una máquina virtual. Si bien es cierto la base de datos pudo ser implementada afuera, no tiene mucho sentido, pues la base de datos únicamente puede comunicarse con el API.
Gracias a esta implementación se logró una efectiva comprensión de conceptos técnicos y requerimientos del usuario mediante ubiquitous language, además se logró enfocar en el desarrollo de un subdominio mediante bounded context’s. Adicionalmente, como beneficios se tuvieron otros factores como lo son un proyecto más cercano a lo que se requería, un código bien organizado que aparte de ser fácil de unir y organizar se presta para diferentes pruebas aisladas y una mantenibilidad a largo plazo.


# Funcionalidad y Despliegue de cada servicio
A nivel de funcionalidad se tiene una serie de servicios que comprende la solución propuesta, entre ellos están los siguientes:

### Servicio para visualizar los datos: 
Básicamente es una página web en angular que solicita la información de los gastos al api, es accesado por usuarios.
![WhatsApp Image 2022-11-15 at 9 23 04 AM](https://user-images.githubusercontent.com/37353257/202045646-867614c6-c78c-4947-ac35-fdd6d92e6e8c.jpeg)

### Servicio de subir datos: 
Es otra página web en angular que hace post al API, es accesado por usuarios.
![WhatsApp Image 2022-11-14 at 6 54 51 PM](https://user-images.githubusercontent.com/37353257/202045685-f3bc7225-4b66-4dd9-ba9f-98b789b6782f.jpeg)

### Servicio de la Base: 
Es donde se almacenan los datos que son consultados únicamente por el API se encuentra en la misma virtual machine.

### Servicio del API: 
Es el único al que se le permite acceso a la base de datos, este API es únicamente consultado por los servicios de las páginas web, se encuentra en la misma virtual machine.
![WhatsApp Image 2022-11-14 at 9 10 01 PM](https://user-images.githubusercontent.com/37353257/202045411-f45786be-9538-451b-bd25-f1d6cedd367b.jpeg)



### Load balancer: 
Básicamente se encarga de balancear y evitar problemas, en este caso, este tiene una IP y un puerto y dentro se montaron las VM que se balancearon. Las solicitudes siempre se enrutan al grupo de instancias más cercano al usuario, si el grupo más cercano no tiene suficiente capacidad, la solicitud se envía al grupo más cercano que sí la tenga. Acá las VM están en un grupo de instancias. Básicamente se asegura de que el tráfico web no se use en un solo servidor y evitar la sobrecarga debido a tantas peticiones de clientes.
![WhatsApp Image 2022-11-15 at 11 09 59 PM](https://user-images.githubusercontent.com/37353257/202089271-4ff8db9f-0f4f-4cdc-b4f7-99864f575a58.jpeg)


# Diagrama de componentes de la arquitectura

En el siguiente diagrama de componentes se puede visualizar el sistema propuesto a nivel de arquitectura.


## Diseño inicial de la Arquitectura (Arquitectura PRESCRIPTIVA)

Inicialmente no se sabía si iba a estar la base de datos y el API en un servicio aparte por lo tanto inicialmente se propuso la siguiente arquitectura prescriptiva
![Untitled Diagram drawio-23](https://user-images.githubusercontent.com/37353257/202045055-dc548d93-5e37-41a7-b5e0-4d21764d1c6f.png)


## Diseño final de la arquitectura (Arquitectura Descriptiva)

Cada componente tiene su propio servicio, un servicio para el frontend (ambas web) y para el API y la base de datos se encuentran en una máquina virtual. Si bien es cierto la base de datos pudo ser implementada afuera, no tiene mucho sentido, pues la base de datos únicamente puede comunicarse con el API.
![Untitled Diagram drawio-22](https://user-images.githubusercontent.com/37353257/202044280-8c594dec-f01d-4ce5-802c-c766a3d1999f.png)


