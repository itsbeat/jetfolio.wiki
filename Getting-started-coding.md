## Prerequisiti:
* php 7+.
* composer.
* npm @vue/cli.
* mysql attivo.
* database già creato chiamato 'jetfolio' (va creato a mano).

## start coding
### Scarica la repository ed entrare nella cartella jetfolio.
`git clone git@github.com:itsbeat/jetfolio.git`

### preparare il backend
1. Entrare nella cartella 'code' e poi 'server'.
1. Avviare mysql server (tramite xampp/lampp).
1. Assicurarsi di avere una versione aggiornata di php 
    `php --version`
>e composer
>`php PATH\composer.phar --version`.
1. Assicurarsi di avere tutte le istanze di composer aggiornate, comando: `composer install`.
1. Copiare il file .env.example e nominarlo .env, al suo interno modificare la voce DB_DATABASE=jetfolio.
> NB. assicurarsi di aver precedentemente creato in locale un db nominato 'jetfolio'.
1. Avviare larvel server: `php artisan serve`

### preparare il frontend
2. Entrare nella cartella 'code' e poi 'client'.
2. Assicurarsi di avere tutte le istanze ed i pacchetti npm aggiornati: 
>`npm install`
2. Avviare il server locale: 
>`npm run serve`