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
Entrare nella cartella 'code' e poi 'server'.
Avviare mysql server (tramite xampp/lampp).
Assicurarsi di avere una versione aggiornata di php `php --version` e composer `php PATH\composer.phar --version`.
Assicurarsi di avere tutte le istanze di composer aggiornate, comando: `composer install`.
Avviare larvel server: `php artisan serve`

### preparare il frontend
Entrare nella cartella 'code' e poi 'client'.
Assicurarsi di avere tutte le istanze ed i pacchetti npm aggiornati: `npm install`.
Avviare il server locale: npm run serve