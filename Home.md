# [RU Wiki](#features)
***

## EN Wiki
+ [Features](#features)
+ [How to host TrydeX](#how-to-host-trydex)
+ [How to host TrydeX with Docker](#how-to-host-trydex-with-docker)
+ [TrydeX API](#trydex-api)


### Features
+ Ad free
+ JavaScript free
+ Torrent results from popular torrent sites
+ Tor hidden service results
+ Special queries (e.g.: 2.4 btc to usd)
+ Bang search (e.g.: !yt linux)
+ Tracking snippets from URLs are removed
+ Multiple color themes
+ Supports both POST and GET requests
+ Popular social media sites (YouTube, Instagram etc.) are replaced with privacy friendly front-ends
+ Easy to use JSON API for developers
+ No 3rd party libs / frameworks are used
+ Easy to host

### How to host TrydeX

These instructions are for Debian GNU/Linux but it should be similar on all GNU/Linux distros and *BSD systems.

<br>

Install the packages
```
sudo apt install php php-fpm php-dom php-curl nginx git
```

Clone TrydeX
```
git clone https://github.com/lencodigitexer/trydex.git
```

Rename the config and opensearch file
```
cd librex
mv config.php.example config.php
mv opensearch.xml.example opensearch.xml
```

Change opensearch.xml to point to your domain
```
sed -i 's/http:\/\/localhost:80/https:\/\/your.domain/g' opensearch.xml
```

Example nginx config
```
server {
        listen 80;

        server_name your.domain;

        root /var/www/html/librex;
        index index.php;

        location ~ \.php$ {
               include snippets/fastcgi-php.conf;
               fastcgi_pass unix:/run/php/php-fpm.sock;
        }
}
```

Remove the .php extension (optional)
```
location / {
       try_files $uri $uri/ @extensionless-php;
}

location @extensionless-php {
       rewrite ^(.*)$ $1.php last;
}
```

Start the php-fpm and the nginx systemd service
```
sudo systemctl enable --now php-fpm nginx
```

Now TrydeX should be running!

### How to host TrydeX with Docker

Clone TrydeX

```bash
git clone https://github.com/lencodigitexer/trydex.git
```

Change opensearch.xml to point to your domain

```bash
cd trydex
sed -i 's/http:\/\/localhost/https:\/\/your.domain/g' opensearch.xml
```
Building a docker image

```bash
docker build -t trydex .
```

Running the docker image

```bash
docker run --rm -p 80:80 --name trydex trydex
```

### TrydeX API

You can search on TrydeX this way: `https://trydex.tk/api.php?q=GNU&p=2&type=0`

+ `q` is the search query
+ `p` is the page (first page is `0`)
+ `t` type of search 
  + `0` = google
  + `10` = yandex
  + `1` = forums
  + `2` = videos

The API supports both POST and GET requests.

Example result for general search:
```
[
...
{
    "title": "GNU - Википедия",
    "url": "https://ru.wikipedia.org/wiki/GNU",
    "base_url": "https://ru.wikipedia.org/",
    "description": "GNU (/gnu/ (инф.), рекурсивный акроним от англ. GNU's Not UNIX — «GNU — не Unix») — свободная Unix-подобная операционная система, разрабатываемая Проектом ..."
  },
...
]
```


# RU Wiki
+ [Особенности](https://github.com/LencoDigitexer/trydex/wiki/features)
+ [Хостинг TrydeX](https://github.com/LencoDigitexer/trydex/wiki/How-to-host-LibreX)
+ [Хостинг TrydeX используя Docker](https://github.com/LencoDigitexer/trydex/wiki/How-to-host-LibreX-with-Docker)

+ [Как добавить свой экземпляр в список](https://github.com/LencoDigitexer/trydex/wiki/How-to-add-your-instance-to-the-list)
+ [TrydeX API](https://github.com/LencoDigitexer/trydex/wiki/LibreX-API)
+ [Донат](https://github.com/LencoDigitexer/trydex/wiki/Donate)