Nginx :

installer nginx
# apt-get install nginx

créer les dossiers et y placer les pages web
 # mkdir /usr/share/nginx/www
 # mkdir /usr/share/nginx/b2b
 # mkdir /usr/share/nginx/intranet
 # cp /usr/share/nginx/html/index.html /usr/share/nginx/www/index.html
 # cp /usr/share/nginx/html/index.html /usr/share/nginx/b2b/index.html
 # cp /usr/share/nginx/html/index.html /usr/share/nginx/instranet/index.html



- exemple de page:
<html>
<head>
<title>Welcome to wt11</title>
</head>
<body>
<h1>Success! woodytoys is working!</h1>
<p> (www) </p>
</body>
</html>

 # mkdir /var/www/b2b.ephec-ti.be/public_html  
 # nano  /var/www/b2b.ephec-ti.be/public_html/index.html  
- exemple de page:
<html>
<head>
<title>Welcome to wt11</title>
</head>
<body>
<h1>Success! woodytoys is working!</h1>
<p> (b2b) </p>
</body>
</html>

 # mkdir /var/www/intranet.ephec-ti.be/public_html  
 # nano  /var/www/intranet.ephec-ti.be/public_html/index.html  
- exemple de page:
<html>
<head>
<title>Welcome to wt11</title>
</head>
<body>
<h1>Success! woodytoys is working!</h1>
<p> (intranet) </p>
</body>
</html>

copier 000-default.conf et modifier les lignes indiqués (nano)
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