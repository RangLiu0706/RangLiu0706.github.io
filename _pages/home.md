---
layout: default
title: "Home"
permalink: /
sidebar: true
description: "Rang Liu is a Humboldt Postdoctoral Research Fellow at FAU Erlangen-Nürnberg working on integrated sensing and communication (ISAC), reconfigurable intelligent surfaces, reconfigurable antennas, and MIMO signal processing."
---

<h1 class="visually-hidden">Rang Liu</h1>

## <i class="fas fa-user section-icon" aria-hidden="true"></i> About Me {#about-me}

{% assign pubs = site.data.publications %}
{% assign lead_journals = pubs.journals_first | concat: pubs.journals_corresponding %}
{% assign journals = lead_journals | concat: pubs.journals_coauthor %}
{% assign cited = journals | where: "highly_cited", true %}

I work on signal processing and optimization for wireless networks that sense their surroundings while they communicate. My main topic is integrated sensing and communication (ISAC), with a particular focus on what massive MIMO, reconfigurable intelligent surfaces (RIS), and reconfigurable antennas can bring to it.

I have co-authored [{{ journals | size }} journal papers]({{ '/publications/' | relative_url }}){:target="_self"}, including {{ lead_journals | size }} as first or corresponding author and {{ cited | size }} that are highly cited. I also release code for my papers on [GitHub](https://github.com/RangLiu0706?tab=repositories).

I am currently a Humboldt Postdoctoral Research Fellow at the Institute for Digital Communications, Friedrich-Alexander University Erlangen-Nürnberg (FAU), working with [Prof. Robert Schober](https://www.idc.tf.fau.eu/faudir/prof-dr-ing-robert-schober/). Before that, I spent two and a half years as a Postdoctoral Scholar at the University of California, Irvine, with [Prof. A. Lee Swindlehurst](https://engineering.uci.edu/directory/swindlehurst_lee.php). I received my Ph.D. in 2023, advised by [Prof. Ming Li](https://faculty.dlut.edu.cn/2014011075/en/index.htm), and my B.Eng. in 2018, both from Dalian University of Technology, China.

<div class="research-tags">
  <span class="research-tag">ISAC</span>
  <span class="research-tag">RIS</span>
  <span class="research-tag">Reconfigurable Antennas</span>
  <span class="research-tag">Massive MIMO</span>
  <span class="research-tag">MIMO-OFDM</span>
  <span class="research-tag">Beamforming</span>
  <span class="research-tag">Signal Processing</span>
  <span class="research-tag">Optimization</span>
</div>

{% assign tutorial_url = "https://globecom2026.ieee-globecom.org/events/tut-14-clutter-aware-integrated-sensing-and-communication-models-suppression-and-proactive" %}
{% assign tutorial_end = "2026-12-07T17:00:00+08:00" %}
{% assign end_epoch = tutorial_end | date: "%s" | plus: 0 %}
{% assign build_epoch = site.time | date: "%s" | plus: 0 %}

## <i class="fas fa-book-open section-icon" aria-hidden="true"></i> Selected Research {#selected-research}

<div class="research-highlights" id="selected-code-repositories">
  <article>
    {% include research-figure.html name="clutter-scenarios" height="610" alt="Four ISAC environments with clutter: an urban street, an office, a rural area, and a factory" %}
    <div class="research-body">
    <h3>Clutter-aware ISAC</h3>
    {% if build_epoch < end_epoch %}
    <a class="tutorial-notice" data-upcoming-until="{{ tutorial_end }}" href="{{ tutorial_url }}"><i class="fas fa-calendar-alt" aria-hidden="true"></i> <span><strong>Upcoming tutorial</strong> · IEEE GLOBECOM · <time datetime="2026-12-07T14:00:00+08:00">Dec.&nbsp;7</time> · Macau&nbsp;<span aria-hidden="true">→</span></span></a>
    {% endif %}
    <p>Echoes from buildings, terrain, and other objects often bury the target that a network is trying to sense. This review covers how to model clutter in MIMO-OFDM ISAC systems, how to suppress it at the receiver, and how to design transmissions that avoid it. MATLAB examples are included.</p>
    <div class="research-links">
      <a href="https://ieeexplore.ieee.org/document/11456914/">Proceedings of the IEEE, 2026</a>
      {% include publication-code.html repo="RangLiu0706/Clutter-Aware-ISAC-Tutorial" %}
      <a href="{{ tutorial_url }}"{% if build_epoch < end_epoch %} data-show-after="{{ tutorial_end }}" hidden{% endif %}>GLOBECOM tutorial</a>
    </div>
    </div>
  </article>
  <article>
    {% include research-figure.html name="multi-domain-network" height="426" alt="Several base stations and reconfigurable surfaces in a city jointly serving users and sensing targets" %}
    <div class="research-body">
    <h3>Multi-domain ISAC optimization</h3>
    <p>Most ISAC designs optimize the baseband processing of a single access point. This article adds electromagnetic shaping and network cooperation, and examines the trade-offs of optimizing all three domains together. The code reproduces the case study in Figure 5.</p>
    <div class="research-links">
      <a href="https://ieeexplore.ieee.org/document/11347588/">IEEE Wireless Communications, 2026</a>
      {% include publication-code.html repo="RangLiu0706/Multi-Domain-Optimization-for-ISAC" %}
    </div>
    </div>
  </article>
  <article>
    {% include research-figure.html name="ofdm-estimation" height="527" alt="Data cube over angle, range, and Doppler bins with a single peak at the target" %}
    <div class="research-body">
    <h3>Target estimation with MIMO-OFDM signals</h3>
    <p>A base station can sense with the same OFDM signal it uses for communication. This paper estimates the angle, range, and velocity of each target jointly from all received echoes, which improves both processing gain and resolution. The webinar extends the topic to waveform design and resource allocation.</p>
    <div class="research-links">
      <a href="https://ieeexplore.ieee.org/document/10634583">IEEE Trans. Signal Processing, 2024</a>
      {% include publication-code.html repo="RangLiu0706/Parameter-Estimation-MIMO-OFDM-ISAC" %}
      <a href="https://signalprocessingsociety.org/events/sps-webinar-mimo-ofdm-isac-parameter-estimation-waveform-and-resource-allocation-design">IEEE SPS webinar</a>
      <a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626">Video</a>
      <a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626_sld">Slides</a>
    </div>
    </div>
  </article>
  <article>
    {% include research-figure.html name="ris-deployments" height="480" alt="RIS deployments in a city: active, distributed, drone-mounted, and target-mounted surfaces" %}
    <div class="research-body">
    <h3>RIS-assisted ISAC</h3>
    <p>A reconfigurable intelligent surface shapes the propagation environment, which can benefit sensing and communication at the same time. Three highly cited papers cover the main applications and open problems, joint waveform and surface design, and beamforming for target detection and parameter estimation.</p>
    <div class="research-links">
      <span><a href="https://ieeexplore.ieee.org/document/10077119/">Overview, 2023</a> {% include publication-code.html repo="RangLiu0706/RIS_ISAC_magazine" %}</span>
      <span><a href="https://ieeexplore.ieee.org/document/9769997">Waveform design, 2022</a> {% include publication-code.html repo="RangLiu0706/waveform-design-for-RIS-ISAC" %}</span>
      <span><a href="https://ieeexplore.ieee.org/document/10364735">Beamforming design, 2024</a> {% include publication-code.html repo="RangLiu0706/SNR-CRB-constrained-beamforming-for-RIS-ISAC" %}</span>
    </div>
    </div>
  </article>
</div>

Figures are taken from the corresponding papers; select one to enlarge it. © IEEE.
{: .research-credit}

[All publications]({{ '/publications/' | relative_url }}){:target="_self"} · [All GitHub repositories](https://github.com/RangLiu0706?tab=repositories)
{: .research-more}

<h2 id="-news"><i class="fas fa-newspaper section-icon" aria-hidden="true"></i> News</h2>

<div class="news-section">
  <ul class="news-timeline">
    <li>
      <span class="news-date">Dec. 2026</span>
      <span class="news-text">Gave a tutorial on clutter-aware ISAC at <a href="https://www.idc.tf.fau.eu/2026/12/10/strong-idc-participation-at-ieee-globecom-2026-in-macau/">IEEE GLOBECOM 2026</a> in Macau, together with A. Lee Swindlehurst and Ming Li.</span>
    </li>
    <li>
      <span class="news-date">Nov. 2026</span>
      <span class="news-text">Presented two papers at <a href="https://isac2026.isac-ieee.org/sites/default/files/downloads/2026-11/isac-2026_programme_v20261112.pdf">IEEE ISAC 2026</a> in Lisbon, Portugal, on multiuser MIMO-AFDM beamforming and diffusion-based clutter suppression.</span>
    </li>
    <li>
      <span class="news-date">Oct. 2026</span>
      <span class="news-text">Appointed Editor of <a href="https://www.comsoc.org/publications/journals/ieee-tcom/ieee-transactions-communications-editorial-board">IEEE Transactions on Communications</a>.</span>
    </li>
    <li>
      <span class="news-date">Oct. 2026</span>
      <span class="news-text">Presented our work on <a href="https://ieeexplore.ieee.org/document/11777966/">pixel antenna arrays</a> at the International Workshop on Smart Antennas (WSA 2026) in Barcelona, Spain.</span>
    </li>
    <li>
      <span class="news-date">Oct. 2026</span>
      <span class="news-text">Named to the Stanford/Elsevier list of the World's Top 2% Scientists for the third consecutive year.</span>
    </li>
  </ul>
  <details class="news-archive">
    <summary class="news-toggle-btn"><i class="fas fa-chevron-down news-toggle-icon" aria-hidden="true"></i> <span class="news-label-collapsed">View Earlier News</span><span class="news-label-expanded">Hide Earlier News</span></summary>
    <ul class="news-timeline news-timeline-archive">
      <li>
        <span class="news-date">Sep. 2026</span>
        <span class="news-text">Received the <a href="/profile/#honors-awards" target="_self">2025 Liaoning Provincial Outstanding Doctoral Dissertation Award</a>.</span>
      </li>
      <li>
        <span class="news-date">Sep. 2026</span>
        <span class="news-text">Appointed Associate Editor of <a href="https://www.comsoc.org/publications/journals/ieee-ojcoms/ieee-open-journal-communications-society-editorial-board">IEEE Open Journal of the Communications Society</a> and <a href="https://www.comsoc.org/publications/journals/ieee-wcl/ieee-wireless-communications-letters-editorial-board">IEEE Wireless Communications Letters</a>.</span>
      </li>
      <li>
        <span class="news-date">Apr. 2026</span>
        <span class="news-text">Joined FAU Erlangen-Nürnberg as a Humboldt Postdoctoral Research Fellow.</span>
      </li>
      <li>
        <span class="news-date">Mar. 2026</span>
        <span class="news-text">Our review of <a href="https://ieeexplore.ieee.org/document/11456914/">clutter-aware ISAC</a> was accepted by Proceedings of the IEEE. We also released code for several papers on <a href="https://github.com/RangLiu0706?tab=repositories">GitHub</a>.</span>
      </li>
      <li>
        <span class="news-date">Mar. 2024</span>
        <span class="news-text">Gave an invited IEEE SPS webinar on RIS-assisted ISAC. [<a href="https://rc.signalprocessingsociety.org/education/webinars/spsweb24007">video</a>], [<a href="/RIS-ISAC.pdf">slides</a>]</span>
      </li>
      <li>
        <span class="news-date">Sep. 2023</span>
        <span class="news-text">Joined the University of California, Irvine, as a Postdoctoral Scholar.</span>
      </li>
      <li>
        <span class="news-date">Jul. 2023</span>
        <span class="news-text">Defended my doctoral dissertation.</span>
      </li>
    </ul>
  </details>
</div>

<div class="site-stats" hidden>
  <script async src="//busuanzi.ibruce.info/busuanzi/2.3/busuanzi.pure.mini.js"></script>
  <span id="busuanzi_container_site_pv" class="site-stat-item">
    Views <span id="busuanzi_value_site_pv"></span>
  </span>
  <span id="busuanzi_container_site_uv" class="site-stat-item">
    Visitors <span id="busuanzi_value_site_uv"></span>
  </span>
</div>
