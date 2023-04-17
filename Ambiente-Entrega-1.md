# Ambiente Entrega I

Para esta primera entrega se realizo por medio de AWS Academy por medio del laboratorio que se nos compartio dentro del curso

<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/232313233-ec380658-8819-44e4-bab3-36c1c7c1c4ec.png" width="700px">
<img src="https://user-images.githubusercontent.com/111206402/232313279-36706368-b627-4c16-b709-e250901e16f2.png" width="500px">

</div>

## Caracteristicas del ambiente
### Escenario 1
* Instancia tipo T2 small
* 2CPU 
* OS: ubuntu-jammy-22.04
* Ram 1GB
* 20 GB de almacenamiento

### Escenario 2
* Instancia tipo T2 medium
* 2CPU 
* OS: ubuntu-jammy-22.04
* Ram 4GB
* 20 GB de almacenamiento

## Servicios o herramientas instaladas en las instancia
* PostgreSQL 14.7
* Redis
* Python 3.10
* gunicorn
* nginx version: nginx/1.18.0 (Ubuntu) --> Utilizado como proxy de la aplicacion

## Desarrollo del ambiente
Para el desarrollo del ambiente se creo un servicio para gunicorn, celery, redis y la respectiva configuracion de nginx como proxy

<code>/etc/systemd/system/API.service</code><br>

```shell
[Unit]
Description=Gunicorn instance to serve APINUBE 
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/Nube_Api_Uniandes/API
ExecStart=/home/ubuntu/Nube_Api_Uniandes/API/started.sh

[Install]
WantedBy=multi-user.target
```

> started.sh

```bash
#!/bin/bash
gunicorn --workers 3 --bind unix:API.sock -m 007 app:app
```

<hr>
<code>/etc/systemd/system/celeryAPI.service</code>

```shell
[Unit]
Description=Gunicorn instance to serve APINUBE 
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/Nube_Api_Uniandes
ExecStart=/home/ubuntu/Nube_Api_Uniandes/startedCelery.sh

[Install]
WantedBy=multi-user.target
```

<code>startedCelery.sh</code>

```bash
#!/bin/bash
celery -A WORKER.queue worker -l info
```
<hr>
<H2>NGINX</H2>
Finalmente para nginx se realiza la siguiente configuración:

<code> /etc/nginx/sites-available/API </code>

```shell
server {
    listen 80;
    server_name   3.218.249.152 3.218.249.152;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/Nube_Api_Uniandes/API/API.sock;
    }
}
```

## Prueba
Se realiza de acuerdo a la IP de la maquina se verifica si se esta ejecutando el flask por el puerto 80

<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/232323916-eab00234-2c66-4139-ad54-5be7772850ff.png" width="1000">
<img src="https://user-images.githubusercontent.com/111206402/232324032-e38f01ca-c772-47b6-9f01-46f834fcff7e.png" width="700">

</div>
