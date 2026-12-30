---
layout: default
title: "Home"
permalink: /
sidebar: true
---

## <i class="fas fa-user section-icon" aria-hidden="true"></i> About Me {#about-me}

I am currently a Humboldt Postdoctoral Research Fellow at the Institute for Digital Communications, Friedrich-Alexander University Erlangen-Nürnberg (FAU), where I work with [Prof. Robert Schober](https://www.idc.tf.fau.eu/faudir/prof-dr-ing-robert-schober/). I received the B.Eng. degree in Electronic and Information Engineering from Dalian University of Technology, Dalian, China, in 2018, and the Ph.D. degree in Information and Communication Engineering from the same university in 2023, under the supervision of [Prof. Ming Li](https://faculty.dlut.edu.cn/2014011075/en/index.htm). From September 2023 to March 2026, I was a Postdoctoral Scholar in the Department of Electrical Engineering and Computer Science at the University of California, Irvine, where I worked with [Prof. A. Lee Swindlehurst](https://github.com/LS-Wireless).

My research interests include optimization and signal processing for wireless communication systems, with a particular focus on massive MIMO, reconfigurable intelligent surfaces, reconfigurable antennas, and integrated sensing and communication.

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
    <h3>Clutter-aware ISAC</h3>
    {% if build_epoch < end_epoch %}
    <a class="tutorial-notice" data-upcoming-until="{{ tutorial_end }}" href="{{ tutorial_url }}"><i class="fas fa-calendar-alt" aria-hidden="true"></i> <span><strong>Upcoming tutorial</strong> · IEEE GLOBECOM · <time datetime="2026-12-07T14:00:00+08:00">Dec.&nbsp;7</time> · Macau&nbsp;<span aria-hidden="true">→</span></span></a>
    {% endif %}
    <p>How do unwanted echoes affect sensing in a communications network? Our review compares clutter models and suppression methods, with MATLAB examples for testing how they work.</p>
    <div class="research-links">
      <a href="https://ieeexplore.ieee.org/document/11456914/">Proceedings of the IEEE paper</a>
      {% include publication-code.html repo="RangLiu0706/Clutter-Aware-ISAC-Tutorial" stars=false %}
      <a href="{{ tutorial_url }}"{% if build_epoch < end_epoch %} data-show-after="{{ tutorial_end }}" hidden{% endif %}>GLOBECOM tutorial</a>
    </div>
  </article>
  <article>
    <h3>Multi-domain ISAC optimization</h3>
    <p>What changes when antennas, baseband processing, and network resources are designed together? The simulations reproduce the sensing and communications trade-offs in Figure 5 of our paper.</p>
    <div class="research-links">
      <a href="https://ieeexplore.ieee.org/document/11347588/">IEEE Wireless Communications paper</a>
      {% include publication-code.html repo="RangLiu0706/Multi-Domain-Optimization-for-ISAC" stars=false %}
    </div>
  </article>
  <article>
    <h3>MIMO-OFDM sensing</h3>
    <p>How can a receiver estimate a target’s angle, range, and velocity from the same OFDM signal used for communication? Our paper develops a joint estimator, and the webinar connects that work to waveform design and resource allocation.</p>
    <div class="research-links">
      <a href="https://ieeexplore.ieee.org/document/10634583">IEEE Transactions on Signal Processing paper</a>
      {% include publication-code.html repo="RangLiu0706/Parameter-Estimation-MIMO-OFDM-ISAC" stars=false %}
      <a href="https://signalprocessingsociety.org/events/sps-webinar-mimo-ofdm-isac-parameter-estimation-waveform-and-resource-allocation-design">IEEE SPS webinar</a>
      <a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626">Video</a>
      <a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626_sld">Slides</a>
    </div>
  </article>
</div>

[All publications]({{ '/publications/' | relative_url }}){:target="_self"} · [All GitHub repositories](https://github.com/RangLiu0706?tab=repositories)

<h2 id="-news"><i class="fas fa-newspaper section-icon" aria-hidden="true"></i> News</h2>

<div class="news-section">
  <ul class="news-timeline">
    <li>
      <span class="news-date">Dec. 2026</span>
      <span class="news-text">Co-presented a tutorial on clutter-aware ISAC with A. Lee Swindlehurst and Ming Li at <a href="https://www.idc.tf.fau.eu/2026/12/10/strong-idc-participation-at-ieee-globecom-2026-in-macau/">IEEE GLOBECOM 2026</a> in Macau.</span>
    </li>
    <li>
      <span class="news-date">Nov. 2026</span>
      <span class="news-text">Presented two papers at <a href="https://isac2026.isac-ieee.org/sites/default/files/downloads/2026-11/isac-2026_programme_v20261112.pdf">IEEE ISAC 2026</a> in Lisbon, Portugal: one on multiuser MIMO-AFDM beamforming and one on diffusion-based clutter suppression.</span>
    </li>
    <li>
      <span class="news-date">Oct. 2026</span>
      <span class="news-text">Appointed Editor of <a href="https://www.comsoc.org/publications/journals/ieee-tcom/ieee-transactions-communications-editorial-board">IEEE Transactions on Communications</a>.</span>
    </li>
    <li>
      <span class="news-date">Oct. 2026</span>
      <span class="news-text">Attended the International Workshop on Smart Antennas (WSA 2026) in Barcelona, Spain, and presented our work on <a href="https://ieeexplore.ieee.org/document/11777966/">pixel antenna arrays</a>.</span>
    </li>
    <li>
      <span class="news-date">Oct. 2026</span>
      <span class="news-text">Named to the Stanford University/Elsevier list of the World's Top 2% Scientists.</span>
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
        <span class="news-text">Started as a Humboldt Postdoctoral Research Fellow at Friedrich-Alexander University Erlangen-Nürnberg (FAU).</span>
      </li>
      <li>
        <span class="news-date">Mar. 2026</span>
        <span class="news-text">Our paper on clutter-aware integrated sensing and communication was accepted for publication in Proceedings of the IEEE, and open-source implementations for several papers were released on GitHub.</span>
      </li>
      <li>
        <span class="news-date">Aug. 2025</span>
        <span class="news-text">Named to the Stanford University/Elsevier list of the World's Top 2% Scientists.</span>
      </li>
      <li>
        <span class="news-date">Aug. 2024</span>
        <span class="news-text">Named to the Stanford University/Elsevier list of the World's Top 2% Scientists.</span>
      </li>
      <li>
        <span class="news-date">Mar. 2024</span>
        <span class="news-text">Delivered an invited IEEE SPS webinar on RIS-ISAC. [<a href="https://rc.signalprocessingsociety.org/education/webinars/spsweb24007">website</a>], [<a href="https://drive.google.com/file/d/18s4gF51hxSQIrkyjua2B9HT15ZJNLcc2/view?usp=drive_link">video</a>], [<a href="/RIS-ISAC.pdf">slides</a>]</span>
      </li>
      <li>
        <span class="news-date">Sep. 2023</span>
        <span class="news-text">Started a postdoctoral appointment at UCI.</span>
      </li>
      <li>
        <span class="news-date">Jul. 2023</span>
        <span class="news-text">Successfully defended my doctoral dissertation.</span>
      </li>
      <li>
        <span class="news-date">Jul. 2022</span>
        <span class="news-text">Launched personal blog.</span>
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
