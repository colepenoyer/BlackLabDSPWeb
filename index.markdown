---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults


layout: default
---

<section class="fluke-hero" aria-labelledby="fluke-title">
  <div>
    <h1 id="fluke-title">Fluke</h1>
    <p>Fluke was my best friend growing up. He’s also the name behind the high-gain guitar amp sim I built in JUCE. This is where I share how I built it and what I learned by playing through it.</p>
  </div>
{% assign fluke_photo = site.static_files | where: "path", "/assets/fluke.jpg" | first %}
{% if fluke_photo %}
  <img class="fluke-photo"
       src="{{ fluke_photo.path | relative_url }}"
       alt="Fluke, my childhood black Lab">
{% endif %}
</section>


<div class="fluke-demos fluke-grid">
  <a href="{{ '/demos/' | relative_url }}">
    Demos <span aria-hidden="true">→</span>
  </a>
  <a href="{{ '/downloads/' | relative_url }}">
    Download Fluke <span aria-hidden="true">↓</span>
  </a>
</div>




<section class="fluke-features" aria-labelledby="fluke-features-title">
  <h2 id="fluke-features-title">How it works</h2>
  <div class="fluke-grid">
    <a href="{{ '/preamp/' | relative_url }}">Preamp Gain &amp; Clipping <span aria-hidden="true"></span></a>
    <a href="{{ '/cab-convolution/' | relative_url }}">Cab Convolution <span aria-hidden="true"></span></a>
    <a href="{{ '/vision/' | relative_url }}">Vision</a>
    <a href="{{ '/fuzzer/' | relative_url }}">Fuzzer</a>
    <a href="{{ '/phaser/' | relative_url }}">Phaser</a>
    <a href="{{ '/signal-flow/' | relative_url }}">Signal Flow</a>
  </div>
</section>





