---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
description: "Portfolio of Rajashekhar Reddy, PhD student at Harvard University advised by Minlan Yu. Research at the intersection of power and LLM inference."
keywords: "Harvard, Minlan Yu, LLM Inference, Power, Energy, AI Infrastructure, Microsoft Research, Systems for ML, ML for Systems, IIT Dharwad, FPGA, RAN"

---

Hi! I’m **Rajashekhar**, a PhD student at [Harvard University](https://seas.harvard.edu/), where I am advised by [Prof. Minlan Yu](https://minlanyu.seas.harvard.edu/). My research sits at the intersection of **power and LLM inference**.  

Before starting my PhD, I was a Pre-Doctoral Research Fellow with the [AI Infrastructure group](https://www.microsoft.com/en-us/research/project/ai-infrastructure/) at [Microsoft Research India](https://www.microsoft.com/en-us/research/lab/microsoft-research-india/), where I was fortunate to collaborate with [Debopam Bhattacherjee](https://bdebopam.github.io/), [Rohan Gandhi](https://rohangandhigen.github.io/), and [Anjaly Prayil](https://www.microsoft.com/en-us/research/people/aparayil/) on **systems for machine learning and machine learning for systems**.  

Earlier, I was a member of the [Future Generation Lab](https://futuregnetworks.iitdh.ac.in/home) at [IIT Dharwad](https://www.iitdh.ac.in/), where I worked under the supervision of [Koteswararao Kondepu](https://scholar.google.com/citations?user=X-yZFQkAAAAJ&hl=en). My work focused on problems at the intersection of **networks and systems**, including resource optimization for radio access networks (RAN), energy analysis across RAN generations, and UAV-based communication systems.  

I was also selected as a [Globalink Research Intern](https://www.mitacs.ca/our-programs/globalink-research-internship-students/) through [MITACS](https://www.mitacs.ca/), which gave me the opportunity to conduct research at [Lakehead University](https://www.lakeheadu.ca/), Barrie, Canada, with [Shafiqul Hai](https://lakehead.engineering/people/dr-shafiqul-hai/). There, I worked on the intersection of **FPGA and machine learning**, implementing CNNs on FPGA to achieve ultra-reliable, low-latency, and energy-efficient inference.  

I earned my **B.Tech. in Computer Science and Engineering** from IIT Dharwad in 2024. Outside of research, I enjoy playing badminton and maintaining a regular fitness routine.  

You can find my CV [here](https://rrtella.github.io/files/Rajashekhar_CV.pdf).

---

## Recent News

{% assign sorted_news = site.news | sort: 'date' | reverse %}
<ul class="news-list news-list--homepage">
{% for item in sorted_news limit:5 %}
  {% include news-item.html date=item.date title=item.title description=item.description link=item.link icon=item.icon show_description=false %}
{% endfor %}
</ul>

<a href="/news/" class="news-view-all">View all news &rarr;</a>

