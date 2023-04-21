# Configuracion maquina virtual API
### Configuracion gunicorn con Nginx

1. Se procede a descargar el repositorio con ```git clone```
2. Ejcutar el comando ```sudo su```
3. Se ingresa al path Nube_Api_Uniandes/API/ y se ejecuta ```pip install -r requirenment.txt```
4. Se procede a ejecutar lo siguiente:
   * pip install wheel
   * pip install gunicorn flask
5. Se procede a crear el servicio para Gunicorn ```vi /etc/systemd/system/apiGunicorn.service```donde escribimos lo siguiente:
```shell
[Unit]
Description=Gunicorn instance to serve API
After=network.target

[Service]
User=[USER]
Group=[USER]
WorkingDirectory=/home/[USER]/Nube_Api_Uniandes/API
ExecStart=/home/[USER]/Nube_Api_Uniandes/API/comando.sh
```
6. Procedemos a crear el archivo ejecutable sh ```vi /Home/[USER]/Nube_Api_Uniandes/API/comando.sh``` y escribimos lo siguiente:
```shell
#!/bin/bash
gunicorn --workers 3 --bind unix:api.sock -m 007 app:app
```
7. Proporcionamos los respectivos permisos al archivo comando.sh ```chmod a+x /Home/[USER]/Nube_Api_Uniandes/API/comando.sh```
8. Nos dirigimos a la siguiente ruta ```cd /etc/systemd/system```
9. Ejecutamos los siguiente comandos:
   * ```systemctl start apiGunicorn.service```
   * ```systemctl enable apiGunicorn.service```
   * ```systemctl status apiGunicorn.service```

</br>
<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/233483290-d370f9d0-08d9-47d8-b37d-2adc7a13591c.png" width="200px">
</div>
</br>

10. Instalar nginx ```sudo apt install nginx```
11. Procedemos a configurar nginx, dado a esto ejecutamos el siguiente comando: ```nano /etc/nginx/sites-available/apiNginx```
12. Escribimos lo siguiente:
```
server {
    listen 80;
    server_name [External IP] [External IP];

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/[USER]/Nube_Api_Uniandes/API/api.sock;
    }
}
```
13. Procedmos ir al archivo de configuracion en la siguiente ruta ```/etc/nginx/nginx.conf``` y modificamos solo el usuario al cual pertenece el servidor y guardamos:
```shell
user root;

worker_processes 1;

error_log /var/log/nginx/error.log warn;

pid /var/run/nginx.pid;

events {

. . .

}

http {

. . .

}
```
14.  Ejecutamos el siguiente comando ```ln -s /etc/nginx/sites-available/apiNginx /etc/nginx/sites-enabled```
15. Realizamos verificacion de errores ```nginx -t``` en nginx
16. SI ejecuta correctamente reiniciamos el servicio nginx ```systemctl restart nginx```
17. Ahora dejamos nginx full para que la aplicacion solo se muestre por nginx, dado a esto ejecutamos lo sigueinte:
    * ```ufw delete allow 5000```
    * ```ufw allow 'Nginx Full'```
18. Comprobar en el navegador que aparesca Not found como se muestra a continuacion