## Configuraciones realizadas

Para esta entrega adicional, se utilizaron las siguientes herramientas de Cloud:
* Balanceador de cargas
* Instance group API
* Instancia WORKER
* Instancia NFS

Para esta entrega se realizó el ejercicio para autoescalar de acuerdo a la demanda. Para realizar este proceso se tenía una configuración y características previas a esta actividad.

### Máquina virtual API
* ​Tipo de máquina: custom-1-1024 
* ​vCPU: 1 
* ​Memory: 1 GB 
* ​Imagen: ubuntu-2204-jammy-v20230415 
*​ Tamaño: 10 GB 
* ​Firewalls: Allow HTTP traffic 
* ​Zona: us-central1-a 
* ​Serie: N1
### Máquina virtual NFS
* ​Tipo de máquina: custom-1-1024 
* ​vCPU: 1 
* ​Memory: 1 GB 
* ​Imagen: ubuntu-2204-jammy-v20230415 
*​ Tamaño: 10 GB 
* ​Firewalls: Allow HTTP traffic 
* ​Zona: northamerica-northeast2-a
* ​Serie: N1
### Máquina virtual WORKER
* ​Tipo de máquina: custom-1-1024 
* ​vCPU: 1 
* ​Memory: 1 GB 
* ​Imagen: Ubuntu-2204-jammy-v20230415 
*​ Tamaño: 10 GB 
* ​Firewalls: Allow HTTP traffic 
* ​Zona: northamerica-northeast2-a
* ​Serie: N1


### Cloud SQL
Especificaciones SQL Google Cloud:
* Región: us-central1 (Iowa)
* Versión de la base de datos: PostgreSQL 14.5
* CPU virtuales: 4 CPU virtual(es)
* Memoria: 26 GB
* Almacenamiento: 20 GB

Dado a lo anterior se procedió a sacar una imagen del API ya con sus servicios y procesos automáticos, Luego de haber creado la imagen se creó el respectivo templete, para luego crear el instance group y luego conectarlo al balanceador. Luego de esto, la API podrá autoescalarse o incrementarse Horizontalmente para atender la demanda.

Para conocer las configuraciones que se realizaron en el templeate [Haz click aquí CONFIGURACIÓN TEMPLEATE Y Balanceador](https://github.com/CBarreiro22/Nube_Api_Uniandes/wiki/Configuraciones-Templeate-y-Balanceador)




