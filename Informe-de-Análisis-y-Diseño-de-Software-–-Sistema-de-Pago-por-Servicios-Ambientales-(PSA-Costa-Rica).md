<a id="tabla-de-contenidos"></a>
# Informe de Análisis y Diseño de Software – Sistema de Pago por Servicios Ambientales (PSA Costa Rica)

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
  - [4.1 Recursos visuales y elementos pendientes](#sec-4-1)

---

<a id="sec-1"></a>
## 1. Introducción [⬆️](#tabla-de-contenidos)

El presente documento describe el análisis y diseño del **Sistema de Pago por Servicios Ambientales (PSA Costa Rica)**, una solución web orientada a la gestión de fincas, su evaluación técnica por parte de un Ingeniero Forestal y la administración de pagos bajo reglas configurables. Este informe servirá como guía de referencia para la construcción, mantenimiento y evolución del sistema dentro del **Proyecto 2 de Hummingbird Solutions**.

<a id="sec-1-1"></a>
### 1.1 Propósito [⬆️](#tabla-de-contenidos)

El propósito de este documento es detallar la propuesta de diseño del sistema, de manera que el equipo cuente con una referencia clara para la implementación del software. Se documentan componentes técnicos, visuales, estructurales y de navegación que permitan mantener consistencia durante el desarrollo del MVP y en futuras iteraciones.

<a id="sec-1-2"></a>
### 1.2 Antecedentes [⬆️](#tabla-de-contenidos)

El sistema surge como parte del Proyecto 2 del curso, con el objetivo de construir una aplicación web para apoyar un proceso de **registro de fincas**, **evaluación técnica**, **parametrización de pagos**, **seguimiento de cuotas** y **auditoría de acciones críticas**.

El diseño parte de tres insumos principales:

- La **Especificación de Requerimientos de Software (ERS)** del proyecto.
- Los **wireframes preliminares elaborados en Figma**.
- La definición inicial del modelo de datos contenida en las hojas **“Tablas Final”** y **“Modelo Entidad Relacion MER”**.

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

- Diseño técnico
- Diseño gráfico
- Estructura de la aplicación
- Mapa de navegación
- Wireframes
- Estándares técnicos
- Anexos de apoyo visual y elementos pendientes

---

<a id="sec-2"></a>
## 2. Referencias [⬆️](#tabla-de-contenidos)

Las referencias base para esta primera versión del IAS son las siguientes:

- Documento **ERS – Sistema de Pago por Servicios Ambientales**.
- Prototipos preliminares del sistema elaborados en **Figma**.
- Definición de tablas y relaciones del proyecto en las hojas **“Tablas Final”** y **“Modelo Entidad Relacion MER”**.
- Material de clase sobre **arquitectura por capas** para backend.
- Pressman, R. S., & Maxim, B. R. (2020). *Software engineering: A practitioner’s approach* (9th ed.). McGraw-Hill.
- Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.
- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.
- World Wide Web Consortium (W3C). (2023). *HTML standards*.
- Microsoft. (s.f.). Documentación oficial de **ASP.NET**, **Web API**, **C#** y **SQL Server**.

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

El sistema se implementará bajo una **arquitectura por capas**, siguiendo el enfoque trabajado en el proyecto de referencia tipo eCommerce y el material académico del curso. Esta arquitectura busca mantener separación de responsabilidades, bajo acoplamiento y facilidad de mantenimiento.

Las capas definidas para el sistema son:

- **WebApp**  
  Capa de presentación. Muestra formularios, paneles y vistas para los distintos roles del sistema: propietario, ingeniero forestal y administrador.

- **WebAPI**  
  Capa de exposición de servicios. Recibe solicitudes HTTP desde la WebApp, valida la estructura de entrada, delega la lógica al núcleo del sistema y devuelve respuestas controladas.

- **AppCore**  
  Capa de lógica de negocio. Orquesta reglas, validaciones, cálculos, flujos del sistema y coordinación entre procesos. En esta capa deben residir decisiones como elegibilidad técnica, generación de planes de pago, aplicación de configuraciones y validaciones del negocio.

- **DataAccess**  
  Capa de persistencia. Encapsula el acceso a datos, ejecución de consultas, procedimientos almacenados, mapeo entre filas y objetos y comunicación con SQL Server.

- **SQL Server**  
  Capa de almacenamiento relacional. Contiene las tablas del dominio, relaciones, restricciones, datos de configuración, evidencias, cuotas, auditoría y demás entidades necesarias para el sistema.

Además, la solución se desplegará en **Azure Students**, contemplando como mínimo:

- Un **WebApp**
- Un **WebAPI**
- Una **base de datos SQL Server**

##### Decisiones arquitectónicas clave

- La WebApp **no debe acceder directamente a la base de datos**.
- La WebAPI **no debe contener lógica de negocio compleja**.
- AppCore debe funcionar como **orquestador del negocio**.
- DataAccess debe encapsular la persistencia y el acceso a SQL Server.
- La solución debe estar preparada para crecimiento modular por entidad y por funcionalidad.
- El acceso al sistema será por **correo electrónico y contraseña**.
- Los **tokens** se utilizarán exclusivamente en procesos de **recuperación de contraseña**.

##### 3.1.1.1 Diagrama de arquitectura

La siguiente figura corresponderá al diagrama general de arquitectura del sistema.

![Diagrama de arquitectura del sistema](ruta/a/arquitectura-psa-costa-rica.png)

**Pendiente de incorporación visual:** construir un diagrama que refleje el flujo `WebApp -> WebAPI -> AppCore -> DataAccess -> SQL Server`, así como el despliegue esperado en Azure.

<a id="sec-3-1-2"></a>
#### 3.1.2 Modelo de Base de Datos [⬆️](#tabla-de-contenidos)

El modelo de base de datos del MVP se construye sobre una estructura relacional orientada a roles, fincas, evaluaciones, pagos, evidencias y auditoría.

##### Entidades principales del modelo

- **Roles**
- **Usuarios**
- **TokensRecuperacion**
- **Fincas**
- **EvaluacionesTecnicas**
- **CuentasBancarias**
- **ConfiguracionesPago**
- **ConfiguracionPagoDetalle**
- **PlanesPago**
- **CuotasPago**
- **AuditoriaLog**
- **FincaEvidencias**
- **EvaluacionEvidencias**
- **Notificaciones**

##### Entidades consideradas fuera del MVP actual

Inicialmente se contempló la tabla **TransaccionesPago**, pero para el MVP se acuerda que el evento de pago no será automatizado ni estará conectado a un sistema bancario real. En su lugar, el estado de pago se controlará dentro de **CuotasPago**, mediante campos de estado y confirmación manual de pago por parte del **Ingeniero Forestal** o el **Administrador**.

##### Relaciones principales del MER

- **Roles 1 ---- N Usuarios**
- **Usuarios 1 ---- N TokensRecuperacion**
- **Usuarios 1 ---- N Fincas** como propietario
- **Usuarios 1 ---- N EvaluacionesTecnicas** como ingeniero
- **Fincas 1 ---- N EvaluacionesTecnicas**
- **Usuarios 1 ---- N CuentasBancarias**
- **ConfiguracionesPago 1 ---- N ConfiguracionPagoDetalle**
- **Fincas 1 ---- N PlanesPago**
- **EvaluacionesTecnicas 1 ---- N PlanesPago**
- **ConfiguracionesPago 1 ---- N PlanesPago**
- **CuentasBancarias 1 ---- N PlanesPago**
- **PlanesPago 1 ---- N CuotasPago**
- **Usuarios 1 ---- N AuditoriaLog**

##### Reglas de negocio reflejadas en el modelo

- Un usuario puede tener **varias cuentas bancarias**, pero cada plan de pago debe quedar asociado a **una cuenta bancaria específica**.
- Una finca puede tener **múltiples evaluaciones técnicas** a lo largo del tiempo.
- Una finca puede tener **múltiples planes de pago históricos**, pero solo **uno activo por año**.
- La aprobación del plan de pago ocurre antes de la asociación bancaria; luego el sistema notifica al propietario para registrar una cuenta bancaria válida.
- Mientras un plan no tenga una cuenta bancaria asociada, **no se podrán registrar pagos**.
- La finca debe manejar al menos los siguientes estados:
  - Pendiente
  - Asignada para evaluación
  - Aprobada
  - Rechazada
  - Suspendida
- **EstadoEvaluacion** y **DecisionTecnica** se mantienen como conceptos separados:
  - **EstadoEvaluacion:** Pendiente / En Proceso / Finalizada
  - **DecisionTecnica:** Califica / No Califica

##### Consideraciones para crecimiento futuro

- Se espera que las evaluaciones técnicas puedan generarse nuevamente conforme pasen los años.
- Existe una expectativa futura de que una nueva evaluación técnica se origine automáticamente cuando falten tres meses para vencer el plan de pago activo de una finca.
- Esta automatización no se considera parte obligatoria del MVP actual, pero debe dejarse prevista a nivel de diseño.

##### 3.1.2.1 Diagrama de base de datos

La siguiente figura corresponderá al modelo de base de datos del sistema.

![Diagrama de base de datos](ruta/a/modelo-bd-psa-costa-rica.png)

**Pendiente de incorporación visual:** construir el diagrama entidad-relación formal a partir de las tablas finales validadas.

<a id="sec-3-1-3"></a>
#### 3.1.3 Modelo de Objetos [⬆️](#tabla-de-contenidos)

El modelo de objetos debe representar las entidades del dominio sin mezclar clases técnicas internas que no formen parte del negocio. En esta etapa, el sistema puede organizarse alrededor de los siguientes objetos principales:

##### Objetos del dominio

- **Rol**
- **Usuario**
- **TokenRecuperacion**
- **Finca**
- **EvaluacionTecnica**
- **CuentaBancaria**
- **ConfiguracionPago**
- **DetalleConfiguracionPago**
- **PlanPago**
- **CuotaPago**
- **AuditoriaLog**
- **FincaEvidencia**
- **EvaluacionEvidencia**
- **Notificacion**

##### Responsabilidades esperadas de los objetos

- **Usuario:** representar la identidad del sistema, credenciales, rol y estado.
- **Finca:** consolidar la información principal de la propiedad, ubicación y características.
- **EvaluacionTecnica:** registrar el proceso de revisión, observaciones, fecha de visita, ajustes y decisión técnica.
- **ConfiguracionPago** y **DetalleConfiguracionPago:** mantener la parametrización versionada usada para calcular pagos.
- **PlanPago:** representar la planificación anual generada para una finca aprobada.
- **CuotaPago:** descomponer el plan anual en cuotas mensuales con su estado.
- **AuditoriaLog:** registrar trazabilidad de acciones y cambios relevantes.
- **Notificacion:** comunicar eventos importantes al usuario propietario.

##### Criterios para el modelo de objetos

- Debe existir separación entre entidades del dominio y objetos de transferencia de datos.
- Las reglas del negocio deben ser aplicadas en la capa de lógica, no en la vista.
- Los objetos del dominio deben poder crecer sin romper la estructura general del sistema.

##### 3.1.3.1 Diagrama de clases

La siguiente figura corresponderá al modelo de objetos del sistema.

![Diagrama de clases](ruta/a/modelo-objetos-psa-costa-rica.png)

**Pendiente de incorporación visual:** construir el diagrama UML del dominio usando únicamente las entidades del negocio y sus relaciones principales.

---

<a id="sec-3-2"></a>
### 3.2 Diseño Gráfico [⬆️](#tabla-de-contenidos)

El diseño gráfico del sistema parte de la línea visual observada en los wireframes preliminares. La propuesta busca transmitir una identidad asociada con sostenibilidad, naturaleza, trazabilidad y claridad operativa.

<a id="sec-3-2-1"></a>
#### 3.2.1 Paleta de Colores [⬆️](#tabla-de-contenidos)

La interfaz contempla soporte para **modo claro** y **modo oscuro**, ambos requeridos dentro del alcance del sistema.

##### Paleta base propuesta

**Modo claro**
- Fondo principal: `#F4F7F3`
- Superficie: `#FFFFFF`
- Borde suave: `#D8E3D6`
- Texto principal: `#162117`
- Texto secundario: `#5F6E61`
- Verde principal: `#24742E`
- Verde de acción: `#2E9739`

**Modo oscuro**
- Fondo principal: `#07140B`
- Superficie: `#0E1F12`
- Borde suave: `#1E3A24`
- Texto principal: `#EAF2EA`
- Texto secundario: `#A9B5A9`
- Verde principal: `#2E9739`
- Verde de acción: `#39A845`

##### Colores complementarios por estado

- Éxito / aprobado: `#2E9739`
- Advertencia / pendiente: `#C99612`
- Error / rechazo: `#D94A4A`
- Información / navegación técnica: `#0EA5C6`

##### Justificación visual

- El verde domina la identidad del producto por su asociación directa con ambiente, bosque, finca y protección.
- El contraste entre fondos y superficies facilita lectura en paneles administrativos.
- El uso de colores por estado ayuda a identificar rápidamente aprobación, pendientes, rechazo y acciones críticas.
- La coexistencia de modo claro y oscuro favorece accesibilidad visual y alineación con el prototipo actual.

<a id="sec-3-2-2"></a>
#### 3.2.2 Tipografía [⬆️](#tabla-de-contenidos)

Se propone utilizar la fuente **Inter** como tipografía principal del sistema.

##### Justificación de la tipografía propuesta

- Alta legibilidad en interfaces web.
- Buen comportamiento en tamaños pequeños y medianos.
- Apariencia moderna, limpia y profesional.
- Adecuada para paneles, tablas, formularios y dashboards.

##### Escala tipográfica sugerida

- Tamaño base: `16px`
- Texto secundario / ayuda: `14px`
- H1: `40px`
- H2: `30px`
- H3: `24px`
- H4: `20px`
- Etiquetas y estados: `12px – 14px`

##### Reglas de uso

- Encabezados con mayor peso visual.
- Texto descriptivo con peso normal o medio.
- Etiquetas de estado con contraste fuerte y lectura inmediata.
- Mantener consistencia entre formularios, tarjetas, tablas y módulos de navegación.

<a id="sec-3-2-3"></a>
#### 3.2.3 Imágenes y Recursos [⬆️](#tabla-de-contenidos)

##### Recursos definidos o identificados

- **Logo preliminar del sistema** con ícono de árbol en verde.
- Íconos de apoyo para paneles de usuario, propiedad, pagos, auditoría y reportes.
- Prototipos preliminares en Figma para autenticación y dashboards por rol.

##### Recomendaciones de uso

- Formatos permitidos: `.png`, `.jpg`, `.svg`
- Priorizar `.svg` para íconos y logos
- Tamaño máximo recomendado por recurso raster: `500KB`
- Mantener estilo visual coherente entre íconos
- Usar imágenes solo cuando aporten contexto funcional y no recarguen la interfaz

##### Logo del sistema

La siguiente figura corresponderá al logo del sistema validado para el proyecto.

![Logo PSA Costa Rica](ruta/a/logo-psa-costa-rica.png)

**Pendiente de incorporación visual:** reemplazar esta ruta con la versión final exportada del logo preliminar aprobado por el equipo.

---

<a id="sec-3-3"></a>
### 3.3 Estructura de la Aplicación [⬆️](#tabla-de-contenidos)

La organización del proyecto debe seguir una estructura alineada con la arquitectura por capas y con el estilo de solución trabajado en el proyecto académico de referencia.

<a id="sec-3-3-1"></a>
#### 3.3.1 Estructura de Carpetas [⬆️](#tabla-de-contenidos)

Se propone la siguiente estructura base para la solución:

```text
/PSA-Costa-Rica
│── PSA-Costa-Rica.sln
│
├── /PSA.WebApp
│   ├── /Controllers
│   ├── /Views
│   ├── /wwwroot
│   │   ├── /css
│   │   ├── /js
│   │   ├── /img
│   │   └── /lib
│   ├── /Models
│   └── /Helpers
│
├── /PSA.WebAPI
│   ├── /Controllers
│   ├── /Models
│   ├── /DTOs
│   ├── /Mappers
│   └── /Helpers
│
├── /PSA.AppCore
│   ├── /Managers
│   ├── /Servicios
│   ├── /Validaciones
│   └── /Utilidades
│
├── /PSA.DataAccess
│   ├── /CRUD
│   ├── /DAO
│   ├── /Mappers
│   ├── /Factory
│   └── /SQL
│
├── /PSA.EntidadesDTO
│   ├── /Entidades
│   ├── /DTOs
│   └── /Base
│
└── /BaseDatos
    ├── /Tablas
    ├── /ProcedimientosAlmacenados
    ├── /DatosSemilla
    └── /Scripts

Propósito de la estructura

Separar claramente presentación, servicios, lógica de negocio y persistencia.

Facilitar mantenimiento por módulo y por entidad.

Preparar la solución para ampliación futura.

Mantener una organización consistente entre backend, frontend y scripts de base de datos.

<a id="sec-3-3-2"></a>

3.3.2 Convenciones Generales [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

Las siguientes convenciones deberán aplicarse en todo el proyecto:

Los nombres técnicos del código se manejarán en español.

Cada clase debe tener una responsabilidad clara y única.

Los controladores deben mantenerse ligeros y actuar solo como intermediarios.

La lógica del negocio debe vivir en AppCore.

Los DTOs deben ser usados para transporte de datos entre capas.

El acceso a la base de datos debe quedar encapsulado en DataAccess.

No se permite acceso directo desde WebAPI hacia SQL Server.

Las entidades del dominio no deben asumir responsabilidades de interfaz.

Las reglas configurables de pagos deben poder cambiar sin recompilar el sistema.

Las transacciones históricas o cuotas ya definidas no deben afectarse retroactivamente por cambios de configuración futuros.

<a id="sec-3-4"></a>

3.4 Mapa de Navegación [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

<a id="sec-3-4-1"></a>

3.4.1 Descripción [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

El mapa de navegación del sistema organiza la experiencia según el rol autenticado del usuario. El ingreso al sistema se realiza por una entrada común, a partir de la cual se redirige al panel correspondiente.

Entradas comunes

Inicio de sesión

Registro de usuario

Recuperación de contraseña

Navegación por rol

Propietario

Panel de propietario

Registrar nueva propiedad

Mis propiedades

Detalle de finca

Historial de pagos

Estado de cuotas

Gestión de cuenta bancaria

Notificaciones

Ingeniero Forestal

Panel de ingeniero forestal

Visitas pendientes

Detalle de finca

Formulario de evaluación técnica

Evidencias de evaluación

Reportes del ingeniero

Historial de evaluaciones

Administrador

Panel de administración

Gestión de usuarios

Configuración de parámetros de pago

Reportes generales

Auditoría / logs

Revisión de registros

Seguimiento de planes de pago

<a id="sec-3-4-2"></a>

3.4.2 Herramientas sugeridas [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

Para construir y mantener el mapa de navegación se recomienda el uso de herramientas como:

Figma

draw.io

Lucidchart

Miro

<a id="sec-3-4-3"></a>

3.4.3 Ejemplo Mapa de Navegación [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)
Inicio
├── Iniciar sesión
├── Registrarse
└── Recuperar contraseña

Después de autenticación
├── Propietario
│   ├── Panel principal
│   ├── Registrar finca
│   ├── Mis propiedades
│   ├── Detalle de finca
│   ├── Historial de pagos
│   ├── Cuenta bancaria
│   └── Notificaciones
│
├── Ingeniero Forestal
│   ├── Panel principal
│   ├── Visitas pendientes
│   ├── Agenda del día
│   ├── Detalle de finca
│   ├── Evaluación técnica
│   ├── Evidencias
│   └── Reportes
│
└── Administrador
    ├── Panel principal
    ├── Gestionar usuarios
    ├── Configuración de pagos
    ├── Reportes
    ├── Auditoría
    ├── Revisiones pendientes
    └── Resumen por provincia

La siguiente figura corresponderá al mapa visual de navegación.

Pendiente de incorporación visual: construir el mapa definitivo según el flujo aprobado por rol.

<a id="sec-3-5"></a>

3.5 Wireframes [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

<a id="sec-3-5-1"></a>

3.5.1 Definición [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

Los wireframes son representaciones visuales preliminares de la interfaz del sistema. Su propósito es mostrar distribución de componentes, jerarquía visual, navegación y elementos funcionales antes de la implementación definitiva.

<a id="sec-3-5-2"></a>

3.5.2 Consideraciones [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

Para el proyecto PSA Costa Rica, los wireframes deben servir como guía para:

Validar la experiencia de usuario por rol

Alinear el diseño visual con la temática ambiental

Identificar pantallas pendientes antes del desarrollo

Confirmar estructura de formularios, tablas, tarjetas y paneles

Mantener consistencia entre modo claro y modo oscuro

Además, los wireframes deberán cubrir no solo las pantallas ya prototipadas, sino también aquellas necesarias para completar el MVP funcional.

Pantallas ya identificadas en prototipos preliminares

Inicio de sesión

Registro de usuario

Panel de propietario

Panel de ingeniero forestal

Panel de administración

Variante en modo claro y modo oscuro

Pantallas pendientes de completar en wireframes

Recuperar contraseña

Registro de finca

Detalle de finca

Formulario de evaluación técnica

Historial de pagos

Configuración de parámetros de pago

Auditoría / logs

Reportes

<a id="sec-3-5-3"></a>

3.5.3 Ejemplo Wireframe [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

La siguiente figura corresponderá a una de las pantallas prototipadas del sistema.

Nota: en esta primera versión del IAS, las capturas actuales deben entenderse como prototipos preliminares en Figma, sujetos a refinamiento visual y funcional.

<a id="sec-3-6"></a>

3.6 Estándares [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

<a id="sec-3-6-1"></a>

3.6.1 Estándares CSS [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

Los estilos visuales deberán seguir lineamientos consistentes y reutilizables.

Reglas generales

Definir variables globales de color, tipografía, bordes y espaciado.

Separar estilos por responsabilidad y por módulo visual.

Evitar estilos inline.

Favorecer clases reutilizables para botones, tarjetas, formularios, tablas y estados.

Implementar soporte para modo claro y modo oscuro mediante variables o clases raíz.

Usar nombres de clase descriptivos y consistentes en español cuando sea posible.

Ejemplos de organización
/wwwroot/css
├── global.css
├── variables.css
├── autenticacion.css
├── propietario.css
├── ingeniero.css
├── administrador.css
└── componentes.css
Buenas prácticas

Usar :root para variables globales.

Mantener separación entre layout, componentes y estados.

Cuidar contraste visual y legibilidad.

Mantener consistencia en márgenes, padding, bordes y radios.

No duplicar reglas si pueden centralizarse.

<a id="sec-3-6-2"></a>

3.6.2 Estándares JavaScript [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

Aunque la solución está centrada en C#, los scripts del lado cliente que apoyen la WebApp deben seguir criterios claros.

Reglas generales

Mantener JavaScript en archivos separados.

Evitar código embebido en la vista.

Usar nombres descriptivos en español para variables, funciones y módulos.

Separar lógica por pantalla o componente.

Centralizar llamadas fetch o peticiones a la API cuando aplique.

Validar entradas antes de enviar datos al backend.

Manejar errores de forma controlada y visible para el usuario.

Ejemplos de organización
/wwwroot/js
├── autenticacion.js
├── registro-finca.js
├── evaluaciones.js
├── pagos.js
├── auditoria.js
└── utilidades.js
Buenas prácticas

Usar addEventListener en lugar de eventos inline.

Esperar carga del DOM antes de manipular elementos.

Mantener funciones cortas y especializadas.

Reutilizar utilidades comunes.

Evitar lógica de negocio en JavaScript que deba estar validada en el servidor.

<a id="sec-3-6-3"></a>

3.6.3 Estándares HTML [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

Las vistas del sistema deben construirse con estructura semántica y foco en accesibilidad.

Reglas generales

Usar etiquetas semánticas como header, main, section, nav, article, footer.

Asociar siempre label con sus campos de formulario.

Respetar jerarquía correcta de encabezados.

Mantener formularios claros, legibles y agrupados por contexto.

Asegurar navegación entendible por teclado y lectores de pantalla.

Evitar estructuras innecesariamente complejas.

Buenas prácticas

Usar botones para acciones y enlaces para navegación.

Añadir textos de apoyo donde exista validación o ambigüedad.

Incluir mensajes de error visibles y comprensibles.

Mantener consistencia entre formularios de autenticación, registro, fincas y pagos.

Diseñar tablas con encabezados claros y estructura accesible.

<a id="sec-4"></a>

4. Anexos [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

<a id="sec-4-1"></a>

4.1 Recursos visuales y elementos pendientes [⬆️](https://github.com/dcruzm-ops/HummingBird_Solutions/wiki/Informe-de-An%C3%A1lisis-y-Dise%C3%B1o-de-Software-%E2%80%93-Sistema-de-Pago-por-Servicios-Ambientales-%28PSA-Costa-Rica%29/_edit#tabla-de-contenidos)

En esta primera versión del IAS quedan identificados los siguientes elementos pendientes de incorporación o refinamiento:

Diagramas pendientes

Diagrama de arquitectura por capas

Diagrama entidad-relación formal

Diagrama de clases del dominio

Mapa de navegación visual

Wireframes pendientes

Recuperación de contraseña

Registro de finca

Detalle de finca

Formulario de evaluación técnica

Historial de pagos

Configuración de parámetros de pago

Auditoría / logs

Reportes
