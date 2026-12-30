---
layout: default
title: "연구실 소개"
description: "RF/Microwave 회로 설계와 RF Power Amplifier를 중심으로 연구하는 MaRCH Lab을 소개합니다."
lang: "ko_KR"
---

<header class="page-header">
  <div class="container">
    <h1 class="page-title">연구실 소개</h1>
    <p class="page-subtitle">{{ site.data.about.hero.subtitle }}</p>
  </div>
</header>

<section class="inner-section">
  <div class="container">
    <div class="about-intro">
      <div class="about-visual">
        <img src="{% include image-url.html path=site.data.about.intro.image %}" alt="MaRCH Lab 구성원 단체 사진" class="about-visual-image" loading="lazy" width="800" height="600">
      </div>
      <div class="about-intro-text">
        <h2>{{ site.data.about.intro.heading }}</h2>
        <p>{{ site.data.about.intro.paragraph_1 | replace: "\n", " " }}</p>
        <p>{{ site.data.about.intro.paragraph_2 | replace: "\n", " " }}</p>
        <a href="{{ site.baseurl }}/research/" class="home-more">연구 분야 자세히 보기 {% include icon.html name="arrow-right" size="small" %}</a>
      </div>
    </div>
  </div>
</section>

<section class="inner-section inner-section--rule" aria-labelledby="vision-heading">
  <div class="container">
    <h2 id="vision-heading" class="inner-heading">연구 방향</h2>
    <ol class="about-vision">
      {% for item in site.data.about.vision %}
      <li class="about-vision-item">
        <span class="about-vision-num" aria-hidden="true">{{ forloop.index | prepend: "0" }}</span>
        <h3 class="about-vision-title">{{ item.title }}</h3>
        <p class="about-vision-text">{{ item.description }}</p>
      </li>
      {% endfor %}
    </ol>
  </div>
</section>

<section class="inner-section inner-section--rule" aria-labelledby="workflow-heading">
  <div class="container">
    <h2 id="workflow-heading" class="inner-heading">연구는 이렇게 진행됩니다</h2>
    <ol class="about-flow">
      {% for step in site.data.about.workflow %}
      <li class="about-flow-step">
        <span class="about-flow-num" aria-hidden="true">{{ forloop.index }}</span>
        <h3 class="about-flow-title">{{ step.title }}</h3>
        <p class="about-flow-text">{{ step.description }}</p>
      </li>
      {% endfor %}
    </ol>
  </div>
</section>

{% include join-band.html %}
