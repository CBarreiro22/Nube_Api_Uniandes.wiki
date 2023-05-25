Para esta entrega se utilizó lo que es la implementación de APP Engine y Cloud run

<div align="center">

<img src="https://github.com/CBarreiro22/Nube_Api_Uniandes/assets/111206402/631467e8-22b5-48f1-b859-22c4f0b03b4e" width="300px">
<img src="https://github.com/CBarreiro22/Nube_Api_Uniandes/assets/111206402/f5a38124-49d7-4d4d-bf19-4b2638ee96ca" width="116px">

</div>

Para la realización del ejercicio se procedió a realizar los siguientes pasos para el despliegue de APP engine y CLoud Run

## App Engine
* Se procedió abrir la consola Cloud Shell
![image](https://github.com/CBarreiro22/Nube_Api_Uniandes/assets/111206402/d9a3ec79-e177-4137-849f-9c4a53655a93)
* Se procedió activar la consola y a descargar el repositorio con los siguientes comandos:

<code>gcloud config set project api-nube-semana-3</code> 

<code> git clone https://github.com/CBarreiro22/Nube_Api_Uniandes</code>

* Luego de esto procedemos ir al siguiente directorio <code>cd Nube_Api_Uniandes/API</code> y ejecutamos el siguiente comando:
<code>gcloud app deploy</code>

* Luego de que se realice la carga, se podrá revisar en la sección de App Engine la versión subida:
![image](https://github.com/CBarreiro22/Nube_Api_Uniandes/assets/111206402/1460960b-8b62-4a1a-90f3-2380212abb30)

Para el desarrollo de esto se agregó adicional un archivo <code>app.yaml</code>, agregándose lo siguiente:

```yaml

# Especifica el tiempo de ejecución utilizado para la aplicación (en este caso, Python).
runtime: python

# Indica que se utilizará el entorno flexible de Google App Engine.
env: flex

# Define el punto de entrada para ejecutar la aplicación utilizando Gunicorn como servidor HTTP.
# "$PORT" se reemplazará con el número de puerto asignado automáticamente por App Engine.
# "app:app" especifica el módulo y objeto de la aplicación que Gunicorn debe ejecutar.
entrypoint: gunicorn -b :$PORT app:app


runtime_config:
  # Configuración adicional del tiempo de ejecución.
  # En este caso, se especifica el sistema operativo Ubuntu 22 como sistema base.
  operating_system: ubuntu22
  

manual_scaling:
  # Permite ajustar manualmente la cantidad de instancias en las que se ejecutará la aplicación.
  # Aquí, se establece en 1, lo que significa que solo se ejecutará una instancia.
  instances: 1
  

resources:
  # Especifica la cantidad de CPU asignada a cada instancia de la aplicación.
  # En este caso, se asigna 1 unidad de CPU.
  cpu: 1
  
  # Especifica la cantidad de memoria RAM asignada a cada instancia de la aplicación (en gigabytes).
  # Aquí, se asignan 0.5 gigabytes de memoria.
  memory_gb: 0.5

  # Especifica el tamaño del disco asignado a cada instancia de la aplicación (en gigabytes).
  # Aquí, se asignan 10 gigabytes de espacio en disco.
  disk_size_gb: 10


```

## Cloud run

Para cloud run se procedió a desplegarlo desde la consola shell, luego de tener el proyecto allí, nos dirigimos a la siguiente ubicación del  archivo <code>Nube_Api_Uniandes/WORKER </code>, ya estando alli ejecutamos el siguiente comando

<code>gcloud run deploy mi-worker --source .</code>