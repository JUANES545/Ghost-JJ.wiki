
1. **PE001 - Intento de recuperación de contraseña fallido**
   - **Funcionalidad**: Login
   - **Tipo**: Funcional - Negativo
   - **Descripción**: La prueba intenta recuperar una contraseña con un correo válido, pero se produce un fallo.
   - **Video**: [Video prueba PE001](enlace_video_PE001)
   - **Errores**: ID 001

2. **PE002 - Inicio de sesión exitoso**
   - **Funcionalidad**: Login
   - **Tipo**: Funcional - Positivo
   - **Descripción**: Inicio de sesión correcto con credenciales válidas.
   - **Video**: [Video prueba PE002](enlace_video_PE002)
   - **Errores**: No aplica

3. **PE003 - Error en cambio de color de fondo en encabezado**
   - **Funcionalidad**: Custom design
   - **Tipo**: Funcional - Negativo
   - **Descripción**: Cambio de color de fondo en el encabezado provoca un error visual.
   - **Video**: [Video prueba PE003](enlace_video_PE003)
   - **Errores**: ID 002

4. **PE004 - Cambio de color de acento en encabezado exitoso**
   - **Funcionalidad**: Custom design
   - **Tipo**: Funcional - Positivo
   - **Descripción**: Cambio exitoso de color de acento en el encabezado.
   - **Video**: [Video prueba PE004](enlace_video_PE004)
   - **Errores**: No aplica

5. **PE005 - Error al agregar un Name en Edit Tier**
   - **Funcionalidad**: Tiers
   - **Tipo**: Funcional - Negativo
   - **Descripción**: El nombre agregado en "Edit Tier" desborda el campo.
   - **Video**: [Video prueba PE005](enlace_video_PE005)
   - **Errores**: ID 003

6. **PE006 - Error al agregar un Description en Edit Tier**
   - **Funcionalidad**: Tiers
   - **Tipo**: Funcional - Negativo
   - **Descripción**: La descripción ingresada en "Edit Tier" se desborda y no se visualiza correctamente.
   - **Video**: [Video prueba PE006](enlace_video_PE006)
   - **Errores**: ID 004

7. **PE007 - Error al agregar un Site Description en Title & Description**
   - **Funcionalidad**: Title & Description
   - **Tipo**: Funcional - Negativo
   - **Descripción**: El "Site Description" se desborda y no se visualiza correctamente.
   - **Video**: [Video prueba PE007](enlace_video_PE007)
   - **Errores**: ID 005

8. **PE008 - Error al agregar un Site Title demasiado largo**
   - **Funcionalidad**: Title & Description
   - **Tipo**: Funcional - Negativo
   - **Descripción**: El "Site Title" con más de 150 caracteres se desborda en la visualización.
   - **Video**: [Video prueba PE008](enlace_video_PE008)
   - **Errores**: ID 006

9. **PE009 - Error en Site Language**
   - **Funcionalidad**: Publication Language
   - **Tipo**: Funcional - Negativo
   - **Descripción**: El campo "Site Language" acepta cualquier tipo de dato, sin restricciones.
   - **Video**: [Video prueba PE009](enlace_video_PE009)
   - **Errores**: ID 007

10. **PE010 - Ingreso correcto de Site Language**
    - **Funcionalidad**: Publication Language
    - **Tipo**: Funcional - Positivo
    - **Descripción**: Ingreso exitoso de un lenguaje válido en "Site Language".
    - **Video**: [Video prueba PE010](enlace_video_PE010)
    - **Errores**: No aplica

11. **PE011 - Error al agregar un Label demasiado largo en Members**
    - **Funcionalidad**: Members
    - **Tipo**: Funcional - Negativo
    - **Descripción**: Al ingresar un Label demasiado largo, el error se muestra en un campo incorrecto.
    - **Video**: [Video prueba PE011](enlace_video_PE011)
    - **Errores**: ID 008

12. **PE012 - Agregar Label válido en Members**
    - **Funcionalidad**: Members
    - **Tipo**: Funcional - Positivo
    - **Descripción**: Agregar un Label válido en el apartado de "Members" se completa correctamente.
    - **Video**: [Video prueba PE012](enlace_video_PE012)
    - **Errores**: No aplica

13. **PE013 - Error al ingresar un URL incorrecto en Social accounts**
    - **Funcionalidad**: Social accounts
    - **Tipo**: Funcional - Negativo
    - **Descripción**: Ingreso de un URL no válido para la cuenta de Facebook.
    - **Video**: [Video prueba PE013](enlace_video_PE013)
    - **Errores**: ID 009

14. **PE014 - Ingreso de un URL válido en Social accounts**
    - **Funcionalidad**: Social accounts
    - **Tipo**: Funcional - Positivo
    - **Descripción**: El ingreso de una URL válida para la cuenta de Facebook se completa sin problemas.
    - **Video**: [Video prueba PE014](enlace_video_PE014)
    - **Errores**: No aplica

15. **PE015 - Navegación en el perfil del usuario**
    - **Funcionalidad**: User avatar
    - **Tipo**: Funcional - Positivo
    - **Descripción**: Navegación a través de las secciones del perfil del usuario en el navbar.
    - **Video**: [Video prueba PE015](enlace_video_PE015)
    - **Errores**: No aplica

16. **PE016 - Cerrar sesión**
    - **Funcionalidad**: User avatar
    - **Tipo**: Funcional - Positivo
    - **Descripción**: La sesión se cierra correctamente desde el perfil del usuario.
    - **Video**: [Video prueba PE016](enlace_video_PE016)
    - **Errores**: No aplica

17. **PE017 - Cambio de tema claro/oscuro en el navbar**
    - **Funcionalidad**: Navbar
    - **Tipo**: Funcional - Positivo
    - **Descripción**: El botón de cambio de tema en el navbar funciona correctamente.
    - **Video**: [Video prueba PE017](enlace_video_PE017)
    - **Errores**: No aplica

18. **PE018 - Navegación en el navbar**
    - **Funcionalidad**: Navbar
    - **Tipo**: Funcional - Positivo
    - **Descripción**: Navegación exitosa a través de las secciones del navbar.
    - **Video**: [Video prueba PE018](enlzace_video_PE018)
    - **Errores**: No

19. **PE019 - Cambio de título y descripción en View Site**
    - **Funcionalidad**: View Site
    - **Tipo**: Funcional - Positivo
    - **Descripción**: El cambio realizado en el título y la descripción se refleja correctamente en la vista previa del sitio.
    - **Video**: [Video prueba PE019](enlace_video_PE019)
    - **Errores**: No aplica

20. **PE020 - Cambio de título en View Site con 150 caracteres**
    - **Funcionalidad**: View Site
    - **Tipo**: Funcional - Negativo
    - **Descripción**: Ingreso de un título de 150 caracteres en la vista del sitio provoca desbordamiento y visualización incorrecta.
    - **Video**: [Video prueba PE020](enlace_video_PE020)
    - **Errores**: ID 010

