
PROMPTS

1.
haz un wireframe y un mockup con lo que pide el pdf, no me des codigo ni adicionales solo una imagen con el resultado que se espera de la pagina 

![Imagen generada por Gemini](assets/MockUp-WireFrame.jpeg)

Razon:
El objetivo era para poder dimensionar correctamente su maquetacion, gracias a esto pude realizar mas facilmente la primera version de maquetado de la pagina.

Tecnica aplicada: contexto, ya que use el pdf para darle informacion sobre lo que queria.

 esta parte en codigo html nada mas como lo pondrias?
HTML


2.
esta parte en codigo html nada mas como lo pondrias? 

<button type="submit">Suscribirme</button>

y el espacio a la izquierda como label?
HTML

<label for="email-hero">Correo electrónico</label>

como quedaria entonces ambos juntos de manera funcional

Para que funcionen juntos de forma accesible y válida en HTML5 (sin JavaScript), el <label> debe apuntar al id del <input type="email"> mediante el atributo for. Así, al hacer clic en la etiqueta o en el campo, el foco queda en el input y los lectores de pantalla asocian ambos elementos.
HTML

<form action="#faq" method="post">
  <label for="email-hero">Correo electrónico</label>
  <input
    id="email-hero"
    name="email"
    type="email"
    placeholder="tu@correo.com"
    required
  />
  <button type="submit">Suscribirme</button>
</form>

Detalles clave de este bloque

    for e id iguales (email-hero): vincula explícitamente la etiqueta con el campo de texto.

    type="email" y required: permiten que el navegador valide el formato de correo y el campo obligatorio de forma nativa sin usar JavaScript.

    Reutilización en el boletín (#faq): si colocas otro formulario igual más abajo, cámbiale el id y el for (por ejemplo, email-newsletter) para que no haya dos id duplicados en el mismo index.html.


Razon:
El objetivo en estos 3 prompt usados fue para entender como usar el form en la secciones de hero y faq, ya que inicialmente tuve la idea de usar form pero no sabia como se implementaria exactamente ya que tenia una idea mas extensa y compleja esto me ayudo a acortarme el tiempo (una de las cosas que hice despues fue por parte del label dejar el texto pero esconderlo por pragmatismo y yo entender mejorde que es dicha seccion)

Tecnica aplicada: rol, contexto, tarea, son los que considero ya que viene con contexto de la prueba, y su rol y tarea fue darme una idea completa del uso de form.


3.

 la propiedad hidden se puede usar en este caso que muestra la pregunta y luego la respuesta? o eso es js

El atributo hidden por sí solo no alterna entre mostrar y ocultar al hacer clic: si lo pones estático en el HTML, oculta el elemento y para quitarlo o cambiarlo dinámicamente normalmente necesitas JavaScript (lo cual está prohibido en esta prueba)
.   
Prueba Tecnica.pdf

Para lograr preguntas y respuestas interactivas en HTML + CSS puro, sin JavaScript y de forma accesible con teclado, tienes dos opciones nativas:

    <details> y <summary>: el navegador maneja solo la apertura y el cierre al hacer clic o pulsar Enter/Espacio, sin JS. <summary> lleva la pregunta y el contenido siguiente dentro de <details> es la respuesta.

    Patrón con <input type="checkbox"> (o radio) + <label>: el <label> actúa como disparador de la pregunta y, mediante CSS (:checked + selector de hermano como ~ o +), muestras u ocultas la respuesta.

¿Cuál conviene defender en la prueba?

En una defensa técnica, <details> y <summary> suelen ser muy sólidas porque son semánticas, accesibles por teclado de fábrica y no dependen de trucos con checkboxes, aunque luego estilices el marcador (::marker) y la apariencia en tu CSS
. Si optas por un checkbox oculto, ten en cuenta que el <label> debe quedar bien asociado y visiblemente enfocable (:focus-visible) para cumplir con accesibilidad y navegación por teclado
.   
Prueba Tecnica.pdf

¿Qué comportamiento visual esperas para esas preguntas en tu maqueta: que abran una por una o que puedan abrirse varias a la vez?

Razon: 
el objetivo en este caso fue sobre la parte de preguntas, ya que tenia dudas sobre que podia hacer en dicha seccion, la primera fue el uso de hidden mas no sabia si era algo de js o de no serlo si era factible, en este caso me fue de demaciada ayuda ya que al conocer el uso de <details> y <summary>, eso hizo que pudiera hacer el cuestionario de manera sencilla y despues me ayudo demaciado a modificar el nav para que pueda tener un menu hamburguesa sin el uso de JS.


RESUMEN

la verdad a este punto ando algo perdido con que hace referencia esta parte de tecnica aplicada pero una vez mas el uso mayoritario en la AI fue pura informativa sobre que alternativas puedo usar, la AI me dio la respuesta en los casos 2 y 3 de cosas mas practicas y rapidas a ideas que tenia principalmente ahorrandome en caso de no tenerla tener que leer 27 documentos hasta que uno me diga lo mismo y sobre el caso 1 porque al ser yo alguien mas visual me ayudo a entender mejor el maquetado y dar una solucion concreta.

Por ultimo complementando lo ya mencionado en README, no concidero que le delege a la AI el CSS ya que tome mis propias decisiones y aclaraciones al final, agregando y quitando cosas que no me gustaban o que la AI hizo mal ya que procure verificar que todo este correcto lo mejor posible (un ejemplo es con el carrusel que se mostraba carrusel en todo momento, que aunque no terminaba de verse mal preferia que fuera un bloque grid en pantallas menores y volviera a ser carrusel en mayores).
