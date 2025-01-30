# Especificaciones para el Módulo de Servicios de Red e Internet
**Docente:** Sergio Sánchez Martín 

Con el propósito de realizar el proyecto integrado, se establece la obligatoriedad de **implementar, junto con el servicio de resolución de nombres (DNS) y de configuración automática y dinámica de parámetros de red (DHCP), al menos uno de los siguientes grupos de servicios** detallados a continuación:

* DNS, DHCP y servicio web.
* DNS, DHCP, servicio web y servicio de transferencia de ficheros.
* DNS, DHCP y servicio de correo.
* DNS, DHCP y otros servicios.

***

## **Especificaciones por servicio**
### 1. Servicio de resolución de nombres.

Configurar parámetros importantes del DNS, configuraciones de red.

Registrar nombres correspondientes a una zona nueva, con opciones relativas a servidores de correo y alias. 

Configurar servicios jerárquicos de resolución de nombres.

Preparar el servicio para reenviar consultas de recursos externos a otro servidor de nombres y/o para almacenar y distribuir las respuestas procedentes de otros servidores.


### 2. Servicios de configuración automática.
Instalar servidores de configuración de los parámetros de red, como por ejemplo, ISC DHCP.

Preparar el servicio para asignar, identificar y verificar la configuración básica de parámetros a los equipos de una red local, realizando 
configuraciones estáticas y/o dinámicas.

Ilustrar los procedimientos y pautas que intervienen en una solicitud de configuración de los parámetros de red.


### 3. Servicio web.
Instalar y configurar servidores web (por ejemplo, Apache).

Activación y configuración de módulos, como monitorización del servicio.

Crear y configurar sitios virtuales.

Establecer mecanismos de autenticación y control de acceso del servidor.

Obtener e instalar certificados digitales.


### 4. Servicio de transferencia de archivos.
Instalar y configurar servidores de transferencia de archivos (por ejemplo, vsftpd o ProFTPd).

Configurar el acceso anónimo y establecer límites en los distintos modos de acceso.

Crear usuarios y grupos para el acceso remoto al servidor, con clientes como FileZilla.

Comprobar el acceso en modo activo y modo pasivo.


### 5. Servicio de correo electrónico.
Instalar y configurar servidores de correo electrónico (por ejemplo, Postfix) como un servicio seguro.

Crear cuentas de usuario y verificar el acceso de las mismas.

Instalar servicios para permitir la recogida remota del correo existente en los buzones de usuario (por ejemplo, Dovecot).

Usar clientes de correo electrónico para enviar y recibir correos.

Utilizar firma digital y correo cifrado.


### 6. Servicio de audio y vídeo.
Instalar y configurar servidores de distribución de audio y/o vídeo.

Instalar y configurar el cliente para el acceso a los servidores de audio y vídeo.

Instalar y configurar herramientas de reproducción de audio en el cliente.

Instalar y configurar herramientas de gráficas para realizar llamadas de voz o videoconferencias.

***


### Consideraciones Adicionales.
Seguridad de los servicios de red: incluir medidas de seguridad adicionales, como la encriptación de datos, uso de certificados y configuración de cortafuegos.


### Documentación y Reporting.
Documentar detalladamente todos los procedimientos de instalación, configuración y administración de los distintos servicios, así como posibles recomendaciones de uso del servicio.