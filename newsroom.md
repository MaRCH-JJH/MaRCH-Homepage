---
layout: page
title: "뉴스룸"
subtitle: "MaRCH Lab이 매주 펴내는 RF 전력증폭기 주간 브리핑, Newsfeed입니다."
lang: "ko_KR"
---

{% assign issues = site.newsroom | sort: "date" | reverse %}
{% if issues.size > 0 %}
<div class="news-list" role="list">
  {% for issue in issues %}
  {% assign web_url = issue.web | relative_url %}
  <article class="news-card" role="listitem">
    <a href="{{ web_url }}" class="news-image-link" aria-label="{{ issue.title }} 웹으로 보기" target="_blank" rel="noopener">
      <img src="{% include image-url.html path=issue.thumbnail %}" alt="" class="news-image" loading="lazy" width="400" height="225">
    </a>
    <div class="news-content">
      <div class="news-meta">
        <time class="news-date" datetime="{{ issue.date | date_to_xmlschema }}">{{ issue.date | date: "%Y.%m.%d" }}</time>
        <span class="news-category">제{{ issue.issue }}호</span>
      </div>
      <h3 class="news-title"><a href="{{ web_url }}" target="_blank" rel="noopener">{{ issue.title }}</a></h3>
      {% if issue.summary %}<p class="news-excerpt">{{ issue.summary }}</p>{% endif %}
      <p class="newsroom-links">
        <a href="{{ web_url }}" class="news-read-more" target="_blank" rel="noopener">웹으로 보기 {% include icon.html name="arrow-right" size="small" %}</a>
        {% if issue.pdf %}<a href="{{ issue.pdf | relative_url }}" class="news-read-more" download>PDF 내려받기 {% include icon.html name="arrow-right" size="small" %}</a>{% endif %}
      </p>
    </div>
  </article>
  {% endfor %}
</div>
{% else %}
<div class="collection-empty-state">
  <p>아직 발행된 호가 없습니다.</p>
</div>
{% endif %}
