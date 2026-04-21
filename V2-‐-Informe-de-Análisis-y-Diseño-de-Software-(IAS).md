<a id="tabla-de-contenidos"></a>
--
# V2 Informe de Análisis y Diseño de Software – Sistema de Pago por Servicios Ambientales (PSA Costa Rica)
 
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
- [3.4.2 Representación del Mapa de Navegación](#sec-3-4-2)
- [3.5 Wireframes](#sec-3-5)
- [3.5.1 Definición](#sec-3-5-1)
- [3.5.2 Consideraciones](#sec-3-5-2)
- [3.5.3 Ejemplo Wireframe](#sec-3-5-3)
- [3.6 Estándares](#sec-3-6)
- [3.6.1 Estándares CSS](#sec-3-6-1)
- [3.6.2 Estándares JavaScript](#sec-3-6-2)
- [3.6.3 Estándares HTML](#sec-3-6-3)
- [4. Anexos](#sec-4)
- [4.1 Hallazgos, deuda técnica y observaciones](#sec-4-1)
- [4.2 Reglas de negocio consolidadas](#sec-4-2)
- [4.3 Seguridad y control de acceso](#sec-4-3)
- [4.4 Consideraciones no funcionales](#sec-4-4)
- [4.5 Decisiones de diseño](#sec-4-5)
- [4.6 Conclusión](#sec-4-6)
 
---
 
<a id="sec-1"></a>
## 1. Introducción
 
El presente documento corresponde al **Informe de Análisis y Diseño de Software (IAS)** del sistema **PSA Costa Rica**, elaborado con base en el estado actual del repositorio (WebApp, WebAPI, AppCore, DataAccess, DTOs/Entidades y scripts SQL).
 
<a id="sec-1-1"></a>
### 1.1 Propósito
 
El propósito de este documento es detallar la propuesta de diseño del sistema, de manera que el equipo cuente con una referencia clara para la implementación del software. Se documentan componentes técnicos, visuales, estructurales y de navegación que permitan mantener consistencia durante el desarrollo del MVP y en futuras iteraciones.
 
<a id="sec-1-2"></a>
### 1.2 Antecedentes
 
El sistema se desarrolló como una solución web por capas para gestionar:
 
- Registro de fincas.
- Evaluación técnica por rol de ingeniería.
- Configuración y cálculo de pagos.
- Seguimiento de planes, cuotas y estados.
- Seguridad de acceso y auditoría de acciones.
 
El desarrollo de esta aplicación se enmarca en el contexto académico del curso **Proyecto 2**.
 
El IAS histórico se utiliza únicamente como referencia de estructura documental; el contenido de esta versión se deriva de artefactos de implementación actuales.
 
<a id="sec-1-3"></a>
### 1.3 Audiencia
- Equipo de desarrollo.
- Equipo de calidad.
- Coordinación académica y gestión de proyecto.
- Docentes o revisores técnicos.
 
<a id="sec-1-4"></a>
### 1.4 Visión General
 
Este documento conserva la estructura del IAS original, pero con contenido actualizado sobre:
 
- Diseño técnico real.
- Diseño de datos vigente.
- Navegación y módulos implementados.
- Seguridad, estándares y deuda técnica observable.
 
---
 
<a id="sec-2"></a>
## 2. Referencias
 
Fuentes utilizadas para esta versión del informe:
 
- Código fuente actual del repositorio PSA Costa Rica.
- Solución `.slnx` y proyectos por capa (WebApp/WebAPI/AppCore/DataAccess/EntidadesDTO).
- Scripts SQL de `BaseDatos/` y `scripts/sql/`.
- Flujo CI de `.github/workflows/ci.yml`.
- Documento de despliegue `docs/deploy-azure-cicd.md`.
 
Referencias de marco teórico (vigentes para contexto académico):
 
- Pressman & Maxim (2020), *Software Engineering: A Practitioner's Approach*.
- Sommerville (2016), *Software Engineering*.
 
---
 
<a id="sec-3"></a>
## 3. Especificación de Diseño
 
<a id="sec-3-1"></a>
### 3.1 Diseño Técnico
 
<a id="sec-3-1-1"></a>
#### 3.1.1 Arquitectura de la aplicación
 
La solución usa arquitectura por capas con separación clara de responsabilidades:
 
- **PSA.WebApp (MVC)**: presentación, navegación, sesión web por cookies.
- **PSA.WebAPI**: endpoints HTTP, JWT, autorización por rol/política.
- **PSA.AppCore**: managers y servicios con reglas de negocio.
- **PSA.DataAccess**: DAOs y acceso a SQL Server.
- **SQL Server**: almacenamiento relacional, SPs, vistas, trazabilidad.
 
Decisiones arquitectónicas observadas:
 
- WebApp consume API; no hay acceso directo a base de datos desde UI.
- API delega reglas de negocio relevantes a AppCore.
- Seguridad híbrida por rol (`Authorize(Roles=...)`) y permisos (`Policy`, claim `perm`).
 
##### 3.1.1.1 Diagrama de arquitectura
 
<img width="500" height="400" alt="diagrama arquitectura" src="https://github.com/user-attachments/assets/cc3f8ca8-ac34-46b9-aa53-f7ca49ac5b5a" />

 
##### 3.1.1.2 Diagrama de despliegue
 
<img width="200" height="400" alt="despliegue" src="https://github.com/user-attachments/assets/8efaeb52-a474-4d2e-b3fb-59e11f3f6526" />
 
<a id="sec-3-1-2"></a>
#### 3.1.2 Modelo de Base de Datos
 
Modelo relacional principal (corroborado en scripts):
 
- Seguridad: `Roles`, `Permisos`, `RolesPermisos`, `Usuarios`, `TokensRecuperacion`.
- Núcleo: `Fincas`, `EvaluacionesTecnicas`, `FincaEvidencias`, `EvaluacionEvidencias`.
- Pagos: `ConfiguracionesPago`, `ConfiguracionPagoDetalle`, `PlanesPago`, `PlanesPagoDetalleCalculo`, `CuotasPago`, `TransaccionesPago`.
- Soporte: `CuentasBancarias`, `Notificaciones`, `AuditoriaLog`, `CatalogoFincaValores`.
 
Relaciones funcionales relevantes:
 
- Usuario -> Rol y Rol -> Permisos.
- Propietario -> Fincas -> Evaluaciones.
- Evaluación -> Plan -> Cuotas.
- Usuario -> Notificaciones y Auditoría.
 
Observaciones de consistencia:
 
- Existen scripts de normalización para variantes históricas de tabla (`RolesPermisos` / `RolPermisos`).
- Se refuerza una única configuración de pago activa con índice filtrado.
- `No se pudo corroborar en el código` una integración bancaria externa productiva, aunque existe tabla transaccional.
 
##### 3.1.2.1 Diagrama de base de datos
 
<img width="3927" alt="Base de Datos - PSA Costa Rica" src="https://github.com/user-attachments/assets/f4f6539d-3412-4e24-93d8-ac0c3e0d0cca" />

 
<a id="sec-3-1-3"></a>
#### 3.1.3 Modelo de Objetos
 
Objetos/DTOs de negocio más relevantes en la versión final:
 
- Autenticación y seguridad: `InicioSesionDTO`, `RegistrarUsuarioDTO`, `RespuestaInicioSesionDTO`, `TokenRecuperacion`.
- Fincas: `RegistrarFincaDTO`, `FincaResumenDTO`, `FincaDetalleDTO`.
- Evaluaciones: DTOs de flujo técnico y estados (`Pendiente`, `En proceso`, `Evaluada – Califica`, etc.).
- Pagos: `PlanPagoDTO`, `CuotaPlanPagoDTO`, DTOs de lectura Owner/Engineer/Admin y estados de plan/cuota.
- Perfil, administración, reportes y notificaciones con ViewModels/DTOs de soporte.
 
##### 3.1.3.1 Diagrama de clases
 
<img width="900" height="350" alt="clases" src="https://github.com/user-attachments/assets/2de1eec0-e0f2-400a-a06f-3bc49857f3a5" />
 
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
 
<a id="sec-3-3-1"></a>
#### 3.3.1 Estructura de Carpetas
 
Estructura base real de solución:
 
```text
/psa-costa-rica.slnx
/PSA.WebApp
/PSA.WebAPI
/PSA.AppCore
/PSA.DataAccess
/PSA.EntidadesDTO
/PSA.AppCore.Tests
/BaseDatos
/scripts/sql
/docs
```
 
<a id="sec-3-3-2"></a>
#### 3.3.2 Convenciones Generales
 
Convenciones efectivas observables:
 
- Separación por responsabilidad de capa/proyecto.
- Managers/Services para reglas de negocio en AppCore.
- DAO para persistencia y consultas SQL.
- DTOs para intercambio de datos y contratos API.
- Uso de auditoría para eventos sensibles.
 
---
 
<a id="sec-3-4"></a>
### 3.4 Mapa de Navegación
 
<a id="sec-3-4-1"></a>
#### 3.4.1 Descripción
 
La navegación se organiza por autenticación inicial y redirección por rol:
 
- Público: inicio, login, registro, recuperación/restablecimiento.
- Propietario: fincas, pagos, reportes propios, notificaciones, perfil.
- Ingeniero: bandeja/evaluación técnica, pagos pendientes de aprobación final, reportes técnicos.
- Administrador: usuarios, roles/permisos, configuración de pagos, validación de cuentas, auditoría, reportes.
 
<a id="sec-3-4-2"></a>
#### 3.4.2 Representación del Mapa de Navegación
 
```text
Inicio
├── Iniciar sesión
├── Registro
└── Recuperación de contraseña
└── Validar token / restablecer
 
Autenticado
├── Dashboard por rol
│
├── Propietario
│   ├── Mis fincas / Registrar finca / Detalle
│   ├── Renovación anual
│   ├── Pagos (planes, detalle, historial, cuenta bancaria)
│   ├── Reportes dueño
│   ├── Notificaciones
│   └── Mi perfil
│
├── Ingeniero
│   ├── Fincas pendientes / evaluaciones
│   ├── Resultado técnico
│   ├── Planes pendientes de aprobación final
│   ├── Reportes ingeniero
│   ├── Notificaciones
│   └── Mi perfil
│
└── Administrador
├── Gestión de usuarios
├── Roles y permisos
├── Parámetros de pago
├── Validación de cuentas bancarias
├── Auditoría
├── Reportes administrativos
└── Mi perfil
```
 
<img width="1500" height="450" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/51a8d552-de5c-4adf-8597-4b6c65983048" />

 
---
 
<a id="sec-3-5"></a>
### 3.5 Wireframes
 
3.5.1 Consideraciones
Para el proyecto PSA Costa Rica, los wireframes deben servir como guía para:

Validar la experiencia de usuario por rol
Alinear el diseño visual con la temática ambiental
Identificar pantallas pendientes antes del desarrollo
Confirmar estructura de formularios, tablas, tarjetas y paneles
Mantener consistencia entre modo claro y modo oscuro
Pantallas identificadas en prototipos preliminares
Inicio de sesión
Registro de usuario
Panel de propietario
Panel de ingeniero forestal
Panel de administración
Variante en modo claro y modo oscuro
Recuperar contraseña
Registro de finca
Detalle de finca
Formulario de evaluación técnica
Historial de pagos
Configuración de parámetros de pago
Auditoría / logs
Reportes
El siguiente enlace corresponde a las pantallas prototipadas del sistema.

Enlace a los Wireframes: https://www.figma.com/design/Gb7LjSbR4Zq6xulB4Z9p9l/wireframes?node-id=0-1&t=m2om1e9REqDA1VFH-1
---
 
<a id="sec-3-6"></a>
### 3.6 Estándares
 
<a id="sec-3-6-1"></a>
#### 3.6.1 Estándares CSS
- Evitar el uso de estilos inline en las vistas Razor.
- Centralizar estilos en archivos CSS reutilizables (variables.css, layout, componentes).
- Mantener consistencia visual entre módulos (Propietario, Ingeniero, Administrador).
- Uso de clases reutilizables basadas en Bootstrap para estructura y diseño responsivo.
 
<a id="sec-3-6-2"></a>
#### 3.6.2 Estándares JavaScript
- Separar scripts por vista o funcionalidad (ej: RegistrarFinca.js, MisFincas.js).
- Evitar lógica de negocio en el cliente; toda validación crítica se realiza en la API.
- Uso de fetch o servicios JS para consumir endpoints del WebAPI.
- Manejo de eventos del DOM (ej: DOMContentLoaded) para inicializar scripts.
- Mostrar mensajes de error/éxito al usuario según respuesta del API.
 
<a id="sec-3-6-3"></a>
#### 3.6.3 Estándares HTML
- Uso de HTML semántico en vistas Razor (form, section, nav, etc.).
- Formularios con validaciones claras (required, mensajes de error visibles).
- Uso de @Html.AntiForgeryToken() en formularios POST.
- Navegación coherente entre vistas (Mis Fincas → Detalle → Evaluación).
- Accesibilidad básica: etiquetas claras, botones identificables y estructura ordenada.
 
---
 
<a id="sec-4"></a>
## 4. Anexos
 
<a id="sec-4-1"></a>
### 4.1 Hallazgos, deuda técnica y observaciones
1. Coexistencia de controladores con alcance similar (`FincaController` y `FincasController`) sugiere evolución incremental.
2. En `04_creacion_stored_procedures.sql` existen bloques repetidos de procedimientos en el histórico del archivo.
3. Persisten scripts de compatibilidad para normalizar roles/permisos por diferencias históricas de esquema.
4. Tabla `TransaccionesPago` existe, pero `No se pudo corroborar en el código` integración bancaria real de extremo a extremo.
 
<a id="sec-4-2"></a>
### 4.2 Reglas de negocio consolidadas
- Decisión técnica válida: `Califica` / `No Califica`.
- Si finca califica, se genera plan preliminar para ciclo siguiente.
- Tope de ajuste de pago limitado por configuración y tope institucional de 40%.
- No se recalcula/sobrescribe plan para misma finca-año cuando ya existe.
- Renovación anual restringida por elegibilidad de estado de plan y existencia de evaluación pendiente.
- Recuperación de contraseña: token expirable, un uso e invalidación de tokens previos.
 
<a id="sec-4-3"></a>
### 4.3 Seguridad y control de acceso
- JWT en API y cookie auth en WebApp.
- Autorización por rol + políticas por permisos.
- Throttle de intentos de login por email/IP.
- Auditoría de eventos de autenticación y operaciones sensibles.
 
<a id="sec-4-4"></a>
### 4.4 Consideraciones no funcionales
- **Mantenibilidad:** separación por capas y proyectos.
- **Escalabilidad:** modelo extensible de permisos y configuración de pagos.
- **Rendimiento:** uso de SPs/vistas para operaciones de reporte.
- **Disponibilidad:** pipeline CI activo; despliegue cloud real `Pendiente de validación`.
- **Trazabilidad:** bitácora en `AuditoriaLog`.
 
<a id="sec-4-5"></a>
### 4.5 Decisiones de diseño
- Arquitectura por capas para desacoplar UI/API/negocio/datos.
- Control de acceso granular por permisos.
- Motor de pagos basado en configuración activa versionable.
- Notificaciones in-app y correo para hitos de proceso.
 
<a id="sec-4-6"></a>
### 4.6 Conclusión
El sistema PSA Costa Rica, según su estado en el repositorio, muestra una arquitectura y diseño funcionales que son coherentes para un entorno académico o profesional en una etapa avanzada de construcción. El documento refleja el estado real del software, conserva la estructura original del IAS y señala vacíos de corroboración sin inventar comportamientos que no están respaldados por el código.
 

<br class="Apple-interchange-newline">