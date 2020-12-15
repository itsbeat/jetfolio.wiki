[Torna alla Home](./Home)

## Prerequisiti:
* php 7+.
* composer.
* npm @vue/cli.
* mysql attivo.
* database già creato chiamato 'jetfolio' (va creato a mano).
* node.js installato

## start coding
### Scarica la repository ed entrare nella cartella jetfolio.
`git clone git@github.com:itsbeat/jetfolio.git`

### preparare il backend
1. Entrare nella cartella 'code' e poi 'server'.
2. Avviare mysql server (tramite xampp/lampp).
3. Assicurarsi di avere una versione aggiornata di php con il comando `php --version`
  e composer `composer --version`.
4. Assicurarsi di avere tutte le istanze di composer aggiornate, comando: `composer install`.  
5. Copiare il file .env.example e nominarlo .env, al suo interno modificare la voce DB_DATABASE=jetfolio.  
NB. assicurarsi di aver precedentemente creato in locale un db nominato 'jetfolio'.  
6. Avviare larvel server: `php artisan serve`. 

Nel caso in cui cui gli alias php e composer non funzionassero e necessario crearli.
1. Creare un file .bashrc nella directory principale o verificare che non esista già
2. All'interno del file inserire questo comando `alias php="/c/xampp/php/php.exe`
NB: verificare che il path dove si trova php.exe sia uguale, in caso contrario bisogna modificarlo in base a dove si trova sul vostro computer
3. Verificare che nella stessa cartella di php.exe sia presente un file chiamato composer.phar, in caso contrario è necessario utilizzare il seguente comando `php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`e eseguire il file appena scaricato.
4. Tornare nel file .bashrc e inserire questo comando `alias composer="/c/xampp/php/php.exe /c/xampp/php/composer.phar"`


### preparare il frontend
1. Entrare nella cartella 'code' e poi 'client'.  
2. Assicurarsi di avere tutte le istanze ed i pacchetti npm aggiornati:  
`npm install`
3. Avviare il server locale:  
`npm run serve`  