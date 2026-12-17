---
title: "Variantes de diseño"
permalink: /variants/
author_profile: false
sitemap: false
---

{% include base_path %}

<!-- Temporary page to compare designs. Remove together with _variants/ once a design is chosen. -->

<div class="intro-note" markdown="1">
Página temporal para comparar diseños. Todas las variantes tienen el mismo contenido y el mismo formato (barra superior de color, fondo gris claro y tarjetas blancas). Cambian el color de la barra y de los acentos, y la letra de los títulos. En cada una puedes navegar por todas las páginas y probar el modo oscuro con el icono del sol, arriba a la derecha.
</div>

{% assign variants = "|1 · Burdeos (la web principal)|Barra burdeos y acentos en el rojo de tu web de Google Sites. Títulos sin serifa.;2-burdeos-serif|2 · Burdeos con títulos serif|La misma, con títulos en letra serif, como tu web actual.;3-antracita|3 · Barra antracita|Barra gris muy oscuro, como la web de referencia, con acentos burdeos.;4-azul-marino|4 · Azul marino|Barra azul marino y acentos azules." | split: ";" %}
<div class="refs">
{%- for v in variants %}{% assign f = v | split: "|" %}{% if f[0] != "" %}{% capture root %}{{ base_path }}/variants/{{ f[0] }}{% endcapture %}{% else %}{% assign root = base_path %}{% endif %}
<article class="ref">
<p class="ref__title"><a href="{{ root }}/">{{ f[1] }}</a></p>
<p class="ref__meta">{{ f[2] }}</p>
<p class="ref__links"><a class="ref__btn" href="{{ root }}/">Home</a><a class="ref__btn ref__btn--secondary" href="{{ root }}/publications/">Publications</a><a class="ref__btn ref__btn--secondary" href="{{ root }}/working-papers/">Working Papers</a><a class="ref__btn ref__btn--secondary" href="{{ root }}/teaching/">Teaching</a><a class="ref__btn ref__btn--secondary" href="{{ root }}/in-the-media/">In the media</a></p>
</article>
{%- endfor %}
</div>
