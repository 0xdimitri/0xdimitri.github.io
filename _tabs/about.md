---
# the default layout is 'page'
icon: fas fa-info-circle
permalink: /
title: whoami
---

<style>
  .pf-lead { font-size: 1.15rem; color: var(--text-muted-color); margin: 0 0 1rem; }
  .pf-name { font-size: 2rem; font-weight: 700; color: var(--heading-color); margin: 0 0 .25rem; }
  .pf-name span.g { color: #9fef00; }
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
/*------------achieve list------------------*/
.pf-achieve-list { display: flex; flex-direction: column; gap: 1.4rem; margin: 1rem 0 2rem; }
.pf-achieve-item {
  display: flex; gap: 1rem; align-items: center;
}
.pf-achieve-icon {
  flex: 0 0 auto; width: 44px; height: 44px; border-radius: 50%;
  background: var(--card-bg, #1f1f1f); border: 1px solid var(--main-border-color, #333);
  display: flex; align-items: center; justify-content: center;
  color: var(--text-muted-color); font-size: 1.1rem;
}
.pf-achieve-title { font-weight: 700; color: var(--heading-color); margin: 0; line-height: 1.3; }
.pf-achieve-meta { font-size: .88rem; color: var(--text-muted-color); margin: .1rem 0 0; line-height: 1.3; }

.pf-modal { border: 0; padding: 0; width: min(960px, 94vw); height: 90vh; border-radius: .75rem; overflow: hidden;
  background: var(--main-bg, #1b1b1e); color: var(--text-color); }
.pf-modal[open] { display: flex; flex-direction: column; }
.pf-modal::backdrop { background: rgba(0,0,0,.75); backdrop-filter: blur(4px); }
.pf-modal-bar { display: flex; align-items: center; justify-content: space-between; gap: 1rem;
  padding: .6rem 1rem; border-bottom: 1px solid var(--main-border-color, #444); }
.pf-modal-bar > span { font-weight: 700; color: var(--heading-color); }
.pf-modal iframe { flex: 1; width: 100%; border: 0; background: #fff; }
button.pf-btn { background: transparent; cursor: pointer; font: inherit; font-weight: 600; margin: 0; }
.pf-sn {
  position: relative; padding: 1rem 1.1rem; border-radius: .75rem;
  border: 1px solid var(--main-border-color, #444);
  background: var(--card-bg, transparent);
}
 div.pf-sn:hover { border-color: #9fef00 !important; transform: translateY(-2px); }
  .pf-title { font-weight: 700; font-size: 1.05rem; color: var(--heading-color); margin-bottom: .25rem; }
  .pf-meta { font-size: .85rem; color: var(--text-muted-color); }
  .pf-sn p { margin: .5rem 0 .6rem; font-size: .92rem; }
  .pf-stat b { display: block; font-size: 1.5rem; color: var(--heading-color); }
  .pf-chip {
    display: inline-block; padding: .1rem .6rem; margin: .15rem .15rem 0 0;
    border-radius: 1rem; font-size: .78rem;
    border: 1px solid var(--main-border-color, #444);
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
    border: 1px solid var(--main-border-color, #1f1f1f) !important;
    background: var(--card-bg, transparent); color: inherit;
    text-decoration: none !important; transition: .15s;
  }
  .pf-card.pf-stat { line-height: 1.5; }
.pf-stat b { line-height: 1.2; }
  .pf-card, .pf-sn, .pf-proj-card { box-shadow: 6px 6px 15px rgba(0,0,0,.18); }
a.pf-card:hover, .pf-proj-card:hover { box-shadow: 0 6px 15px rgba(15, 27, 0, 0.28); }
div.pf-card:hover { box-shadow: 6px 6px 15px rgba(15, 27, 0,.28); }
a.pf-card:hover, .pf-proj-card:hover { border-color: #9fef00 !important; transform: translateY(-2px); }
div.pf-card:hover { border-color: #9fef00 !important; transform: translateY(-2px); }
  .pf-title { font-weight: 700; font-size: 1.05rem; color: var(--heading-color); margin-bottom: .25rem; }
  .pf-meta { font-size: .85rem; color: var(--text-muted-color); }
  .pf-card p { margin: .5rem 0 .6rem; font-size: .92rem; }
  .pf-stat b { display: block; font-size: 1.5rem; color: var(--heading-color); }
  .pf-chip {
    display: inline-block; padding: .1rem .6rem; margin: .15rem .15rem 0 0;
    border-radius: 1rem; font-size: .78rem;
    border: 1px solid var(--main-border-color, #444);
  }
  div.pf-card:hover { border-color: #9fef00 !important; transform: translateY(-2px); }
  
  .pf-chip.done { background: #9fef00; color: #111; border-color: #9fef00; font-weight: 600; }
  .pf-chip.prog { background: #f7fb03; color: #111; border-color: #f7fb03; font-weight: 600; }
  .pf-chip.ver { background: #1f3213; color: #bec49d; border-color: #1f3213; font-weight: 600; }
  .pf-skill { margin: 0 0 1rem; }
  .pf-skill > .pf-meta { display: block; margin-bottom: .3rem; font-weight: 600; }

/*--------------------------project-card---------------------------*/

.pf-proj-card {
  display: flex; flex-direction: column; overflow: hidden;
  border-radius: .75rem; border: 1px solid var(--main-border-color, #2a2a2a);
  background: var(--card-bg, transparent); text-decoration: none !important; color: inherit;
  transition: .15s;
}

.pf-proj-banner { margin: 0; border-radius: .75rem .75rem 0 0; }
.pf-proj-top { display: flex; align-items: center; justify-content: space-between; gap: .6rem; }
.pf-proj-right { display: flex; align-items: center; gap: .6rem; flex: 0 0 auto; }
.pf-proj-banner { width: 100%; height: 140px; object-fit: cover; display: block; }
.pf-proj-body { padding: 1.1rem 1.2rem; display: flex; flex-direction: column; flex: 1; }
.pf-proj-top { display: flex; align-items: flex-start; justify-content: space-between; gap: .6rem; }
.pf-proj-title { font-weight: 700; font-size: 1.05rem; color: var(--heading-color); line-height: 1.3; }
.pf-proj-ext { color: var(--text-muted-color); flex: 0 0 auto; margin-top: .2rem; text-decoration: none !important; }
.pf-proj-ext:hover { color: #9fef00; }
.pf-status {
  display: inline-flex; align-items: center; gap: .35rem; white-space: nowrap;
  padding: .15rem .65rem; border-radius: 1rem; font-size: .76rem; font-weight: 600;
  border: 1px solid currentColor;
}
.pf-status .dot { width: 6px; height: 6px; border-radius: 50%; background: currentColor; }
.pf-status.shipped { color: #9fef00ba; }
.pf-status.inprog { color: #5b5b5b; }
.pf-status.verify { color: #9fef00; }
.pf-proj-meta { font-size: .85rem; color: var(--text-muted-color); margin: .3rem 0 0; }
.pf-proj-desc { font-size: .9rem; margin: .7rem 0 0; line-height: 1.5; }
.pf-proj-tags { display: flex; flex-wrap: wrap; gap: .3rem; flex: 1 1 auto; }
.pf-proj-tags .pf-chip { margin: 0; }
.pf-proj-foot { display: flex; align-items: center; justify-content: space-between; gap: .8rem; margin-top: auto; padding-top: 1rem; }
.pf-proj-foot .pf-btn { flex: 0 0 auto; border: 1px solid #323232 !important; margin: 0; padding: .35rem .8rem; font-size: .85rem; }
.pf-proj-note { font-size: .82rem; color: var(--text-muted-color); font-style: italic; }

.pf-proj-grid { display: grid; gap: 1rem; margin: 1rem 0 1rem; }
.pf-proj-grid.cols-2 { grid-template-columns: repeat(2, 1fr); }
.pf-proj-grid.cols-3 { grid-template-columns: repeat(3, 1fr); }
@media (max-width: 760px) {
  .pf-proj-grid.cols-2, .pf-proj-grid.cols-3 { grid-template-columns: 1fr; }
}

/* rail draws in on scroll
.pf-sn::after { transform: scaleX(0); transition: transform 1.6s ease; }
.pf-sn:nth-child(1)::after, .pf-sn:nth-child(2)::after { transform-origin: left center; }
.pf-sn:nth-child(4)::after, .pf-sn:nth-child(5)::after { transform-origin: right center; }
.pf-sn.pf-seen::after { transform: scaleX(1); }
.pf-sn:nth-child(3)::before { transform: scaleY(0); transform-origin: top; transition: transform 1.6s ease; }
.pf-sn:nth-child(3).pf-seen::before { transform: scaleY(1); } */

/* scanline sweep on the straight connectors only */
@keyframes pf-scan { 0% { background-position: -40px 0; } 100% { background-position: 40px 0; } }
.pf-sn:nth-child(1)::after, .pf-sn:nth-child(2)::after,
.pf-sn:nth-child(4)::after, .pf-sn:nth-child(5)::after {
  background-color: var(--rail);
  background-image: linear-gradient(90deg, transparent, #9fef00, transparent);
  background-size: 200% 100%;
}
.pf-sn.pf-seen::after { animation: pf-scan 2.2s linear infinite; }

.pf-sn { cursor: pointer; }
.pf-sn p { display: none; } /* detail only lives in the modal now */
.pf-tl-toggle { float: right; color: var(--rail); font-weight: 700; }
.pf-sn.pf-active { border-color: #9fef00 !important; box-shadow: 0 0 0 2px rgba(159,239,0,.25), 6px 6px 15px rgba(0,0,0,.18); }

.pf-tl-modal {
  border: 1px solid rgba(159,239,0,.4); border-radius: 1rem; padding: 0;
  width: min(480px, 90vw); background: rgba(27,27,30,.2);
  backdrop-filter: blur(20px) saturate(180%); color: var(--text-color);
}
.pf-tl-modal::backdrop { background: rgba(0,0,0,.0); backdrop-filter: blur(3px); }
.pf-tl-modal-body { padding: 1.6rem; }
.pf-tl-modal-body .pf-tl-date { font-family: monospace; font-size: .8rem; color: var(--text-muted-color); }
.pf-tl-modal-body .pf-tl-title { font-size: 1.3rem; margin: .4rem 0 .8rem; color: var(--heading-color); }
.pf-tl-modal-body p { font-size: .95rem; line-height: 1.6; margin: 0; }
.pf-tl-close {
  position: absolute; top: .7rem; right: 1rem; background: none; border: none;
  color: var(--text-muted-color); font-size: 1.3rem; cursor: pointer;
}
.pf-tl-nav {
  display: flex; justify-content: space-between; align-items: center;
  padding: .8rem 1.2rem; border-top: 1px solid rgba(255,255,255,.08);
}

/* light mode override */
html[data-bs-theme="light"] .pf-tl-modal { background: rgba(255, 255, 255, 0.3); color: #1e1e1e; }
html[data-bs-theme="light"] .pf-tl-modal-body .pf-tl-date { color: #555; }
html[data-bs-theme="light"] .pf-tl-modal-body .pf-tl-title { color: #111; }
html[data-bs-theme="light"] .pf-tl-modal-body p { color: #1b1b1e; }
html[data-bs-theme="light"] .pf-tl-close { color: #333; }
html[data-bs-theme="light"] .pf-tl-nav { border-top-color: rgba(0,0,0,.08); }

/* buttons */
.pf-tl-nav button {
  appearance: none; -webkit-appearance: none; font: inherit;
  background: transparent; border: 1px solid rgba(159,239,0,.5); color: #669a00;
  border-radius: .5rem; padding: .4rem .9rem; cursor: pointer; font-weight: 600;
}
.pf-tl-nav button:disabled { opacity: .3; cursor: default; }
html[data-bs-theme="light"] .pf-tl-nav button { border-color: rgba(0,0,0,.3); color: #111; }

/*--------padding for mobile---------------*/


/*----------*/
.pf-proj-ext,
.pf-proj-ext:hover,
a:has(.pf-chip.ver),
a:has(.pf-chip.ver):hover,
.pf-chip.ver {
  text-decoration: none !important;
  border-bottom: none !important;
}
a:has(.pf-chip.done),
a:has(.pf-chip.done):hover,
.pf-chip.done {
  text-decoration: none !important;
  border-bottom: none !important;
}
a:has(.pf-chip.pf-stat),
a:has(.pf-chip.pf-stat):hover,
.pf-chip.done {
  text-decoration: none !important;
  border-bottom: none !important;
}
a:has(.pf-btn),
a:has(.pf-btn):hover,
.pf.btn {
  text-decoration: none !important;
  border-bottom: none !important;
  color: var(--text-color) !important;
}


</style>
<div class="pf-page" markdown="1">
<div class="pf-name">Hello, I'm Shibasis</div>
<p class="pf-lead">Penetration testing student with hands-on Hack The Box (HTB) and CTF experience. Developing a custom Command & Control (C2) framework with custom agent. Online as 0xdimitri</p>

<div>
  <a href="https://github.com/0xdimitri"  ><span class="pf-btn primary"><i class="fab fa-github"></i> GitHub</span></a>
  <a href="https://www.linkedin.com/in/shibasis-choudhury-b5a384312"  ><span class="pf-btn"><i class="fab fa-linkedin"></i> LinkedIn</span></a>
  <a href="mailto:shibasis271@gmail.com"><span class="pf-btn"><i class="fas fa-envelope"></i>Email</span></a>
  <a href="https://profile.hackthebox.com/profile/019d3802-7348-7256-bbca-dfa9b5ed2ad1?utm_medium=copy_url"  ><span class="pf-btn"><i class="fas fa-cube"></i>HTB</span></a>
  <a href="{{ '/blog' | relative_url }}"><span class="pf-btn"><i class="fa-solid fa-quote-left"></i>Blog</span></a>
  <a href="{{ '/assets/pdf/resume.pdf' | relative_url }}"
   data-pdf="{{ '/assets/pdf/resume.pdf' | relative_url }}" data-title="Resume"><span class="pf-btn"><i class="fas fa-file-arrow-down"></i> Resume</span></a>
</div>

<div class="pf-grid">
  <div class="pf-card pf-stat"><b>eJPT certified</b><span class="pf-meta">204089539 | 15-12-2026</span></div>
  <div class="pf-card pf-stat"><b>WebApplication Pentesting</b><span class="pf-meta"></span></div>
  <div class="pf-card pf-stat"><b>Malware Development</b><span class="pf-meta"></span></div>
</div>

## <b>Hello, friend.</b>

Yeah, I'm talking to you again, even though we both know you're just a process running in the back of my head. 

I know, another portfolio. Another clean UI, a few carefully curated links, and a polite little pitch about passion and synergy. Everyone loves a clean "About Me" page. A bold title, three bullet points, a polite little lie about passion and synergy. They package themselves like SaaS products and pray nobody reads the source code. You already know the default script, and frankly, it's exhausting. 


<!-- 
  So you actually opened the source. i guess you are cool enough to not be corporate enough.
  look i'm just a 20y old kid who is kind of obsessed with elliot and dreams to become as good as him before i reach his age. pls hire me i need to learn :) 
  -->



Here's what actually runs under the hood: I build things, I break them to see where they leak, and I fix the parts everyone else ignored because it wasn't in the spec. I don't care about vanity metrics or loud rooms. I care about clean architecture, quiet execution, and systems that don't collapse the second someone looks at them wrong. I am learning, breaking stuff, one stuff at a time.

Every system has a boot sequence. You don't get to the clean execution without seeing the early crashes, the rewrites, and the incremental patches. Here's the trace log up to now.


### <b>Trace log</b>

<div class="pf-snake">
  <div class="pf-sn" tabindex="0" role="button" aria-expanded="false">
  <div class="pf-tl-date">2011-2017 <span class="pf-tl-toggle">+</span></div>
  <div class="pf-tl-title">The Beginning</div>
  <p>I was 5 when I had my first desktop computer. My uncle gave it to me. It was a big box with Windows XP running on it. I deleted "My Computer" a few months later and then cried a lot cause I couldn't find it lol. Many things happened, I crashed my Windows a lot, and once I forgot my password and had to completely wipe everything off. It was a big deal for me; it felt like someone erased my world cause I made a mess. Fast forward to 2015, and I could boot up a new Windows using a USB on my own. yayy</p>
</div>
  <div class="pf-sn" tabindex="0" role="button" aria-expanded="false">
  <div class="pf-tl-date">2020-2022 <span class="pf-tl-toggle">+</span></div>
    <div class="pf-tl-title">The Spark</div>
    <p>It was COVID, and I was searching for new stuff to do (as we all were). Well, it is pretty evident what I found. I searched "learn hacking" and Udemy popped up. I completed it, and IT WAS FUN. But I did not continue it further cause it felt like what will I even do with this rn (I should have continued, but I played games,I'm sorry). I never left it tho; I always learnt small stuff here and there. Then I wanted to run Kali on bare metal, so I learned dual booting, and it was a nightmare as my motherboard didn't had the drivers. </p>
  </div>
  <div class="pf-sn" tabindex="0" role="button" aria-expanded="false">
  <div class="pf-tl-date">2025 <span class="pf-tl-toggle">+</span></div>
    <div class="pf-tl-title">College</div>
    <p>"My college discipline is Mechanical Engineering cause I'm stupid, I thought I would manage, so I chose a better college with a major I won't be following (it's common in India). I should have gone with the CS majors I was getting in some lower-tier NITs. Keeping all that aside, it was 1st yr, I was not really exploring; I pretty much knew what I wanted to do. I searched and found NetworkChuck and The Cyber Mentor, Heath had almost everything a beginner needs for Active Directory on his channel. (goldmine)</p>
  </div>
  <div class="pf-sn" tabindex="0" role="button" aria-expanded="false">
  <div class="pf-tl-date"> 2025 <span class="pf-tl-toggle">+</span></div>
    <div class="pf-tl-title">Mr Robot</div>
    <p>I don't think I need to explain after my intro before. I'm obsessed with Elliot. The amount of skill he possesses is of such massive scale I can only start to gauge its range. When I started watching Mr. Robot, it hit me like a bus every time that I love this field, I want to be in this, I want to learn, I want to grow, and I definitely want to be like him before I reach his age. That's the goal. I'm grateful I found this cause I enjoy the time I'm studying and learning cyber, and I want to learn more, and it's a great feeling doing the shit you love.</p>
  </div>
  
  <div class="pf-sn" tabindex="0" role="button" aria-expanded="false">
  <div class="pf-tl-date">Jan 2026<span class="pf-tl-toggle">+</span></div>
    <div class="pf-tl-title">Hack The Box</div>
    <p>This has to be the greatest resource for learning cybersecurity in a very addictive way. I am grateful to the Discord folks who recommended HTB so aggressively I had to check it out, and IT IS SO GOOOOOD. It is extremely addictive, and it is difficult to follow at first as I came from watching videos to now reading text. I got my academy subscription and started my first CWES path. It felt like I'm being introduced to a whole diff world rn, like really, just changing one ID can make the backend server think I'm some diff guy? Crazy.</p>
  </div>
  <div class="pf-sn" tabindex="0" role="button" aria-expanded="false">
  <div class="pf-tl-date">Apr 2026 <span class="pf-tl-toggle">+</span></div>
    <div class="pf-tl-title">PortSwigger & Projects</div>
    <p>After almost completing the CWES path, I learned there is a lot more I can learn that is not included in the academy subscription, i.e., in the PortSwigger Academy. I started completing labs I already knew from my CWES, and it has much more to offer in those topics as well, later new topics. I soon plan to take the BSCP exam. I did build some minor projects, but then I was like, can I build my own Metasploit (cause it was my first tool and it's cool)? Found out they are called C2 servers. rn I'm building one of mine. It's called Astra.</p>
  </div>
  </div>

## <b>Featured Projects & Writeups</b>

<div class="pf-proj-grid cols-2">

  <div class="pf-proj-card">
    <img class="pf-proj-banner" src="/assets/img/pw/img1.jpg" alt="Recon framework">
    <div class="pf-proj-body">
      <div class="pf-proj-top">
  <div class="pf-proj-title">Netcat</div>
  <div class="pf-proj-right">
    <span class="pf-status shipped"><span class="dot"></span>Shipped</span>
    <a class="pf-proj-ext" href="https://github.com/0xdimitri/netcat"><i class="fa-solid fa-arrow-right fa-rotate-by" style="--fa-rotate-angle: -45deg;"></i></a>
  </div>
</div>
      <div class="pf-proj-meta">Personal project · built from scratch</div>
      <p class="pf-proj-desc">A lightweight Python reimplementation of core netcat functionality, built for network communication, remote command execution, and file transfer during security testing and lab exercises.</p>
      <div class="pf-proj-foot">
        <div class="pf-proj-tags">
          <span class="pf-chip">Python</span><span class="pf-chip">Network</span><span class="pf-chip">Socket</span>
        </div>
        <a href="https://github.com/0xdimitri/netcat"><span class="pf-btn"><i class="fab fa-github"></i>Source</span></a>
      </div>
    </div>
  </div>

  <div class="pf-proj-card">
    <img class="pf-proj-banner" src="/assets/img/doubletake/img1.png" alt="Recon framework">
    <div class="pf-proj-body">
      <div class="pf-proj-top">
  <div class="pf-proj-title">DoubleTake - Hack The Box Walkthrough</div>
  <div class="pf-proj-right">
    <span class="pf-status shipped"><span class="dot"></span>Published</span>
    <a class="pf-proj-ext" href="/posts/doubletake/"  ><i class="fa-solid fa-arrow-right fa-rotate-by" style="--fa-rotate-angle: -45deg;"></i></a>
  </div>
</div>
      <div class="pf-proj-meta">Machine writeup</div>
      <p class="pf-proj-desc">A CVE-driven Hack The Box challenge centered on vulnerability chaining, leveraging an initial known exploit for Remote Code Execution (RCE) before pivoting into a second CVE for full privilege escalation.</p>
      <div class="pf-proj-foot">
        <div class="pf-proj-tags">
          <span class="pf-chip">ssh</span><span class="pf-chip">cve-2026-41567</span><span class="pf-chip">cve-2026-123158</span>
        </div>
        <a href="/posts/doubletake/"><span class="pf-btn"><i class="fa-solid fa-quote-left"></i>Writeup</span></a>
      </div>
    </div>
  </div>

  <div class="pf-proj-card">
    <div class="pf-proj-body">
      <div class="pf-proj-top">
       <div class="pf-proj-title">Astra - A Command & Control Framework</div>
       <div class="pf-proj-right">
      </div>
    </div>
      <div class="pf-proj-meta">Red team tooling · from scratch</div>
      <p class="pf-proj-desc">A custom-built Command and Control (C2) framework featuring a dedicated operator server and custom implant agent for secure tasking, session management, and encrypted communications. Engineered with a modular architecture to support external payload staging and custom execution loaders in controlled adversary simulation labs.</p>
      <div class="pf-proj-foot">
        <div class="pf-proj-tags">
          <span class="pf-chip">Adversary Simulation</span><span class="pf-chip">Python</span><span class="pf-chip">Cryptography</span><span class="pf-chip">Networking</span>
        </div>
        <span class="pf-status inprog"><span class="dot"></span>In progress</span>
      </div>
    </div>
  </div>

  <div class="pf-proj-card">
    <div class="pf-proj-body">
      <div class="pf-proj-top">
       <div class="pf-proj-title">SyscallCraft - A Modular Payload Development & EDR Evasion Toolkit</div>
       <div class="pf-proj-right">
      </div>
    </div>
      <div class="pf-proj-meta">Red team tooling · from scratch</div>
      <p class="pf-proj-desc">A standalone payload engineering and endpoint evasion toolkit focused on low-level Windows internals, direct/indirect syscalls, and binary obfuscation. Built to analyze static and behavioral detection mechanisms and integrate seamlessly as the payload delivery layer for the Astra C2 framework.</p>
      <div class="pf-proj-foot">
        <div class="pf-proj-tags">
          <span class="pf-chip">Malware Development</span><span class="pf-chip">Windows Internals</span><span class="pf-chip">Edr Evasion</span><span class="pf-chip">C</span>
        </div>
        <span class="pf-status inprog"><span class="dot"></span>In progress</span>
      </div>
    </div>
  </div>
</div>
    
<!-- <div class="pf-proj-grid cols-3">


  <div class="pf-proj-card">
    <img class="pf-proj-banner" src="/assets/img/pw/img4.jpg" alt="Recon framework">
    <div class="pf-proj-body">
      <div class="pf-proj-top">
       <div class="pf-proj-title">Recon framework</div>
    </div>
      <div class="pf-proj-meta">Red team tooling · from scratch</div>
      <p class="pf-proj-desc">Command-and-control framework with a custom agent.</p>
      <div class="pf-proj-foot">
        <div class="pf-proj-tags">
          <span class="pf-chip">Python</span><span class="pf-chip">Networking</span>
        </div>
            <span class="pf-status inprog"><span class="dot"></span>In progress</span>
      </div>
    </div>
  </div>

</div> -->

## <b>Certifications & Training</b>

<div class="pf-grid">

  <div class="pf-card">
    <div class="pf-title">eLearnSecurity Junior Penetration Tester (eJPT)</div>
    <span class="pf-chip">INE Security</span>
    <span class="pf-chip">Certification</span><br>
    <a href="{{ '/assets/pdf/ejpt.pdf' | relative_url }}"
   data-pdf="{{ '/assets/pdf/ejpt.pdf' | relative_url }}" data-title="eJPT Certificate"><span class="pf-chip done">view<i class="fa-solid fa-arrow-right fa-rotate-by" style="--fa-rotate-angle: -45deg;"></i></span></a>
    <a href="https://certs.ine.com/51e92134-4b81-4d50-8067-d896dc5e97c3#acc.WdIwqlbO"  ><span class="pf-chip ver">verify<i class="fa-solid fa-arrow-right fa-rotate-by" style="--fa-rotate-angle: -45deg;"></i></span></a>
  </div>
  <div class="pf-card">
    <div class="pf-title">Google Cybersecurity Professional Certificate</div>
    <span class="pf-chip">Google</span>
    <span class="pf-chip">Certification</span><br>
     <a href="{{ '/assets/pdf/Coursera-DSTBWDZKOBSS.pdf' | relative_url }}"
   data-pdf="{{ '/assets/pdf/Coursera-DSTBWDZKOBSS.pdf' | relative_url }}" data-title="Google Cybersecurity Professional Certificate"><span class="pf-chip done">view<i class="fa-solid fa-arrow-right fa-rotate-by" style="--fa-rotate-angle: -45deg;"></i></span></a>
    <a href="https://coursera.org/verify/professional-cert/DSTBWDZKOBSS"  ><span class="pf-chip ver">verify<i class="fa-solid fa-arrow-right fa-rotate-by" style="--fa-rotate-angle: -45deg;"></i></span></a>
  </div>
  <div class="pf-card">
     <div class="pf-title">Burp Suite Certified Practitioner (BSCP)</div>
    <span class="pf-chip">PortSwigger</span>
    <span class="pf-chip">Certification</span>
     <span class="pf-status inprog"><span class="dot"></span>In progress</span>
  </div>
  <div class="pf-card">
    <div class="pf-title">HTB CWES Path</div>
    <span class="pf-chip">Training</span>
    <span class="pf-status inprog"><span class="dot"></span>In progress</span>
  </div>
</div>

## <b>Achievements</b>

<div class="pf-achieve-list">
  <div class="pf-achieve-item">
    <div class="pf-achieve-icon"><i class="fas fa-trophy"></i></div>
    <div>
      <div class="pf-achieve-title">HTB Cyber Apocalypse 2026</div>
      <p class="pf-achieve-meta">Team Rank: 630/6,744</p>
    </div>
  </div>
</div>

## <b>Skills</b>

<div class="pf-grid wide">
  <div class="pf-card pf-icons">
    <div class="pf-title">Languages</div>
    <img src="https://skillicons.dev/icons?i=py,bash,c,cpp,go,md&perline=6" alt="Languages">
  </div>
  <div class="pf-card pf-icons">
    <div class="pf-title">Platforms and tools</div>
    <img src="https://skillicons.dev/icons?i=kali,linux,windows,docker,git,github,vim,vscode,mysql,graphql&perline=6" alt="Platforms and tools">
  </div>
  <div class="pf-card" style="grid-column: 1 / -1;">
    <div class="pf-title">Offensive</div>
    <span class="pf-chip">Web app testing</span><span class="pf-chip">Recon and enumeration</span><span class="pf-chip">CTFs</span><span class="pf-chip">HTB machines and labs</span><span class="pf-chip">Burp Suite</span><span class="pf-chip">Nmap</span><span class="pf-chip">Nuclei</span>
  </div>
</div>

## <b>Latest writeups</b>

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

<!-- Currently working toward eJPT, BSCP & Building a Custom C2 Framework.
{: .prompt-info }
-->
## Contact

Open to VAPT and offensive security internships. Reach me at my [email](mailto:shibasis271@gmail.com) or [LinkedIn](https://www.linkedin.com/in/shibasis-choudhury-b5a384312).

<dialog class="pf-modal" id="pf-modal">
  <div class="pf-modal-bar">
    <span id="pf-modal-title"></span>
    <div>
      <a class="pf-btn" id="pf-modal-dl" href="#" download><i class="fas fa-download"></i> Download</a>
      <button class="pf-btn" id="pf-modal-close" type="button"><i class="fas fa-xmark"></i> Close</button>
    </div>
  </div>
  <iframe id="pf-modal-frame" title="PDF viewer"></iframe>
</dialog>
<dialog class="pf-tl-modal" id="pf-tl-modal">
  <button class="pf-tl-close" id="pf-tl-close" type="button">&times;</button>
  <div class="pf-tl-modal-body" id="pf-tl-modal-body"></div>
  <div class="pf-tl-nav">
    <button id="pf-tl-prev" type="button">&larr; Prev</button>
    <button id="pf-tl-next" type="button">Next &rarr;</button>
  </div>
</dialog>
<script>
(function () {
  var m = document.getElementById('pf-modal');
  var f = document.getElementById('pf-modal-frame');
  var dl = document.getElementById('pf-modal-dl');
  function close() {
    m.close();
  }
  document.addEventListener('click', function (e) {
    var a = e.target.closest('a[data-pdf]');
    if (!a || window.matchMedia('(max-width: 760px)').matches) return;
    e.preventDefault();
    document.getElementById('pf-modal-title').textContent = a.dataset.title || '';
    if (dl && a.dataset.pdf) {
      dl.href = a.dataset.pdf;
    }
    f.src = a.dataset.pdf + '#toolbar=0&navpanes=0';
    m.showModal();
  });
  document.getElementById('pf-modal-close').onclick = close;
  m.addEventListener('click', function (e) {
    if (e.target === m) close();
  });
  m.addEventListener('close', function () {
    f.src = 'about:blank';
  });
})();
</script>
<script>
(function () {
  var el = document.querySelector('.pf-name');
  if (!el || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  var map = { a: ['4','@'], e: ['3'], i: ['1','!'], o: ['0'], s: ['5','$'], t: ['7'], l: ['1'], b: ['8','6'] };
  var text = el.textContent.trim();
  el.setAttribute('aria-label', text);
  el.innerHTML = text.split('').map(function (c) {
    return '<span aria-hidden="true" data-c="' + c + '">' + c + '</span>';
  }).join('');
  var spans = Array.prototype.filter.call(el.children, function (s) {
    return map[s.dataset.c.toLowerCase()];
  });
  var queue = [], last = null;
function refill() {
  queue = spans.slice();
  for (var i = queue.length - 1; i > 0; i--) {
    var j = Math.floor(Math.random() * (i + 1)), tmp = queue[i];
    queue[i] = queue[j]; queue[j] = tmp;
  }
  var n = queue.length - 1;
  if (n > 0 && queue[n] === last) { var t2 = queue[0]; queue[0] = queue[n]; queue[n] = t2; }
}
function glitch() {
  if (!queue.length) refill();
  var s = queue.pop(); last = s;
  var opts = map[s.dataset.c.toLowerCase()];
  s.textContent = opts[Math.floor(Math.random() * opts.length)];
  s.classList.add('g');
  setTimeout(function () { s.textContent = s.dataset.c; s.classList.remove('g'); }, 1500 + Math.random() * 250);
  setTimeout(glitch, 2000 + Math.random() * 1200);
}
  if (spans.length) glitch();
})();
</script>
<script>
(function () {
  var nodes = Array.prototype.slice.call(document.querySelectorAll('.pf-sn'));
  if (!nodes.length) return;
  var modal = document.getElementById('pf-tl-modal');
  var body = document.getElementById('pf-tl-modal-body');
  var prevBtn = document.getElementById('pf-tl-prev');
  var nextBtn = document.getElementById('pf-tl-next');
  var idx = 0;

  function render(i) {
    idx = i;
    var n = nodes[i];
    var date = n.querySelector('.pf-tl-date').childNodes[0].textContent.trim();
    var title = n.querySelector('.pf-tl-title').textContent;
    var desc = n.querySelector('p') ? n.querySelector('p').textContent : '';
    body.innerHTML = '<div class="pf-tl-date">' + date + '</div><div class="pf-tl-title">' + title + '</div><p>' + desc + '</p>';
    nodes.forEach(function (x) { x.classList.remove('pf-active'); });
    n.classList.add('pf-active');
    prevBtn.disabled = i === 0;
    nextBtn.disabled = i === nodes.length - 1;
  }

  nodes.forEach(function (n, i) {
    n.addEventListener('click', function () { render(i); modal.showModal(); });
    n.addEventListener('keydown', function (e) { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); render(i); modal.showModal(); } });
  });
  prevBtn.addEventListener('click', function () { if (idx > 0) render(idx - 1); });
  nextBtn.addEventListener('click', function () { if (idx < nodes.length - 1) render(idx + 1); });
  document.getElementById('pf-tl-close').onclick = function () { modal.close(); };
  modal.addEventListener('click', function (e) { if (e.target === modal) modal.close(); });
  modal.addEventListener('close', function () { nodes.forEach(function (x) { x.classList.remove('pf-active'); }); });
})();
</script>
</div>