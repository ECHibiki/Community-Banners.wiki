In addition to what's written on the readme, NGINX server configuration could be done like this, assuming you have a letsencrypt SSL cert.

```
banners
server{
	add_header Connection "keep-alive";

         listen 443;
         listen [::]:443;

        server_name banners.kissu.moe;
	location /{
		proxy_set_header X-Real-IP  $remote_addr;
		proxy_set_header X-Forwarded-For $remote_addr;
		proxy_set_header Host $host;
		proxy_pass http://127.0.0.1:8000;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
	}
    ssl_certificate /etc/letsencrypt/live/kissu.moe/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/kissu.moe/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

```