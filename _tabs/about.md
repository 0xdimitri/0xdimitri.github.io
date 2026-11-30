---
# the default layout is 'page'
icon: fas fa-info-circle
permalink: /
title: whoami
---

<style>
  .pf-lead { font-size: 1.15rem; color: var(--text-muted-color); margin: 0 0 1rem; }
  .pf-name { font-size: 2rem; font-weight: 700; color: var(--heading-color); margin: 0 0 .25rem; }
  .pf-btn {
    display: inline-flex; align-items: center; gap: .5rem;
    padding: .5rem 1rem; margin: 0 .5rem .5rem 0; border-radius: .5rem;
    border: 1px solid #9fef00 !important; color: inherit;
    font-weight: 600; text-decoration: none !important;
  }
  .pf-icons img { display: block; margin: .6rem 0 0; max-width: 100%; height: auto; box-shadow: none; border-radius: 0; }
  .pf-grid.wide { grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); }
  .pf-snake {
  --gap: 2.2rem; --rail: #9fef0099;
  display: grid; grid-template-columns: repeat(3, 1fr); grid-auto-rows: 1fr;
  gap: var(--gap); margin: 1.5rem 0 2rem; padding-right: 2rem;
}
.pf-sn {
  position: relative; padding: 1rem 1.1rem; border-radius: .75rem;
  border: 1px solid var(--main-border-color, #444);
  background: var(--card-bg, transparent);
}
.pf-sn::after { content: ""; position: absolute; background: var(--rail); }
.pf-sn:nth-child(4) { grid-area: 2 / 3; }
.pf-sn:nth-child(5) { grid-area: 2 / 2; }
.pf-sn:nth-child(6) { grid-area: 2 / 1; }

/* connectors: rows 1 and 2 */
.pf-sn:nth-child(1)::after, .pf-sn:nth-child(2)::after { left: 100%; top: 50%; width: var(--gap); height: 2px; }
.pf-sn:nth-child(4)::after, .pf-sn:nth-child(5)::after { right: 100%; top: 50%; width: var(--gap); height: 2px; }

/* the turn on the right edge */
.pf-sn:nth-child(3)::before {
  content: ""; position: absolute; left: 100%; top: 50%;
  width: 1.6rem; height: calc(100% + var(--gap));
  border: 2px solid var(--rail); border-left: 0; border-radius: 0 1.2rem 1.2rem 0;
}

.pf-tl-date { font-family: monospace; font-size: .8rem; letter-spacing: .03em; color: var(--text-muted-color); }
.pf-tl-title { font-weight: 700; color: var(--heading-color); margin: .1rem 0; }
.pf-sn p { margin: .3rem 0 0; font-size: .88rem; }

@media (max-width: 760px) {
  .pf-snake { grid-template-columns: 1fr; grid-auto-rows: auto; padding-right: 0; --gap: 1.6rem; }
  .pf-sn:nth-child(n) { grid-area: auto; }
  .pf-sn:nth-child(n)::before { display: none; }
  .pf-sn:nth-child(n)::after { left: 50%; right: auto; top: 100%; width: 2px; height: var(--gap); }
  .pf-sn:last-child::after { display: none; }
}
  .pf-tl-date { font-family: monospace; font-size: .8rem; letter-spacing: .03em; color: var(--text-muted-color); }
  .pf-tl-title { font-weight: 700; color: var(--heading-color); }
  .pf-tl-item p { margin: .2rem 0 0; font-size: .92rem; }
  .pf-btn.primary { background: #9fef00; color: #111 !important; }
  .pf-btn:hover { transform: translateY(-2px); }
  .pf-grid {
    display: grid; gap: 1rem; margin: 1rem 0 2rem;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  }
  .pf-card {
    display: block; padding: 1.1rem 1.2rem; border-radius: .75rem;
    border: 1px solid var(--main-border-color, #444) !important;
    background: var(--card-bg, transparent); color: inherit;
    text-decoration: none !important; transition: .15s;
  }
  a.pf-card:hover { border-color: #9fef00 !important; transform: translateY(-2px); }
  .pf-title { font-weight: 700; font-size: 1.05rem; color: var(--heading-color); margin-bottom: .25rem; }
  .pf-meta { font-size: .85rem; color: var(--text-muted-color); }
  .pf-card p { margin: .5rem 0 .6rem; font-size: .92rem; }
  .pf-stat b { display: block; font-size: 1.7rem; color: var(--heading-color); }
  .pf-chip {
    display: inline-block; padding: .1rem .6rem; margin: .15rem .15rem 0 0;
    border-radius: 1rem; font-size: .78rem;
    border: 1px solid var(--main-border-color, #444);
  }
  .pf-chip.done { background: #9fef00; color: #111; border-color: #9fef00; font-weight: 600; }
  .pf-chip.prog { background: #f7fb03; color: #111; border-color: #f7fb03; font-weight: 600; }
  .pf-skill { margin: 0 0 1rem; }
  .pf-skill > .pf-meta { display: block; margin-bottom: .3rem; font-weight: 600; }
</style>
<div class="pf-name">Hey, I'm Shibasis</div>
<p class="pf-lead">ewfwefwefwefefw</p>

<div>
  <a class="pf-btn primary" href="https://github.com/0xdimitri" target="_blank" rel="noopener"><i class="fab fa-github"></i> GitHub</a>
  <a class="pf-btn" href="http://www.linkedin.com/in/shibasis-choudhury-b5a384312" target="_blank" rel="noopener"><i class="fab fa-linkedin"></i> LinkedIn</a>
  <a class="pf-btn" href="https://profile.hackthebox.com/profile/019d3802-7348-7256-bbca-dfa9b5ed2ad1?utm_medium=copy_url" target="_blank" rel="noopener"><i class="fas fa-cube"></i> Hack The Box</a>
  <a class="pf-btn" href="mailto:shibasis314@proton.me"><i class="fas fa-envelope"></i> Email</a>
  <a class="pf-btn" href="{{ '/assets/resume.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fas fa-file-arrow-down"></i> Resume</a>
</div>

<div class="pf-grid">
  <div class="pf-card pf-stat"><b>CWES</b><span class="pf-meta">HTB certified web exploitation specialist</span></div>
  <div class="pf-card pf-stat"><b>Top 10%</b><span class="pf-meta">HTB Cyber Apocalypse 2026, out of ~6,700 teams</span></div>
  <div class="pf-card pf-stat"><b>Pro Lab</b><span class="pf-meta">Most of it completed</span></div>
</div>

## Story

I'm a mechanical engineering student at NIT Durgapur who moved into offensive security. **[One or two sentences on what pulled you in: the first box you rooted, a CTF, a bug. Write this part yourself.]**

Since then I've learned by doing: HTB machines and labs, CTFs, and building my own tools. I publish writeups here so the reasoning is on the page, not just the flag.
### How it came together

<div class="pf-snake">
  <div class="pf-sn">
    <div class="pf-tl-date">[YEAR]</div>
    <div class="pf-tl-title">Mechanical engineering</div>
    <p>[What first pointed you toward security.]</p>
  </div>
  <div class="pf-sn">
    <div class="pf-tl-date">[MONTH YEAR]</div>
    <div class="pf-tl-title">Google Cybersecurity Certificate</div>
    <p>[What it gave you.]</p>
  </div>
  <div class="pf-sn">
    <div class="pf-tl-date">[MONTH YEAR]</div>
    <div class="pf-tl-title">Hack The Box</div>
    <p>[The first box that clicked.]</p>
  </div>
  <div class="pf-sn">
    <div class="pf-tl-date">[MONTH YEAR]</div>
    <div class="pf-tl-title">HTB CWES</div>
    <p>[What it proved.]</p>
  </div>
  <div class="pf-sn">
    <div class="pf-tl-date">2026</div>
    <div class="pf-tl-title">Cyber Apocalypse, top 10%</div>
    <p>[What you solved.]</p>
  </div>
  <div class="pf-sn">
    <div class="pf-tl-date">2026</div>
    <div class="pf-tl-title">Recon framework and this blog</div>
    <p>[Why you started building publicly.]</p>
  </div>
</div>
## Featured projects

<div class="pf-grid">
  <a class="pf-card" href="https://github.com/0xdimitri/netcat" target="_blank" rel="noopener">
    <div class="pf-title">Netcat</div>
    <p>A Python reimplementation of core netcat functionality, built for network communication, remote command execution, and file transfer</p>
    <span class="pf-chip">Python</span><span class="pf-chip">Networking</span>
  </a>
  <a class="pf-card" href="https://github.com/0xdimitri/tcpproxy" target="_blank" rel="noopener">
    <div class="pf-title">tcpproxy</div>
    <p>A transparent TCP proxy for intercepting, logging, and modifying traffic between a client and a remote host.</p>
    <span class="pf-chip">Python</span><span class="pf-chip">Networking</span>
  </a>
  <!-- Add a card here only once the repo has a real README (C2, AD lab, payload framework) -->
</div>

## Certifications and training

<div class="pf-grid">

  
  <div class="pf-card">
    <a href="{{ '/assets/Coursera-DSTBWDZKOBSS.pdf' | relative_url }}" target="_blank" rel="noopener"><div class="pf-title">Google Cybersecurity Professional Certificate</div></a>
    <span class="pf-chip">Google</span>
    <span class="pf-chip">Certification</span>
    <span class="pf-chip done">Completed</span>
    <a href="https://coursera.org/verify/professional-cert/DSTBWDZKOBSS" target="_blank" rel="noopener"><span class="pf-chip done">verify</span></a>
  </div>
<a class="pf-card" href="#certifications-and-training"> <!-- target="_blank" rel="noopener"-->
    <div class="pf-title">Burp Suite Certified Practitioner (BSCP)</div>
    <span class="pf-chip">PortSwigger</span>
    <span class="pf-chip">Certification</span>
    <span class="pf-chip prog">In progress</span>
  </a>
<a class="pf-card" href="#certifications-and-training"> <!-- target="_blank" rel="noopener"-->
    <div class="pf-title">eLearnSecurity Junior Penetration Tester (eJPT)</div>
    <span class="pf-chip">INE Security</span>
    <span class="pf-chip">Certification</span>
    <span class="pf-chip prog">In progress</span>
</a>
  <div class="pf-card">
    <div class="pf-title">HTB CWES Path</div>
    <div class="pf-meta">Hack The Box</div>
    <span class="pf-chip">Training</span>
    <span class="pf-chip prog">In progress</span>
  </div>
</div>

## CTFs and achievements

<div class="pf-grid">
  <a class="pf-card" href="{{ '/assets/ctf-cert.pdf' | relative_url }}" target="_blank" rel="noopener">
    <div class="pf-title">HTB Cyber Apocalypse 2026</div>
    <span class="pf-chip done">Team Rank: 630/6744 </span>
    <p>Challenges across crypto, reversing, web, hardware, forensics, and OSINT.</p>
  </a>
  <!-- Add each CTF you want to list: name, placement, one line on what you solved -->
</div>

## Skills

<div class="pf-grid wide">
  <div class="pf-card pf-icons">
    <div class="pf-title">Languages</div>
    <img src="https://skillicons.dev/icons?i=py,bash,c,cpp,go,md&perline=6" alt="Languages">
  </div>
  <div class="pf-card pf-icons">
    <div class="pf-title">Platforms and tools</div>
    <img src="https://skillicons.dev/icons?i=kali,linux,windows,docker,git,github,vim,vscode,mysql,graphql&perline=5" alt="Platforms and tools">
  </div>
  <div class="pf-card" style="grid-column: 1 / -1;">
    <div class="pf-title">Offensive</div>
    <span class="pf-chip">Web app testing</span><span class="pf-chip">Recon and enumeration</span><span class="pf-chip">CTFs</span><span class="pf-chip">HTB machines and labs</span><span class="pf-chip">Burp Suite</span><span class="pf-chip">Nmap</span><span class="pf-chip">Nuclei</span>
  </div>
</div>

## Latest writeups

<div class="pf-grid">
{% for post in site.posts limit: 3 %}
  <a class="pf-card" href="{{ post.url | relative_url }}">
    <div class="pf-title">{{ post.title }}</div>
    <div class="pf-meta">{{ post.date | date: "%b %-d, %Y" }}{% if post.categories.size > 0 %} · {{ post.categories | join: ' / ' }}{% endif %}</div>
  </a>
{% endfor %}
  <a class="pf-card" href="{{ '/blog/' | relative_url }}">
    <div class="pf-title">All writeups <i class="fas fa-arrow-right"></i></div>
    <div class="pf-meta">HTB machines and CTF solutions</div>
  </a>
</div>

> Currently working toward eJPT, BSCP & Building a Custom C2 Framework.
{: .prompt-info }

## Contact

Open to offensive security internships. The fastest way to reach me is [email](mailto:you@example.com) or [LinkedIn](https://www.linkedin.com/in/YOUR-HANDLE).