 Requerimientos No Funcionales

 2.1 Seguridad

**RNF-01:** El sistema debe almacenar las contraseñas cifradas utilizando algoritmos de hashing seguros.

**RNF-02:** El sistema debe implementar control de acceso basado en roles (Dueño, Ingeniero Forestal, Administrador).

**RNF-03:** Toda la comunicación entre cliente y servidor debe realizarse mediante protocolo HTTPS.

**RNF-04:** El token de recuperación de contraseña debe:

* Tener una validez máxima de 1 minuto.
* Ser único por usuario.
* Invalidarse automáticamente después de su uso.
* Generarse nuevamente en cada solicitud de recuperación.

**RNF-05:** El sistema debe registrar en logs todos los movimientos críticos (inicio de sesión, modificaciones, evaluaciones, pagos y cambios administrativos).



## 2.2 Rendimiento

**RNF-06:** El tiempo de respuesta del sistema no debe superar los 3 segundos en condiciones normales de operación.

**RNF-07:** El sistema debe soportar al menos 200 usuarios concurrentes sin degradación significativa del servicio.

**RNF-08:** El cálculo automático de pagos debe ejecutarse en menos de 2 segundos.

---

## 2.3 Disponibilidad

**RNF-09:** El sistema debe garantizar una disponibilidad mínima del 99% mensual.

**RNF-10:** El sistema debe contar con mecanismos de respaldo periódico de la base de datos.

---

 2.4 Usabilidad

**RNF-11:** El sistema debe ser accesible desde navegadores web modernos (Chrome, Edge, Firefox).

**RNF-12:** El proceso de registro de finca no debe exceder los 10 minutos en condiciones normales de uso.

**RNF-13:** El módulo de ubicación debe permitir seleccionar la localización mediante mapa interactivo con precisión geográfica.



 2.5 Mantenibilidad y Escalabilidad

**RNF-14:** El sistema debe desarrollarse bajo una arquitectura modular que permita modificaciones en reglas de negocio sin afectar otros módulos.

**RNF-15:** El código fuente debe estar documentado y versionado.

**RNF-16:** El sistema debe permitir la modificación dinámica del precio por hectárea y porcentajes de ajuste sin necesidad de recompilar el sistema.



