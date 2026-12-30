---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 5
---

<div class="post cv-index">
  <header class="post-header cv-heading">
    <h1 class="post-title">CV</h1>

    <nav class="cv-pdf-card" aria-label="Curriculum vitae PDFs">
      <a class="cv-pdf-button cv-pdf-button--primary" href="{{ '/assets/pdf/cv-en.pdf' | relative_url | bust_file_cache }}" target="_blank" rel="noopener noreferrer">
        <span>Curriculum Vitae</span>
        <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
      </a>
      <a class="cv-pdf-button cv-pdf-button--secondary" href="{{ '/assets/pdf/cv-zh.pdf' | relative_url | bust_file_cache }}" target="_blank" rel="noopener noreferrer" lang="zh-CN">
        <span>个人简历</span>
        <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
      </a>
    </nav>

  </header>

  <div class="cv-web">
    <section class="cv-section" aria-labelledby="cv-education">
      <h2 id="cv-education">Education</h2>

      <div class="cv-section-content">
        <article class="cv-entry">
          <div>
            <h3>University of Pennsylvania</h3>
            <p class="cv-entry-meta">Visiting PhD Student · GRASP Lab</p>
            <p class="cv-entry-meta"><span class="cv-highlight">Advisor: Prof. Kostas Daniilidis</span></p>
          </div>
          <time>Sep 2025 – Aug 2026</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3>ShanghaiTech University</h3>
            <p class="cv-entry-meta">PhD Student in Computer Science · Mobile Perception Lab</p>
            <p class="cv-entry-meta"><span class="cv-highlight">Advisor: Prof. Laurent Kneip</span></p>
            <p class="cv-entry-summary">Visual localization, 3D reconstruction, and event-based vision.</p>
          </div>
          <time>Sep 2021 – Jun 2027</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3>ShanghaiTech University</h3>
            <p class="cv-entry-meta">B.Eng. in Computer Science</p>
          </div>
          <time>Sep 2017 – Jun 2021</time>
        </article>
      </div>
    </section>

    <section class="cv-section" aria-labelledby="cv-research">
      <h2 id="cv-research">Selected Research</h2>

      <div class="cv-section-content">
        <article class="cv-entry">
          <div>
            <h3><a href="https://arxiv.org/pdf/2604.18744" target="_blank" rel="noopener noreferrer">Match-Any-Events: Zero-Shot Motion-Robust Feature Matching Across Wide Baselines for Event Cameras</a></h3>
            <p class="cv-entry-meta"><span class="cv-highlight">ECCV 2026</span></p>
            <p class="cv-entry-summary">Transformer-based detector-free event matching from local tracking to wide-baseline, zero-shot generalization.</p>
          </div>
          <time>2026</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3><a href="https://arxiv.org/pdf/2507.22733" target="_blank" rel="noopener noreferrer">A Linear N-Point Solver for Structure and Motion from Asynchronous Tracks</a></h3>
            <p class="cv-entry-meta"><span class="cv-highlight">ICCV 2025 · Highlight</span> · First author</p>
            <p class="cv-entry-summary">A unified linear solver for asynchronous multi-view observations across global-shutter, rolling-shutter, and event cameras.</p>
          </div>
          <time>2025</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3><a href="https://openaccess.thecvf.com/content/CVPR2024/papers/Gao_An_N-Point_Linear_Solver_for_Line_and_Motion_Estimation_with_CVPR_2024_paper.pdf" target="_blank" rel="noopener noreferrer">An N-Point Linear Solver for Line and Motion Estimation with Event Cameras</a></h3>
            <p class="cv-entry-meta"><span class="cv-highlight">CVPR 2024 · Oral</span></p>
            <p class="cv-entry-summary">A general linear N-point solver with improved numerical stability and over 600× faster computation.</p>
          </div>
          <time>2024</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3><a href="https://arxiv.org/pdf/2412.00816" target="_blank" rel="noopener noreferrer">Motion-Aware Optical Camera Communication with Event Cameras</a></h3>
            <p class="cv-entry-meta"><span class="cv-highlight">IEEE Robotics and Automation Letters · ICRA 2025</span> · First author</p>
            <p class="cv-entry-summary">Dynamic visual markers and a complete screen-to-camera communication system supporting localization under camera motion.</p>
          </div>
          <time>2024</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3><a href="https://openaccess.thecvf.com/content/ICCV2023/papers/Gao_A_5-Point_Minimal_Solver_for_Event_Camera_Relative_Motion_Estimation_ICCV_2023_paper.pdf" target="_blank" rel="noopener noreferrer">A 5-Point Minimal Solver for Event Camera Relative Motion Estimation</a></h3>
            <p class="cv-entry-meta"><span class="cv-highlight">ICCV 2023 · Oral</span> · Co-first author</p>
            <p class="cv-entry-summary">Established a motion-geometry model for event-camera line features and designed a 5-point minimal solver to estimate camera translation velocity with known rotation.</p>
          </div>
          <time>2023</time>
        </article>
      </div>
    </section>

    <section class="cv-section" aria-labelledby="cv-experience">
      <h2 id="cv-experience">Experience</h2>

      <div class="cv-section-content">
        <article class="cv-entry">
          <div>
            <h3>AGIBOT</h3>
            <p class="cv-entry-meta"><span class="cv-highlight">Spatial Intelligence Intern</span></p>
          </div>
          <time>Dec 2026 – Present</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3>Changan Automobile</h3>
            <p class="cv-entry-meta"><span class="cv-highlight">Intern</span> · Autonomous Driving Group · Chongqing, China</p>
          </div>
          <time>Aug 2021</time>
        </article>

        <article class="cv-entry">
          <div>
            <h3>ShanghaiTech University</h3>
            <p class="cv-entry-meta"><span class="cv-highlight">Teaching Assistant</span> · Machine Learning, Introduction to Programming, Computer Architecture</p>
          </div>
          <time>2020 – 2022</time>
        </article>
      </div>
    </section>

    <section class="cv-section" aria-labelledby="cv-honors">
      <h2 id="cv-honors">Honors</h2>

      <div class="cv-section-content">
        <article class="cv-entry cv-entry-compact">
          <h3>Outstanding Student (Top 10%)</h3>
          <time>2022, 2024, 2025</time>
        </article>
        <article class="cv-entry cv-entry-compact">
          <h3>Merit Student (Top 5%)</h3>
          <time>2023</time>
        </article>
        <article class="cv-entry cv-entry-compact">
          <h3>Outstanding Thesis (Top 5%)</h3>
          <time>2021</time>
        </article>
        <article class="cv-entry cv-entry-compact">
          <h3>Second Prize, Shanghai Division, China Undergraduate Mathematical Contest in Modeling</h3>
          <time>2020</time>
        </article>
        <article class="cv-entry cv-entry-compact">
          <h3>First Prize, Provincial Division, National Olympiad in Informatics (NOIP)</h3>
          <time>Nov 2016</time>
        </article>
      </div>
    </section>

    <section class="cv-section" aria-labelledby="cv-service-skills">
      <h2 id="cv-service-skills">Service & Skills</h2>
      <div class="cv-section-content">
        <dl class="cv-facts">
          <dt>Reviewer</dt>
          <dd>CVPR, NeurIPS, ECCV, BMVC, ICRA, IROS, IEEE TR-O, IEEE T-MECH, IEEE RA-L</dd>
          <dt>Languages</dt>
          <dd>C++, Python</dd>
          <dt>Tools</dt>
          <dd>PyTorch, ROS, NumPy, Eigen, Ceres, CMake, Git, COLMAP, Pixi</dd>
        </dl>
      </div>
    </section>

  </div>
</div>
