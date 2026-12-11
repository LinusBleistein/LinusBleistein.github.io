---
layout: default
---
<h1 class="visually-hidden">Linus Bleistein</h1>

<div class="intro" markdown="1">
<img class="portrait" src="{{ '/assets/img/linus.webp' | relative_url }}" alt="Linus Bleistein" width="561" height="748">

<div markdown="1">

I am a lead research scientist at **Schneider Electric**, where I work on foundation models, AI safety, the theory of benchmarking and AI for the physical world.
{: .lead}

Prior to this, I was an AI Center postdoctoral fellow at EPFL and a postdoctoral researcher at Inria Montpellier, where I worked with [Julie Josse](https://juliejosse.com) and Aurélien Bellet. My PhD was supervised by [Agathe Guilloux](https://sites.google.com/view/agatheguilloux-personalwebsite/) (Inria Paris) and Anne-Sophie Jannot (Inria Paris, AP-HP).

A mathematician and a social scientist by training, I am interested in questions at the intersection of machine learning, statistics and the social sciences.

<p class="links"><a href="mailto:{{ site.email }}?cc={{ site.email_cc }}">Email</a> <a href="https://github.com/{{ site.github }}">GitHub</a> <a href="https://www.linkedin.com/in/{{ site.linkedin }}/">LinkedIn</a> <a href="https://x.com/{{ site.x }}">X</a></p>

</div>
</div>

I host informal **coffee chats** for students and young researchers from underprivileged backgrounds: do not hesitate to reach out.

I am increasingly concerned by the ecological burden of modern research and the international conference system. To push for a more sustainable system, I have been involved for many years in the NeurIPS in Paris initiative, and I am serving as a general chair for [NeurIPS Europe](https://neurips.cc) this year. See also my [travel policy]({{ '/travel/' | relative_url }}).

{% include featured.html %}

## News

{% include news.html limit=site.news_limit offset=0 %}

<details class="more" markdown="0"><summary>Older news</summary>
{% include news.html limit=200 offset=site.news_limit %}
</details>

## Latest from the blog

{% include posts.html limit=3 %}
