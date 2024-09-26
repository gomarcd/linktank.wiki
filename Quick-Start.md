# Quick Start

Follow these steps to quickly clone down the repo and start working on LinkTank. More detailed guide [here](https://github.com/gomarcd/linktank/wiki/Detailed-Guide:-Setting-Up-Development-Environment).

## Clone
Clone down the git repo:
```
git clone https://github.com/gomarcd/linktank
```
Adjust `.git/config` as needed.
## Config
```
cd linktank && cp docker-compose.yml.example docker-compose.yml && cp app/.env.example app/.env
```
Remember to [import Caddy cert](https://github.com/gomarcd/linktank/wiki/Detailed-Guide:-Setting-Up-Development-Environment#local-https).
## Launch
```
docker compose up -d
```
If it's the first time you launch the stack, run the commands below.
## Setup
Install dependencies, generate app key, run migrations, seed database and build assets and run Vite:
```
docker compose exec app composer install
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate
docker compose exec app php artisan db:seed --class=BookmarkSeeder
docker compose exec app npm install
docker compose exec app npm run build
docker compose exec app npm run dev
```
## View app
App now ready at:
```
https://localhost
```