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
Es un ORM. Que asigna objetos .NET a una base de datos desde la aplicación, y viceversa. Proporciona métodos de extensión en las conexiones de bases de datos para simplificar las consultas con la base de datos.

# Entity Framework
ORM Framework. Permite a los desarrolladores trabajar con datos en forma de propiedades y objetos específicos del dominio, como clientes y direcciones de clientes, sin tener que preocuparse por las tablas y columnas de base de datos subyacentes donde se almacenan estos datos

# MVC (Modelo-Vista-Controlador)
Es un patrón de Arquitectura de software que separa datos y la lógica del negocio para desarrollar software, usando la reutilización de código y separación de conceptos.

# MVVM
Patrón de arquitectura que principalmente trata con el View y Model, es decir, la interfaz con la que interactuara el usuario y la lógica detrás de la aplicación. Separando ambas para que funcionen de manera independiente.

# DDD
Domain Driven Design. Conjunto de principios y prácticas enfocadas a la solución de problemas de negocio (Dominio). Se divide en capas la estructura del modelo, donde cada capa actúa como una entidad con sus resposabilidades y parametros, buscando que sean independientes pero trabajen en conjunto para resolver el problema de negocio (conformar el Dominio del software).