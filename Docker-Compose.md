To run the complete [faf-stack](https://github.com/FAForever/faf-stack)
Java Api must be setup correctly and then you need this section in the `docker-compose.yml`

```yml
clanapp:
  build: ./dragonfire/clans
  env_file:
    - ./dragonfire/clans/faf.env
  environment:
    - TEMPLATE_NGINX_HTML=0
    - VIRTUAL_HOST=clans.test.faforever.com
  ports:
    - "8096:8080"
```

Don't forget to adapt the `faf.env`
```env
API_BASE_URL=https://japi.test.faforever.com
OAUTH_CLIENT_ID=83891c0c-feab-42e1-9ca7-515f94f808ef
OAUTH_REDIRECT_URI=https://clans.test.faforever.com
VIRTUAL_HOST=clans.test.faforever.com
ACME_CA_URI=https://acme-staging.api.letsencrypt.org/directory
LETSENCRYPT_HOST=clans.test.faforever.com
LETSENCRYPT_EMAIL=admin@faforever.com
```

`docker-compose up -d clanapp`