# Nginx :

* installer nginx

> `apt-get install nginx`

* créer les dossiers et y placer les pages web

> `mkdir /usr/share/nginx/www`

> `mkdir /usr/share/nginx/b2b`

> `mkdir /usr/share/nginx/intranet`

> `cp /usr/share/nginx/html/index.html /usr/share/nginx/www/index.html`

> `cp /usr/share/nginx/html/index.html /usr/share/nginx/b2b/index.html`

> `cp /usr/share/nginx/html/index.html /usr/share/nginx/instranet/index.html`



* modification de la page de base pour chaque site:
* www

<html>
<head>
        <title>Welcome</title>
</head>
<body>
                <center>Bienvenue sur le site de www.wt11.ephec-te.be</center>
</body>
</html>

* b2b

<html>
<head>
        <title>Welcome</title>
</head>
<body>
                <center>Bienvenue sur le site de b2b.wt11.ephec-te.be</center>
</body>
</html>


* intranet

<html>
<head>
        <title>Welcome</title>
</head>
<body>
                <center>Bienvenue sur le site de instranet.wt11.ephec-te.be</center>
</body>
</html>




* copier default.conf un fois pour chaque site et 
> `cp /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/www.wt11.ephec-ti.be.conf`

> `cp /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/b2b.wt11.ephec-ti.be.conf`

> `cp /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/intranet.wt11.ephec-ti.be.conf`


* modifier les lignes pour www.wt11.ephec-ti.be.conf

 listen       80;
    server_name  .wt11.ephec-ti.be;

    #charset koi8-r;
    #access_log  /var/log/nginx/log/host.access.log  main;

    location / {
        root   /usr/share/nginx/www;
        index  index.html index.htm;
    }




 # cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/www.wt11.ephec-ti.be.conf
ServerAdmin admin@wt11.ephec-ti.be
DocumentRoot /var/www/www.wt11.ephec-ti.be/public_html
ServerName wt11.ephec-ti.be
ServerAlias www.wt11.ephec-ti.be

 # cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/b2b.wt11.ephec-ti.be.conf
ServerAdmin admin@wt11.ephec-ti.be
DocumentRoot /var/www/b2b.wt11.ephec-ti.be/public_html
ServerName wt11.ephec-ti.be
ServerAlias b2b.wt11.ephec-ti.be

 # cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/intranet.wt11.ephec-ti.be.conf
ServerAdmin admin@wt11.ephec-ti.be
DocumentRoot /var/www/intranet.wt11.ephec-ti.be/public_html
ServerName wt11.ephec-ti.be
ServerAlias intranet.wt11.ephec-ti.be

accorder les nouveaux hostfiles virtuelles
 # a2ensite www.wt11.ephec-ti.be.conf
 # a2ensite b2b.wt11.ephec-ti.be.conf
 # a2ensite intranet.wt11.ephec-ti.be.conf
redémarrer le tout
 # service apache2 restart