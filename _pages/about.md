---
layout: about
title: about
permalink: /
discover_papers: true
subtitle:

selected_papers: false
custom_publications: false
custom_education: false
custom_service: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<style>
  .post-header {
    display: none;
  }
</style>

<div class="home-hero" id="biography">
  <div class="home-portrait">
    <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Python Song">

    <address class="home-address">
      <i class="fa-solid fa-location-dot" aria-hidden="true"></i>
      <span>San Francisco, CA 94105, USA</span>
    </address>

  </div>

  <div class="home-intro">
    <h1 class="home-title">Hello, I'm <span class="home-name">Python Song.</span></h1>

    <div class="typing-intro" aria-label="I am a researcher in foundation models, robot learning, and AI for science">
      <span aria-hidden="true">I am <span id="typed-text"></span><span class="typing-cursor">|</span></span>
    </div>

    <p>
      I graduated with a master's degree from <a href="https://www.columbia.edu/">Columbia University</a> in 2026. My research focuses on
      <strong class="research-key">foundation models, world models, robot learning, and AI for science</strong>.
      My research has been covered by <em>DeepBlue Embodied AI</em> and <em>Embodied AI Heart</em>.
    </p>

    <div class="phd-callout">
      <div class="phd-title">I am actively seeking Ph.D. opportunities for Fall 2027.</div>
      <div class="phd-description">
        I am in search of a great advisor kind enough to take me in. In return, I promise hard work, big ideas, and a few papers worth being proud of.
      </div>
    </div>

    <div class="homepage-links">
      <a href="https://github.com/Geeksongs" target="_blank" rel="noopener noreferrer" class="link-btn">
        <i class="fa-brands fa-github" aria-hidden="true"></i> GitHub
      </a>
      <a href="mailto:js6665@columbia.edu" class="link-btn"> <i class="fa-solid fa-envelope" aria-hidden="true"></i> Email </a>
    </div>

  </div>

  <div class="research-grid">
    <article class="research-card">
      <div class="stat-panel"><i class="fa-solid fa-earth-americas stat-icon" aria-hidden="true"></i><span class="stat-big">Foundation Models &amp; World Models</span></div>
      <div class="card-body">
        <div class="card-head"><strong class="research-key area-label">EMNLP Oral (Top 1%)</strong></div>
        <p>In my first-author work, I led the development of the largest world model designed for <strong class="research-key">Proactive AI</strong>. This work was accepted as an <strong class="research-key">EMNLP Oral (top ~1%)</strong>.</p>
      </div>
    </article>

    <article class="research-card">
      <div class="stat-panel"><i class="fa-solid fa-robot stat-icon" aria-hidden="true"></i><span class="stat-big">Robot Learning</span></div>
      <div class="card-body">
        <div class="card-head"><strong class="research-key area-label">#1 Performance on LIBERO-Pro &amp; RoboCasa365</strong></div>
        <p>I developed a robot learning framework that evolves itself and achieves <strong class="research-key">#1 performance</strong> on both <strong>LIBERO-Pro</strong> and <strong>RoboCasa365</strong>, surpassing results from the robotics company Physical Intelligence.</p>
      </div>
    </article>

    <article class="research-card">
      <div class="stat-panel"><i class="fa-solid fa-flask stat-icon" aria-hidden="true"></i><span class="stat-big">AI for Science</span></div>
      <div class="card-body">
        <div class="card-head"><strong class="research-key area-label">I Broke the World Record</strong></div>
        <p>In my work on AI-driven scientific discovery, I <strong class="research-key">surpassed the previous world record</strong> on the three-color Pythagorean triples problem, raising the bound from 10 million to 25 million. Marijn J. H. Heule, now an associate professor at Carnegie Mellon University, and Oliver Kullmann set the previous record. I also produced a <strong class="research-key">first proof</strong> for a notoriously hard open problem in number theory.</p>
      </div>
    </article>

    <article class="research-card">
      <div class="stat-panel"><i class="fa-solid fa-dna stat-icon" aria-hidden="true"></i><span class="stat-big">AGI</span></div>
      <div class="card-body">
        <div class="card-head"><strong class="research-key area-label">A Brand-New Paradigm of AI Learning</strong></div>
        <p>I am researching true AGI: with no loss function, no ground-truth data, and no backpropagation, I use Darwinian evolution. We have observed the emergence of few-shot autonomous learning ability, opening a new route toward true AGI. This paper has been submitted to <strong class="research-key">Nature</strong>.</p>
      </div>
    </article>

  </div>

  <div class="home-collab">
    <p>
      I conducted research under the guidance of <a href="https://jessethomason.com/">Prof. Jesse Thomason</a> at Georgia Tech, and
      <a href="https://www.cs.columbia.edu/~junfeng/">Prof. Junfeng Yang</a> and <a href="https://lsl.zone/">Prof. Shilong Liu</a> at Columbia. I have also
      conducted robot learning research with <a href="https://siddancha.github.io/">Siddharth Ancha</a> at UC Berkeley and
      <a href="https://ai.stanford.edu/~amandlek/">Ajay Mandlekar</a> at NVIDIA.
    </p>
    <div class="affil-logos" aria-label="Research collaborations">
      <a class="affil-logo-columbia" href="https://www.columbia.edu/" target="_blank" rel="noopener noreferrer"><img src="{{ '/assets/img/columbia-university-vector-logo-seeklogo/columbia-university-seeklogo.png' | relative_url }}" alt="Columbia University"></a>
      <a href="https://www.gatech.edu/" target="_blank" rel="noopener noreferrer"><img src="{{ '/assets/img/gatech-logo.svg' | relative_url }}" alt="Georgia Tech"></a>
      <a href="https://www.berkeley.edu/" target="_blank" rel="noopener noreferrer"><img src="{{ '/assets/img/berkeley-university-vector-logo-seeklogo/berkeley-university-seeklogo.png' | relative_url }}" alt="UC Berkeley"></a>
      <a href="https://www.nvidia.com/" target="_blank" rel="noopener noreferrer"><img src="{{ '/assets/img/nvidia-logo-horizontal.svg' | relative_url }}" alt="NVIDIA"></a>
    </div>
  </div>
