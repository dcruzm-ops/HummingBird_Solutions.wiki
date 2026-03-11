<a id="tabla-de-contenidos"></a>
# Informe de Diseño de Software – Sistema de Gestión Ambiental

## Tabla de Contenidos
- [1. Introducción](#sec-1)
  - [1.1 Propósito](#sec-1-1)
  - [1.2 Antecedentes](#sec-1-2)
  - [1.3 Audiencia](#sec-1-3)
  - [1.4 Visión General](#sec-1-4)
- [2. Referencias](#sec-2)
- [3. Especificación de Diseño](#sec-3)
  - [3.1 Diseño Técnico](#sec-3-1)
    - [3.1.1 Arquitectura de la aplicación](#sec-3-1-1)
    - [3.1.2 Modelo de Base de Datos](#sec-3-1-2)
    - [3.1.3 Modelo de Objetos](#sec-3-1-3)
  - [3.2 Diseño Gráfico](#sec-3-2)
    - [3.2.1 Paleta de Colores](#sec-3-2-1)
    - [3.2.2 Tipografía](#sec-3-2-2)
    - [3.2.3 Imágenes y Recursos](#sec-3-2-3)
  - [3.3 Estructura de la Aplicación](#sec-3-3)
    - [3.3.1 Estructura de Carpetas](#sec-3-3-1)
    - [3.3.2 Convenciones Generales](#sec-3-3-2)
  - [3.4 Mapa de Navegación](#sec-3-4)
    - [3.4.1 Descripción](#sec-3-4-1)
    - [3.4.2 Herramientas sugeridas](#sec-3-4-2)
    - [3.4.3 Ejemplo Mapa de Navegación](#sec-3-4-3)
  - [3.5 Wireframes](#sec-3-5)
    - [3.5.1 Definición](#sec-3-5-1)
    - [3.5.2 Consideraciones](#sec-3-5-2)
    - [3.5.3 Ejemplo Wireframe](#sec-3-5-3)
  - [3.6 Estándares](#sec-3-6)
    - [3.6.1 Estándares CSS](#sec-3-6-1)
    - [3.6.2 Estándares JavaScript](#sec-3-6-2)
    - [3.6.3 Estándares HTML](#sec-3-6-3)
- [4. Anexos](#sec-4)
  - [4.1 División del Documento – Hummingbird Solutions](#sec-4-1)

---

<a id="sec-1"></a>
## 1. Introducción [⬆️](#tabla-de-contenidos)

El presente documento describe el diseño del **Sistema de Gestión Ambiental**, incluyendo su estructura técnica, lineamientos visuales, organización de la aplicación, navegación y estándares de desarrollo. Este informe servirá como guía para la construcción, mantenimiento y evolución del sistema dentro del Proyecto 2 de **Hummingbird Solutions**.

<a id="sec-1-1"></a>
### 1.1 Propósito [⬆️](#tabla-de-contenidos)

El propósito de este documento es detallar el diseño del sistema propuesto, de manera que el equipo pueda contar con una referencia clara para la implementación del software. Se documentan los componentes visuales, técnicos y estructurales necesarios para garantizar consistencia durante el desarrollo.

<a id="sec-1-2"></a>
### 1.2 Antecedentes [⬆️](#tabla-de-contenidos)

El diseño del sistema surge como parte del Proyecto 2 del curso, orientado al desarrollo de una solución web enfocada en la **gestión ambiental**, permitiendo organizar información, procesos y funcionalidades relacionadas con el dominio del problema definido por el equipo.

<a id="sec-1-3"></a>
### 1.3 Audiencia [⬆️](#tabla-de-contenidos)

Este documento está dirigido a:

- Equipo de desarrollo  
- Equipo de calidad  
- Coordinación del proyecto  
- Docentes evaluadores  

<a id="sec-1-4"></a>
### 1.4 Visión General [⬆️](#tabla-de-contenidos)

El documento se divide en las siguientes secciones principales:

- Especificación de diseño  
- Diseño gráfico  
- Estructura de la aplicación  
- Mapa de navegación  
- Wireframes  
- Estándares técnicos  

---

<a id="sec-2"></a>
## 2. Referencias [⬆️](#tabla-de-contenidos)

Las referencias se presentan en formato APA:

- Beck, K. (2000). *Extreme programming explained: Embrace change*. Addison-Wesley.  
- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.  
- Pressman, R. S., & Maxim, B. R. (2020). *Software engineering: A practitioner’s approach* (9th ed.). McGraw-Hill.  
- Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.  
- World Wide Web Consortium (W3C). (2023). *HTML & CSS standards*. https://www.w3.org/  

---

<a id="sec-3"></a>
## 3. Especificación de Diseño [⬆️](#tabla-de-contenidos)

La especificación de diseño contempla los siguientes componentes principales:

- Diseño técnico  
- Diseño gráfico  
- Estructura de la aplicación  
- Mapa de navegación  
- Wireframes  
- Estándares  

<a id="sec-3-1"></a>
### 3.1 Diseño Técnico [⬆️](#tabla-de-contenidos)

<a id="sec-3-1-1"></a>
#### 3.1.1 Arquitectura de la aplicación [⬆️](#tabla-de-contenidos)

Se debe presentar la arquitectura general del sistema, identificando los componentes principales y su interacción. Para el Sistema de Gestión Ambiental, se recomienda representar al menos:

- Cliente web / interfaz de usuario  
- Lógica de negocio  
- Base de datos  
- Servicios o módulos principales del sistema  

##### 3.1.1.1 Diagrama de arquitectura
La siguiente figura corresponde al diagrama de arquitectura del sistema.

![Diagrama de arquitectura del sistema](ruta/a/arquitectura.png)

<a id="sec-3-1-2"></a>
#### 3.1.2 Modelo de Base de Datos [⬆️](#tabla-de-contenidos)

En esta sección se debe incluir el modelo de base de datos del sistema. Si el modelo es amplio, puede dividirse según módulos funcionales del sistema de gestión ambiental.

##### 3.1.2.1 Diagrama de base de datos
La siguiente figura corresponde al modelo de base de datos.

![Diagrama de base de datos](ruta/a/base-datos.png)

<a id="sec-3-1-3"></a>
#### 3.1.3 Modelo de Objetos [⬆️](#tabla-de-contenidos)

Esta sección debe mostrar el modelo de clases del sistema y las relaciones entre ellas, reflejando las entidades del negocio. No deben incluirse clases técnicas internas que no formen parte del dominio del problema.

##### 3.1.3.1 Diagrama de clases
La siguiente figura corresponde al modelo de objetos del sistema.

![Diagrama de clases](ruta/a/modelo-objetos.png)

---

<a id="sec-3-2"></a>
### 3.2 Diseño Gráfico [⬆️](#tabla-de-contenidos)

En esta sección se definen los lineamientos visuales del sistema.

<a id="sec-3-2-1"></a>
#### 3.2.1 Paleta de Colores [⬆️](#tabla-de-contenidos)

Se propone una línea visual asociada a la temática ambiental:

- Color primario: `#2E7D32`  
- Color secundario: `#81C784`  
- Color de acento: `#A5D6A7`  
- Fondo principal: `#F1F8E9`  
- Texto principal: `#1B1B1B`  

<a id="sec-3-2-2"></a>
#### 3.2.2 Tipografía [⬆️](#tabla-de-contenidos)

- Fuente principal: `Arial`  
- Fuente secundaria: `Verdana`  
- Tamaño base: `16px`  

Encabezados:

- H1: `32px`  
- H2: `24px`  
- H3: `20px`  

<a id="sec-3-2-3"></a>
#### 3.2.3 Imágenes y Recursos [⬆️](#tabla-de-contenidos)

- Formatos permitidos: `.png`, `.jpg`, `.svg`  
- Tamaño máximo recomendado: `500KB`  
- Resolución mínima: `72dpi`  
- Íconos: estilo consistente (`outline` o `solid`)  
- Se recomienda el uso de recursos visuales relacionados con sostenibilidad, reciclaje, medio ambiente y gestión ecológica.  

---

<a id="sec-3-3"></a>
### 3.3 Estructura de la Aplicación [⬆️](#tabla-de-contenidos)

Se define el estándar para la organización del proyecto.

<a id="sec-3-3-1"></a>
#### 3.3.1 Estructura de Carpetas [⬆️](#tabla-de-contenidos)

La estructura de carpetas debe separar claramente vistas, estilos, scripts, recursos y componentes reutilizables.

Ejemplo:

```text
/gestion-ambiental
│── /css
│── /js
│── /img
│── /pages
│── index.html