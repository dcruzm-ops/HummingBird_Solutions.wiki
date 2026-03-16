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