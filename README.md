#  Resumen de Módulos Cisco CCNA v7: Introducción a las Redes (6-10)

Este repositorio contiene la documentación técnica y el resumen de conceptos fundamentales de los módulos 6 al 10 del currículo oficial de Cisco, abarcando desde la capa de enlace hasta la configuración básica de routers.

---

##  Información del Estudiante
*   **Nombre:** Fabián Andrés Perilla Manjarrés
*   **Profesión:** Profesional en telecomunicaciones y estudiante de Ingeniería de Telecomunicaciones
*   **Objetivo:** Ethical Hacking

---

##  Módulo 6: Capa de Enlace de Datos (Data Link Layer)
La función de esta capa es preparar los datos para la transmisión y controlar cómo se accede a los medios físicos.

*   **Subcapas IEEE 802:**
    *   **LLC (Logical Link Control):** Se comunica con la capa de red e identifica el protocolo de capa superior para permitir que múltiples protocolos de red utilicen la misma interfaz de red y medios[cite: 1].
    *   **MAC (Media Access Control):** Define los procesos de acceso al medio y proporciona el direccionamiento de hardware (MAC Address)[cite: 1].
*   **Topologías:**
    *   **Física:** Muestra las conexiones físicas e identifica cómo se interconectan los dispositivos finales y los dispositivos intermedios[cite: 1].
    *   **Lógica:** Se refiere a la forma en que una red transfiere tramas de un nodo al siguiente[cite: 1].

---

##  Módulo 7: Conmutación Ethernet (Ethernet Switching)
Ethernet opera en las capas 1 y 2. Es la tecnología LAN más utilizada en el mundo.

*   **Dirección MAC:** Dirección de 48 bits expresada en 12 dígitos hexadecimales[cite: 1]. Los primeros 3 bytes son el Identificador Único de Organización (OUI)[cite: 1].
*   **Tabla de Direcciones MAC:** El switch la construye dinámicamente analizando la **dirección MAC de origen** de cada trama que recibe[cite: 1].
*   **Métodos de Reenvío en Switches:**
    *   **Store-and-Forward:** Recibe toda la trama y realiza una verificación de errores (CRC) antes de reenviarla[cite: 1].
    *   **Cut-Through:** Reenvía la trama inmediatamente después de leer la dirección MAC de destino, reduciendo la latencia[cite: 1].

---

##  Módulo 8: Capa de Red (Network Layer)
Proporciona servicios para permitir que los dispositivos finales intercambien datos a través de la red.

*   **Características del Protocolo IP:**
    *   **Sin conexión:** No se establece una conexión de extremo a extremo antes de enviar los datos[cite: 1].
    *   **Servicio de mejor esfuerzo (Best Effort):** No garantiza la entrega de los paquetes (es un protocolo no confiable)[cite: 1].
    *   **Independiente de los medios:** Funciona independientemente de si el medio es cobre, fibra óptica o inalámbrico[cite: 1].
*   **Encabezado IPv4:** Contiene campos clave como la Dirección IP de origen, Dirección IP de destino y el Tiempo de vida (TTL)[cite: 1].

---

##  Módulo 9: Resolución de Direcciones
Permite que los dispositivos localicen a otros dispositivos en la misma red local asociando direcciones IP con direcciones MAC.

*   **ARP (Address Resolution Protocol):** Se utiliza en IPv4 para asignar una dirección IPv4 conocida a una dirección MAC de destino[cite: 1].
*   **ICMPv6 Neighbor Discovery:** Es el proceso utilizado por IPv6 para realizar la resolución de direcciones (sustituyendo a ARP) mediante mensajes de solicitud y anuncio de vecino[cite: 1].

