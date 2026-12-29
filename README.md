# caddy-wiki-farm

Only one program can use ports 80 and 443. This is that program for the server: it gets the certificates and passes visitors on to the sites. It doesn't matter what the sites are made with.

## Deploying

```sh
docker compose up -d --build
```

Do this before starting the sites, because it creates the network they join. To update, run `git pull` and the same command.

## Adding a site

1. Point the domain at the server.
2. In the site's own Compose file, connect the container that answers visitors to the network, under a name that no other site uses:

   ```yaml
   services:
     web:
       networks:
         default:
         caddy:
           aliases:
             - example

   networks:
     caddy:
       external: true
   ```

   Leave databases and the like out of it.

3. Create `conf/sites/example.caddy`:

   ```
   example.com {
   	reverse_proxy example:3000
   }
   ```

   Add `import log example` for an access log in `logs/example.caddylog`.

4. Load it. If there is a mistake in it, Caddy says so and the other sites keep running:

   ```sh
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```

To remove a site, delete its file and do step 4 again.
