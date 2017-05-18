# Introducción

Resty - JSON API Errors, es una librería PHP (agnostica a cualquier Framework) que permite estandarizar y serializar de forma fácil cualquier mensaje de error que pueda devolver una API Restfull, para ello utiliza el estándar JSON-API.

### ¿Qué es JSON-API?

[JSON API](http://jsonapi.org) es una especificación de cómo un cliente debe solicitar recursos a una API Rest y cómo un servidor debe responder a esas solicitudes.

JSON API está diseñado para minimizar tanto el número de solicitudes como la cantidad de datos transmitidos entre clientes y servidores. Esta eficiencia se logra sin comprometer la legibilidad, flexibilidad o detección.

### ¿JSON-API Errors?

La especificación de [errores de JSON API](http://jsonapi.org/format/#errors) define objetos error para proporcionar información adicional acerca de los problemas encontrados durante un request pudiendo devolver uno o mas objetos dentro de un array.

Un objeto de error puede tener los siguientes atributos:

* id: Identificador único para esta ocurrencia particular del problema.
* links: Objeto Links que contiene los siguientes miembros:
    * about: Enlace que conduce a mayores detalles sobre esta ocurrencia del problema.
* status: Código de estado HTTP del problema, expresado como un valor string.
* code: Código de error específico de la aplicación, expresado como un valor string.
* title: Breve resumen del problema. NO DEBE cambiar si el problema se repite.
* detail: Explicación mas detallada del problema.
* source: Un objeto que contiene referencias a la fuente del error, opcionalmente incluyendo cualquiera de los siguientes miembros:
    * pointer: JSON Pointer RFC6901 para la entidad asociada en el documento de solicitud [por ejemplo, /data para un objeto de datos principal, o /data/attributes/title para un atributo específico].
    * parameter: Cadena que indica qué parámetro de consulta URI provocó el error.}
* meta: Objeto meta que contiene meta-información no estándar sobre el error.

__Formato ejemplo__

```
{
    "errors": [
        {...},
        {...}
    ]
}
```