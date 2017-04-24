Ro run the complete [faf-stack](https://github.com/FAForever/faf-stack)

Java Api must be setup and then you need this section in the `docker-compose.yml`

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

`docker-compose up -d clanapp`