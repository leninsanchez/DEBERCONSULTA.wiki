# DISEÑO DIRIGIDO POR EL DOMINIO 
Se enfoca en el desarrollo de software con necesidades complejas, provee una estructura de prácticas y terminologías para tomar decisiones de diseño y además se enfoca y acelera el manejo de dominios complejos en los proyectos de software. 
## Requisitos Previos: 
                   * Su dominio no es trivial_
                   * El equipo cuenta con experiencia e interés en POO_
                   * Se tiene acceso a expertos de dominio _
## Definiciones: 
### Dominio
Es el área a la que el usuario aplica un programa
### Modelo
Sistema de abstracciones que describe aspectos de un dominio y se puede utilizar para resolver problemas relacionados con ese dominio
### Lenguaje Ubicuo
Lenguaje estructurado en torno al modelo de dominio y utilizado por todos los miembros del equipo para conectar todas las actividades del equipo con el software.. 
### Contexto
El entorno en el que una palabra o una declaración aparece y el cual determina su significado.
## Pilares DDD:
Potenciar la colaboración con los interesados y expertos del dominio, tiene que existir un lenguaje ubicuo, es decir, tiene que haber un mismo lenguaje que esté en todas partes, tanto en los expertos del dominio, técnicos, modelo, código; es decir todo el mundo participa en todo. 
## Características
### Alineados
Con el modelo de negocio, estrategias y procesos.
### Caso aislado
De otros domains y capas en el negocio.

### Ser el diseño con más soltura
Sin dependencias en las capas de la aplicación en cualquier parte de la capa domain.

### Capaz de re-utilizarse
Para obviar modelos duplicados.

### Una capa abstracta y claramente separada 
Para mantenerse, ser testeado y tener una versión más fácil.

### Dependencias mínimas en la infraestructura de los marcos 
Para evitar esos marcos y obtener un acoplamiento ajustado en frameworks.

### Diseñado por un “Plain Old Java Object” de modelo de programación
Sin tener ninguna tecnología o dependencias de framework