---
layout: default
title: "Home"
permalink: /
sidebar: true
description: "Rang Liu is a Humboldt Postdoctoral Research Fellow at FAU Erlangen-Nürnberg working on integrated sensing and communication (ISAC), reconfigurable intelligent surfaces, reconfigurable antennas, and MIMO signal processing."
---

<h1 class="visually-hidden">Rang Liu</h1>

## <i class="fas fa-user section-icon" aria-hidden="true"></i> About Me {#about-me}

My research focuses on signal processing and optimization for integrated sensing and communication (ISAC). I design waveforms and beamformers for massive MIMO systems and investigate how reconfigurable intelligent surfaces (RISs) and reconfigurable antennas can enhance sensing and communication performance. My recent work addresses target parameter estimation and clutter suppression in MIMO-OFDM systems.

A long-term goal of my research is to enable wireless networks to learn about their physical surroundings from continuous radio observations and use this knowledge to improve both sensing and communication.

I am a Humboldt Postdoctoral Research Fellow at FAU Erlangen-Nürnberg, where I work with [Prof. Robert Schober](https://www.idc.tf.fau.eu/faudir/prof-dr-ing-robert-schober/). Previously, I was a Postdoctoral Scholar at the University of California, Irvine, working with [Prof. A. Lee Swindlehurst](https://engineering.uci.edu/directory/swindlehurst_lee.php). I received my Ph.D. from Dalian University of Technology in 2023 under the supervision of [Prof. Ming Li](https://faculty.dlut.edu.cn/2014011075/en/index.htm).

Code and reproducible examples for selected publications are available on [GitHub](https://github.com/RangLiu0706?tab=repositories).

{% assign tutorial_url = "https://globecom2026.ieee-globecom.org/events/tut-14-clutter-aware-integrated-sensing-and-communication-models-suppression-and-proactive" %}
{% assign tutorial_end = "2026-12-07T17:00:00+08:00" %}
{% assign end_epoch = tutorial_end | date: "%s" | plus: 0 %}
{% assign build_epoch = site.time | date: "%s" | plus: 0 %}

## <i class="fas fa-book-open section-icon" aria-hidden="true"></i> Selected Research {#selected-research}

<div class="research-highlights" id="selected-code-repositories">
  <article>
    <h3>Joint Target Parameter Estimation in MIMO-OFDM Systems</h3>
    {% include research-figure.html name="ofdm-estimation" height="527" alt="Data cube over angle, range, and Doppler bins with a single peak at the target" %}
    <div class="research-body">
    <p>We jointly estimate the angle, range, and radial velocity of multiple targets by processing the echoes of a MIMO-OFDM communication signal across antennas, subcarriers, and OFDM symbols. Differences in range or Doppler help resolve targets with similar angles of arrival.</p>
    <div class="research-links research-links--rows">
      <span><a href="https://ieeexplore.ieee.org/document/10634583">IEEE Trans. Signal Processing, 2024</a> {% include publication-code.html repo="RangLiu0706/Parameter-Estimation-MIMO-OFDM-ISAC" %}</span>
      <span><a href="https://signalprocessingsociety.org/events/sps-webinar-mimo-ofdm-isac-parameter-estimation-waveform-and-resource-allocation-design">IEEE SPS webinar</a> <a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626">Video</a> <a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626_sld">Slides</a></span>
      <span><a href="https://arxiv.org/abs/2603.13580">Preprint on extended targets, 2026</a></span>
    </div>
    </div>
  </article>
  <article>
    <h3>Clutter-Aware ISAC</h3>
    {% include research-figure.html name="clutter-scenarios" height="610" alt="Four ISAC environments with clutter: an urban street, an office, a rural area, and a factory" %}
    <div class="research-body">
    {% if build_epoch < end_epoch %}
    <a class="tutorial-notice" data-upcoming-until="{{ tutorial_end }}" href="{{ tutorial_url }}"><i class="fas fa-calendar-alt" aria-hidden="true"></i> <span><strong>Upcoming tutorial</strong> · IEEE GLOBECOM · <time datetime="2026-12-07T14:00:00+08:00">Dec.&nbsp;7</time> · Macau&nbsp;<span aria-hidden="true">→</span></span></a>
    {% endif %}
    <p>In MIMO-OFDM sensing, clutter statistics can vary with the transmitted data even when the scene does not change. We review how to model this dependence, suppress clutter at the receiver across space, time, and frequency, and design transmit beams and waveforms that avoid it.</p>
    <div class="research-links research-links--rows">
      <span><a href="https://ieeexplore.ieee.org/document/11456914/">Proceedings of the IEEE, 2026</a> {% include publication-code.html repo="RangLiu0706/Clutter-Aware-ISAC-Tutorial" %}</span>
      <span><a href="{{ tutorial_url }}"{% if build_epoch < end_epoch %} data-show-after="{{ tutorial_end }}" hidden{% endif %}>GLOBECOM tutorial</a> <a href="/files/GLOBECOM2026_TUT14_Part2.pdf">Slides, Part 2</a> <a href="/files/GLOBECOM2026_TUT14_Part3.pdf">Slides, Part 3</a></span>
    </div>
    </div>
  </article>
  <article>
    <h3>RIS-Assisted Sensing and Communication</h3>
    {% include research-figure.html name="ris-deployments" height="480" alt="RIS deployments in a city: active, distributed, drone-mounted, and target-mounted surfaces" %}
    <div class="research-body">
    <p>We jointly design transmit waveforms, beamformers, and RIS reflection coefficients. One design maximizes the radar SINR under communication quality-of-service constraints. Another maximizes the downlink sum rate under constraints on target detection or parameter estimation.</p>
    <div class="research-links research-links--rows">
      <span><a href="https://ieeexplore.ieee.org/document/10077119/">Overview, 2023</a> {% include publication-code.html repo="RangLiu0706/RIS_ISAC_magazine" %}</span>
      <span><a href="https://ieeexplore.ieee.org/document/9769997">Waveform design, 2022</a> {% include publication-code.html repo="RangLiu0706/waveform-design-for-RIS-ISAC" %}</span>
      <span><a href="https://ieeexplore.ieee.org/document/10364735">Beamforming design, 2024</a> {% include publication-code.html repo="RangLiu0706/SNR-CRB-constrained-beamforming-for-RIS-ISAC" %}</span>
    </div>
    </div>
  </article>
  <article>
    <h3>Multi-Domain Optimization for ISAC</h3>
    {% include research-figure.html name="multi-domain-network" height="426" alt="Several base stations and reconfigurable surfaces in a city jointly serving users and sensing targets" %}
    <div class="research-body">
    <p>We study the interplay between electromagnetic shaping, baseband processing, and network cooperation in ISAC. Our case study jointly optimizes access point selection, subcarrier allocation, beamforming, and antenna polarization to maximize the radar SINR under a downlink sum-rate constraint.</p>
    <div class="research-links">
      <a href="https://ieeexplore.ieee.org/document/11347588/">IEEE Wireless Communications, 2026</a>
      {% include publication-code.html repo="RangLiu0706/Multi-Domain-Optimization-for-ISAC" %}
    </div>
    </div>
  </article>
</div>

[All publications]({{ '/publications/' | relative_url }}){:target="_self"} · [All GitHub repositories](https://github.com/RangLiu0706?tab=repositories)
{: .research-more}

<h2 id="-news"><i class="fas fa-newspaper section-icon" aria-hidden="true"></i> News</h2>

<div class="news-section">
  <ul class="news-timeline">
    <li>
      <span class="news-date">Dec. 2026</span>
      <span class="news-text">Co-presented a tutorial on clutter-aware ISAC with A. Lee Swindlehurst and Ming Li at <a href="https://www.idc.tf.fau.eu/2026/12/10/strong-idc-participation-at-ieee-globecom-2026-in-macau/">IEEE GLOBECOM 2026</a> in Macau.</span>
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
        <span class="news-date">Aug. 2026</span>
        <span class="news-text">Co-presented a tutorial on reconfigurable wireless systems with Shanpu Shen, Hongyu Li, and Pinjun Zheng at <a href="https://iccc2026.ieee-iccc.org/tutorials">IEEE/CIC ICCC 2026</a>.</span>
      </li>
      <li>
        <span class="news-date">Jul. 2026</span>
        <span class="news-text">Gave an <a href="https://signalprocessingsociety.org/events/sps-webinar-mimo-ofdm-isac-parameter-estimation-waveform-and-resource-allocation-design">IEEE SPS webinar</a> on MIMO-OFDM ISAC with Zichao Xiao. [<a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626">video</a>], [<a href="https://rc.signalprocessingsociety.org/education/publication-webinars/sps_edu_web_xiao_071626_sld">slides</a>]</span>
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
