## EjercicioIntentPMDM

- Partiendo del proyecto Intent, creo una rama nueva llamada *reenviodeinformacion . En ella se modifican las clases MainActivityFragment* y *SecondActivity*. También se cambian los layouts *fragment_main.xml* y *fragment_second.xml*, añadiendo un TextView en el primero y un Button y EditText al segundo con los que se realizará el intercambio de información.

- En la clase MainActivityFragment, creo la variable para el TextView que recibirá el mensaje escrito en el EditText de SecondActivity. Modifico la condición para el diseño portrait usando el método startActivityForResult() que llama a SecondActivity esperando una respuesta. Sobreescribo el método onActivityResult() que emplea los datos obtenidos de SecondActivity. 

- En la clase SecondActivity, creo las variables para el Button y el EditText nuevos y defino el método setOnClickListener() del botón, que enviará de vuelta a MainActivityFragment el mensaje escrito en el EditText. Dentro de este método, creo un nuevo intent que recoge el mensaje. Este es retornado a través del método setResult(). Por último, finalizo la actividad con el método finish().

 
