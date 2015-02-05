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


##Retoques del servidor para instalar ProcessWire


Si nos diera un error con la librería DB, la instalamos:  
```bash
$ apt-get install php5-gd
$ sudo service apache2 restart
```

Si nos da un error de mod_rewrite, escribimos lo siguiente:
```bash
$ sudo a2enmod rewrite
$ sudo service apache2 restart
```

Para usar mod_rewrite en los ficheros .htaccess (cosa muy común), editar el VirtualHost  
**sudo nano /etc/apache2/sites-available/000-default.conf**   
por defecto y buscar la linea  “DocumentRoot /var/www/html” y añadir justo debajo esto:
```bash
<Directory "/var/www/html">
    AllowOverride All
</Directory>

```

```bash
$ sudo service apache2 restart
```

Paso 1 antes de instalar, por regla general debemos cambiar algunos permisos de carpetas y ficheros, en este caso:
```bash
$ sudo chmod 777 -R ./site/assets ./site/modules
$ sudo chmod 777  ./site/config.php
# si nos lo pide cambiar htaccess.txt de nombre
$ sudo mv htaccess.txt .htaccess
```
Paso 2 después de instalarlo
```bash
$ sudo find -type d -exec chmod 755 {} \;
$ sudo find -type f -exec chmod 644 {} \;
$ chmod 644  ./site/config.php
$ sudo service apache2 restart
```
