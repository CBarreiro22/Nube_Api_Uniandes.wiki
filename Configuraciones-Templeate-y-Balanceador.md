A continuación se va a explicar pasa a paso las configuraciones adicionales que se realizaron para esta entrega:

1. Creación de la imagen en relación con la instance API desarrollada

<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/236650110-4396d229-9fa8-42ab-8b84-881b164a56e9.png" width="500px">
<img src="https://user-images.githubusercontent.com/111206402/236650165-ce20d2a6-3ac8-42c4-9ef2-517cedd221fd.png" width="500px">
</div>

### Parámetros:
* Source disk : <i> api </i>
* Location: <i>Multi-regional</i>
* Select Location: <i>us (multiple region in UNited state)</i>

Otros parámetros por default

<hr>

2. Realizar el templeate de la imagen de API

<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/236650565-c9487164-ba00-48ce-a480-1673c37dc557.png" width="500px">
</div>

### Parámetros:
* Machine configuration:
   * Series: *N1*
   * CPU: *1*
   * Memory: *1 GB*
* Boot disk:
   * image: *api-image-2.0*
   * Size: 10 GB

Las demás configuraciones realizarlas por default.

<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/236650826-dc19701a-098d-47eb-acac-9772a84643e2.png" width="500px">
</div>

<hr>

3. Se realiza la creación del instance group

<div align="center">

<img src="https://user-images.githubusercontent.com/111206402/236650956-ec8be8bf-74c3-4911-81d8-3b5ae5b05f74.png" width="500px">

</div>

### Parámetros

* Instance templeate: Instance-group-02
* Auto-scaling
   * Auto-scaling mode : *On add  and remove instance to and from the group*
   * Minimum number of instances: 1
   * Maximum number of instances: 3
* Edit signal
   * Signal Type: *CPU utilization*
   * Target CPU utilization: *17%*
* Port mapping
   * Port name: *unicorn*
   * POrt number: 50000

<div align="center">
<img width="500px" src="https://user-images.githubusercontent.com/111206402/236651669-5bc86ec6-51bf-49da-b463-7868f26061f9.png">
</div>

<hr>

4. Creación de la regla de firewall

* En Red de VPC se selecciona Firewall

### Parámetros

* Nombre: *app-allow-http*
* Red: *my-internal-app*
* Destinos: *Etiquetas de destino especificadas*
* Etiquetas de destino: *lb-backend*
* Filtro de origen: *Rangos de IPv4*
* Rangos de IPv4 de origen: *0.0.0.0/0*
* Protocolos y puertos: *Protocolos y puertos especificados; marque tcp y escriba 80*


<hr>

5. Configuración del balanceo de carga
<div align="center">

<img width="500px" src="https://user-images.githubusercontent.com/111206402/236652313-ba6eaed4-1bbb-4230-9bbc-bd177c109410.png">


</div>

### Parámetros

* Configuraciones Frontend
   * Ip puerto frontend 1
      * Nombre: *http-ipv4*
      * Protocolo: *HTTP*
      * Nivel de servicio de red: *Premium*
      * Direccion IP: *Efímera (34.117.203.128)*
      * Puerto: *80*
   * Ip puerto frontend 2
      * Nombre: *http-ipv6*
      * Protocolo: *HTTP*
      * Nivel de servicio de red: *Premium*
      * Dirección IP: *Efímera (2600:1901:0:5781::)*
      * puerto: *80*
* Configuraciones Backend:
  * Servicio de backend
      * Backend-services
         * Tipo de backend: *Grupo de instancias*
         * Protocolo: *HTTP*
         * Puerto con nombre: *Unicorn*
         * Tiempo de espera:  *30 Segundos*
         * Grupo de instancias: *Instance-group-1*
         * Número de puerto: *5000*
         * Modo de balanceo: *Tasa*
         * Máximo de RPS: 48
         * Alcance: por instancia
         * Capacidad: 100
* Normas de enrutamiento:
  * Modo : *Regla simple de host y ruta de acceso*
  * Backend1: *backend-service*



 




