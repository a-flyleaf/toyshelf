---
layout: 1
title: art feed
css: "#art{display:none;}
	/*if sorted by year // h2,#gallery{text-align:center;} h2{font-size:1.75em; border:0;}*/
	#g2{text-align:center; line-height:initial;}
	#g2 a{display:inline-block; margin:2.5px 5px;}
	#g2 a:hover,#g2 a:active,#g2 a:focus{opacity:.75;}
	#g2 img{display:block; border-radius:2.5px;}
"
---
All the art on this site, ordered chronologically.
<!--200x200 JPG90%-->

{%capture years%}{%-for art in site.art-%}{{art.date|date:"%Y"}}{%unless forloop.last%},{%endunless%}{%-endfor-%}{%endcapture%}<!--unique years only-->{%assign art-years=years|split:","|uniq%}

<!--update: figured this out and then decided I Don't Like It. makes it feel like some years Should have more, when it's really more a byproduct of whichever characters I uplaod & when I drew them most :V BUT I am keeping the code here for future reference.
[%-for a-year in art-years-%]<h2 id="[[a-year]]">[[a-year]]</h2>
<div id="gallery">[%-for art in site.art%][%capture year%][[art.date|date:"%Y"]][%endcapture%][%if a-year==year%]<a href="[%include url.html%][[art.url]]"><img src="[%include url.html%]/assets/img/art/[[art.date|date:"%F"]]-tn.jpg" alt="[[art.title]]"/></a>[%endif%][%-endfor-%]</div>[%-endfor-%]

<!--
	- wow I forgot the `%-``-%` was an option <https://stackoverflow.com/questions/55908817/shopify-remove-whitespace-foorloop>
	- multiple `#gallery`s is ugly but I did not. account for multiple galleries in the CSS. we'll fix that another time :I
-->

<div id="gallery">{%-for art in site.art-%}
	<a href="{%include url.html%}{{art.url}}"><img src="{%include url.html%}/assets/img/art/{{art.date|date:"%F"}}-tn.jpg" alt="{{art.title}}"/></a>
{%-endfor-%}</div>

## 2026 onward
This year I made [a devoted art site](https://a-flyleaf.github.io/art-2026), and stopped posting elsewhere. Since I don't want to reupload everything again, here are direct links to the gallery pages. (All open in new tabs.)

<div id="g2">{%-for a in site.data.art-newer-%}
	{%capture year%}{{a.date|date:"%Y"}}{%endcapture%}<!--`capture` has to be on the same line or whitespace gets messed up--><a href="https://a-flyleaf.github.io/art-{{year}}/{{a.slug}}" target="_blank"><img src="https://a-flyleaf.github.io/art-{{year}}/assets/art/{{a.slug}}_100.png" alt="{{a.title}}"></a>
{%-endfor-%}</div>