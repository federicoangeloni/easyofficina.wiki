1. Dalla root del progetto, aprire il terminale e lanciare il comando:  
`composer require "laravelcollective/html":"^5.3.0"`  
2. Dentro config/app.php, sotto la voce providers, aggiungere:  
`Collective\Html\HtmlServiceProvider::class,`
3. Sempre nello stesso file, aggiungere i due aliases:
```
 'Form' => Collective\Html\FormFacade::class,  
 'Html' => Collective\Html\HtmlFacade::class,
```
4. Per dettagli sulle form vedere:  
[Guida](https://laravelcollective.com/docs/5.3/html)

5. Esempio di Form
```php
<!doctype html>
<html lang="it-IT">
<head>
    <meta charset="UTF-8">
    <title>
        I Form di Laravel
    </title>
</head>
<body>
    {{ Form::open(array('url'=>'dati-form')) }}

    {{ Form::label('titolo','Titolo', array( 'id'=>'label-title' )) }}
    {{ Form::text('titolo','Titolo articolo', array( 'id'=>'inp-title' )) }} <br />

    {{ Form::label('testo','Testo', array( 'id'=>'label-testo' )) }} <br />
    {{ Form::textarea('txtarea','Testo articolo', array( 'id'=>'txt-testo' )) }} <br />

    {{ Form::label( 'categoria', 'Categoria', array('id'=>'label-cat')) }}
    {{ Form::select( 'categoria', array( '0'=>'Sport','1'=>'Attualità', '2' => 'Politica') ) }}

    {{ Form::submit( 'Invia ') }}

    {{ Form::close() }}
</body>
</html>
```

