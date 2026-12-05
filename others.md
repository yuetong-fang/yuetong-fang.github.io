---
layout: default
title: Others
last_modified: 2026-10-02

---
<div class="page-title">
    <h1>Others</h1>
</div>



<section class="section">
    <h3 class="section-title">Links</h3>
{% assign links = site.data.links %}
{% if links.size > 0 %}
<div class="link-list">
    {% for link in links %}
    <div class="link-item">
        <a href="{{ link.url }}" target="_blank" class="link-name">{{ link.name }}</a>
        {% if link.description %}
        <span class="link-description">— {{ link.description }}</span>
        {% endif %}
    </div>
    {% endfor %}
</div>
{% else %}
<div class="no-links">No links available at the moment.</div>
{% endif %}
</section>


<section class="section">
    <h3 class="section-title">Outreach</h3>
    <p>
        I participated in the
        <a href="https://ile.in2p3.fr/" target="_blank" class="text-link">Projet de ILE</a>
        initiative in 2026, helping primary school pupils at École Marcel Callo discover geometry and gain an introduction to mathematical research through presentations and interactive discussions.
    </p>

    <p>
        In 2026, I participated in the
        <a href="https://www.bretagne-pays-de-la-loire.cnrs.fr/fr/cnrsinfo/la-science-taille-xx-elles-une-nouvelle-edition-de-lexposition-celebre-les-femmes" target="_blank" class="text-link">La Science taille XX elles</a>
        programme in Pays de la Loire, organised by the CNRS to promote women's contributions to science in France.
    </p>

    <p>
        In 2025, I volunteered with
        <a href="https://www.mathenjeans.fr/" target="_blank" class="text-link">MATh.en.JEANS</a>
        at
        <a href="https://mathenjeans.fr/content/Lycee-Joachim-Du-Bellay-Angers-2025-2026" target="_blank" class="text-link">Lycée Joachim Du Bellay</a>,
        supporting high school students in exploring mathematical research through collaborative projects.
    </p>
</section>

<p>
        
        <a href="https://arxiv.org/abs/2609.32028v1" target="_blank" class="text-link">What math means to me</a>
        by Larry Guth.
    </p>