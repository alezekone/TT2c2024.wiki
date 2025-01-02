# Problema con despliegue en GitHub Pages

## Contexto

Los libros que se muestran se levantan de un json, el cual contiene la info general para cada libro y el nombre del archivo de imagen correspondiente. 
1.- El json se encuentra en /assets/books y se llama "book.json".
2.- Los archivos de imagen se encuentran en /assets/books/img y tienen la forma "img8.jpg", por ejemplo.
Estas imagenes se levantan desde el script "script_index.js".

## Problema

En la función "showBooks()" tuve que hacer el fetch de dos modos distintos:

1.- En el código que corre localmente en mi máquina --> `fetch('assets/books/books.json')`
2.- El el código que subí al repo para que GitHub Pages lo publique --> `fetch('TT2c2024/assets/books/books.json')`

De otro modo, no mostraba la imagen.

## Solución

Para solucionar esto debe leerse lo siguiente, es este orden:
1.- https://stackoverflow.com/a/19173888
2.- Lo anterior viene de una discusión más extensa en https://github.com/jekyll/jekyll/issues/332#issuecomment-18952908
3.- [Acá](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll#adding-a-theme) parece indicar -superficialmente- como usar _config.yml en GitHub pages.
4.- Hay varios links interesantes que hablan de cómo usar _config.yml para GitHub pages:
-- https://docs.github.com/es/pages/quickstart
-- https://curiosidadesespaciales.ar/2020/09/20/Tutorial-blog-1/
-- https://curiosidadesespaciales.ar/2020/09/21/Tutorial-blog-2/ (este no tiene nada que ver, pero explica como publicarlo en Argentina, lo cual está muy, pero muy bueno).
-- https://docs.github.com/es/pages/setting-up-a-github-pages-site-with-jekyll/setting-a-markdown-processor-for-your-github-pages-site-using-jekyll

A partir de lo anterior, el procedimiento sería el siguiente:

1. Crear un archvio _config.yml en el raíz del proyecto.



