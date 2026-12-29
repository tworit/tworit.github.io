---
layout: default
title: Tworit Dash | TU Delft
---
<div class="profile">
  <img src="{{ '/assets/images/tworit-dash.jpg' | relative_url }}" alt="Tworit Dash">
  <div>
    <h1>Tworit Dash</h1>
    <p>Postdoctoral researcher at TU Delft</p>
    <p>I study what we can learn from a measurement and how accurately we can estimate it. Most of my work has been on weather radar. I also work on spectral estimation and antenna measurements.</p>
    <div class="socials" aria-label="Profile links"><a href="{{ '/Tworit_Kumar_Dash_Resume.pdf' | relative_url }}">CV</a><a href="https://scholar.google.com/citations?hl=en&amp;user=XDojC18AAAAJ">Google Scholar</a><a href="https://orcid.org/0000-0003-3127-8841">ORCID</a><a href="https://research.tudelft.nl/en/persons/tk-dash/">TU Delft</a><a href="https://github.com/tworitdash">GitHub</a></div>
    <a href="mailto:T.K.Dash@tudelft.nl">T.K.Dash@tudelft.nl</a>
  </div>
</div>
<section class="news">
  <h2>News and notes</h2>
  <article><time datetime="2026-12-29">29 Dec 2026</time><div><a href="{{ '/archive/meeting-roger-penrose/' | relative_url }}"><img src="{{ '/assets/archive/penrose-oxford.jpg' | relative_url }}" alt="Sir Roger Penrose and me in Oxford">How I met Sir Roger Penrose</a><p>I went to Oxford hoping to photograph a pavement. I came back with a photograph of the two of us.</p></div></article>
  <article><time datetime="2026-12-27">27 Dec 2026</time><div>Our <a href="{{ '/publications/' | relative_url }}#polarimetric-whittle">preprint on estimating polarimetric and Doppler moments</a> is on arXiv.</div></article>
  <article><time datetime="2026-12-15">15 Dec 2026</time><div>New preprint on <a href="{{ '/publications/' | relative_url }}#bias-aware-crb">how bias affects uncertainty bounds in Doppler weather radar</a>.</div></article>
  <article><time datetime="2026-12">Dec 2026</time><div>Our paper on <a href="{{ '/publications/' | relative_url }}#joint-retrieval">retrieving wind, fall velocity and drop diameter</a> appeared in <i>IEEE Access</i>.</div></article>
</section>
<script>
const section = location.hash.slice(1);
if (['about','research','publications','software','supervision','archive','contact'].includes(section)) {
  location.replace("{{ '/' | relative_url }}" + section + '/');
}
</script>