</div>

<section class="home-section-card" markdown="1" aria-labelledby="news">

## News {#news}

{% include news.liquid %}

</section>

<section class="home-section-card" markdown="1" aria-labelledby="education">

## Education {#education}

{% include custom_education.liquid %}

</section>

<section class="home-section-card" markdown="1" aria-labelledby="professional-experience">

## Professional Experience {#professional-experience}

{% include research_experience.liquid %}

</section>

<section class="home-section-card" markdown="1" aria-labelledby="selected-publications">

## Publications {#selected-publications}

{% include selected_papers.liquid %}

[See all publications](/publications/)

### Popular Book

**Learn Android Development from Scratch (Chinese Edition)** · Python Song (sole author) · Mechanical Industry Press, 2022. A **best-selling** title that **ranked 9th globally** on the Programmers' Frequently-Read Books List on JD.com.

</section>

<section class="home-section-card" markdown="1" aria-labelledby="technical-reports">

## Technical Reports & Interesting Projects {#technical-reports}

{% include technical_reports.liquid %}

</section>

<section class="home-section-card" markdown="1" aria-labelledby="honors-awards">

## Honors & Awards {#honors-awards}

<div class="home-awards">
  <section class="award-group" aria-labelledby="award-scholarships">
    <h3 id="award-scholarships">Scholarships &amp; Honors</h3>
    <div class="award-card">
      <span class="award-icon"><i class="fa-solid fa-award" aria-hidden="true"></i></span>
      <div><h4><span class="award-key">Silver Reviewer Award</span>, ICML</h4><p>2026</p></div>
    </div>
    <div class="award-card">
      <span class="award-icon"><i class="fa-solid fa-trophy" aria-hidden="true"></i></span>
      <div><h4>EMNLP 2026 Oral <span class="award-key">(Top 1%)</span></h4><p>Proactive Learning with Lifelong Memory via World Models · 2026</p></div>
    </div>
    <div class="award-card">
      <span class="award-icon"><i class="fa-solid fa-graduation-cap" aria-hidden="true"></i></span>
      <div><h4>Dalyell Scholar</h4><p>University of Sydney · 2022</p></div>
    </div>
  </section>
  <section class="award-group" aria-labelledby="award-competitions">
    <h3 id="award-competitions">Competitions</h3>
    <div class="award-card">
      <span class="award-icon"><i class="fa-solid fa-chart-line" aria-hidden="true"></i></span>
      <div><h4>CCF Big Data and Computing Intelligence Contest: <span class="award-key">Top 2%</span></h4><p>2021</p></div>
    </div>
    <div class="award-card">
      <span class="award-icon"><i class="fa-solid fa-atom" aria-hidden="true"></i></span>
      <div><h4>National High School Physics Olympiad: <span class="award-key">National First-Prize (Top 0.01%)</span></h4><p>2018</p></div>
    </div>
  </section>
</div>

</section>

<section class="home-section-card" markdown="1" aria-labelledby="academic-service">

## Academic Service & Activities {#academic-service}

<div class="home-academic-services">
  <section class="home-service" aria-labelledby="conference-reviewing">
    <span class="service-icon"><i class="fa-solid fa-user-check" aria-hidden="true"></i></span>
    <h3 id="conference-reviewing">Conference Reviewing</h3>
    <ul class="service-venues" aria-label="Reviewed conferences">
      <li><strong>AAAI</strong><span>2025–2026</span></li>
      <li><strong>NeurIPS</strong><span>2026</span></li>
      <li><strong>ICML</strong><span>2026 · Silver Reviewer</span></li>
      <li><strong>ICLR</strong><span>2027</span></li>
    </ul>
  </section>
