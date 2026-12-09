---
layout: default
title: My Skills
---

## Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

{% for group in site.data.skills %}
  <h3>{{ group.category }}</h3>
  <p>
  {% for skill in group.items %}
    <img src="https://img.shields.io/badge/{{ skill.name | uri_escape }}-{{ skill.color }}?style=for-the-badge&logo={{ skill.logo }}&logoColor={{ skill.logoColor | default: 'white' }}"
         alt="{{ skill.name }}">
  {% endfor %}
  </p>
{% endfor %}
