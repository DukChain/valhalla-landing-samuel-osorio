VALHALLA
Samuel Osorio Taborda
Clan: Nakamoto
Cohorte 8 plus

***
ENLACES

Repo: https://github.com/DukChain/valhalla-landing-samuel-osorio
site: https://dukchain.github.io/valhalla-landing-samuel-osorio/

USO HERRAMIENTAS
Iconos: heroicons
Imagenes: unplash (about-valhalla fue generada con AI)

***
IMG

375px
![Imagen generada por Gemini](assets/tamanio-360-1.png)
![Imagen generada por Gemini](assets/tamanio-360-2.png)
![Imagen generada por Gemini](assets/tamanio-360-3.png)

1440px
![Imagen generada por Gemini](assets/tamanio-1440-1.png)
![Imagen generada por Gemini](assets/tamanio-1440-2.png)

***
Decisiones

1. Aunque en su gran mayoria se usa HTML semantico en secciones menores se usa div para no caer en bucle entre section y article, ayudando a difenciar en parte las secciones menores,hice uso de span para las pequeñas secciones de texto por pura comodidad y que las mismas no terminen repitiendo estilos y use hgroup porque hay secciones de texto (ejemplo el hero) que su texto conforma 2 partes y me parece que hgroup es una excelente alternativa.

2. tanto para .hero como #faq use form type email, personalmente es mas sencillo de manera visual (aunque soy pesimo como diseñador)

3. bajo las reglas que yo considero donde usare grid sera mayormente en secciones de contenedores, ejemplo la separacion de las preguntas frecuentes y su lateral de como ayudarte, mas su contenido sera con flexbox ya que el mismo no se ve afectado en su mayoria a la hora de responsive (tambien otro ejemplo seria sobre nosotros con toda la parte de texto con la imagen)

***

PLUS A

Tailwind v3 

Razon me parece mucho mas comodo, ya que aunque boostrap trae mucho predefinido me parece que tailwind aun siendo una version anterior (v3)
es muy practico y eficiente a la hora de editar a gusto.



***
Declaracion de uso de AI
Si.

La AI se uso en 2 partes.

La primera fue la seccion estructural, en ella se hizo uso de GEMINI.

se pidio un mockup y wireframe para tener una imagen completa de la estructura que me ayudo a resolver mis dudas y hacer el maquetado por mi cuenta.

adicional me ayudo con la imagen de about-valhalla, el como hacer para que funcione el form y me mostro una alternativa a la sección de preguntas usando details y summary.


La segunda, fue el css, en ella se hizo uso de Claude, esta parte la hizo la AI porque como mencione anteriormente soy muy malo en diseño, entiendo completamente el css y las pocas cosas que hizo especiales las termine de comprender en el tiempo restante, no quiere decir que no sepa, se hacer css unicamente para una prueba de tiempo me tomaria 8 horas solo para que cada cosa quede como quiero.

De igual manera no fue algo de que delege completamente, le pedi especificamente que usar y como hacerlo, siendo como "limitacion" no hacer modificacion en mi HTML unicamente adicionar los css.


***
PROMPTS

GEMINI
https://share.gemini.google/D7hj9V6vyZYi

CLAUDE

https://claude.ai/share/a5f85291-c5a7-4b25-b3d2-149e0b6be142
