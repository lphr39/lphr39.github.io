---
title: "Variantes de diseño"
permalink: /variants/
author_profile: false
sitemap: false
---

{% include base_path %}

<!-- Temporary page to compare designs. Remove together with _variants/ once a design is chosen. -->

Página temporal para comparar diseños. Todas las variantes tienen el mismo contenido y la misma plantilla; cambian los colores y la tipografía. En cada una puedes navegar por todas las páginas y probar el modo oscuro con el icono del sol, arriba a la derecha.

<div class="refs">
<article class="ref"><div class="ref__year">0</div><div class="ref__main">
<p class="ref__title"><a href="{{ base_path }}/">Actual (default)</a></p>
<p class="ref__venue">Turquesa y gris, títulos sin serifa. Es la que está publicada ahora.</p>
</div></article>
{% assign variants = "1-burdeos-clasico|Burdeos clásico|El rojo oscuro de tu web de Google Sites, con títulos en letra serif. Lo más parecido a tu web actual.;2-burdeos|Burdeos|El mismo rojo, con títulos sin serifa. Más moderno.;3-air|Air|Azul sobre fondo gris claro, con el pie de página en color.;4-mint|Mint|Verde menta, fondo claro.;5-sunrise|Sunrise|Naranja cálido.;6-dirt|Dirt|Tonos tierra, con títulos en letra serif.;7-contrast|Contrast|Alto contraste, blanco y negro con acentos fuertes." | split: ";" %}
{% for v in variants %}{% assign f = v | split: "|" %}
<article class="ref"><div class="ref__year">{{ forloop.index }}</div><div class="ref__main">
<p class="ref__title"><a href="{{ base_path }}/variants/{{ f[0] }}/">{{ f[1] }}</a></p>
<p class="ref__venue">{{ f[2] }}</p>
<p class="ref__links"><a class="ref__btn" href="{{ base_path }}/variants/{{ f[0] }}/">Home</a><a class="ref__btn" href="{{ base_path }}/variants/{{ f[0] }}/research/">Research</a><a class="ref__btn" href="{{ base_path }}/variants/{{ f[0] }}/teaching/">Teaching</a><a class="ref__btn" href="{{ base_path }}/variants/{{ f[0] }}/in-the-media/">In the media</a></p>
</div></article>
{% endfor %}
</div>