</div>

{% include homepage_impact.liquid %}

</section>

<section class="home-section-card" markdown="1" aria-labelledby="skills">

## Skills {#skills}

<div class="home-skills">
  <section class="skill-group" aria-labelledby="skill-lang">
    <span class="skill-icon"><i class="fa-solid fa-code" aria-hidden="true"></i></span>
    <div>
      <h3 id="skill-lang">Programming Languages</h3>
      <div class="skill-tags">
        <span>Python</span><span>C++</span><span>C</span><span>CUDA</span><span>Bash</span><span>SQL</span><span>Java</span><span>Kotlin</span><span>LaTeX</span>
      </div>
    </div>
  </section>
  <section class="skill-group" aria-labelledby="skill-dl">
    <span class="skill-icon"><i class="fa-solid fa-brain" aria-hidden="true"></i></span>
    <div>
      <h3 id="skill-dl">Deep Learning &amp; LLM</h3>
      <div class="skill-tags">
        <span>PyTorch</span><span>JAX</span><span>TensorFlow</span><span>Hugging Face Transformers</span><span>Diffusers</span><span>DeepSpeed</span><span>FSDP</span><span>vLLM</span><span>PEFT / LoRA</span><span>TRL</span><span>Flash Attention</span><span>Weights &amp; Biases</span>
      </div>
    </div>
  </section>
  <section class="skill-group" aria-labelledby="skill-robot">
    <span class="skill-icon"><i class="fa-solid fa-robot" aria-hidden="true"></i></span>
    <div>
      <h3 id="skill-robot">Robotics &amp; Simulation</h3>
      <div class="skill-tags">
        <span>NVIDIA Isaac Sim</span><span>Isaac Lab</span><span>ManiSkill</span><span>MuJoCo</span><span>robosuite</span><span>RoboCasa</span><span>LIBERO</span><span>PyBullet</span><span>Habitat</span><span>ROS</span><span>Gymnasium</span><span>OpenPI</span><span>LeRobot</span>
      </div>
    </div>
  </section>
  <section class="skill-group" aria-labelledby="skill-rl">
    <span class="skill-icon"><i class="fa-solid fa-gamepad" aria-hidden="true"></i></span>
    <div>
      <h3 id="skill-rl">Reinforcement Learning</h3>
      <div class="skill-tags">
        <span>PPO</span><span>SAC</span><span>Stable-Baselines3</span><span>RLlib</span><span>Offline RL</span><span>Imitation Learning</span><span>Diffusion Policy</span><span>VLA models</span>
      </div>
    </div>
  </section>
  <section class="skill-group" aria-labelledby="skill-sys">
    <span class="skill-icon"><i class="fa-solid fa-server" aria-hidden="true"></i></span>
    <div>
      <h3 id="skill-sys">Systems &amp; Tools</h3>
      <div class="skill-tags">
        <span>Linux</span><span>Git</span><span>Docker</span><span>Slurm</span><span>SSH</span><span>tmux</span><span>Conda</span><span>NumPy</span><span>Pandas</span><span>scikit-learn</span><span>OpenCV</span><span>Matplotlib</span><span>Jekyll</span>
      </div>
    </div>
  </section>
</div>

</section>

<nav class="home-contact-rail" aria-label="Quick contact links">
  <a href="mailto:js6665@columbia.edu" aria-label="Email" title="Email"><i class="fa-solid fa-envelope" aria-hidden="true"></i></a>
  <a href="https://github.com/Geeksongs" target="_blank" rel="noopener noreferrer" aria-label="GitHub" title="GitHub"><i class="fa-brands fa-github" aria-hidden="true"></i></a>
</nav>

<script src="{{ '/assets/js/homepage-interactions.js' | relative_url }}?v={{ site.time | date: '%s' }}" defer></script>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    const phrases = [
      "a researcher in Foundation Models & World Models",
      "a robot learning researcher",
      "an AI for Science explorer",
      "a creator of digital life",
      "chasing AGI"
    ];
    const typedText = document.getElementById("typed-text");
    if (!typedText) return;

    if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
      typedText.textContent = phrases[0];
      return;
    }

    let phraseIndex = 0;
    let charIndex = 0;
    let deleting = false;

    function type() {
      const phrase = phrases[phraseIndex];
      if (deleting) {
        charIndex--;
        typedText.textContent = phrase.slice(0, charIndex);
        if (charIndex === 0) {
          deleting = false;
          phraseIndex = (phraseIndex + 1) % phrases.length;
          setTimeout(type, 300);
          return;
        }
        setTimeout(type, 38);
      } else {
        charIndex++;
        typedText.textContent = phrase.slice(0, charIndex);
        if (charIndex === phrase.length) {
          deleting = true;
          setTimeout(type, 1400);
          return;
        }
        setTimeout(type, 70);
      }
    }

    type();
  });
</script>
