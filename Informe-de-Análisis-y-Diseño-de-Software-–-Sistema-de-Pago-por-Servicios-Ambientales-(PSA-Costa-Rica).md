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
    - [3.4.2 Representación del Mapa de Navegación](#sec-3-4-3)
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
## 1. Introducción

El presente documento describe el análisis y diseño del **Sistema de Pago por Servicios Ambientales (PSA Costa Rica)**, una solución web orientada a la gestión de fincas, su evaluación técnica por parte de un Ingeniero Forestal y la administración de pagos bajo reglas configurables. Este informe servirá como guía de referencia para la construcción, mantenimiento y evolución del sistema dentro del **Proyecto 2 de Hummingbird Solutions**.

<a id="sec-1-1"></a>
### 1.1 Propósito

El propósito de este documento es detallar la propuesta de diseño del sistema, de manera que el equipo cuente con una referencia clara para la implementación del software. Se documentan componentes técnicos, visuales, estructurales y de navegación que permitan mantener consistencia durante el desarrollo del MVP y en futuras iteraciones.

<a id="sec-1-2"></a>
### 1.2 Antecedentes

El sistema surge como parte del Proyecto 2 del curso, con el objetivo de construir una aplicación web para apoyar un proceso de **registro de fincas**, **evaluación técnica**, **parametrización de pagos**, **seguimiento de cuotas** y **auditoría de acciones críticas**.

El diseño parte de tres insumos principales:

- La **Especificación de Requerimientos de Software (ERS)** del proyecto.
- Los **wireframes preliminares elaborados en Figma**.
- La definición inicial del modelo de datos contenida en las hojas **“Tablas Final”** y **“Modelo Entidad Relacion MER”**.

<a id="sec-1-3"></a>
### 1.3 Audiencia

Este documento está dirigido a:

- Equipo de desarrollo
- Equipo de calidad
- Coordinación del proyecto
- Docentes evaluadores

<a id="sec-1-4"></a>
### 1.4 Visión General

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
## 2. Referencias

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
## 3. Especificación de Diseño

La especificación de diseño contempla los siguientes componentes principales:

- Diseño técnico
- Diseño gráfico
- Estructura de la aplicación
- Mapa de navegación
- Wireframes
- Estándares

<a id="sec-3-1"></a>
### 3.1 Diseño Técnico

<a id="sec-3-1-1"></a>
#### 3.1.1 Arquitectura de la aplicación

El sistema se implementará bajo una **arquitectura por capas**, siguiendo el enfoque técnico definido para el proyecto y el material académico del curso. Esta arquitectura busca mantener separación de responsabilidades, bajo acoplamiento y facilidad de mantenimiento.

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

La siguiente figura corresponde al diagrama general de arquitectura del sistema.

<a href="https://github.com/user-attachments/assets/51a0c268-70df-4651-aa3e-3f40bb56e93d">
  <img width="207" alt="Diagrama de Arquitectura por Capas PAS" src="https://github.com/user-attachments/assets/337f268a-f5d7-4d5a-903a-4fdf29a5d09d" />
</a>

La siguiente figura corresponde al diagrama de despliegue en Azure.

<a href="https://github.com/user-attachments/assets/c34dfdc7-1cde-4dc5-9d36-d97c7f71036c">
  <img width="272" alt="Diagrama de despliegue en Azure PAS" src="https://github.com/user-attachments/assets/687293f8-4269-4bb4-bffd-3a5e1413816d" />
</a>



<a id="sec-3-1-2"></a>
#### 3.1.2 Modelo de Base de Datos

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

<a href="https://github.com/user-attachments/assets/62561108-9bdd-41c1-b559-a5ac956ba14b">
  <img width="2082" alt="Model Entidad-Relacion MER" src="https://github.com/user-attachments/assets/62561108-9bdd-41c1-b559-a5ac956ba14b" />
</a>


<a id="sec-3-1-3"></a>
#### 3.1.3 Modelo de Objetos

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

La siguiente figura corresponde al modelo de objetos del sistema.

<a href="https://github.com/user-attachments/assets/02daed9b-743f-4233-b225-aff3194d366c">
  <img width="4463" alt="Propuesta Diagrama de Clases PAS" src="https://github.com/user-attachments/assets/02daed9b-743f-4233-b225-aff3194d366c" />
</a>


---

<a id="sec-3-2"></a>
### 3.2 Diseño Gráfico

El diseño gráfico del sistema parte de la línea visual observada en los wireframes preliminares. La propuesta busca transmitir una identidad asociada con sostenibilidad, naturaleza, trazabilidad y claridad operativa.

<a id="sec-3-2-1"></a>
#### 3.2.1 Paleta de Colores

La interfaz contempla soporte para **modo claro** y **modo oscuro**, ambos requeridos dentro del alcance del sistema.

##### Paleta base propuesta

**Modo claro**
- Fondo principal: `#F4F7F3` <img width="100" height="14" alt="colores" src="https://github.com/user-attachments/assets/527e2ce8-ebf4-484f-8b9e-49fc8cb6db54" />

- Superficie: `#FFFFFF` <img width="100" height="14" alt="ffffff" src="https://github.com/user-attachments/assets/c2755970-d632-4d21-b9d4-f8df5c28343b" />

- Borde suave: `#D8E3D6` <img width="100" height="14" alt="color" src="https://github.com/user-attachments/assets/88e94c91-bde0-49fe-afae-59e67e11ffed" />

- Texto principal: `#162117` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/6c965d6c-da1e-4a14-aa4d-7765e1e19a34" />

- Texto secundario: `#5F6E61` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/f629779f-6dd2-4f34-962d-3fab02c5f53e" />

- Verde principal: `#24742E` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/ad09eff3-4260-4b4b-9a75-6df72a0e837f" />

- Verde de acción: `#2E9739` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/2eb1cc59-cf6b-44fb-8a1d-20635e959c5e" />


**Modo oscuro**
- Fondo principal: `#07140B` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/5b689282-32db-47e3-acfc-321df865b914" />

- Superficie: `#0E1F12` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/061c97d3-f91f-4b95-8b8c-5ac99f8e6626" />

- Borde suave: `#1E3A24` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/a3061693-f7f2-4414-b34e-3faea565e873" />

- Texto principal: `#EAF2EA` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/4346b5a3-e066-49ea-97aa-b3f2fbe24a97" />

- Texto secundario: `#A9B5A9` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/6252dce7-3c37-4666-b66c-606dd228fb2a" />

- Verde principal: `#2E9739` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/0856c557-6e45-4bc2-808c-08ccb9fdbd67" />

- Verde de acción: `#39A845` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/f1391756-e56a-42c7-8fb3-2d049feabd49" />


##### Colores complementarios por estado

- Éxito / aprobado: `#2E9739` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/f1cdde29-d75a-4833-bd2f-b06c28ed539c" />

- Advertencia / pendiente: `#C99612` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/e190db30-74c2-4aa7-a602-0bf5b485221a" />

- Error / rechazo: `#D94A4A` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/4190d858-e6d5-4f6d-9fd9-b2808e65a3ee" />

- Información / navegación técnica: `#0EA5C6` <img width="100" height="14" alt="image" src="https://github.com/user-attachments/assets/5fffcf20-222e-4f4b-a183-acee026eeba2" />


##### Justificación visual

- El verde domina la identidad del producto por su asociación directa con ambiente, bosque, finca y protección.
- El contraste entre fondos y superficies facilita lectura en paneles administrativos.
- El uso de colores por estado ayuda a identificar rápidamente aprobación, pendientes, rechazo y acciones críticas.
- La coexistencia de modo claro y oscuro favorece accesibilidad visual y alineación con el prototipo actual.

<a id="sec-3-2-2"></a>
#### 3.2.2 Tipografía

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
#### 3.2.3 Imágenes y Recursos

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


<a href="https://github.com/user-attachments/assets/d228adf9-6958-4b7a-832f-979922991a45">
  <img width="1024" alt="PSA Costa Rica " src="https://github.com/user-attachments/assets/d228adf9-6958-4b7a-832f-979922991a45" />
</a>

---

<a id="sec-3-3"></a>
### 3.3 Estructura de la Aplicación

La organización del proyecto debe seguir una estructura alineada con la arquitectura por capas y con los lineamientos técnicos definidos para la solución.

<a id="sec-3-3-1"></a>
#### 3.3.1 Estructura de Carpetas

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
```

##### Propósito de la estructura

- Separar claramente presentación, servicios, lógica de negocio y persistencia.
- Facilitar mantenimiento por módulo y por entidad.
- Preparar la solución para ampliación futura.
- Mantener una organización consistente entre backend, frontend y scripts de base de datos.

<a id="sec-3-3-2"></a>
#### 3.3.2 Convenciones Generales

Las siguientes convenciones deberán aplicarse en todo el proyecto:

- Los nombres técnicos del código se manejarán en español.
- Cada clase debe tener una responsabilidad clara y única.
- Los controladores deben mantenerse ligeros y actuar solo como intermediarios.
- La lógica del negocio debe vivir en AppCore.
- Los DTOs deben ser usados para transporte de datos entre capas.
- El acceso a la base de datos debe quedar encapsulado en DataAccess.
- No se permite acceso directo desde WebAPI hacia SQL Server.
- Las entidades del dominio no deben asumir responsabilidades de interfaz.
- Las reglas configurables de pagos deben poder cambiar sin recompilar el sistema.
- Las transacciones históricas o cuotas ya definidas no deben afectarse retroactivamente por cambios de configuración futuros.

<a id="sec-3-4-3"></a>

<a id="sec-3-4"></a>
### 3.4 Mapa de Navegación

<a id="sec-3-4-1"></a>
#### 3.4.1 Descripción

El mapa de navegación del sistema **PSA Costa Rica** organiza la experiencia del usuario a partir de una **entrada común de autenticación** y una **redirección automática según el rol autenticado**. Esta estructura responde al enfoque multirol definido en el ERS, donde el sistema contempla tres perfiles principales:

- **Dueño de finca**
- **Ingeniero Forestal**
- **Administrador**

La navegación del sistema se estructura en tres niveles principales:

1. **Pantallas públicas de acceso**
   - Inicio de sesión
   - Registro de usuario
   - Recuperación de contraseña
   - Restablecimiento de contraseña mediante token

2. **Pantallas base por rol**
   - Dashboard del Dueño
   - Dashboard del Ingeniero Forestal
   - Dashboard del Administrador

3. **Pantallas operativas por módulo**
   - Registro y consulta de fincas
   - Evaluación técnica
   - Parametrización de pagos
   - Gestión de planes y cuotas
   - Reportes
   - Auditoría y trazabilidad

La propuesta de navegación busca mantener los siguientes principios:

- Un único punto de entrada para todos los usuarios.
- Acceso restringido según el rol autenticado.
- Navegación clara desde paneles principales hacia listados, formularios y pantallas de detalle.
- Separación funcional entre procesos del Dueño, del Ingeniero Forestal y del Administrador.
- Coherencia con los wireframes preliminares elaborados para autenticación, dashboards, registro de finca, evaluación técnica, cálculo de pagos y auditoría.

Además, el sistema debe mantener consistencia entre sus variantes de **modo claro** y **modo oscuro**, sin que esto implique rutas de navegación distintas, ya que ambas corresponden a la misma estructura funcional.

<a id="sec-3-4-2"></a>
#### 3.4.2 Mapa de Navegación Visual

El siguiente esquema representa la estructura de navegación propuesta para el MVP del sistema PSA Costa Rica.

```text
Inicio
├── Iniciar sesión
├── Registrarse
└── Recuperar contraseña
    └── Restablecer contraseña con token

Después de autenticación
├── Dueño de Finca
│   ├── Dashboard principal
│   ├── Registrar finca
│   ├── Mis fincas
│   │   └── Detalle de finca
│   │       ├── Datos generales
│   │       ├── Ubicación en mapa
│   │       ├── Características de la finca
│   │       ├── Evidencias
│   │       ├── Estado de evaluación
│   │       ├── Historial de pagos
│   │       ├── Plan anual y cuotas
│   │       └── Cuenta bancaria
│   │           └── Registrar o actualizar cuenta bancaria
│   ├── Notificaciones
│   └── Cerrar sesión
│
├── Ingeniero Forestal
│   ├── Dashboard principal
│   ├── Fincas registradas o pendientes
│   │   └── Detalle de finca
│   │       ├── Información general de la finca
│   │       ├── Evidencias del dueño
│   │       └── Nueva evaluación técnica
│   │           ├── Registrar fecha de visita
│   │           ├── Ajustar datos técnicos
│   │           ├── Registrar observaciones
│   │           ├── Adjuntar evidencia técnica
│   │           └── Emitir decisión técnica
│   │               ├── Califica
│   │               └── No califica
│   ├── Evaluaciones en proceso
│   ├── Historial de evaluaciones
│   ├── Reportes del ingeniero
│   └── Cerrar sesión
│
└── Administrador
    ├── Dashboard principal
    ├── Gestión de usuarios
    ├── Parámetros de pago
    │   ├── Precio base por hectárea
    │   ├── Ajustes porcentuales
    │   ├── Tope de ajuste
    │   └── Versionado de configuración
    ├── Validación de cuentas bancarias
    ├── Planes de pago
    │   └── Detalle del plan
    │       ├── Cuotas mensuales
    │       ├── Estado de pago
    │       └── Atrasos acumulados
    ├── Reportes generales
    ├── Auditoría y logs
    └── Cerrar sesión
```

La siguiente figura corresponderá al diagrama visual definitivo del mapa de navegación del sistema.
<a href="https://github.com/user-attachments/assets/a7494e66-903d-4ed6-bc13-036ea6f345e3">
  <img width="10256" alt="Mapa de Navegacion - PSA Costa Rica por Hummingbird Solutions" src="https://github.com/user-attachments/assets/a7494e66-903d-4ed6-bc13-036ea6f345e3" />
</a>



##### Consideraciones del mapa propuesto

- El **Dueño de finca** concentra su experiencia en el registro de propiedades, consulta del estado de evaluación, visualización de pagos y gestión de cuenta bancaria.
- El **Ingeniero Forestal** concentra su experiencia en la revisión técnica, ajuste de información, adjunto de evidencia, seguimiento del estado de evaluación y emisión de la decisión técnica.
- El **Administrador** concentra su experiencia en la parametrización del sistema, gestión de usuarios, validación de cuentas bancarias, seguimiento de planes de pago y consulta de auditoría.
- Las variantes de interfaz en modo claro y modo oscuro no alteran la lógica de navegación, únicamente la presentación visual.
- Este mapa corresponde al flujo funcional esperado para el **MVP** y podrá refinarse conforme se consoliden los wireframes finales y las decisiones de implementación.

<a id="sec-3-5"></a>
### 3.5 Wireframes

<a id="sec-3-5-1"></a>
#### 3.5.1 Consideraciones

Para el proyecto PSA Costa Rica, los wireframes deben servir como guía para:

- Validar la experiencia de usuario por rol
- Alinear el diseño visual con la temática ambiental
- Identificar pantallas pendientes antes del desarrollo
- Confirmar estructura de formularios, tablas, tarjetas y paneles
- Mantener consistencia entre modo claro y modo oscuro

##### Pantallas identificadas en prototipos preliminares

- Inicio de sesión
- Registro de usuario
- Panel de propietario
- Panel de ingeniero forestal
- Panel de administración
- Variante en modo claro y modo oscuro
- Recuperar contraseña
- Registro de finca
- Detalle de finca
- Formulario de evaluación técnica
- Historial de pagos
- Configuración de parámetros de pago
- Auditoría / logs
- Reportes

El siguiente enlace corresponde a las pantallas prototipadas del sistema.

Enlace a los Wireframes: https://www.figma.com/design/Gb7LjSbR4Zq6xulB4Z9p9l/wireframes?node-id=0-1&t=m2om1e9REqDA1VFH-1

**Nota:** en esta primera versión del IAS, las capturas actuales deben entenderse como prototipos preliminares en Figma, sujetos a refinamiento visual y funcional.

<a id="sec-3-6"></a>
### 3.6 Estándares

<a id="sec-3-6-1"></a>
#### 3.6.1 Estándares CSS

Los estilos visuales deberán seguir lineamientos consistentes y reutilizables.

##### Reglas generales

- Definir variables globales de color, tipografía, bordes y espaciado.
- Separar estilos por responsabilidad y por módulo visual.
- Evitar estilos inline.
- Favorecer clases reutilizables para botones, tarjetas, formularios, tablas y estados.
- Implementar soporte para modo claro y modo oscuro mediante variables o clases raíz.
- Usar nombres de clase descriptivos y consistentes en español cuando sea posible.

##### Ejemplos de organización

```text
/wwwroot/css
├── global.css
├── variables.css
├── autenticacion.css
├── propietario.css
├── ingeniero.css
├── administrador.css
└── componentes.css
```

##### Buenas prácticas

- Usar `:root` para variables globales.
- Mantener separación entre layout, componentes y estados.
- Cuidar contraste visual y legibilidad.
- Mantener consistencia en márgenes, padding, bordes y radios.
- No duplicar reglas si pueden centralizarse.

<a id="sec-3-6-2"></a>
#### 3.6.2 Estándares JavaScript

Aunque la solución está centrada en C#, los scripts del lado cliente que apoyen la WebApp deben seguir criterios claros.

##### Reglas generales

- Mantener JavaScript en archivos separados.
- Evitar código embebido en la vista.
- Usar nombres descriptivos en español para variables, funciones y módulos.
- Separar lógica por pantalla o componente.
- Centralizar llamadas `fetch` o peticiones a la API cuando aplique.
- Validar entradas antes de enviar datos al backend.
- Manejar errores de forma controlada y visible para el usuario.

##### Ejemplos de organización

```text
/wwwroot/js
├── autenticacion.js
├── registro-finca.js
├── evaluaciones.js
├── pagos.js
├── auditoria.js
└── utilidades.js
```

##### Buenas prácticas

- Usar `addEventListener` en lugar de eventos inline.
- Esperar carga del DOM antes de manipular elementos.
- Mantener funciones cortas y especializadas.
- Reutilizar utilidades comunes.
- Evitar lógica de negocio en JavaScript que deba estar validada en el servidor.

<a id="sec-3-6-3"></a>
#### 3.6.3 Estándares HTML

Las vistas del sistema deben construirse con estructura semántica y foco en accesibilidad.

##### Reglas generales

- Usar etiquetas semánticas como `header`, `main`, `section`, `nav`, `article`, `footer`.
- Asociar siempre `label` con sus campos de formulario.
- Respetar jerarquía correcta de encabezados.
- Mantener formularios claros, legibles y agrupados por contexto.
- Asegurar navegación entendible por teclado y lectores de pantalla.
- Evitar estructuras innecesariamente complejas.

##### Buenas prácticas

- Usar botones para acciones y enlaces para navegación.
- Añadir textos de apoyo donde exista validación o ambigüedad.
- Incluir mensajes de error visibles y comprensibles.
- Mantener consistencia entre formularios de autenticación, registro, fincas y pagos.
- Diseñar tablas con encabezados claros y estructura accesible.

<a id="sec-4"></a>
## 4. Anexos

<a id="sec-4-1"></a>
### 4.1 Recursos visuales y elementos pendientes

En esta primera versión del IAS quedan identificados los siguientes elementos pendientes de incorporación o refinamiento:

##### Diagramas pendientes

- Mapa de navegación visual
