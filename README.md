# Toilemaker :: Traefik Server

## Services

### Traefik
- Auto SSL (letsencrypt)
- HTTP3
- Access logs
- Expose docker services by labels
- Dashboard UI _(disabled by default)_

### Exposed ports 
- "80/tcp" _required to upgrade requests to ssl_
- "443/tcp" _required for ssl_
- "443/udp" _required for http3_

## Setup

**1. create external network:**
```sh
docker network create toilemaker-services
```

**2. create letsencrypt acme.json:** (for https certs)
```sh
echo "{}" > ./.letsencrypt/acme.json && chmod 600 ./.letsencrypt/acme.json
```

**3. start traefik:**
```sh
docker-compose up -d
```


### Environments

| Variable | Default | Description |
| --- | --- | --- |
| `TRAEFIK_RESTART` | `unless-stopped` | Traefik services restart policy |
| `TRAEFIK_TZ` | `Europe/Paris` | Timezone used for access logs |
| `TRAEFIK_ENABLE_DASHBOARD` | `false` | Enable traefik UI dashboard |
| `HOST` | `127.0.0.1.nip.io` | Host used for traefik UI dashboard _(if enabled)_ |

**use env variable inline:**
```sh
HOST=your-domain.com docker-compose up -d
```

## Logs

```sh
# access logs
tail -f ./.logs/access.log

# traefik logs
tail -f ./.logs/traefik.log
```

> `tail -f file.log` is used to view live update whereas `cat file.log` is used to display all file content


## Github actions depoly

### Secrets

| Variable | Description |
| --- | --- |
| `SSH_PRIVATE_KEY` | SSH private key to access server |
| `HOST_DIRECTORY` | Path to this repository on server |