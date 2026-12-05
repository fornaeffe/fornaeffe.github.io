---
layout: page
title: "Le mie apps"
permalink: /apps/
---

Una lista di web apps, estensioni e altri progetti che potrebbero essere utili
e/o interessanti anche per qualcun altro.

{% for app in site.data.apps %}
## {{ app.title }}

[{{ app.url }}]({{ app.url }})

{{ app.description | markdownify }}

{% if app.image %}
[![Screenshot di {{ app.title }}]({{ app.image | relative_url }})]({{ app.url }})
{% endif %}
{% endfor %}
