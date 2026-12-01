# node:22 (e non 20 come gli altri tool) perché rileva da solo se maps.js è ESM
# (export default) o CommonJS (module.exports), senza bisogno di package.json.
# fetch è nativo: nessuna dipendenza npm da installare.
FROM node:22-alpine

WORKDIR /app

COPY . .

# ENTRYPOINT + CMD vuoto: le opzioni passate a `docker compose run` arrivano allo script
# es. docker compose run --rm initialize-dmm --dry-run --survey=NAMA_10R_3NLP
ENTRYPOINT ["node", "register-light-maps.mjs"]
CMD []
