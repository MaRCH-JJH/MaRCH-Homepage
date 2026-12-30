---
layout: page
title: "멤버"
subtitle: "MaRCH Lab의 연구원들을 소개합니다."
lang: "ko_KR"
body_class: "members-page"
---

<div class="members-tabs" role="tablist" aria-label="멤버 카테고리">
  <button class="tab-btn active" data-category="all" role="tab" aria-selected="true" aria-controls="panel-all">전체</button>
  {% assign tab_count = site.data.members.items | where: "category", "professor" | size %}
  {% if tab_count > 0 %}
  <button class="tab-btn" data-category="professor" role="tab" aria-selected="false" aria-controls="panel-professor">교수</button>
  {% endif %}
  {% assign tab_count = site.data.members.items | where: "category", "postdoc" | size %}
  {% if tab_count > 0 %}
  <button class="tab-btn" data-category="postdoc" role="tab" aria-selected="false" aria-controls="panel-postdoc">박사후연구원</button>
  {% endif %}
  {% assign tab_count = site.data.members.items | where: "category", "phd" | size %}
  {% if tab_count > 0 %}
  <button class="tab-btn" data-category="phd" role="tab" aria-selected="false" aria-controls="panel-phd">박사과정</button>
  {% endif %}
  {% assign tab_count = site.data.members.items | where: "category", "master" | size %}
  {% if tab_count > 0 %}
  <button class="tab-btn" data-category="master" role="tab" aria-selected="false" aria-controls="panel-master">석사과정</button>
  {% endif %}
  {% assign tab_count = site.data.members.items | where: "category", "undergrad" | size %}
  {% if tab_count > 0 %}
  <button class="tab-btn" data-category="undergrad" role="tab" aria-selected="false" aria-controls="panel-undergrad">학부연구생</button>
  {% endif %}
  {% assign tab_count = site.data.members.items | where: "category", "alumni" | size %}
  {% if tab_count > 0 %}
  <button class="tab-btn" data-category="alumni" role="tab" aria-selected="false" aria-controls="panel-alumni">졸업생</button>
  {% endif %}
</div>

<div class="members-grid" role="list" aria-label="멤버 목록">
  {% assign sorted_members = site.data.members.items | sort: "order" %}
  {% for member in sorted_members %}
  {% include member-card.html member=member %}
  {% endfor %}
</div>