# Diseño Funcional pvp-mcsv

## Índice


- [Diseño Funcional pvp micrservices ](#diseño-funcional-pvp-mcsv)
  - [Índice](#índice)
  - [1. Descripción ](#1-descripción)
  - [2. Diseño Funcional](#2-diseño-funcional)
  - [2.1. Operación buscar precios](#21-operación-buscar-precios)
    - [2.1.1. Descripción](#211-descripción)
    - [2.1.2. Características](#212-características)
    - [2.1.3. Estructura del mensaje](#213-estructura-del-mensaje)
    - [2.1.4. Ejemplos Mensajes](#214-ejemplos-mensajes)
  - [3. Modelo de trabajo](#3-modelo-de-trabajo)
  - [4. Mapeo de errores](#4-mapeo-de-errores)


---

## 1. Descripción

Dentro del sistema core del ecommerce de Inditex mantenemos una base de datos que almacena los precios de los productos para cada una de las marcas. Para gestionar esta información, utilizamos una tabla llamada "PRICES". Esta tabla contiene los datos esenciales de los precios de productos, como el precio final de venta (PVP), la tarifa a aplicar en un determinado rango de fechas y otros detalles relevantes

[Volver al Índice](#índice)

---

## 2. Diseño Funcional

## 2.1. Operación buscar precios

Integración

![Diagrama](https://github.com/dpanqueva/pvp-mcsv/blob/master/docu/diagramas/hexagonalArchitecture.png)


Diseño de la arquitectura hexagonal:
La arquitectura hexagonal, también conocida como arquitectura de puertos y adaptadores, es un enfoque que separa las preocupaciones centrales del dominio de los detalles de implementación y las tecnologías externas. 

**Domain:** Contendrá la lógica de dominio y los objetos de dominio relevantes. 

**Application:** Este nivel contendrá los casos de uso y servicios de aplicación. 

**Infrastructure:** En este nivel se implementarán los detalles técnicos y las tecnologías externas. 
**Capa de Infraestructura:**
Adaptadores Primarios: Conectan el mundo exterior con nuestra aplicación (API REST, CLI)
Adaptadores Secundarios: Manejan la persistencia y servicios externos (Base de Datos, Cache)
**Capa de Aplicación:**
Puertos de Entrada: Definen los casos de uso y operaciones que pueden realizarse
Puertos de Salida: Especifican cómo se comunicará con el exterior para almacenamiento y notificaciones
**Dominio/Core**:
Contiene toda la lógica de negocio pura
No tiene dependencias externas
Define las reglas del negocio


## 2.1.1. Descripción
Esta operación recibe por medio de requestParam (?parameter=value) applicationDate, productId y brandId, parámetros fundamentales para realizar la búsqueda en base de datos y así traer el precio final de venta de un producto para una fecha establecida. 


---

## 2.1.2. Características

**Swagger**
http://localhost:8080/swagger-ui/index.html

|**Característica**|**Descripción**|
| :-: | :-: |
|**Iniciador**|Consumidor interno/externo|
|**Método de transferencia**|REST|
|**Sintaxis**|JSON|
|**Método HTTP**|GET|
|**Path interno**|<p>/api/v1/pvp-prices</p>|

## 2.1.3. Estructura del Mensaje
|**(I/O)**|**Type**|**Field Name**|**Child Fields**|**Description**|**Type**|**Required?**|
| :- | :- | :- | :- | :- | :- | :- |
|**I**|RequestParam|applicationDate|NA|Fecha inicialde búsqueda|DateTimeFormat(pattern = "yyyy-MM-ddHH:mm:ss")|Y|
|**I**|RequestParam|productId|NA|Id o identificador del producto a buscar|numeric|Y|
|**I**|RequestParam|brandId|NA|id o identificador de la marca a buscar|numeric|Y|
|**O**|Body|idPrice|NA|Identificador del producto encontrado|numeric|N|
|**O**|Body|brandId|NA|Identificador de marca encontrado|numeric|Y|
|**O**|Body|startDate|NA|Fecha de inicio Indican la validez del precio y la tarifa|date|Y|
|**O**|Body|endDate|NA|Fecha final Indican la validez del precio y la tarifa|date|Y|
|**O**|Body|priceList|NA|identificador que corresponde a la tarifa específica que se aplica a un producto en un período determinado|STRING|Y|
|**O**|Body|productId|NA|identificador único para cada producto|numeric|Y|
|**O**|Body|priority|NA|valor numérico que se utiliza para desambiguar la aplicación de precios en caso de que dos tarifas coincidan en un rango de fechas|numeric|Y|
|**O**|Body|pricePvp|NA|Indica el precio final de venta del producto en la moneda correspondiente|float|Y|
|**O**|Body|curr|NA|Aquí se almacena el código ISO de la moneda en la que se establece el precio.|STRING|Y|


## 2.1.4. Ejemplos Mensajes

Request \[URL/body]
GET http://localhost:8080/prices?applicationDate=2020-06-1621:00:00&productId=35455&brandId=1

Response body

```json
{
	"idPrice": 1,
	"brandId": 1,
	"startDate": "2020-06-14T00:00:00",
	"endDate": "2020-12-31T23:59:59",
	"priceList": "1",
	"productId": 35455,
	"priority": 0,
	"pricePvp": 35.5,
	"curr": "EUR"
}
```

[Volver al Índice](#índice)

---
### 3. Modelo de trabajo

- Se creó el tablero: https://trello.com/invite/b/67d83b46eb844504d7b62924/ATTIa06dc21c919151c15642d0459585319aC5C3C5F2/prueba-tech
  para tener las tareas identificadas.
- Se inicia con la creación del repositorio y de las ramas
- Se gestiona el workflow para ci/cd en GitHub
- Se procede a crear feat para la subida y PR de feat -> develop y de develop -> master.
- Se crean test unitarios. 


### 4. Mapeo de Errores
Response body
status 400
```json
{
    "Message": "UPS! Bad request, date must have the format yyyy-mm-ddHH:mm:ss. Example: 2020-06-1410:10:00"
}
```
status 404
```json
{
    "Message": "Product not found"
}
```

status 500
```json
{
    "Message": "UPS! Unexpected error, contact system administrator"
}
```

[Volver al Índice](#índice)
---
