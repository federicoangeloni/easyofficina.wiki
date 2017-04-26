- Va prima reinstallato Laravel con: _composer install_
- Supponendo che sia installato NodeJS, lanciare: _npm install_
- Se non è su git il file "ide_helper.php", lanciare: _php artisan ide-helper:generate_
- Va creato il _.env_ copiando il _.env.example_ e vanno cambiate le seguenti righe per usare il DB di default di mysql su XAMPP:  
   `DB_HOST=localhost`  
   `DB_DATABASE=mysql`  
   `DB_USERNAME=root`  
   `DB_PASSWORD=`  
- Va generata la key con _php artisan key:generate_
- Va fatta la migration del db con _php artisan migrate_
- Vanno ripopolati i seed con _php artisan db:seed_
