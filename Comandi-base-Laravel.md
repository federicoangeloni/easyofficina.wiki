
* **Creazione Controller**  
Dalla root del progetto:  
`php artisan make:controller nomecontroller`

* **Route verso controller**  
Da routes/web.php:  
```php
Route::get('/', [ 'as' => 'home', 'uses' => 'FrontendController@getHome']);
```

* **Esempio Controller (notare metodo richiamato prima dalla rotta)**  
```php
class FrontendController extends Controller
{
    
    public function getHome()
    {
        return View::make('home');
    }

    public function getPrivatePage()
    {
    	return View::make('private');
    }

    public function addFavouriteBook($bookId)
    {
    	Auth::user()->books()->attach(Book::findOrFail($bookId));
    	return redirect(route('private-page'));
    }

}
```

* **Route verso controller parametrica**  
Da routes/web.php:  
```php
Route::get('/book/{id}', [ 'as' => 'bookDetail', 'uses' => 'FrontendController@getBookDetail']);
```

* **Creazione Nuovo Modello**  
Dalla root del progetto:  
`php artisan make:model nomemodel`

* **Definizione Modelli**  
Partiamo con la creazione delle tabelle tramite le relative migrations. I comandi da eseguire sono:  
`php artisan make:migration create_books_table`    
La tabella (books) rappresenta l’entità Book. Tutte le migrations dovranno implementare sia il metodo up che il metodo down. I metodi up si occuperanno della definizione vera a propria della tabella, mentre i down solo della loro eliminazione:
```php
class CreateBooksTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('books', function (Blueprint $table) 
        {
            $table->increments('id');
            $table->string('title');
            $table->integer('author_id')->unsigned();
            $table->timestamps();
        });

        Schema::table('books', function (Blueprint $table) 
        {
            $table->foreign('author_id')
                ->references('id')->on('authors')
                ->onDelete('cascade');
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::drop('books');
    }
}
```  
Una volta definite le migration, lanciamo il comando:  
`php artisan migrate`  
e dovremmo ritrovare la tabella sul database.  
Si passa quindi alla definizione delle classi PHP che rappresentano i modelli. Da linea di comando lanciamo:  
`php artisan make:model Book`   

* **Esempio di model**
```php
class Book extends Model
{
    
    public $fillable = [ 'title', 'author_id' ];

    public static $rules = [
    	'title' => 'required|min:3|max:200',
    	'author_id' => 'required'
    ];

    public function author()
    {
    	return $this->belongsTo('Biblios\Author');
    }

    public function users()
    {
    	return $this->belongsToMany('Biblios\User')->withTimestamps();
    }
} 
```  
* **Importazione CSS nelle view di Blade (i css vanno in public/css)**

```php
{{ Html::style('css/prova.css') }}
```  
* **Anchor nelle view di Blade**

```php
{{ Html::link('form', 'Inserisci nuovo articolo')}}
```  

* **Esempio di view Blade con controlli**

```php
@extends('layouts.masterLayout')

@section('title', 'Mostra Risultati')
@section('content')
    <div id="stamparisultati">

        @foreach($articolo as $key => $value)
            <h3>{{ $value -> titolo }}</h3>
            <p>
                Testo Articolo = {{ $value -> testo }}<br/>
                Categoria =
                @if ($value -> categoria == 0)
                    Sport
                @elseif ($value -> categoria == 1)
                    Attualità
                @elseif ($value -> categoria == 2)
                    Politica
                @endif
            </p><br/>
        @endforeach

    </div>
    <br><br>
    {{ Html::link('form', 'Inserisci nuovo articolo')}}
@endsection
```