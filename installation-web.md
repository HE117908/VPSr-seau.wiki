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

`<html>`<br>
`<head>`<br>
        `<title>Welcome</title>`<br>
`</head>`<br>
`<body>`<br>
                `<center>Bienvenue sur le site de www.wt11.ephec-te.be</center>`<br>
`</body>`<br>
`</html>`<br>

* b2b

`<html>`<br>
`<head>`<br>
        `<title>Welcome</title>`<br>
`</head>`<br>
`<body>`<br>
                `<center>Bienvenue sur le site de b2b.wt11.ephec-te.be</center>`<br>
`</body>`<br>
`</html>`<br>



* intranet

`<html>`<br>
`<head>`<br>
        `<title>Welcome</title>`<br>
`</head>`<br>
`<body>`<br>
                `<center>Bienvenue sur le site de intranet.wt11.ephec-te.be</center>`<br>
`</body>`<br>
`</html>`<br>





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


* modifier les lignes pour b2b.wt11.ephec-ti.be.conf

 listen       80;
    server_name  .wt11.ephec-ti.be;

    #charset koi8-r;
    #access_log  /var/log/nginx/log/host.access.log  main;

    location / {
        root   /usr/share/nginx/b2b;
        index  index.html index.htm;
    }


* modifier les lignes pour intranet.wt11.ephec-ti.be.conf

 listen       80;
    server_name  .wt11.ephec-ti.be;

    #charset koi8-r;
    #access_log  /var/log/nginx/log/host.access.log  main;

    location / {
        root   /usr/share/nginx/intranet;
        index  index.html index.htm;
    }

* redémarrer le tout

> `service nginx restart`