<div align="center">

<img src="https://ucenfotec.ac.cr/wp-content/uploads/2021/12/Logo-Ucenfotec-250-105-.png" width="300"/>

<br><br><br>

<p style="font-size:28px;"><strong>Universidad Cenfotec</strong></p>

<p style="font-size:22px;">Proyecto de Ingeniería de Software 2</p>

<br><br><br>

<p style="font-size:26px;"><strong>Ficha Técnica del Equipo</strong></p>

<p style="font-size:24px;">Hummingbird Solutions</p>

<br><br>

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1IVpNqutLvn6a4K8Rtsb66PQQ7j52OTim" 
       alt="Hummingbird Solutions Logo" 
       width="250"/>
</p>

<br><br><br>

<p><strong>Profesor:</strong> Isaias Chavarria Mora</p>
<p><strong>Curso Lectivo:</strong> C1 2026</p>

<br><br><br>

San José, Costa Rica  
2026

</div>

---

# Introducción

El presente documento corresponde a la Especificación de Requerimientos de Software (ERS) del Sistema de Pago por Servicios Ambientales (PSA).

Este documento ha sido elaborado a partir de una sesión de levantamiento de requerimientos realizada con los interesados del proyecto, en la cual se definieron los actores, procesos, reglas de negocio, restricciones y necesidades funcionales y no funcionales del sistema.

El objetivo de esta ERS es describir de forma clara, estructurada y verificable los requerimientos que deberá cumplir el sistema, permitiendo que el equipo de desarrollo pueda diseñar e implementar la solución, y que el equipo de calidad pueda validar su cumplimiento.

El documento se organiza de la siguiente manera:

**Propósito:** Describe la necesidad que da origen al sistema.

**Definiciones, acrónimos y abreviaturas:** Presenta términos técnicos utilizados en el documento.

**Requerimientos funcionales:** Detalla las funcionalidades que el sistema debe implementar.

**Requerimientos no funcionales:** Define las restricciones y atributos de calidad del sistema.

---

# Propósito

El propósito del sistema es permitir la gestión integral del pago por servicios ambientales a propietarios de fincas que contribuyen a la conservación y mejora del ambiente.

El sistema busca:
- Facilitar el registro de propietarios y sus propiedades.
- Permitir la evaluación técnica de las fincas por parte de ingenieros forestales.
- Automatizar el cálculo de pagos según reglas configurables.
- Gestionar el seguimiento, aprobación y ejecución de pagos.
- Proporcionar mecanismos de monitoreo, auditoría y generación de reportes para la toma de decisiones.

La solución pretende mejorar la transparencia, trazabilidad y eficiencia del proceso de pago por servicios ambientales, especialmente en zonas rurales del país.

---

# Ámbito del sistema

## Descripción de la industria y del cliente.
## Problema a resolver
## Objetivos primarios
## Objetivos secundarios
## Restricciones o limitaciones del sistema.

---

# Definiciones, acrónimos y abreviaturas

**PSA:** Pago por Servicios Ambientales. 
Compensación económica otorgada a propietarios de fincas que contribuyen a la conservación ambiental.

**Finca:** Propiedad rural registrada en el sistema para evaluación y posible pago por servicios ambientales.

**Ingeniero Forestal:** Profesional encargado de evaluar técnicamente la propiedad registrada y determinar si califica para el pago.

**Administrador:** Usuario con permisos para configurar parámetros del sistema, gestionar usuarios, modificar reglas de pago y supervisar la actividad del sistema.

**Propietario:** Dueño de la finca que registra su propiedad para optar por el pago por servicios ambientales.

**OTP (One-Time Password):** Contraseña de un solo uso con tiempo limitado de validez (máximo 1 minuto).

**Token:** Código único generado por el sistema para validar procesos sensibles como registro o recuperación de contraseña.

**Hectárea:** Unidad de medida de superficie equivalente a 10,000 metros cuadrados.

**Vegetación primaria:** Bosque natural sin intervención significativa humana.

**Vegetación secundaria:** Bosque regenerado tras intervención humana.

**Log:** Registro de eventos o actividades realizadas dentro del sistema.

**Pendiente del terreno:** Nivel de inclinación de la propiedad (plana, inclinada, muy inclinada).

**Recursos hídricos:** Presencia de ríos, quebradas o nacientes dentro de la propiedad.

---

# Referencias

---

# Perspectiva del producto

---

## Requerimientos


1. **Requerimientos funcionales**

