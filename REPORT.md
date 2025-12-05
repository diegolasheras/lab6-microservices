# Lab 6 Microservices - Project Report

## 1. Configuration Setup

**Configuration Repository**: https://github.com/diegolasheras/lab6-microservices.git

Describe the changes you made to the configuration:

- **What did you modify in `accounts-service.yml`?**
    Se modificó el puerto inicial del servicio `accounts` (que por defecto era 3333) para que usara el puerto **2222**. Esto se logró añadiendo el siguiente bloque al archivo `config/config/accounts-service.yml`:
    ```yaml
    server:
      port: 2222
    ```
    El Config Server se reinició para cargar esta nueva configuración.

- **Why is externalized configuration useful in microservices?**
    La configuración externalizada (mediante Spring Cloud Config Server) es útil porque permite **centralizar** la gestión de los ajustes de todos los microservicios en un único repositorio. Esto facilita la **agilidad** al permitir que los servicios actualicen su configuración (como el puerto) sin necesidad de ser recompilados o redeployados.

***

## 2. Service Registration (Task 1)

### Accounts Service Registration

![Accounts Registration Log](docs/screenshots/accounts-registration.png)

Explain what happens during service registration.

Durante la registración, el `Accounts Service` (un **Eureka Client**) se inicia y envía una solicitud de registro al **Eureka Server** (`discovery` service). Esta solicitud incluye su nombre de aplicación (`ACCOUNTS-SERVICE`) y su ubicación (IP y puerto). El log esperado muestra `registration status: 204`, confirmando que Eureka ha aceptado el registro y la instancia está disponible para ser descubierta.

### Web Service Registration

![Web Registration Log](docs/screenshots/web-registration.png)

Explain how the web service discovers the accounts service.

El `Web Service` también se registra en Eureka. Para descubrir el `Accounts Service`, el `Web Service` consulta a Eureka para obtener una lista de todas las instancias activas de `ACCOUNTS-SERVICE`. El `RestTemplate` de Spring se configura automáticamente para usar este servicio de descubrimiento en llamadas balanceadas por carga.

---

## 3. Eureka Dashboard (Task 2)

![Eureka Dashboard](docs/screenshots/eureka-dashboard.png)

Describe what the Eureka dashboard shows:

- **Which services are registered?**
    El Dashboard de Eureka muestra los servicios registrados y en estado **UP** (Activo): `ACCOUNTS-SERVICE` (Servicio Backend), `CONFIGSERVER` (Servidor de Configuración) y `WEB-SERVICE` (Frontend).

- **What information does Eureka track for each instance?**
    Eureka rastrea el **Nombre de la Aplicación**, el **Estado** (`Status`), y la **ID de Instancia** que incluye el hostname y el puerto de la instancia.

---

## 4. Multiple Instances (Task 4)

![Multiple Instances](docs/screenshots/multiple-instances.png)

Answer the following questions:

- **What happens when you start a second instance of the accounts service?**
    Al iniciar la segunda instancia, esta leyó la configuración actualizada del `Config Server` y se inició en el puerto **2222**. Como la instancia original permanecía en el puerto **3333**, el Dashboard de Eureka mostró **dos instancias** separadas bajo el mismo nombre de aplicación: `ACCOUNTS-SERVICE` UP (2).

- **How does Eureka handle multiple instances?**
    Eureka maneja múltiples instancias simplemente **registrando y manteniendo una lista completa** de todas las ubicaciones (hostnames y puertos) bajo el mismo nombre de servicio. Sirve esta lista al `Web Service`.

- **How does client-side load balancing work with multiple instances?**
    El **balanceo de carga del lado del cliente** (`Client-Side Load Balancing`) es implementado por el `Web Service`. El cliente obtiene de Eureka la lista de ambas instancias y utiliza un algoritmo para **distribuir** las peticiones entre ellas. Esto asegura la **escalabilidad** y la **resiliencia**.

---

## 5. Service Failure Analysis (Task 5)

### Initial Failure

![Error Screenshot](docs/screenshots/failure-error.png)

Describe what happens immediately after stopping the accounts service on port 3333.

Inmediatamente después de detener el `Accounts Service` en el puerto 3333 y enviar una petición con `curl`, se produjo un error **500 Internal Server Error** en el `Web Service`. Esto indica que el **Client-Side Load Balancer** falló al comunicarse con la instancia caída y no pudo realizar una conmutación instantánea a la instancia restante (2222), lo que resultó en un fallo temporal para el cliente.

