---
layout: default
title: about
permalink: /
description: Xiangyu Chen is a Ph.D. student at Nanyang Technological University researching robotic manipulation and embodied AI.

announcements:
  limit: 5
---

<link rel="stylesheet" href="{{ '/assets/css/homepage.css' | relative_url | bust_file_cache }}">

{% assign full_name = site.first_name | append: ' ' | append: site.last_name %}

<div class="research-home">
  <header class="home-hero">
    <div class="home-intro">
      <p class="home-affiliation"><a href="https://marsyang.site/">MARS Lab</a> <span aria-hidden="true">·</span> Nanyang Technological University</p>
      <h1>{{ full_name }}</h1>
      <p class="home-summary">I’m a Ph.D. student researching <strong>robotic manipulation</strong> and building embodied AI agents for life science labs.</p>
      <nav class="home-links" aria-label="Contact and profiles">
        <a class="home-email" href="mailto:{{ site.data.socials.email }}">Email</a>
        <a href="{{ site.data.socials.cv_pdf | relative_url }}">CV</a>
        <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}">Google Scholar</a>
        <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
      </nav>
    </div>
    <div class="home-portrait">
      {% include figure.liquid path="assets/img/prof_pic.jpg" alt=full_name width="640" height="800" sizes="(min-width: 741px) 210px, (min-width: 541px) 160px, 104px" loading="eager" cache_bust=true %}
    </div>
  </header>

  <section class="home-work" aria-labelledby="home-publications">
    <div class="home-section-heading">
      <h2 id="home-publications">Selected publications</h2>
      <a href="{{ '/publications/' | relative_url }}">All publications <span aria-hidden="true">↗</span></a>
    </div>
    {% include selected_papers.liquid %}
  </section>

  <div class="home-details">
    <section class="home-bio" aria-labelledby="home-about">
      <h2 id="home-about">About me</h2>
      <p>I am a <strong>Ph.D. student</strong> in the Multimodal AI Research Society (MARS) Lab, School of Mechanical and Aerospace Engineering, Nanyang Technological University (NTU), Singapore, advised by <a href="https://marsyang.site/">Prof. Jianfei Yang</a> (Stanford World's Top 2% Scientists). I also collaborate closely with <a href="https://sairlab.org/chenw/">Prof. Chen Wang</a> and <a href="https://zychaoqun.wixsite.com/chaoqun">Prof. Chaoqun Wang</a>.</p>
      <p>My research centers on <strong>robotic manipulation and dexterous manipulation</strong>. I am currently building <strong>embodied AI agents for life science</strong> that pair foundation models with robotic arms to automate Chem/Bio laboratory work. My goal is a robust, safe, and easy-to-use agent that takes over the repetitive bench tasks for biochemical researchers — much like Copilot assists programmers and ChatGPT assists writers.</p>
      <p>Before joining NTU, I earned my M.Eng. in Control Science and Engineering from <strong>Shandong University</strong> and my B.Eng. in Electrical Engineering and Automation from the <strong>University of Jinan</strong>, where I worked on practical applications of mobile robots.</p>
      <p>Outside of research, I am a keen <strong>basketball</strong> player and enjoy video games — especially Roguelikes and Pokémon — and, like many Ph.D. students, I have recently taken up photography.</p>
      <p>Feel free to <a href="mailto:{{ site.data.socials.email }}">email me</a> if our interests align — I am always happy to discuss research and potential collaborations.</p>
    </section>

    <section class="home-updates" aria-labelledby="home-news">
      <div class="home-section-heading">
        <h2 id="home-news">News</h2>
        <a href="{{ '/news/' | relative_url }}">All news <span aria-hidden="true">↗</span></a>
      </div>
      {% include news.liquid limit=true %}
      {% if site.data.socials.rss_icon %}
        <a class="home-feed" href="{{ site.feed.path | default: '/feed.xml' | relative_url }}">RSS feed</a>
      {% endif %}
    </section>

  </div>
</div>
