A continuacion se muestra como correr localmente el proyecto en caso de no montarlo en una ambiente cloud como se realizo esta entrega:

1) Descargar el repositorio con ```git clone https://github.com/CBarreiro22/Nube_Api_Uniandes```
2) Crear una ambiente virtual con python dentro del repositorio con ```python3 -m venv env```
3) Ingresar al ambiente virtual con ```source env/bin/activate```
4) Dirigirse a la seccion de API e instala los requerenmnet con ```pip install -r requirenment.txt```, realizarlo igualmente en la seccion de worker
5) Cambiar las IP del proyecto en la seccion de app donde apunto a la base de datos para WORKER y API a localhost, adicional en la seccion de Vista para ambos servicios cambiar la IP que apunta al redis a localhost.
6) Tener instaldo redis
7) Tener instaldo postgrel
8) Desplegar dentro de la carpeta API ```flask run```
9) luego volver a la parte inicial del proyecto y correr el siguiente comando ```celery -A WORKER.queue worker -l info```
10) Proceder a ejecutar las API que se muestran en la documentación de postman