## Quick Start
- `docker-compose -f compose.yaml up -d        # Starts Gotify+Ntfy on ports (38080/38081)`
- `docker-compose -f gotify-compose.yaml up -d # Starts Gotify on default port (38080)`
- `docker-compose -f ntfy-compose.yaml up -d   # Starts Ntfy   on default port (38081)`

## Access
- Gotify: http://localhost:38080 (admin / admin)
- Ntfy: http://localhost:38081 (no auth)

## Pushing Messages
### Gotify
https://gotify.net/docs/pushmsg

### Ntfy
https://docs.ntfy.sh/publish/

## Documentation
- Gotify: https://gotify.net/docs/
- Ntfy: https://docs.ntfy.sh/
