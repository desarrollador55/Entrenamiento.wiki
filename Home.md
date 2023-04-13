# Principio Solid
## 1. Principio de Responsabilidad Única
Mantener una única razón de cambio, agrupando cosas por cambio común y separándolas por cambio distinto.
## 2. Principio de Abierto Cerrado
La clase debe ser extendible sin modificarla.
## 3. Principio de Sustitución de Liskov
Se puede utilizar culquier subclase de un programa sin alterar su funcionalidad.
## 4. Principio de Segregación de la Interfaz
Hacer interfaces para un cliente y su necesidad específica.
## 5. Principio de Inversión de Dependencias
Depender de clases abstractas, no concretas para la flexibilidad.

# Principio de Yagni
"You aren´t gonna need it"
Desarrollar los elementos necesarios y no pensar en funcionalidades futuras que no son pedidas o necesarias.

# Principio de KISS
"Keep it simple, stupid"

# Patrones de Diseño
Soluciones generales, reutilizables y aplicables a diferentes problemas de diseño de software. Actúan como platillas de solución de problemas.
## Patrones creacionales -Singleton
## Patrones estructurales -Decorator
## Patrones de comportamiento

# Clases abstractas
Clase de la cual no se crean instancias, su única función es para que otras clases hereden ciertos parámetros o métodos.

# Interfaces c#
Sirve de manera similar a una clase abstracta, heredando métodos, pero esta solo define métodos abstractos, además de poder extenderse de otras interfaces mientras que una clase abstracta no puede heredar de otra.

# Objetos estáticos
Son aquellos de los cuales no hay instancias, sino que solo sirven para definir un valor o características determinadas.

# Métodos de extensión
Métodos estáticos que aplican o generan nuevos métodos existentes sin modificar el método original.

# Lenguaje Markdown
Lenguaje de marcado o escritura, que convierte texto simple a html.

# ORM
Mapeo objeto-relacional. Técnica de programación que usa los principios de Programación Orientada a Objetos y Base de Datos relacional para tratar datos del sistema y poder convertirlos, permitiendo usar elementos como "herencia" y "poliformismo".

# Dapper
Es un Micro-ORM. Que asigna objetos .NET a una base de datos desde la aplicación, y viceversa. Proporciona métodos de extensión en las conexiones de bases de datos para simplificar las consultas con la base de datos.

# Entity Framework
ORM Framework. Permite a los desarrolladores trabajar con datos en forma de propiedades y objetos específicos del dominio, como clientes y direcciones de clientes, sin tener que preocuparse por las tablas y columnas de base de datos subyacentes donde se almacenan estos datos

# MVC (Modelo-Vista-Controlador)
Es un patrón de Arquitectura de software que separa datos y la lógica del negocio para desarrollar software, usando la reutilización de código y separación de conceptos.

# MVVM
Patrón de arquitectura que principalmente trata con el View y Model, es decir, la interfaz con la que interactuara el usuario y la lógica detrás de la aplicación. Separando ambas para que funcionen de manera independiente.

# DDD
Domain Driven Design. Conjunto de principios y prácticas enfocadas a la solución de problemas de negocio (Dominio). Se divide en capas la estructura del modelo, donde cada capa actúa como una entidad con sus resposabilidades y parametros, buscando que sean independientes pero trabajen en conjunto para resolver el problema de negocio (conformar el Dominio del software).

# ONION
Tipo de arquitectura que busca mejorar los conceptos de la arquitectura de capas. Busca establecer una capa de Dominio como la base de todo, y el resto de capas envuelven a la de Dominio que actúa como el centro de todo, con cada capa dependiendo del Dominio. Visualmente las otras capas envuelven al Dominio como una cebolla.

# Arquitectura n-capas(n-layer)
Tipo de arquitectura que busca dividir las funciones de la aplicación en capas, cada capa posee una función específica y estará sujeta a otra, haciendo peticiones y obteniendo respuestas. Son usadas debido a su simplicidad 

# TDD (Test Driven Development)
Desarrollo Dirigido por Pruebas. Se basa en diseñar las pruebas primero antes de empezar a codificar.

# BDD (Behavior Driven Development)
Desarrollo Dirigido por Comportamiento. Desarrollo de software guiado por el TDD, pero enfocado por la Especificación por Ejemplo, donde se hacen métodos y pruebas basados en ejemplos más realistas y específicos que los abstractos.

# Microservicios
Un tipo de arquitectura de software, basado en poseer muchos servicios pequeños pero que son autonomos e independientes de los demás. Normalmente se usan APIs para crear la comunicación entre los distintos servicios.

# Verbos Http 
## Get 
Recuperar información de un recurso.
## Put
Reemplazar/Actualizar informacion.
## Post
Crear un recurso.
## Delete 
Eliminar/Suprimir un recurso identificado en la URL.
## Head
Encabezado, no utiliza el cuerpo de datos.

# Concurrencia de Datos
Capacidad de los Sistemas de Administración de Base de Datos, de permitir que múltiples procesos sean ejecutados al mismo tiempo, y que tambien puedan interactuar entre sí.

# Inyeccion de Dependencias
Patrón de diseño orientado a objetos, en el que se suministran objetos a una clase en lugar de ser la propia clase la que cree dichos objetos.

# Ciclos de vida de Inyeccion de Dependencias (NetCore)

## Transient
Se crean multiples instancias de un objeto cada vez que es solicitado, pero cada instancia es eliminada poco después de su uso.
## Scoped
Aplica de manera similar a Transient pero en una escala mayor, con menos instancias generadas pero que se usan por más tiempo.
## Singleton
Se crea una unica instancia que se usa a lo largo de toda la aplicacion.

# JWT (JSON Web Token)
Es un estándar para transmitir información de forma segura en internet, por medio de archivos en formato JSON. En API es un objeto de JSON (notación de objeto de JavaScript), una herramienta de estándar abierto cuyo objetivo es establecer una transmisión de información entre dos o más campos.

# Async 
Cuando se llama a una función async, esta devuelve un elemento [Promise], cuando la función async devuelve un valor, Promise se resolverá con el valor devuelto. Si la función async genera una excepción o algún valor, Promise se rechazará con el valor generado. Se usan cuando tengas una tarea que tome tiempo considerable y debas esperar a que termine
## Async Await 
Pausa la ejecución de la función asíncrona y espera la resolución de la Promise pasada y, a continuación, reanuda la ejecución de la función async y devuelve el valor resuelto.

# Health check
Middleware y librearías utilizados para reportar el estado de "salud" de un componente de una aplicación, normalmente se usan servicios de monitoreo externos para realizar el análisis de estado o contenedores de Orchestrator. Hay 3 estados que se suelen devolver al realizar el analisis:
## Healthy
El estado significa que todo funciona de manera correcta.
## Unhealthy
El estado significa que la aplicación no funciona de manera correcta, o de manera parcial.
## Degrated
El estado significa que todo se realizo, pero de manera lenta o inestable.