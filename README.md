# Creación de una aplicación web de tres capas con Spring.NET y VB.NET

➡️ Curso relacionado:  
[Creación de una aplicación web de tres capas con Spring.NET y VB.NET](https://stahe.github.io/ales-web3tier-dotnet-avril-2005/)

---

## Introducción

En este documento se explica cómo desarrollar una **aplicación web con una arquitectura de tres capas** utilizando **VB.NET**, **ASP.NET** y **Spring.NET**.  

El objetivo es mostrar cómo se puede estructurar una aplicación estableciendo una separación clara entre:

- la interfaz de usuario  
- la lógica de negocio  
- el acceso a los datos  

Se utiliza el marco **Spring.NET** para configurar y ensamblar los componentes de la aplicación según el principio de **IoC (Inversión de control)**.

Este enfoque permite, en particular, modificar la implementación de una capa sin que ello afecte a las demás partes de la aplicación. 

---

## Objetivos del tutorial

Los objetivos principales de este documento son:

- escribir una **aplicación web de 3 capas**:
  - interfaz de usuario
  - capa de negocio
  - capa de datos
- configurar la aplicación con **Spring IoC**
- producir **diferentes versiones de la aplicación** modificando la implementación de una o más capas, con el fin de ilustrar la flexibilidad de la arquitectura.  
 
---

## Herramientas utilizadas

El tutorial utiliza las siguientes herramientas:

- **Visual Studio .NET** — entorno de desarrollo
- **Cassini** — servidor web para ejecutar la aplicación
- **NUnit** — marco de trabajo para pruebas unitarias
- **Spring.NET** — configuración e integración de las diferentes capas de la aplicación web 

---

## Nivel del documento

Este documento está dirigido a un público de **nivel medio a avanzado**. Para poder entenderlo, es necesario estar familiarizado con diversos conceptos relacionados con .NET y el desarrollo web. 

---

## Requisitos recomendados

Para aprovechar al máximo este tutorial, se recomienda tener conocimientos sobre:

- el **lenguaje VB.NET**
- **desarrollo web con ASP.NET**
- el principio **IoC (Inversión de control)**
- los conceptos básicos del marco **Spring.NET** 

---

## Documentos recomendados

Los siguientes documentos pueden ser útiles para adquirir los conocimientos necesarios:

- *Introducción al lenguaje VB.NET a través de ejemplos*
- *Desarrollo web con ASP.NET 1.1*
- *Spring IoC para .NET*
- Documentación oficial de **Spring.NET** 

---

## Antecedentes y enfoque pedagógico

Este tutorial se inspira en un documento similar del ecosistema Java:

**Arquitecturas de tres capas y arquitecturas MVC con Struts, Spring y Java**

El objetivo es demostrar que:

- las arquitecturas **Java (J2EE)** y **.NET** se basan en principios muy similares
- las habilidades adquiridas en un entorno **pueden reutilizarse en el otro**.  
 
--- 
 
## Arquitectura presentada  
 
La aplicación desarrollada sigue una **arquitectura MVC de tres capas**:
