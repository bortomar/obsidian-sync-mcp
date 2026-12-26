# setup bridge network "proxy"
- shared network for Caddy reverse proxy
```bash
docker network create proxy
```
## run
```bash
cp docker-compose.example.yaml docker-compose.yaml 
docker compose up -d
```

# setup Caddy reverse proxy
## docker-compose.yaml
```yaml
services:
  caddy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - proxy

volumes:
  caddy_data:
  caddy_config:

networks:
  proxy:
    external: true    # síť existuje mimo tento projekt, Compose ji nevytváří ani nemaže

```
## Caddyfile
- each vault MCP has own subdomain
```Caddyfile
vault_01.example.com {
	log {
		format console
	}
	reverse_proxy vault_01:8787
}

vault_02.example.com {
	log {
		format console
	}

	reverse_proxy vault_02:8787
}
```