### Eureka Instance Removal

![Instance Removal](docs/screenshots/instance-removal.png)

Explain how Eureka detects and removes the failed instance:

- **How long did it take for Eureka to remove the dead instance?**
    La eliminación de la instancia no es instantánea. Tomó aproximadamente **5-10 segundos** para que la instancia 3333 fuera eliminada formalmente del registro, como se ve en la captura (el `ACCOUNTS-SERVICE` pasa de `UP (2)` a `UP (1)`).

- **What mechanism does Eureka use to detect failures?**
    Eureka utiliza un mecanismo de **heartbeats** (latidos). Cada instancia debe reportar su estado periódicamente. Si una instancia deja de enviar latidos, Eureka la detecta. La configuración que desactiva la **autopreservación** fuerza a Eureka a **eliminar** la instancia fallida del registro rápidamente después de un *timeout*.

---

## 6. Service Recovery Analysis (Task 6)

![Recovery State](docs/screenshots/recovery.png)

Answer the following questions:

- **Why does the web service eventually recover?**
    El `Web Service` se recupera porque **Eureka elimina la instancia 3333** del registro. Una vez que el `Web Service` actualiza su conocimiento de los servicios disponibles, solo le queda una opción: la instancia en el puerto **2222**. El balanceador de carga dirige el 100% del tráfico a la instancia activa, reanudando la operación exitosa.

- **How long did recovery take?**
    La **conmutación** (la recuperación funcional para el usuario) fue **casi instantánea** después del primer error 500. La **eliminación formal** del registro de Eureka tomó **5-10 segundos**.

- **What role does client-side caching play in the recovery process?**
    El *client-side caching* (caché del cliente) es esencial. El cliente confía en la lista de Eureka. Una vez que la caché se actualiza tras la eliminación por Eureka, esta solo lista el puerto 2222, garantizando que el balanceador de carga solo intente acceder a la instancia funcional.

---

## 7. Conclusions

Summarize what you learned about:

- **Microservices architecture**
    Aprendí que la arquitectura de microservicios permite la **escalabilidad** y la **resiliencia** al estructurar la aplicación en servicios independientes y acoplados de forma flexible, facilitando la autonomía en el desarrollo y despliegue.

- **Service discovery with Eureka**
    Eureka es el núcleo del sistema, actuando como un **registro centralizado** para el **descubrimiento de servicios** y permitiendo que el balanceo de carga se realice de forma dinámica.

- **System resilience and self-healing**
    La práctica demostró la capacidad de **auto-sanación** del sistema. Ante la caída de una instancia, el sistema se recuperó automáticamente y de forma rápida gracias al balanceo de carga del lado del cliente y la detección de fallos de Eureka.

- **Challenges you encountered and how you solved them**
    El principal desafío fue la documentación del fallo, ya que el **Client-Side Load Balancing** es muy eficiente y a menudo oculta los errores. Se resolvió usando `curl` para forzar la petición y obtener el error 500, lo que permitió documentar el punto de fallo antes de la recuperación total.

---

## 8. AI Disclosure

**Did you use AI tools?**

**Sí. Gemini**

- **If YES: Which tools? What did they help with? What did you do yourself?**
    Utilicé un modelo de lenguaje de IA para generar los comandos de **commits atómicos** y ayudar a redactar las explicaciones detalladas y las conclusiones de cada sección del reporte.

    Todo el **trabajo técnico y de verificación** (clonar el repositorio, modificar archivos de configuración, ejecutar todos los servicios, observar logs y el Dashboard, realizar las pruebas de fallo con `curl`, tomar y organizar las capturas de pantalla, y analizar la salida) fue realizado por **mí** directamente.


**Important**: Explain your own understanding of microservices patterns and Eureka behavior, even if AI helped you write parts of this report.

Mi comprensión es que la **resiliencia** es posible porque el `Web Service` utiliza el balanceo de carga del lado del cliente (`Client-Side Load Balancing`), lo que le permite conmutar el tráfico a una instancia activa en cuanto detecta que una ha caído. La rápida eliminación de instancias fallidas por parte de Eureka es clave para la eficiencia de este patrón.

---

