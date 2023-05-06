A continuación se va a explicar pasa a paso las configuraciones adicionales que se realizaron para esta entrega:

1. Creación de la imagen en relación con la instance API desarrollada

<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/236650110-4396d229-9fa8-42ab-8b84-881b164a56e9.png" width="500px">
<img src="https://user-images.githubusercontent.com/111206402/236650165-ce20d2a6-3ac8-42c4-9ef2-517cedd221fd.png" width="500px">
</div>

Parámetros:
* Source disk : <i> api </i>
* Location: <i>Multi-regional</i>
* Select Location: <i>us (multiple region in UNited state)</i>

Otros parámetros por default

2. Realizar el templeate de la imagen de API

<div align="center">
<img src="https://user-images.githubusercontent.com/111206402/236650565-c9487164-ba00-48ce-a480-1673c37dc557.png" width="500px">
</div>

Parámetros:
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






