---
permalink: /
layout: home
title: "Sifan Tao"
excerpt: "Ph.D. student in Statistics at UW-Madison"
body_class: "academic-home-page"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="home-hero" aria-labelledby="hero-title">
  <div class="home-shell home-hero__grid">
    <div class="home-hero__copy">
      <p class="home-kicker"><span>Statistics</span><span>Computer experiments</span><span>Uncertainty quantification</span></p>
      <h1 id="hero-title">Sifan Tao</h1>
      <p class="home-hero__role">Ph.D. student in Statistics at the University of Wisconsin-Madison</p>
      <p class="home-hero__intro">I develop statistical designs and methods for reliable computer experiments, with a focus on Latin hypercube designs, failure-aware experimentation, and multi-model data fusion.</p>
      <p class="home-hero__advisor">Advised by <a href="https://mendota.cdis.wisc.edu/index.html">Professor Peter Chien</a>.</p>
      <div class="home-actions" aria-label="Primary links">
        <a class="home-button home-button--primary" href="/files/cv_tao.pdf">Read my CV <span aria-hidden="true">&#8599;</span></a>
        <a class="home-button home-button--secondary" href="mailto:sifan.tao@wisc.edu">Email me</a>
      </div>
      <dl class="home-hero__facts">
        <div>
          <dt>Based in</dt>
          <dd>Madison, Wisconsin</dd>
        </div>
      </dl>
    </div>

    <figure class="home-portrait">
      <div class="home-portrait__frame">
        <img src="/images/profile.png" alt="Sifan Tao overlooking a winter cityscape" width="3024" height="4032" fetchpriority="high">
      </div>
    </figure>
  </div>
</section>

<section class="home-section home-section--research" id="research" aria-labelledby="research-title">
  <div class="home-shell">
    <div class="home-section__heading">
      <p class="home-section__number">01</p>
      <div>
        <p class="home-eyebrow">Research</p>
        <h2 id="research-title">Designing better experiments for complex computational systems</h2>
      </div>
      <p class="home-section__lead">My work sits at the intersection of experimental design, statistical computation, and uncertainty quantification.</p>
    </div>

    <div class="research-carousel" data-research-carousel>
      <div class="research-carousel__stage">
        <div class="research-carousel__viewport" data-carousel-viewport tabindex="0" aria-label="Research areas carousel">
          <div class="research-grid" data-carousel-track>
            <article class="research-card">
              <h3>Robust experimental design</h3>
              <p>Constructing space-filling designs that remain informative when portions of the input space produce failed or unusable runs.</p>
            </article>
            <article class="research-card">
              <h3>Multi-model data fusion</h3>
              <p>Coordinating overlapping sliced Latin hypercube designs so information from multiple computer models can be combined efficiently.</p>
            </article>
            <article class="research-card">
              <h3>Grouped-variable designs</h3>
              <p>Developing Latin hypercube designs that exploit grouped-variable structure for efficient sampling and variance reduction.</p>
            </article>
          </div>
        </div>

        <button class="research-carousel__button research-carousel__button--previous" type="button" data-carousel-prev aria-label="Show previous research areas">
          <span aria-hidden="true">&#8592;</span>
        </button>
        <button class="research-carousel__button research-carousel__button--next" type="button" data-carousel-next aria-label="Show next research areas">
          <span aria-hidden="true">&#8594;</span>
        </button>
      </div>

      <div class="research-carousel__controls">
        <p class="visually-hidden" data-carousel-status aria-live="polite"></p>
        <div class="research-carousel__pagination" data-carousel-pagination aria-label="Choose carousel position"></div>
      </div>
    </div>
  </div>
</section>

<section class="home-section home-section--publications" id="publications" aria-labelledby="publications-title">
  <div class="home-shell">
    <div class="home-section__heading home-section__heading--compact">
      <p class="home-section__number">02</p>
      <div>
        <p class="home-eyebrow">Selected work</p>
        <h2 id="publications-title">Publications and manuscripts</h2>
      </div>
    </div>

    <div class="publication-list">
      {% assign statuses = "Published|To appear|Submitted" | split: "|" %}
      {% for status in statuses %}
        {% assign papers = site.data.publications | where: "status", status | sort: "sort_date" | reverse %}
        {% for paper in papers %}
          <article class="publication-item">
            <div class="publication-item__body">
              <h3>{% if paper.article_url %}<a href="{{ paper.article_url }}">{{ paper.title | escape }}</a>{% else %}{{ paper.title | escape }}{% endif %}</h3>
              <p>{{ paper.authors }}</p>
              {% if paper.venue %}
              <p class="publication-venue"><cite>{% if paper.venue_url %}<a href="{{ paper.venue_url }}">{{ paper.venue | escape }}</a>{% else %}{{ paper.venue | escape }}{% endif %}</cite>{% if paper.volume %}, {{ paper.volume }}{% if paper.issue %}({{ paper.issue }}){% endif %}{% endif %}{% if paper.pages %}, {{ paper.pages }}{% endif %}.</p>
              {% endif %}
              {% if paper.note %}<p class="publication-note">{{ paper.note | escape }}</p>{% endif %}
            </div>
            <div class="publication-item__meta">
              <span class="publication-status publication-status--{{ status | slugify }}">{{ status }}</span>
            </div>
          </article>
        {% endfor %}
      {% endfor %}
    </div>

  </div>
</section>

<script src="{{ '/assets/js/research-carousel.js' | relative_url }}" defer></script>

<section class="home-section home-section--background" id="background" aria-labelledby="background-title">
  <div class="home-shell">
    <div class="home-section__heading home-section__heading--compact">
      <p class="home-section__number">03</p>
      <div>
        <p class="home-eyebrow">Background</p>
        <h2 id="background-title">Education and recent experience</h2>
      </div>
    </div>

    <div class="background-grid">
      <div class="timeline-block">
        <h3>Education</h3>
        <ol class="home-timeline">
          <li>
            <p class="home-timeline__date">2023 to present</p>
            <h4>Ph.D. in Statistics</h4>
            <p>University of Wisconsin-Madison</p>
          </li>
          <li>
            <p class="home-timeline__date">2019 to 2023</p>
            <h4>B.S. in Statistics</h4>
            <p>University of Virginia</p>
          </li>
          <li>
            <p class="home-timeline__date">Fall 2020</p>
            <h4>UVA at Fudan: Go Local</h4>
            <p>School of Data Science, Fudan University</p>
          </li>
        </ol>
      </div>

      <div class="timeline-block">
        <h3>Recent experience</h3>
        <ol class="home-timeline">
          <li>
            <p class="home-timeline__date">Summer 2026</p>
            <h4>Data Science Ph.D. Intern</h4>
            <p>Capital One, Upmarket Acquisition Behavioral</p>
          </li>
        </ol>
      </div>
    </div>
  </div>
</section>

<section class="home-contact" id="contact" aria-labelledby="contact-title">
  <div class="home-shell home-contact__grid">
    <div>
      <p class="home-eyebrow">Contact</p>
      <h2 id="contact-title">Let’s talk about research.</h2>
    </div>
    <div class="home-contact__body">
      <p>I welcome conversations about experimental design, computer experiments, and uncertainty quantification.</p>
      <a class="home-contact__email" href="mailto:sifan.tao@wisc.edu">sifan.tao@wisc.edu <span aria-hidden="true">&#8599;</span></a>
      <div class="home-contact__links">
        <a href="https://github.com/tao-sfan">GitHub</a>
        <a href="https://twitter.com/sfan_tao">X / Twitter</a>
      </div>
    </div>
  </div>
</section>