| ID        | Nombre del Requerimiento                     | Descripción |
|-----------|----------------------------------------------|------------|
| RF-MP-01  | Registro de Propiedad                       | El sistema debe permitir que un usuario activo registre una propiedad para optar por el pago por servicios ambientales. |
| RF-MP-02  | Selección de Ubicación en Mapa              | El sistema debe mostrar un mapa interactivo que permita seleccionar la ubicación exacta de la finca. |
| RF-MP-03  | Identificación Geográfica Automática        | El sistema debe identificar automáticamente la provincia, cantón y distrito según la ubicación seleccionada en el mapa. |
| RF-MP-04  | Registro de Datos Generales de la Finca     | El sistema debe permitir ingresar los siguientes datos obligatorios: tamaño de la propiedad en hectáreas (mayor a 0), tipo de superficie (plana, inclinada, muy inclinada), presencia de ríos o quebradas, cantidad de nacientes (si aplica), tipo de vegetación (seleccionable, no editable libremente) y uso de suelo (seleccionable y configurable por el administrador). |
| RF-MP-05  | Validación de Datos Numéricos               | El sistema debe validar que el tamaño de la propiedad sea mayor a cero y acepte valores enteros o fraccionarios. |
| RF-MP-06  | Carga de Documentos y Fotografías           | El sistema debe permitir adjuntar fotografías, planos u otros documentos relacionados con la propiedad. |
| RF-MP-07  | Estado Inicial de Solicitud                 | El sistema debe registrar la propiedad con estado “Pendiente de Evaluación” hasta que sea revisada por un ingeniero forestal. |
| RF-MP-08  | Gestión de Propiedades Pendientes           | El sistema debe permitir que el ingeniero forestal visualice una lista de propiedades pendientes por visitar. |
| RF-MP-09  | Cambio de Estado a En Proceso               | El sistema debe permitir que el ingeniero forestal cambie el estado de la propiedad a “En Proceso” cuando inicie la evaluación. |
| RF-MP-10  | Visualización de Metadatos                  | El sistema debe mostrar al ingeniero forestal los datos capturados durante el registro, incluyendo tamaño de la propiedad, tipo de vegetación, pendiente, recursos hídricos, ubicación geográfica y elevación o altitud del terreno (si está disponible). |
| RF-MP-11  | Registro de Evaluación Técnica              | El sistema debe permitir al ingeniero forestal agregar observaciones, subir fotografías adicionales, modificar datos técnicos si corresponde y determinar si la propiedad califica o no. |
| RF-MP-12  | Notificación de Rechazo                     | El sistema debe enviar una notificación al propietario cuando la propiedad no califique, incluyendo un resumen de hallazgos. |
| RF-MP-13  | Aprobación de Propiedad                     | El sistema debe permitir que el ingeniero marque la propiedad como “Aprobada” cuando cumpla los criterios establecidos. |
| RF-MP-14  | Solicitud de Cuenta Bancaria                | El sistema debe solicitar al propietario el ingreso de su cuenta bancaria después de la aprobación de la propiedad. |
| RF-MP-15  | Cálculo Automático de Pago Base             | El sistema debe calcular un pago base mensual por hectárea configurado por el administrador. |
| RF-MP-16  | Ajustes por Vegetación                      | El sistema debe aplicar un porcentaje adicional sobre el precio base según el tipo de vegetación configurado. |
| RF-MP-17  | Ajustes por Recursos Hídricos               | El sistema debe aplicar un porcentaje adicional si existen ríos o quebradas y un porcentaje adicional por cada naciente registrada. |
| RF-MP-18  | Ajustes por Pendiente                       | El sistema debe aplicar un ajuste porcentual según el tipo de pendiente. |
| RF-MP-19  | Límite Máximo de Ajustes                    | El sistema debe garantizar que la suma total de ajustes no supere el porcentaje máximo configurado por el administrador. |
| RF-MP-20  | Generación del Plan de Pagos                | El sistema debe generar automáticamente un plan de pagos mensual para un período anual cuando la propiedad sea aprobada. |
| RF-MP-21  | Cambio de Estado de Pago                    | El sistema debe cambiar automáticamente el estado del pago a “Ejecutado” cuando la fecha de pago sea alcanzada. |
| RF-MP-22  | Consulta de Pagos por el Propietario        | El sistema debe permitir al propietario consultar pagos ejecutados, pagos pendientes, próxima fecha de pago y el detalle del cálculo como comprobante tipo factura. |

2. **Requerimientos no funcionales**

<h1>Requerimientos No Funcionales</h1><h2>2.1 Seguridad</h2>
ID | Nombre del Requerimiento | Descripción
-- | -- | --
RNF-01 | Cifrado de Contraseñas | Las contraseñas deben almacenarse cifradas en la base de datos.
RNF-02 | Control de Acceso por Roles | El sistema debe implementar control de acceso basado en roles.
RNF-03 | Comunicación Segura HTTPS | Toda comunicación debe realizarse mediante protocolo HTTPS.
RNF-04 | Generación Segura de Tokens | Los tokens deben generarse con algoritmos seguros y ser irrepetibles.
RNF-05 | Registro de Logs Auditables | El sistema debe registrar todos los movimientos críticos en logs auditables.
ID | Nombre del Requerimiento | Descripción
-- | -- | --
RNF-06 | Tiempo Máximo de Respuesta | El tiempo de respuesta del sistema no debe superar 4 segundos en condiciones normales.
ID | Nombre del Requerimiento | Descripción
-- | -- | --
RNF-09 | Compatibilidad con Navegadores Modernos | El sistema debe ser accesible desde navegadores modernos.
RNF-10 | Tiempo Máximo de Registro de Finca | El proceso de registro de finca no debe tomar más de 10 minutos en condiciones normales.
RNF-11 | Mapa Interactivo Funcional | El mapa interactivo debe permitir selección visual de la ubicación.
RNF-12 | Personalización de Colores | El sistema debe contar con diversos colores en su interfaz.
ID | Nombre del Requerimiento | Descripción
-- | -- | --
RNF-13 | Arquitectura Modular | El sistema debe desarrollarse bajo arquitectura modular.
RNF-14 | Documentación y Versionado del Código | El código debe estar documentado y versionado.

