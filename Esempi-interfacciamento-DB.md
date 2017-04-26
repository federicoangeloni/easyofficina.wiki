* **Salvare tutti gli elementi (es.di una form) su DB**  
```php
public function store(Request $request)
    {
        Articolo::create($request->all());
    }
```  
* **Ottenere tutti gli elementi da DB**
```php
public function show(Request $request){
        $articolo = Articolo::all();
        $titoli = DB::table('articoli') -> where('titolo','articolo3')->value('testo');
        return view('mostraArticolo',['articolo' => $titoli]);
    }
```