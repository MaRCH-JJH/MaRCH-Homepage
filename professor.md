---
layout: default
title: "지도교수"
description: "MaRCH Lab 지도교수 전주영 교수 소개 - RF 회로 및 시스템, 전력증폭기 연구."
lang: "ko_KR"
---
{% assign prof = site.data.professor %}

<section class="exec-hero" aria-labelledby="prof-name">
  <div class="container exec-hero-inner">
    <div class="exec-hero-photo">
      <img src="{% include image-url.html path=prof.photo %}" alt="{{ prof.name }} 교수" width="800" height="1067">
    </div>
    <div class="exec-hero-text">
      <p class="exec-hero-role">지도교수 · {{ prof.role }}</p>
      <h1 id="prof-name" class="exec-hero-name">{{ prof.name }}</h1>
      <p class="exec-hero-affiliation">{{ prof.affiliation }}</p>
      {% if prof.headline and prof.headline != "" %}
      <p class="exec-hero-headline">{{ prof.headline }}</p>
      {% endif %}
      <dl class="exec-hero-contact">
        <div><dt>이메일</dt><dd><a href="mailto:{{ site.data.site.email }}">{{ site.data.site.email }}</a></dd></div>
        <div><dt>연구실</dt><dd>{{ prof.office }}</dd></div>
      </dl>
    </div>
  </div>
</section>

{% if prof.highlights.size > 0 %}
<section class="exec-facts" aria-label="핵심 이력">
  <div class="container">
    <ul class="exec-facts-list">
      {% for h in prof.highlights %}
      <li><span class="exec-facts-value">{{ h.value }}</span><span class="exec-facts-label">{{ h.label }}</span></li>
      {% endfor %}
    </ul>
  </div>
</section>
{% endif %}

{% if prof.message and prof.message != "" %}
<section class="exec-section" aria-labelledby="message-heading">
  <div class="container exec-grid">
    <h2 id="message-heading" class="exec-section-title">인사말</h2>
    <div class="exec-message">
      {{ prof.message | newline_to_br }}
      <p class="exec-message-sign">{{ prof.name }} 드림</p>
    </div>
  </div>
</section>
{% endif %}

<section class="exec-section" aria-labelledby="interest-heading">
  <div class="container exec-grid">
    <h2 id="interest-heading" class="exec-section-title">연구 관심분야</h2>
    <ul class="exec-interests">
      {% for interest in prof.interests %}
      <li>
        <span class="exec-interest-en">{{ interest.en }}</span>
        <span class="exec-interest-ko">{{ interest.ko }}</span>
      </li>
      {% endfor %}
    </ul>
  </div>
</section>

<section class="exec-section" id="career" aria-labelledby="career-heading">
  <div class="container exec-grid">
    <h2 id="career-heading" class="exec-section-title">경력</h2>
    <ol class="exec-timeline">
      {% for entry in prof.career %}
      {% assign parts = entry.text | split: " : " %}
      <li class="exec-timeline-item">
        {% if parts.size > 1 %}
        <span class="exec-timeline-when">{{ parts[0] }}</span>
        <div class="exec-timeline-body">
          <p class="exec-timeline-what">{{ parts[1] }}</p>
        {% else %}
        <span class="exec-timeline-when">학회 활동</span>
        <div class="exec-timeline-body">
          <p class="exec-timeline-what">{{ entry.text }}</p>
        {% endif %}
          {% if entry.sub_items.size > 0 %}
          <ul class="exec-timeline-sub">
            {% for sub in entry.sub_items %}<li>{{ sub }}</li>{% endfor %}
          </ul>
          {% endif %}
        </div>
      </li>
      {% endfor %}
    </ol>
  </div>
</section>

<section class="exec-section" id="education" aria-labelledby="edu-heading">
  <div class="container exec-grid">
    <h2 id="edu-heading" class="exec-section-title">학력</h2>
    <ol class="exec-timeline">
      {% for entry in prof.education %}
      {% assign year = entry | slice: 0, 4 %}
      {% assign rest = entry | remove_first: year | strip %}
      <li class="exec-timeline-item">
        <span class="exec-timeline-when">{{ year }}</span>
        <div class="exec-timeline-body"><p class="exec-timeline-what">{{ rest }}</p></div>
      </li>
      {% endfor %}
    </ol>
  </div>
</section>

<section class="exec-section" id="publications" aria-labelledby="pub-heading">
  <div class="container exec-grid">
    <h2 id="pub-heading" class="exec-section-title">주요 논문</h2>
    <ol class="exec-refs">
      {% for pub in prof.publications %}
      <li><p class="exec-ref-title">{{ pub.title }}</p><p class="exec-ref-meta">{{ pub.meta }}</p></li>
      {% endfor %}
    </ol>
  </div>
</section>

<section class="exec-section" id="patents" aria-labelledby="patent-heading">
  <div class="container exec-grid">
    <h2 id="patent-heading" class="exec-section-title">특허</h2>
    <ol class="exec-refs">
      {% for patent in prof.patents %}
      <li><p class="exec-ref-title">{{ patent.title }}</p><p class="exec-ref-meta">{{ patent.meta }}</p></li>
      {% endfor %}
    </ol>
  </div>
</section>

{% include join-band.html %}
