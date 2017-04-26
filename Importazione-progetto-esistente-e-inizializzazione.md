- Va prima reinstallato Laravel con: _composer install_
- Va creato il _.env_ copiando il _.env.example_ e vanno cambiate le seguenti righe per usare il DB di default di mysql su XAMPP:  
   `DB_HOST=localhost`  
   `DB_DATABASE=mysql`  
   `DB_USERNAME=root`  
   `DB_PASSWORD=`  
- Va generata la key con _php artisan key:generate_
- Va fatta la migration del db con _php artisan migrate_
- Vanno ripopolati i seed con _php artisan db:seed_
