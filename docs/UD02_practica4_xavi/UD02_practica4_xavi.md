![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.001.png)

**PhpMyAdmin**

**IAW**

Xavi Garcia Ferrando Profesor: Esperanza Micó 2 ASIX/IAW

8 ASIX/IAW

Actualitzar el server i instalar extensions de php necessàries.

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.002.png)

Al instalar phpmyadmin caldra especificar que utilitze lighttpd per a que no utilitze apache com a servidor web ja que anem a utilitzar nginx

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.003.png)

Després caldra establir una contraseña per a Mysql. Configurar phpMyAdmin perquè funcione amb nginx:

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.004.png)

Habilitem el lloc i recarreguem nginx:

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.005.png)

Permetre l’Accés per Contrasenya del root de MySQL.

Canvia el mètode d’autenticació de l’usuari root de MySQL d’auth\_socket a caching\_sha2\_password o mysql\_native\_password:

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.006.png)

Configuració de l’Accés per Contrasenya per a un Usuari Dedicat de MySQL Crea un nou usuari de MySQL amb una contrasenya segura:

Executem sudo mysql -u root -p y establim la contrasenya que hem establit abans.

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.007.png)

Assegura la Instància de phpMyAdmin

Crea un fitxer .htpasswd per emmagatzemar les credencials d’usuari i contrasenya.

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.008.png)

Modifica la configuració del lloc per aplicar l’accés per usuari i contrassenya. També canviarem el port per a que no hi haja conflictes.

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.009.png)

Apliquem canvis:

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.010.png)

Ens asegurem que el firewall escolta el port 8080.

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.011.png)

Després, executem al navegaor [http://ip_server:8080](http://ip_server:8080/)

Ens demanara les credencials del usuari guardades en .htpasswd

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.012.png)

![](Aspose.Words.9a2a8bff-b3e9-4beb-ad3b-0969afd827e6.013.png)
Xavi Garcia Ferrando                                                                                                                                      8
