# Development Environment

This is a detailed step-by-step guide on setting up a minimal containerized php development environment with local HTTPS to develop a Laravel + Livewire + Tailwind application from the ground up including building the initial image out of a Dockerfile.

To get up and running as quickly as possible without all the extra steps, optionally follow the [Quick Start](https://git.gomarcd.dev/linktank/linktank/wiki/Quick-Start) guide instead that uses the already built image.

## Docker

This Dockerfile produces a minimal image to use as a single container with everything you need:

- php 8.3.10 with Composer 2.7.8
- node 22.7.0 with npm 10.8.3
- Caddy for HTTPS

We'll cover how to set this up, launch the stack, accept the Caddy root certificate to avoid unsafe browser errors and then installing Laravel, Livewire, Tailwind etc. The base environment can be reused for pretty much any php project. Specific image versions with corresponding hashes can be used here if that is preferred. Keeping this example clean and simple:

Create file `Dockerfile` in project root with:

```
FROM dunglas/frankenphp
RUN apt-get update && apt-get install -y git curl zip unzip

COPY --from=node /usr/local/bin/ /usr/local/bin/
COPY --from=node /usr/local/lib/ /usr/local/lib/
COPY --from=composer /usr/bin/composer /usr/bin/composer

ENV NPM_CONFIG_CACHE=/tmp/.npm
ENV COMPOSER_HOME=/tmp/composer
ENV XDG_CONFIG_HOME=/tmp/.config

COPY ./app /app
``` 

Now create corresponding `docker-compose.yml`:

```
services:
  app:
    build:
     context: .
     dockerfile: Dockerfile
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
      - "5173:5173"
    volumes:
      - ./app:/app
      - ./frankenphp-data:/data
      - ./frankenphp-config:/config
```
Before starting up this stack, we'll run this command to create our new Laravel project in a new `./app` directory and assign its ownership to your current user:

```
docker run --rm -v $(pwd)/app:/var/www composer:2.7.8 bash -c "composer create-project laravel/laravel /var/www && chown -R $(id -u):$(id -g) /var/www"
```
Now we are ready to start up the whole stack which will build the image based on the Dockerfile  then launch the containers:

```
docker compose up -d
```

## Livewire

We'll be using [Livewire](https://livewire.laravel.com) here, so we can add that with:

```
docker compose exec app composer require livewire/livewire
```

## Vite

We'll be using Vite to handle bundling/loading frontend assets for the application, just run:

```
docker compose exec app npm install
```

There are also some networking considerations with serving frontend assets within such a containerized dev environment.

This is an example of a working `vite.config.js` configuration to make sure assets Vite serves over port 5173 will be reachable:

```
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    server: {
        host: '0.0.0.0',
        port: 5173,
        hmr: {
            host: 'localhost',
            port: 5173
        }
    },
    plugins: [        
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true, 
        }),
    ],
});
```
## Tailwind

Pagination features in Laravel & Livewire use Tailwind by default.

Follow the steps in [Tailwind for Laravel](https://tailwindcss.com/docs/guides/laravel), skipping "Create your project" as we already did that, and hold off on running `npm run dev` just yet.

To run those commands from inside the containerized environment:

```
docker compose exec app npm install -D tailwindcss postcss autoprefixer
```
Edit the `./app/tailwind.config.js` it created:

```
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./resources/**/*.blade.php",
    "./resources/**/*.js",
    "./resources/**/*.vue",
    "./vendor/laravel/framework/src/Illuminate/Pagination/resources/views/*.blade.php",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```
Note: we added the fourth line in content as per the [Laravel documentation](https://laravel.com/docs/11.x/pagination#tailwind-jit) because without it, the pagination component does not render correctly.

Add the following to `./app/resources/css/app.css`:

```
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Local HTTPS

This can be a sticky point. If you simply launch the environment and browse to https://localhost, by default you will be met with issues about the site being insecure or in some cases not working altogether depending on the system/browser configuration due to Caddy's self signed certificate.

This is why we are mounting `./app/frankenphp-data:/data` in the compose yaml above, you can then copy `/app/frankenphp-data/caddy/pki/authorities/local/root.crt` somewhere easily accessible to be imported into the system/browser as a trusted root certificate. If you don't keep the volume mounted, you would have to repeat the steps to have your system/browser trust the new certificate every time you recreate the environment which could be often during development/testing and become very tedious.

The exact steps to trust the cert can vary, but generally:

- Go to browser settings
- Look for Privacy & Security settings
- Look for "Manage Certificates"
- Look for option to import, browse to the mounted location or wherever you copied the root.crt to
- Import that under Trusted Root Cert

Hopefully you get the idea.

## Launch environment

At this stage you should have the main part of the application already up and running, make sure with:

```
docker compose up -d
```

Then launch Vite with:

```
docker compose exec app npm run dev
```

You should see output that resembles this:

```
  VITE v5.4.3  ready in 134 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: http://172.18.0.2:5173/
  ➜  press h + enter to show help

  LARAVEL v11.21.0  plugin v1.0.5

  ➜  APP_URL: http://localhost
```
See `https://localhost` and start developing the application!