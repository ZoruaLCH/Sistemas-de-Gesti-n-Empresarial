# ☁️ UT3. Sistemas basados en la nube (Cloud) y sistemas conectados

> **Módulo:** Digitalización Aplicada a los Sectores Productivos  
> **Ciclo:** Desarrollo de Aplicaciones Multimedia (DAM) - IIT Calderón de la Barca (Pinto)

---

## 📑 Índice de Contenidos
1. [Cloud: Definición, niveles de trabajo y sistemas conectados](#-1-cloud-definición-niveles-de-trabajo-y-sistemas-conectados)
   - [Ventajas principales del Cloud Computing](#ventajas-principales-del-cloud-computing)
   - [Niveles de servicios en la nube (IaaS, CaaS, PaaS, SaaS)](#niveles-de-servicios-en-la-nube)
   - [Modelos de implementación (Tipos de nube)](#modelos-de-implementación-tipos-de-nube)
2. [Edge Computing y su relación con la nube](#-2-edge-computing-y-su-relación-con-la-nube)
   - [Cloud vs. Edge Computing](#comparativa-cloud-computing-vs-edge-computing)
   - [Edge AI (Inteligencia Artificial en el borde)](#edge-ai-inteligencia-artificial-en-el-borde)
3. [Fog y Mist Computing: Relación con la nube](#-3-fog-y-mist-computing-relación-con-la-nube)
   - [Clasificación según la distancia de procesamiento](#clasificación-según-la-distancia-de-procesamiento)
4. [Recursos de la nube y rentabilidad empresarial](#-4-recursos-de-la-nube-y-rentabilidad-empresarial)
   - [Cloud vs. On-Premise (Comparativa empresarial)](#cloud-vs-on-premise-comparativa-empresarial)
   - [Ideas clave y rentabilidad](#ideas-clave-sobre-el-cloud-en-el-ámbito-empresarial)
   - [Sostenibilidad y Medio Ambiente (ODS 13)](#sostenibilidad-y-medio-ambiente-ods-13)
5. [Trabajo en la nube y nuevos perfiles profesionales](#-5-trabajo-en-la-nube-y-nuevos-perfiles-profesionales)
6. [Resumen rápido para el examen (Chuleta)](#-6-resumen-rápido-para-el-examen)

---

## 🌐 1. Cloud: Definición, niveles de trabajo y sistemas conectados

El **Cloud Computing** (computación en la nube) consiste en ofrecer servicios informáticos (servidores, almacenamiento, bases de datos, redes, software, etc.) a través de Internet. Transforma la forma de comunicarse y colaborar de los trabajadores, aumentando la velocidad, agilidad e innovación de las empresas.

> 💡 **Dato clave:** Alrededor del **80%** de los responsables empresariales tienen una visión positiva del cloud durante los primeros 6 meses tras su implantación.

### Ventajas principales del Cloud Computing
* **Cero inversión inicial en hardware:** El proveedor se encarga de adquirir, mantener y dotar de seguridad a los equipos.
* **Escalabilidad flexible:** Permite mejorar (*upgrade*) o reducir (*downgrade*) el servicio fácilmente cambiando la configuración.
* **Rentabilidad desde el minuto uno:** Se beneficia de la economía a gran escala (a más clientes, precios más competitivos).
* **Ahorro energético y de espacio:** No requiere centros de datos propios consumiendo electricidad 24/7 ni oficinas sobredimensionadas.
* **Facilita el teletrabajo y la deslocalización:** En entornos remotos, el acceso y las latencias suelen ser mejores que conectándose a servidores locales de la propia empresa.

### Niveles de servicios en la nube
La elección del servicio depende del **grado de control** que la empresa desee mantener frente a lo que delega en el proveedor:

| Modelo | Significado | ¿Qué gestiona el CLIENTE? | ¿Qué gestiona el PROVEEDOR? | Ejemplo / Símil |
| :--- | :--- | :--- | :--- | :--- |
| **IaaS** | *Infrastructure as a Service* (Infraestructura) | Datos, configuración, aplicaciones, escalabilidad, *runtime* y Sistema Operativo. | Virtualización y Hardware (redes, servidores, almacenamiento). | **Banca privada (BinagorWorld):** Necesita máximo control sobre sus datos y sistemas, delegando solo el hardware físico. |
| **CaaS** | *Container as a Service* (Contenedores) | Datos, configuración, aplicaciones, escalabilidad y *runtime*. | Sistema Operativo, virtualización y hardware. | Desarrollo y despliegue de apps mediante contenedores (ej. Docker/Kubernetes) sin gestionar el SO. |
| **PaaS** | *Platform as a Service* (Plataforma) | Datos, configuración, aplicaciones y escalabilidad. | *Runtime*, Sistema Operativo, virtualización y hardware. | **Símil del coche:** Solo echas gasolina y conduces. *(Ej. TorcalMet instala y usa sus apps sin gestionar el SO).* |
| **SaaS** | *Software as a Service* (Software) | Únicamente sus **datos y configuración** (uso del software). | **Todo lo demás** (Aplicación, escalabilidad, *runtime*, SO, virtualización y hardware). | Webmail, contabilidad online. Supone **1/3 del gasto total** en cloud *(Ej. DragonTel)*. |

> 📊 **Nivel de control del cliente (de mayor a menor):**  
> `IaaS` (Mayor control) ➡️ `CaaS` ➡️ `PaaS` ➡️ `SaaS` (Menor control / Mayor comodidad)

### Modelos de implementación (Tipos de nube)
1. **Nube Pública:** Todas las aplicaciones están alojadas en la infraestructura de un proveedor externo (ej. AWS, Azure, GCP) compartida con otros clientes.
2. **Nube Privada (*On-Premise*):** Infraestructura dedicada exclusivamente a una única organización (no se comparte). Mayor control, pero mayor coste.
3. **Nube Híbrida:** Combina aplicaciones alojadas de forma local (*on-premise*) con aplicaciones en la nube pública.
4. **Nube Comunitaria:** Infraestructura compartida por varias organizaciones del mismo sector (ideal para empresas con menos recursos) para reducir costes y proteger datos conjuntos.

> 🏆 **Sabías que:** **AWS (Amazon Web Services)** es la nube más grande del mundo (más de 200 servicios). Los países que más usan la nube son **Alemania, Japón y EE. UU.**; los que menos, Rusia, China, Vietnam e Indonesia.

---

## ⚡ 2. Edge Computing y su relación con la nube

El **Edge Computing** (computación en el borde) procesa los datos **cerca del lugar donde se generan** (en el propio dispositivo, sensor o servidor local cercano) en lugar de enviarlos a un centro de datos remoto en la nube.

* **¿Por qué surge?** En el Internet de las Cosas (**IoT**), los dispositivos se multiplican exponencialmente. Enviar todos los datos a la nube saturaría la red y generaría retrasos inaceptables.
* **Beneficios:** Reduce drásticamente la **latencia**, mejora la velocidad de respuesta (tiempo real), ahorra ancho de banda y permite funcionar sin conexión a Internet.
* **Casos de uso:**
  * **Vehículos autónomos:** Toman decisiones críticas en tiempo real (la vida de los pasajeros depende de ello).
  * **Semáforos inteligentes:** Deben funcionar continuamente sin depender de una caída de red.
  * **Termostatos y domótica:** Procesan datos del hogar sin compartirlos con terceros (mayor privacidad).

### Comparativa: Cloud Computing vs. Edge Computing

| Característica | Cloud Computing | Edge Computing |
| :--- | :---: | :---: |
| **Lugar de procesamiento** | Servidor remoto en la nube | Cerca del dispositivo / fuente de datos |
| **Latencia** | Media / Alta (depende de la red) | **Muy baja** (respuesta inmediata) |
| **Procesamiento en tiempo real** | ❌ Limitado | ✅ **Sí (Óptimo)** |
| **Dependencia de Internet** | Alta (requiere conexión estable) | Baja (puede operar offline) |
| **Capacidad de cómputo y almacenamiento** | **Muy alta** (procesos complejos) | Limitada |
| **Escalabilidad** | ✅ Alta | ❌ Menor |
| **Costes de Hardware inicial** | ✅ Reducidos (pago por uso) | ❌ Mayores (requiere hardware local) |
| **Seguridad y privacidad** | Depende del proveedor | ✅ **Alta** (los datos no viajan lejos) |

### Edge AI (Inteligencia Artificial en el borde)
Es la combinación de **Edge Computing + Inteligencia Artificial (Machine Learning / Visión Artificial)** ejecutándose directamente en el dispositivo local.
* **Funcionamiento:** El propio dispositivo analiza los *inputs* y toma decisiones autónomas al instante, sin intervención humana (o mínima mediante consolas).
* **Ejemplos:** Conducción autónoma (detección de señales, carriles o colisiones), cámaras de seguridad con reconocimiento facial, cadenas de montaje que identifican piezas en 3D, sistemas de seguridad en centrales nucleares/plantas químicas (desconexión automática ante fugas) y videojuegos de baja latencia.

---

## 🌫️ 3. Fog y Mist Computing: Relación con la nube

Para evitar saturar la red y garantizar la baja latencia en sistemas complejos, la arquitectura de red se divide según la **proximidad física** entre el dispositivo que genera el dato y el lugar donde se procesa:

```text
[Sensores / Dispositivos]  --->  [Mist Computing]  --->  [Fog Computing]  --->  [Cloud Computing]
 (Generación del dato)          (En el dispositivo)      (Local / Regional)      (Servidores remotos)
      <--- MENOR LATENCIA Y MAYOR PRIVACIDAD                 MAYOR POTENCIA Y ALMACENAMIENTO --->
```

### Clasificación según la distancia de procesamiento

1. **Mist Computing (Computación en el rocío):**
   * **Ubicación:** Es el nivel **más cercano**. El procesamiento ocurre **directamente dentro del propio dispositivo o microcontrolador** donde se genera el dato.
   * **Uso:** Sistemas pequeños con un único sensor que trabaja de forma autónoma y requiere respuesta inmediata.
2. **Fog Computing (Computación en la niebla):**
   * **Ubicación:** Procesamiento intermedio, de ámbito **local o regional** (en nodos, gateways o routers cercanos a los dispositivos, antes de llegar a la nube).
   * **Uso:** Empresas o sistemas con **muchos sensores** que necesitan tiempos de respuesta muy bajos (ej. un coche autónomo procesando múltiples cámaras y sensores a la vez).
   * **Punto débil:** Si el procesador central/nodo *fog* se satura o falla, el sistema local puede quedar inoperativo.
3. **Cloud Computing (Computación en la nube):**
   * **Ubicación:** El nivel **más lejano**, en grandes centros de datos remotos.
   * **Uso:** Almacenamiento masivo, análisis histórico y procesamiento complejo que no requiere inmediatez.

> 🔒 **Ventaja de seguridad (Fog y Mist):** Al procesarse los datos localmente sin viajar por Internet, se minimiza el riesgo de ciberataques. Si es necesario enviar datos a la nube, estos sistemas tienen capacidad para encriptarlos previamente.

---

## 💼 4. Recursos de la nube y rentabilidad empresarial

### Cloud vs. On-Premise (Comparativa empresarial)

| Aspecto | Sistemas Clásicos (*On-Premise*) | Sistemas en la Nube (*Cloud*) |
| :--- | :--- | :--- |
| **Seguridad** | Depende de los recursos y personal interno (generalmente limitados). | **Superior:** Proveedores con equipos expertos en ciberseguridad y monitorización 24/7. |
| **Almacenamiento** | Limitado al hardware físico; ampliar requiere comprar e instalar equipos. | **Inmediato:** Se amplía o reduce con unos clics según la demanda. |
| **Costes** | Gran inversión inicial (CAPEX) en servidores y licencias. | **Pago por uso (OPEX):** Desembolso inicial muy bajo y ventajas fiscales. |
| **Mantenimiento** | Costoso y lento (parches, backups y actualizaciones a cargo de la empresa). | **Delegado:** El proveedor actualiza, mantiene y hace copias de seguridad. |
| **Innovación** | Requiere comprar o renovar licencias para tener nuevas versiones. | **Continua:** Acceso automático siempre a la última versión de la plataforma. |
| **Consumo energético** | Alto gasto eléctrico asumido íntegramente por la empresa. | **Compartido:** Reducción drástica en la factura de la luz de la empresa. |
| **Latencia** | **Muy baja** al estar los servidores en la misma oficina. | Mayor (depende de la ubicación del servidor y la calidad de conexión). |
| **Personal IT** | Requiere contratar personal especializado en mantenimiento de infraestructura. | Ahorro en personal de mantenimiento; el proveedor ofrece formación (webinarios, tutoriales). |
| **Fiabilidad** | Riesgo de caída si falla un equipo local (duplicar equipos es muy caro). | **Muy alta:** Uso de equipos redundantes y duplicados por el proveedor. |

### Ideas clave sobre el Cloud en el ámbito empresarial
1. **Economía:** Reducción de costes operativos y energéticos; la tecnología pasa de ser un *gasto* a una *inversión estratégica*.
2. **Seguridad:** Protección profesional de datos y copias de seguridad automatizadas.
3. **Control y flexibilidad:** Alta capacidad de personalización sin necesidad de desarrollos desde cero.
4. **Fiabilidad:** Alta disponibilidad gracias a la redundancia de sistemas.
5. **Escalabilidad:** Adaptación instantánea al crecimiento o decrecimiento del negocio.
6. **Productividad:** Automatización de tareas repetitivas, liberando a los empleados para tareas de mayor valor y fomentando la retención de talento mediante el teletrabajo.

### Sostenibilidad y Medio Ambiente (ODS 13)
El trabajo en la nube es clave para combatir el cambio climático (**ODS 13: Acción por el clima**):
* Al fomentar el teletrabajo y la deslocalización, se reducen los desplazamientos a oficinas y el consumo energético de edificios corporativos.
* Según el informe *"The IT Solution for the 21st Century"*, las soluciones cloud pueden reducir **hasta en un 90% las emisiones de carbono y la huella hídrica**.

---

## 👨‍💻 5. Trabajo en la nube y nuevos perfiles profesionales

La digitalización y el abandono de los sistemas *on-premise* tradicionales han generado una alta demanda de nuevos perfiles especializados en entornos cloud:

* 🏗️ **Arquitecto Cloud:** Experto en migrar servicios *on-premise* a la nube. Diseña y pone en funcionamiento toda la infraestructura cloud de la empresa.
* ⚙️ **Ingeniero Cloud:** Domina plataformas líderes (**AWS, Microsoft Azure, Google Cloud Platform, Oracle Cloud**) y se encarga de diseñar aplicaciones en la nube.
* 💻 **Desarrollador Cloud:** Programa y crea las aplicaciones cloud siguiendo las especificaciones del cliente, trabajando coordinado con el resto del equipo.
* 🗄️ **Arquitecto de Datos Cloud:** Gestiona bases de datos en la nube (ej. **MongoDB**), procesa la información y elabora analíticas e informes para la toma de decisiones.
* 🔄 **Ingeniero DevOps:** Domina herramientas como **Docker, Kubernetes y Jenkins**. Gestiona servidores y contenedores, automatizando e integrando los procesos de desarrollo y operaciones (*CI/CD*) para optimizar el sistema.
* 🧠 **Data Scientist (Científico de Datos):** Crea modelos predictivos mediante *Machine Learning* e IA utilizando lenguajes como **Python y R**, y frameworks como **TensorFlow y PyTorch**.

---

## 📝 6. Resumen rápido para el examen

* **¿Diferencia clave entre IaaS, PaaS y SaaS?**
  * *IaaS:* Alquilas infraestructura (tú instalas el SO y las apps).
  * *PaaS:* Alquilas plataforma (tú solo subes y gestionas tus apps; el proveedor lleva el SO).
  * *SaaS:* Alquilas software listo para usar (tú solo metes tus datos; el proveedor lleva todo).
* **¿Cuándo usar Edge, Fog o Mist en lugar de Cloud?**
  * Cuando se necesite **tiempo real (latencia mínima)**, **funcionamiento sin Internet**, **ahorro de ancho de banda** o **máxima privacidad** (ej. coches autónomos, sensores industriales críticos).
* **Orden de cercanía al dato (de más cerca a más lejos):**
  * `Mist` (en el propio sensor/dispositivo) ➡️ `Fog` (red local/gateway con varios sensores) ➡️ `Cloud` (Internet/servidores remotos).
* **¿Por qué el Cloud es más fiable que On-Premise?**
  * Por la **redundancia** (equipos duplicados) y el mantenimiento/backups continuos del proveedor.
* **Impacto ecológico:**
  * Reduce hasta un **90%** las emisiones de carbono y huella hídrica (ODS 13).