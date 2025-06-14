📍 Roadmap de ChargePass
Version del APP: v1.1.0
Fecha: 26/04/2025
ChargePass continúa su evolución para fortalecer la seguridad, mejorar la experiencia del usuario y ofrecer nuevas funcionalidades avanzadas. A continuación, se detallan las metas a corto, mediano y largo plazo:

***

## 🎯 Metas a Corto Plazo (1 a 3 meses)

- 🔄 **Restricción de dominios permitidos en el registro:**
  - Validar que solo correos de dominios confiables como `@gmail.com`, `@outlook.com`, correos institucionales y corporativos puedan registrarse.
  - Rechazar registros de correos temporales o no válidos automáticamente.

- 🔄 **Validación avanzada del correo electrónico:**
  - Verificar la existencia real del dominio mediante consultas DNS MX (Mail Exchange).

- 🔄 **Mejora de flujos de registro y recuperación:**
  - Enviar emails de recuperación con códigos de expiración limitados en tiempo.

- 🔄 **Optimización de rendimiento:**
  - Implementar lazy loading en vistas de contraseñas.
  - Minimizar tiempos de respuesta en operaciones de cifrado/descifrado.

- 🔄 **Mejorar experiencia de usuario (UX):**
  - Agregar mensajes de éxito o error más descriptivos.
  - Mejorar animaciones de carga y transiciones.

***

## 🚀 Metas a Mediano Plazo (4 a 8 meses)

- 🔒 **Implementar Autenticación Multifactor (MFA):**
  - Segundo factor usando código SMS, correo electrónico o app autenticadora.

- 🔒 **Control de Dispositivos Autorizados:**
  - Registrar dispositivos confiables y bloquear acceso desde dispositivos no autorizados.

- 🔒 **Notificaciones de inicio de sesión sospechoso:**
  - Alertar al usuario cuando se detecte un inicio de sesión desde un dispositivo o ubicación inusual.

- 📦 **Exportar contraseñas cifradas:**
  - Permitir exportar un archivo seguro (`.enc`) de las contraseñas guardadas.

- 🌍 **Internacionalización (i18n):**
  - Soportar múltiples idiomas (español, inglés inicialmente).

- 📈 **Integración de estadísticas de uso:**
  - Mostrar cantidad de contraseñas generadas, eliminadas, nivel promedio de fortaleza, etc.


***

## 🌟 Metas a Largo Plazo (9 a 18 meses)

- 🛡️ **Integrar biometría (huella dactilar, reconocimiento facial):**
  - Autenticación local utilizando la biometría disponible en el dispositivo.

- 🛡️ **Control de sesiones activas:**
  - Ver y cerrar sesiones activas desde otros dispositivos.

- 🛡️ **Sistema de auditoría:**
  - Registro interno de actividad de usuario (creación, modificación y eliminación de contraseñas).

- 🛡️ **Restricciones de seguridad avanzadas:**
  - Límite de intentos fallidos para desbloqueo de la aplicación.
  - Autodestrucción de datos cifrados tras múltiples intentos fallidos (opcional).

- 🌐 **Desarrollo de una WebApp complementaria:**
  - Gestión segura de contraseñas desde navegador web sincronizado.

- 🛡️ **Compliance con estándares OWASP:**
  - Certificación del cumplimiento de las buenas prácticas de seguridad móvil (OWASP MASVS).

***
# 📅 Actualización del Roadmap
Este roadmap es una guía viva que se irá actualizando conforme se realicen avances tecnológicos, cambios estratégicos y feedback de la comunidad.