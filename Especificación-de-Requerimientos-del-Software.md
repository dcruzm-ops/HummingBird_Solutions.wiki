<a id="sec-1"></a>
## 1. Introducción [⬆️](#tabla-de-contenidos)
Este documento define la **Especificación de Requerimientos de Software (ERS)** para un sistema web orientado a la **gestión de fincas**, su **evaluación técnica** por parte de un **Ingeniero Forestal** y la **gestión/cálculo de pagos** bajo reglas configurables por un **Administrador**.

---

<a id="tabla-de-contenidos"></a>
## Tabla de contenidos
- [1. Introducción](#sec-1)
- [2. Propósito](#sec-2)
- [3. Ámbito del Sistema](#sec-3)
  - [3.1. Descripción de la industria y del cliente](#sec-3-1)
  - [3.2. Problema a resolver](#sec-3-2)
  - [3.3. Objetivos primarios](#sec-3-3)
  - [3.4. Objetivos secundarios](#sec-3-4)
  - [3.5. Restricciones o limitaciones del sistema](#sec-3-5)
- [4. Definiciones o Acrónimos](#sec-4)
- [5. Referencias](#sec-5)
- [6. Perspectiva del Producto](#sec-6)
  - [6.1. Requerimientos](#sec-6-1)
    - [6.1.1. Módulo: Usuarios, Roles y Autenticación](#sec-6-1-1)
    - [6.1.2. Módulo: Registro de Fincas (Propiedades)](#sec-6-1-2)
    - [6.1.3. Módulo: Visitas Técnicas y Evaluación (Ingeniero Forestal)](#sec-6-1-3)
    - [6.1.4. Módulo: Pagos, Parámetros y Plan de Pagos](#sec-6-1-4)
    - [6.1.5. Módulo: Reportes, Trazabilidad y Auditoría](#sec-6-1-5)

- [Requerimientos No Funcionales](#sec-rnf)
  - [2.1 Seguridad](#sec-rnf-2-1)
  - [2.2 Rendimiento](#sec-rnf-2-2)
  - [2.3 Disponibilidad](#sec-rnf-2-3)
  - [2.4 Usabilidad](#sec-rnf-2-4)
  - [2.5 Mantenibilidad y Escalabilidad](#sec-rnf-2-5)

---
<a id="sec-2"></a>
# 2. Propósito
Definir de forma clara y verificable:
- **Qué** debe hacer el sistema (requerimientos funcionales).
- **Bajo qué condiciones** de calidad debe operar (requerimientos no funcionales).
- Los límites del sistema, para alinear el desarrollo y la validación del **MVP**.

<a id="sec-3"></a>
# 3. Ámbito del Sistema

<a id="sec-3-1"></a>
## 3.1. Descripción de la industria y del cliente
El sistema está orientado a un contexto de **gestión de fincas** donde se requiere:
- Registro digital estructurado de propiedades.
- Evaluación técnica en campo o por revisión documental.
- Aprobación/rechazo de elegibilidad (califica/no califica) basada en criterios.
- Cálculo de pagos y seguimiento de planes de pago.
- Evidencia y trazabilidad para control interno (auditoría).

<a id="sec-3-2"></a>
## 3.2. Problema a resolver
El proceso actual (manual o disperso) dificulta:
- Mantener consistencia y evidencia sobre cambios a información de fincas.
- Transparencia entre datos reportados por el dueño vs. ajustes técnicos del ingeniero.
- Configuración controlada de parámetros de pago.
- Seguimiento fiable de pagos, atrasos y reportes por rol.

<a id="sec-3-3"></a>
## 3.3. Objetivos primarios
1. Permitir que el **Dueño** registre una finca con ubicación y características requeridas.
2. Permitir que el **Ingeniero Forestal** evalúe, ajuste información y decida si califica.
3. Calcular pagos bajo reglas claras y configurables por **Administrador**, con desglose.
4. Mantener trazabilidad (logs/auditoría) de acciones críticas y cambios.

<a id="sec-3-4"></a>
## 3.4. Objetivos secundarios
- Mejorar la experiencia de usuario reduciendo el tiempo de registro y simplificando flujos.
- Proveer reportes mensuales/anuales por rol.
- Asegurar disponibilidad y respaldos periódicos para continuidad operativa.

<a id="sec-3-5"></a>
## 3.5. Restricciones o limitaciones del sistema
- El sistema **no valida automáticamente** que una cuenta bancaria pertenezca al dueño: requiere **validación humana** antes de habilitar pagos.
- Los parámetros de pago deben ser **modificables dinámicamente** por el Administrador sin recompilar el sistema.
- Los cambios a parámetros **no deben afectar retroactivamente** transacciones ya registradas (solo cálculos futuros).
- El sistema es **web** (no incluye apps móviles nativas dentro del alcance del MVP).

---
<a id="sec-4"></a>
## 4. Definiciones o Acrónimos
- **ERS:** Especificación de Requerimientos de Software.
- **MVP:** Minimum Viable Product (entrega mínima funcional).
- **RF:** Requerimiento Funcional.
- **RNF:** Requerimiento No Funcional.
- **OTP/Token:** Código de un solo uso para recuperación de contraseña o validación.
- **Trazabilidad/Auditoría (Logs):** Registro de acciones y cambios (quién, qué, cuándo).
- **No retroactividad:** Cambios de configuración no alteran pagos ya calculados/registrados.

---
<a id="sec-5"></a>
## 5. Referencias
- Sesiones 1 y 2 de Requerimientos del Sistema junto a los profesores del Curso Proyecto 2
- Reuniones internas de equipo para consolidacion de requerimientos

---
<a id="sec-6"></a>
## 6. Perspectiva del Producto
Aplicación web multi-rol:
- **Dueño de finca:** registra fincas, consulta estado, pagos e histórico.
- **Ingeniero Forestal:** gestiona evaluaciones, ajusta datos y emite decisión técnica.
- **Administrador:** parametriza reglas de pago, gestiona usuarios y accede a auditoría.

---
<a id="sec-6-1"></a>
## 6.1. Requerimientos

<a id="sec-6-1-1"></a>
### 6.1.1. Módulo: Usuarios, Roles y Autenticación

**Descripción**  
Gestiona registro, inicio de sesión, recuperación de contraseña con token y control de acceso por roles.

**Especificación de Requerimientos**

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RF-AUT-01 | Registro de usuario | El sistema debe permitir el registro de usuarios utilizando correo y contraseña. | Alta |
| RF-AUT-02 | Inicio de sesión | El sistema debe permitir inicio de sesión mediante correo y contraseña. | Alta |
| RF-AUT-03 | Control de acceso por roles | El sistema debe restringir funcionalidades según rol: Dueño, Ingeniero Forestal, Administrador. | Alta |
| RF-AUT-04 | Recuperación de contraseña | El sistema debe permitir recuperación de contraseña mediante token/OTP. | Alta |
| RF-AUT-05 | Reglas del token | El token debe ser único por usuario, regenerarse en cada solicitud e invalidarse automáticamente al ser usado. | Alta |
| RF-AUT-06 | Validez del token | El token debe tener una validez máxima de **1 minuto**. | Alta |

**Relación con Requerimientos No Funcionales de Seguridad**

Los siguientes requerimientos no funcionales de seguridad aplican directamente a este módulo y se implementan de la siguiente forma:

- **RNF-01 – Hashing de contraseñas**  
  - Aplica a `RF-AUT-01` y `RF-AUT-02`.  
  - Toda contraseña capturada en los flujos de registro e inicio de sesión se almacena únicamente en forma de hash utilizando un algoritmo seguro (por ejemplo, bcrypt, Argon2), nunca en texto plano.  
  - Las validaciones de acceso se realizan comparando el hash calculado sobre la contraseña ingresada contra el hash almacenado.

- **RNF-02 – Control de acceso por roles**  
  - Aplica principalmente a `RF-AUT-02` y `RF-AUT03`.  
  - Una vez autenticado el usuario, el módulo emite una sesión/identidad asociada a uno o varios roles (Dueño, Ingeniero Forestal, Administrador).  
  - El módulo de autenticación expone esta información de rol para que el resto de módulos solo permitan acceso a pantallas y operaciones autorizadas según rol (por ejemplo, configuración de parámetros de pago solo visible para Administrador).

- **RNF-03 – Comunicación segura**  
  - Aplica a todos los flujos de este módulo (`RF-AUT-01` a `RF-AUT-06`).  
  - El envío de credenciales (correo y contraseña), generación/verificación de tokens y actualización de contraseñas se realiza exclusivamente sobre conexiones HTTPS, evitando el envío de datos sensibles sin cifrado en tránsito.

- **RNF-04 – Política de token de recuperación**  
  - Aplica directamente a `RF-AUT-04`, `RF-AUT-05` y `RF-AUT-06`.  
  - El módulo de recuperación de contraseña debe generar tokens de un solo uso, únicos por usuario, con validez máxima de 1 minuto, que se invalidan automáticamente al ser utilizados o al solicitar un nuevo token.  
  - Estos tokens se vinculan al usuario y a la solicitud de recuperación correspondiente, evitando reutilización o ataques de fuerza bruta sobre enlaces antiguos.

- **RNF-05 – Logs de movimientos críticos**  
  - Aplica a las operaciones críticas del módulo: intentos de inicio de sesión (exitosos y fallidos), cambio de contraseña, generación y uso de tokens de recuperación, creación y desactivación de usuarios.  
  - Cada una de estas acciones debe registrarse en los logs/auditoría con información mínima de quién (usuario), qué (acción), cuándo (fecha/hora) y desde dónde (IP/dispositivo cuando sea posible), alimentando el módulo de Reportes, Trazabilidad y Auditoría.

---

<a id="sec-6-1-2"></a>
### 6.1.2. Módulo: Registro de Fincas (Propiedades)

**Descripción**  
Permite al Dueño registrar una finca con ubicación, evidencia y características base para evaluación y cálculo.

**Especificación de Requerimientos**

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RF-FIN-01 | Registro de finca | El sistema debe permitir registrar una finca con datos generales (provincia, cantón, distrito). | Alta |
| RF-FIN-02 | Ubicación por mapa | El sistema debe permitir seleccionar la localización mediante mapa interactivo con precisión geográfica. | Alta |
| RF-FIN-03 | Características de finca | El sistema debe permitir registrar características: hectáreas, vegetación, recursos hídricos, uso de suelo y pendiente. | Alta |
| RF-FIN-04 | Evidencia | El sistema debe permitir adjuntar evidencia (fotografías/documentos) para soporte de evaluación. | Media |
| RF-FIN-05 | Validación de hectáreas | El sistema debe validar que las hectáreas sean un número positivo y permitir decimales. | Alta |

---

<a id="sec-6-1-3"></a>
### 6.1.3. Módulo: Visitas Técnicas y Evaluación (Ingeniero Forestal)

**Descripción**  
Permite al Ingeniero gestionar el pipeline de evaluación, ajustar datos de la finca, dejar observaciones y emitir decisión califica/no califica.

**Especificación de Requerimientos**

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RF-EVA-01 | Listado de fincas registradas | El sistema debe permitir al Ingeniero visualizar todas las fincas registradas. | Alta |
| RF-EVA-02 | Estado “En Proceso” | El Ingeniero debe poder marcar una o múltiples fincas como “En Proceso”. | Alta |
| RF-EVA-03 | Visualización de detalle | El sistema debe permitir ver el detalle completo de una finca registrada. | Alta |
| RF-EVA-04 | Ajuste de datos | El Ingeniero debe poder modificar/ajustar datos de la finca como resultado de la evaluación. | Alta |
| RF-EVA-05 | Observaciones y evidencia técnica | El Ingeniero debe poder registrar observaciones y adjuntar evidencia adicional. | Media |
| RF-EVA-06 | Registrar fecha de visita | El sistema debe permitir registrar la fecha de visita/evaluación. | Media |
| RF-EVA-07 | Decisión técnica | El Ingeniero debe poder decidir si una finca califica o no califica para pagos. | Alta |
| RF-EVA-08 | Notificación al dueño | El sistema debe notificar al Dueño ante cambios relevantes (en proceso, observaciones, aprobado/rechazado). | Media |

---

<a id="sec-6-1-4"></a>
### 6.1.4. Módulo: Pagos, Parámetros y Plan de Pagos

**Descripción**  
Define el cálculo de pago mensual, parametrización por admin y generación/seguimiento de plan anual.

**Reglas de Cálculo del Pago**

Para este módulo se aplican las siguientes reglas de negocio para el cálculo del pago:

- **Fórmula general de cálculo**  
  - El pago mensual para una finca aprobada se calcula como:  
    - **Pago mensual = Hectáreas × Precio base por hectárea × (1 + Ajuste total)**  
  - Las hectáreas utilizadas en el cálculo corresponden a las hectáreas **aprobadas** y, en caso de existir, ajustadas por el Ingeniero en el módulo de Visitas Técnicas y Evaluación.

- **Uso de hectáreas y precio base por hectárea**  
  - El **precio base por hectárea** es un parámetro configurable por el Administrador (`RF-PAG-01` y `RF-PAG-06`).  
  - El sistema multiplica las hectáreas aprobadas de la finca por el precio base por hectárea para obtener el **pago base mensual**, antes de aplicar ajustes porcentuales.

- **Aplicación de porcentajes de ajuste**  
  - Sobre el pago base se aplica un **Ajuste total**, calculado como la suma de los porcentajes de ajuste configurados para factores como:
    - Vegetación (tipo/cobertura).
    - Presencia y calidad de recursos hídricos.
    - Pendiente del terreno.
    - Otros factores definidos por la organización (por ejemplo, conservación, accesibilidad, etc.).  
  - Cada factor se configura como un porcentaje positivo o negativo y el sistema calcula el Ajuste total como la suma de todos los porcentajes activos para la finca (`RF-PAG-02`).

- **Tope máximo de ajuste**  
  - El **Ajuste total** está sujeto a un **tope máximo** definido por la regla de negocio (`RF-PAG-03`).  
  - Esto implica que, aunque la suma de porcentajes individuales exceda el tope permitido (en valor absoluto), el sistema debe limitar el Ajuste total a ese valor máximo (por ejemplo, no más de +30% de aumento ni más de -20% de disminución, según lo que se defina).

- **No retroactividad de cambios de parámetros**  
  - Los parámetros configurables (precio base por hectárea, porcentajes de ajuste y topes máximos) pueden modificarse dinámicamente por el Administrador (`RF-PAG-06`).  
  - Sin embargo, **los cambios en estos parámetros solo se aplican a cálculos futuros** de pagos.  
  - Los pagos ya registrados en el sistema (transacciones generadas previamente y asociadas a `RF-PAG-05` y `RF-PAG-07`) **no se recalculan ni se modifican**, cumpliendo con la regla de no retroactividad.

**Especificación de Requerimientos**

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RF-PAG-01 | Pago base por hectárea | El sistema debe calcular el pago mensual base por hectárea. | Alta |
| RF-PAG-02 | Ajustes porcentuales | El sistema debe aplicar ajustes (p. ej. vegetación/recursos hídricos/pendiente) según parámetros. | Alta |
| RF-PAG-03 | Tope de ajuste | El sistema debe limitar el ajuste total para no exceder el porcentaje máximo definido por la regla de negocio. | Media |
| RF-PAG-04 | Desglose del cálculo | El sistema debe mostrar un desglose detallado del pago (componentes y total). | Alta |
| RF-PAG-05 | Registro de transacciones | El sistema debe registrar cada pago/transacción con fecha y monto. | Alta |
| RF-PAG-06 | Parametrización dinámica | El Admin debe poder modificar dinámicamente precio por hectárea y porcentajes sin recompilar el sistema. | Alta |
| RF-PAG-07 | No retroactividad | Cambios de parámetros deben aplicar a cálculos futuros sin modificar transacciones ya registradas. | Alta |
| RF-PAG-08 | Registro de cuenta bancaria | Tras aprobación, el Dueño debe poder registrar/actualizar su cuenta bancaria para pagos. | Alta |
| RF-PAG-09 | Validación humana de cuenta | El sistema debe requerir validación humana antes de habilitar pagos. | Alta |
| RF-PAG-10 | Plan anual de pagos | El sistema debe generar un plan de pagos anual (12 meses) por finca aprobada. | Alta |
| RF-PAG-11 | Manejo de atrasos | Si un pago se atrasa, debe acumularse para ejecución posterior sin recargos. | Media |

---

<a id="sec-6-1-5"></a>
### 6.1.5. Módulo: Reportes, Trazabilidad y Auditoría

**Descripción**  
Permite consulta de información por rol y garantiza trazabilidad mediante logs/auditoría.

**Especificación de Requerimientos**

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RF-REP-01 | Reportes del Dueño | El Dueño debe poder consultar pagos mensuales, fechas e histórico por finca. | Alta |
| RF-REP-02 | Reportes del Ingeniero | El Ingeniero debe poder consultar reportes mensuales/anuales de evaluaciones. | Media |
| RF-REP-03 | Reportes del Administrador | El Admin debe poder consultar resumen general, transacciones e historial de movimientos. | Media |
| RF-REP-04 | Logs de movimientos críticos | El sistema debe registrar en logs movimientos críticos: login, modificaciones, evaluaciones, pagos y cambios administrativos. | Alta |
| RF-REP-05 | Consulta de auditoría | El Admin debe poder consultar logs/auditoría de acciones y cambios en el sistema. | Alta |

---
<a id="sec-rnf"></a>
## Requerimientos No Funcionales 

<a id="sec-rnf-2-1"></a>
### 2.1 Seguridad

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RNF-01 | Hashing de contraseñas | El sistema debe almacenar las contraseñas cifradas utilizando algoritmos de hashing seguros. | Alta |
| RNF-02 | Control de acceso por roles | El sistema debe implementar control de acceso basado en roles (Dueño, Ingeniero Forestal, Administrador). | Alta |
| RNF-03 | Comunicación segura | Toda la comunicación entre cliente y servidor debe realizarse mediante protocolo HTTPS. | Alta |
| RNF-04 | Política de token de recuperación | El token de recuperación de contraseña debe: (1) tener validez máxima de 1 minuto, (2) ser único por usuario, (3) invalidarse automáticamente después de su uso, y (4) generarse nuevamente en cada solicitud de recuperación. | Alta |
| RNF-05 | Logs de movimientos críticos | El sistema debe registrar en logs todos los movimientos críticos (inicio de sesión, modificaciones, evaluaciones, pagos y cambios administrativos). | Alta |

<a id="sec-rnf-2-2"></a>
### 2.2 Rendimiento

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RNF-06 | Tiempo de respuesta | El tiempo de respuesta del sistema no debe superar los 3 segundos en condiciones normales de operación. | Media |
| RNF-07 | Concurrencia | El sistema debe soportar al menos 200 usuarios concurrentes sin degradación significativa del servicio. | Media |
| RNF-08 | Tiempo de cálculo de pagos | El cálculo automático de pagos debe ejecutarse en menos de 2 segundos. | Media |

<a id="sec-rnf-2-3"></a>
### 2.3 Disponibilidad

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RNF-09 | Disponibilidad mensual | El sistema debe garantizar una disponibilidad mínima del 99% mensual. | Media |
| RNF-10 | Respaldos de base de datos | El sistema debe contar con mecanismos de respaldo periódico de la base de datos. | Alta |

<a id="sec-rnf-2-4"></a>
### 2.4 Usabilidad

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RNF-11 | Compatibilidad de navegadores | El sistema debe ser accesible desde navegadores web modernos (Chrome, Edge, Firefox). | Media |
| RNF-12 | Tiempo de registro de finca | El proceso de registro de finca no debe exceder los 10 minutos en condiciones normales de uso. | Media |
| RNF-13 | Precisión del mapa | El módulo de ubicación debe permitir seleccionar la localización mediante mapa interactivo con precisión geográfica. | Alta |

<a id="sec-rnf-2-5"></a>
### 2.5 Mantenibilidad y Escalabilidad

| Código | Requerimiento | Descripción Técnica | Prioridad |
|---|---|---|---|
| RNF-14 | Arquitectura modular | El sistema debe desarrollarse bajo una arquitectura modular que permita modificaciones en reglas de negocio sin afectar otros módulos. | Media |
| RNF-15 | Documentación y versionado | El código fuente debe estar documentado y versionado. | Media |
| RNF-16 | Parametrización sin recompilar | El sistema debe permitir la modificación dinámica del precio por hectárea y porcentajes de ajuste sin necesidad de recompilar el sistema. | Alta |