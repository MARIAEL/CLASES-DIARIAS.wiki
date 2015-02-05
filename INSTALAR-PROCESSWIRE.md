Desde nuestra terminal de Ubuntu, vamos a html y creamos la carpeta pw  

cd /var/www/html  
sudo mkdir pw  

Ahora hemos de ir a la web oficial de ProcessWire y copiamos la dirección URL

![](http://grabilla.com/05205-3d17c36d-c170-4544-b9d5-cadc631fa95c.png)

Hacemos clic con el botón dr. y seleccionamos "copiar dirección de enlace", vamos a otra pestaña y la pegamos.  

Volvemos a nuestro terminal Ubuntu y escribimos:  

sudo wget https://github.com/ryancramerdesign/ProcessWire/archive/master.zip  


Hacemos ls y comprobamos que aparece el archivo master.zip  


![](http://grabilla.com/05205-9cc6992d-409d-42f0-afc3-65183d5c83e7.png)  


Ahora hemos de descomprimrlo, para ello ejecutamos:  

sudo unzip master.zip  

Una vez descomprimido lo renombramos  

sudo cp -R ProcessWire-master/* ./  

Nos ha creado una carpeta llamada ProcessWire-master que contiene los archivos ya descomprimidos.  

Vamos a La carpeta que hemos creado:  
cd ProcessWire-master  

y hacemos ls para comprobar que estén los archivos  

![](http://grabilla.com/05205-c9567116-2026-4b99-8bed-d14c33401e89.png)


