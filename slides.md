
<!-- .slide: data-background-image="images/image_title.jpg" data-background-opacity="0.15" -->

<div style="margin-top:120px"></div>

<h2 style="font-size:2.3em; margin-bottom:0.25em;">Same Loop, <span class="accent">Faster Clock</span></h2>

#### What AI Changes, and Does Not Change, in How Science Gets Done

<p style="font-size: 0.9em; opacity: 0.8; margin-top: 1.2em;">Narahara Chari Dingari, Ph.D.</p>
<p style="font-size: 0.6em; font-weight:600; color:#aaaaaa; margin-top: 0.2em;">Department of Data Science, Worcester Polytechnic Institute</p>

Note:
Good afternoon, everyone, and thank you for having me. I'm Chari Dingari, and I want to spend the next forty-five minutes on a claim that I hope will feel less like a pitch and more like common sense. The way we do science is a loop: a question, a look at prior art, a hypothesis, a test, a write-up, criticism, and then the next question. That loop is centuries old. What is new is the clock speed. AI can shorten almost every turn of the loop, but it does not remove a single stage, and it does not shrink the one job that is ours, which is verification. We'll start with how we work today, without AI, and where the hours and friction go. Then we'll walk the loop stage by stage, with examples from physics, chemistry, math, and biology. We'll finish with pitfalls and a few habits you can adopt on Monday. Please interrupt me whenever something doesn't match your experience.

---

<!-- .slide: data-transition="slide-in slide-out" data-visibility="hidden" -->

<h2 style="font-size: 1.3em;">Einstein is my <span class="accent">Academic</span> Ancestor</h2>

<div class="ancestry-container">
    <div class="ancestry-flow">
        <!-- Row 1 -->
        <div class="a-row">
            <div class="a-node highlight a-fade-1">
                <img class="a-avatar" loading="lazy" src="images/einstein.png">
                <div class="a-name">Albert Einstein</div>
                <div class="a-org">Princeton University</div><div class="a-nobel">Nobel Laureate</div>
            </div>
            <div class="a-arrow a-fade-2"><i class="fa-solid fa-arrow-right"></i><span class="a-relation-text">PostDoc</span></div>
            <div class="a-node a-fade-3">
                <img class="a-avatar" loading="lazy" src="images/stern.png">
                <div class="a-name">Otto Stern</div>
                <div class="a-org">University of Hamburg</div><div class="a-nobel">Nobel Laureate</div>
            </div>
            <div class="a-arrow a-fade-4"><i class="fa-solid fa-arrow-right"></i><span class="a-relation-text">PostDoc</span></div>
            <div class="a-node a-fade-5">
                <img class="a-avatar" loading="lazy" src="images/rabi.png">
                <div class="a-name">Isidor Isaac Rabi</div>
                <div class="a-org">Columbia University</div><div class="a-nobel">Nobel Laureate</div>
            </div>
            <div class="a-arrow a-fade-6"><i class="fa-solid fa-arrow-right"></i><span class="a-relation-text">Ph.D.</span></div>
            <div class="a-node a-fade-7">
                <img class="a-avatar" loading="lazy" src="images/zeiger.png">
                <div class="a-name">Herbert J. Zeiger</div>
                <div class="a-org">MIT</div>
            </div>
        </div>
        <!-- Turn around connector -->
        <div class="a-turn a-fade-8">
             <div class="a-arrow"><i class="fa-solid fa-arrow-down"></i><span class="a-relation-text">PostDoc</span></div>
        </div>
        <!-- Row 2 -->
        <div class="a-row">
            <div class="a-node highlight a-fade-15">
                <img class="a-avatar" loading="lazy" src="images/chari.jpg" style="object-position: center;">
                <div class="a-name">Narahara Chari Dingari</div>
                <div class="a-org">MIT</div>
            </div>
            <div class="a-arrow a-fade-14"><i class="fa-solid fa-arrow-left"></i><span class="a-relation-text">PostDoc</span></div>
            <div class="a-node a-fade-13">
                <img class="a-avatar" loading="lazy" src="images/feld.png">
                <div class="a-name">Michael Stephen Feld</div>
                <div class="a-org">MIT</div>
            </div>
            <div class="a-arrow a-fade-12"><i class="fa-solid fa-arrow-left"></i><span class="a-relation-text">Ph.D.</span></div>
            <div class="a-node a-fade-11">
                <img class="a-avatar" loading="lazy" src="images/javan.png">
                <div class="a-name">Ali Mortimer Javan</div>
                <div class="a-org">MIT</div>
            </div>
            <div class="a-arrow a-fade-10"><i class="fa-solid fa-arrow-left"></i><span class="a-relation-text">Ph.D.</span></div>
            <div class="a-node a-fade-9">
                <img class="a-avatar" loading="lazy" src="images/townes.png">
                <div class="a-name">Charles Hard Townes</div>
                <div class="a-org">UC Berkeley</div><div class="a-nobel">Nobel Laureate</div>
            </div>
        </div>
    </div>
</div>
Note:
Before the content, a quick look at where I come from, scientifically. This is my academic lineage: Einstein, Stern, Rabi, Zeiger, Townes, Javan, Feld, and then me. I'm not showing it to name-drop. I'm showing it because each of those generations picked up the best new instruments of its time, whether that was a new kind of spectroscopy, the maser and the laser, or lasers applied to biology, and none of them skipped the loop. They still asked a question, checked what was known, made a hypothesis, tested it, wrote it up, and faced criticism. Knowledge compounds across generations because each person stands on a verified base and hands over a slightly better one. That is the idea I want you to hold onto today. AI is the next instrument in that line, and the obligation to hand on something verified does not change.

---

<!-- .slide: data-transition="slide-in slide-out" data-visibility="hidden" data-journey-map="true" -->

<h2 style="font-size: 1.3em;">From Quantum Physics to AI Leadership</h2>
<br>
<div class="ancestry-container" style="margin-top: -30px;">
<style>
.wide-mode .a-row { gap: 15px; }
.wide-mode .a-arrow { margin: 0 35px; }
</style>
<div class="ancestry-flow wide-mode" style="zoom: 0.90; padding-bottom: 20px;">
<!-- Row 0: Education -->
<div class="a-row">
<div class="a-node a-fade-1">
<img class="a-avatar bg-white-logo" src="images/osmania.png" style="padding: 0; object-fit: contain;">
<div class="a-name">Osmania University</div>
<div class="a-org">B.Sc. Math, Physics, Chemistry</div>
</div>
<div class="a-arrow a-fade-2"><i class="fa-solid fa-arrow-right"></i></div>
<div class="a-node a-fade-3">
<img class="a-avatar bg-white-logo" src="images/logo_uoh.png" style="padding: 0; object-fit: contain;">
<div class="a-name">University of Hyderabad</div>
<div class="a-org">M.Sc. Quantum Physics</div>
</div>
<div class="a-arrow a-fade-4"><i class="fa-solid fa-arrow-right"></i></div>
<div class="a-node a-fade-5">
<img class="a-avatar bg-white-logo" src="images/logo_uri.png">
<div class="a-name">University of Rhode Island</div>
<div class="a-org">Ph.D. Physics</div>
</div>
</div>

<div class="a-turn a-fade-6" style="align-self: flex-end; margin-right: 190px; margin-top: 45px; transform: rotate(32deg);">
<div class="a-arrow"><i class="fa-solid fa-arrow-down"></i></div>
</div>

<!-- Row 1: Early Career -->
<div class="a-row">
<div class="a-node a-fade-13">
<img class="a-avatar bg-white-logo" src="images/prudential.png">
<div class="a-name">Prudential</div>
<div class="a-org">Director</div>
</div>
<div class="a-arrow a-fade-12"><i class="fa-solid fa-arrow-left"></i></div>
<div class="a-node a-fade-11">
<img class="a-avatar bg-white-logo" src="images/logo_dell.png">
<div class="a-name">Dell EMC</div>
<div class="a-org">Analytics Lead</div>
</div>
<div class="a-arrow a-fade-10"><i class="fa-solid fa-arrow-left"></i></div>
<div class="a-node a-fade-9">
<img class="a-avatar bg-white-logo" src="images/mit.png">
<div class="a-name">MIT</div>
<div class="a-org">PostDoc</div>
</div>
<div class="a-arrow a-fade-8"><i class="fa-solid fa-arrow-left"></i></div>
<div class="a-node a-fade-7">
<img class="a-avatar bg-white-logo" src="images/logo_harvard.png">
<div class="a-name">Harvard</div>
<div class="a-org">PostDoc</div>
</div>
</div>

<div class="a-turn a-fade-14" style="align-self: flex-start; margin-left: 65px; margin-top: 90px; transform: rotate(-25deg);">
<div class="a-arrow"><i class="fa-solid fa-arrow-down"></i></div>
</div>

<!-- Row 2: Leadership -->
<div class="a-row">
<div class="a-node a-fade-15">
<img class="a-avatar bg-white-logo" src="images/logo_dnb_official.png">
<div class="a-name">Dun & Bradstreet</div>
<div class="a-org">Sr Director</div>
</div>
<div class="a-arrow a-fade-16"><i class="fa-solid fa-arrow-right"></i></div>
<div class="a-node a-fade-17">
<img class="a-avatar bg-white-logo" src="images/logo_db.png">
<div class="a-name">Deutsche Bank</div>
<div class="a-org">Head of Data Science</div>
</div>
<div class="a-arrow a-fade-18"><i class="fa-solid fa-arrow-right"></i></div>
<div class="a-node highlight a-fade-19">
<img class="a-avatar bg-white-logo" src="images/powerlytics.png">
<div class="a-name">Powerlytics</div>
<div class="a-org">Chief Data & Analytics Officer</div>
</div>
<div class="a-arrow a-fade-20"><i class="fa-solid fa-arrow-right"></i><span class="a-relation-text" style="top: -20px;">Current</span></div>
<div class="a-node highlight a-fade-21" style="width: 280px; margin-left: 20px;">
<img class="a-avatar bg-white-logo" src="images/chari.jpg" style="padding: 0; object-fit: cover;">
<div class="a-name" style="white-space: nowrap; font-size: 0.55em;">Narahara Chari Dingari, Ph.D.</div>
<div class="a-org">CDAO & Board Member</div>
</div>
</div>

<div class="a-turn a-fade-22" style="align-self: flex-end; margin-right: 250px; margin-top: -44px; margin-bottom: -38px;">
<div class="a-arrow"><i class="fa-solid fa-arrow-down"></i><span class="a-relation-text" style="display: inline-block; margin-top: 8px;">Advisory</span></div>
</div>

<!-- Row 3: Advisory -->
<div class="a-row" style="transform: translateX(190px); margin-top: 12px;">
<div class="a-node a-fade-27">
<img class="a-avatar bg-white-logo" src="images/logo_fullsail_official.png">
<div class="a-name">Full Sail Univ</div>
<div class="a-org">Board Member</div>
</div>
<div class="a-arrow a-fade-26"><i class="fa-solid fa-plus"></i></div>
<div class="a-node a-fade-25">
<img class="a-avatar bg-white-logo" src="images/logo_datacamp.png">
<div class="a-name">DataCamp</div>
<div class="a-org">Advisory Board</div>
</div>
<div class="a-arrow a-fade-24"><i class="fa-solid fa-plus"></i></div>
<div class="a-node a-fade-23">
<img class="a-avatar bg-white-logo" src="images/logo_wpi.png">
<div class="a-name">WPI</div>
<div class="a-org">Adjunct Professor</div>
</div>
<div class="a-arrow a-fade-24"><i class="fa-solid fa-plus"></i></div>
<div class="a-node a-fade-23">
<img class="a-avatar bg-white-logo" src="images/logo_aiready.png">
<div class="a-name">AI Ready Veteran</div>
<div class="a-org">Advisory Board</div>
</div>
</div>
</div>
</div>
Note:
A short word on why I care about this. I started as a physicist: a BSc at Osmania, an MSc in quantum physics at the University of Hyderabad, a PhD in physics at URI, then postdoctoral work at Harvard and MIT. After that I moved into industry, at Dell EMC, Prudential, Dun & Bradstreet, and Deutsche Bank, and later as chief data and analytics officer at Powerlytics. Today I teach as an adjunct in data science at WPI and sit on a few advisory boards. Across all of those jobs the same discipline kept paying off: state the question sharply, check what is already known, form a testable hypothesis, test it honestly, and let others attack it. A bank and a spectroscopy lab turn out to share the same loop. So when AI tools arrived, I looked at them as a physicist would, asking which stage they speed up and which checks they leave untouched.

---

<div class="sl" data-id="summary"><div class="kick">Executive summary</div><h2 class="t wide">AI speeds every turn of an old research loop, so <span class="accent">verification</span> becomes the bottleneck</h2><div class="grow" style="flex-direction:column;gap:22px">
<div class="pill3">
<div class="pc"><div class="pn">1 · Discover</div><div class="pt">AI widens the search across fields and vocabularies</div><div class="pv"><i class="fa-solid fa-shield-halved"></i> "No prior work found" is still only a search result</div></div>
<div class="pc"><div class="pn">2 · Do</div><div class="pt">AI drafts derivations, protocols, simulations and analysis code</div><div class="pv"><i class="fa-solid fa-shield-halved"></i> Trust rises only with checks: limits, known answers, formal proof</div></div>
<div class="pc"><div class="pn">3 · Disseminate &amp; serve</div><div class="pt">AI drafts papers, grants, feedback and course material</div><div class="pv"><i class="fa-solid fa-shield-halved"></i> Funders and journals hold you accountable; review material stays private</div></div>
</div>
<div class="gband"><i class="fa-solid fa-user-check"></i><span><b>What does not change:</b> you decide what is true, what is new, and what is yours to sign.</span></div>
</div></div>
Note:
This is the whole talk on one slide, so if you remember nothing else, remember this. The research loop we all run is centuries old, and AI is the newest instrument that speeds up each turn of it. It does that in three places. In discovery, it widens the search for questions and prior art, but a search that finds nothing is still just a search result. In doing the work, it drafts derivations, protocols, simulation code and analysis pipelines, but our trust in any of that should rise only as it passes checks. And in disseminating and serving, writing, grants, advising, teaching and refereeing, it drafts faster, while funders and journals make clear that we stay accountable. What does not change is the part that makes it science: deciding what is true, what is new, and what we are willing to put our name on. The rest of the talk proves each of these three points.

---

<div class="sl" data-id="hook"><div class="trk"><span class="on">The loop</span><span class="">Today</span><span class="">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Judging whether an idea is <span class="accent">new</span> is an old job; only the instruments change</h2><div class="grow" style="gap:46px;zoom:1.18">
<div class="panel" style="text-align:center;max-width:330px;flex:none;width:330px"><img src="images/einstein.png" style="width:150px;height:150px;border-radius:50%;object-fit:cover;object-position:top;border:4px solid rgba(255,255,255,0.25);margin:0 auto 12px;display:block"><div class="lab" style="text-align:center">1902 · Bern</div><div class="txt" style="font-size:26px;color:#fff">Einstein, patent examiner</div><div class="bigl">Read a claim, decide what is known, judge what is new, by hand</div></div>
<div class="tl"><div class="tli"><div class="tly">1665</div><span class="tld"><i class="fa-solid fa-scroll"></i></span><div class="tlt">First scientific journals</div></div><div class="tli"><div class="tly">1945</div><span class="tld"><i class="fa-solid fa-diagram-project"></i></span><div class="tlt">Bush imagines the memex</div></div><div class="tli"><div class="tly">1964</div><span class="tld"><i class="fa-solid fa-quote-right"></i></span><div class="tlt">Science Citation Index</div></div><div class="tli"><div class="tly">1991</div><span class="tld"><i class="fa-solid fa-server"></i></span><div class="tlt">arXiv opens for preprints</div></div><div class="tli now"><div class="tly">Today</div><span class="tld"><i class="fa-solid fa-microchip"></i></span><div class="tlt">AI assistants enter the loop</div></div></div>
</div><div class="foot">Sources: IGE Bern (Einstein history); Royal Society; The Atlantic 1945; Science 1964; arXiv</div></div>
Note:
Here is a story I like. In June 1902 Einstein was appointed Technical Expert, class III, at the Swiss Federal Office for Intellectual Property in Bern. He started work on 23 June, and within about a month he was examining inventions for patentability. That job is the prior-art stage of our loop: read a claim, decide what is already known, and judge whether anything is genuinely new, done with paper files and careful reading. And we have sped that job up before. The Journal des Sçavans and the Philosophical Transactions both began in 1665; I won't claim peer review started then, because formal external refereeing became standard much later. In 1945 Vannevar Bush described the memex in The Atlantic. In 1964 Eugene Garfield introduced the Science Citation Index. In August 1991 Paul Ginsparg started arXiv at Los Alamos. Each instrument compressed a stage. None removed the need for judgment, and AI assistants are the newest entry on this line, not a new line.

Sources: https://www.ige.ch/en/about-us/the-history-of-the-ipi/einstein/einstein-at-the-patent-office ; https://www.ige.ch/en/about-us/the-history-of-the-ipi/einstein/faq ; https://royalsociety.org/journals/publishing-activities/publishing350/history-philosophical-transactions/ ; https://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/303881/ ; https://www.science.org/doi/10.1126/science.144.3619.649 ; https://info.arxiv.org/about/reports/whitepaper.html

---

<div class="sl" data-id="loop"><div class="trk"><span class="on">The loop</span><span class="">Today</span><span class="">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Every project still turns the same <span class="accent">six-stage loop</span>; AI adds no new stage</h2><div class="lp" style="position:relative;width:1180px;height:570px"><svg width="1180" height="570" viewBox="0 0 1180 570"><defs><marker id="ah" markerWidth="10" markerHeight="10" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6" fill="rgba(255,255,255,0.45)"/></marker></defs><circle cx="590" cy="285" r="253" fill="none" stroke="rgba(0,229,255,0.35)" stroke-width="2" stroke-dasharray="6 8"/><g class="lp-outer" transform="rotate(-90 590 285)"><circle class="lp-ring-trail" cx="590" cy="285" r="253" pathLength="1"/><circle class="lp-ring-head" cx="590" cy="285" r="253" pathLength="1"/></g><circle cx="590" cy="285" r="205" fill="none" stroke="rgba(255,255,255,0.18)" stroke-width="3"/><path d="M699.4,111.5 l13.4,0.8" stroke="none"/><polygon points="700.3,112.0 689.0,113.5 696.0,101.4" fill="rgba(255,255,255,0.45)"/><path d="M795.0,293.0 l6.0,12.0" stroke="none"/><polygon points="795.0,294.0 788.0,285.0 802.0,285.0" fill="rgba(255,255,255,0.45)"/><path d="M685.6,466.5 l-7.4,11.2" stroke="none"/><polygon points="684.7,467.0 689.0,456.5 696.0,468.6" fill="rgba(255,255,255,0.45)"/><path d="M480.6,458.5 l-13.4,-0.8" stroke="none"/><polygon points="479.7,458.0 491.0,456.5 484.0,468.6" fill="rgba(255,255,255,0.45)"/><path d="M385.0,277.0 l-6.0,-12.0" stroke="none"/><polygon points="385.0,276.0 392.0,285.0 378.0,285.0" fill="rgba(255,255,255,0.45)"/><path d="M494.4,103.5 l7.4,-11.2" stroke="none"/><polygon points="495.3,103.0 491.0,113.5 484.0,101.4" fill="rgba(255,255,255,0.45)"/><g class="lp-arcs"><path class="lp-arc" data-i="0" pathLength="1" d="M636.1,85.3 A205,205 0 0 1 739.9,145.2"/><path class="lp-arc" data-i="1" pathLength="1" d="M786.0,225.1 A205,205 0 0 1 786.0,344.9"/><path class="lp-arc" data-i="2" pathLength="1" d="M739.9,424.8 A205,205 0 0 1 636.1,484.7"/><path class="lp-arc" data-i="3" pathLength="1" d="M543.9,484.7 A205,205 0 0 1 440.1,424.8"/><path class="lp-arc" data-i="4" pathLength="1" d="M394.0,344.9 A205,205 0 0 1 394.0,225.1"/><path class="lp-arc" data-i="5" pathLength="1" d="M440.1,145.2 A205,205 0 0 1 543.9,85.3"/></g></svg><div class="lp-g" data-i="0"><div class="lp-node" style="position:absolute;left:552px;top:42px;width:76px;height:76px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;"><i class="fa-solid fa-circle-question"></i></div><div style="position:absolute;left:660px;top:50px;width:260px;text-align:left"><div class="lp-lab" style="font-size:30px;font-weight:900">Question</div><div style="font-size:21px;color:#aaaaaa;font-weight:600">What do we ask?</div></div></div><div class="lp-g" data-i="1"><div class="lp-node" style="position:absolute;left:730px;top:144px;width:76px;height:76px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;"><i class="fa-solid fa-book-open"></i></div><div style="position:absolute;left:838px;top:152px;width:260px;text-align:left"><div class="lp-lab" style="font-size:30px;font-weight:900">Prior art</div><div style="font-size:21px;color:#aaaaaa;font-weight:600">What's known?</div></div></div><div class="lp-g" data-i="2"><div class="lp-node" style="position:absolute;left:730px;top:350px;width:76px;height:76px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;"><i class="fa-solid fa-lightbulb"></i></div><div style="position:absolute;left:838px;top:358px;width:260px;text-align:left"><div class="lp-lab" style="font-size:30px;font-weight:900">Hypothesis</div><div style="font-size:21px;color:#aaaaaa;font-weight:600">What might hold?</div></div></div><div class="lp-g" data-i="3"><div class="lp-node" style="position:absolute;left:552px;top:452px;width:76px;height:76px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;"><i class="fa-solid fa-flask-vial"></i></div><div style="position:absolute;left:460px;top:534px;width:260px;text-align:center"><div class="lp-lab" style="font-size:30px;font-weight:900">Test</div><div style="font-size:21px;color:#aaaaaa;font-weight:600">Experiment, compute, prove</div></div></div><div class="lp-g" data-i="4"><div class="lp-node" style="position:absolute;left:374px;top:350px;width:76px;height:76px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;"><i class="fa-solid fa-pen-nib"></i></div><div style="position:absolute;left:82px;top:358px;width:260px;text-align:right"><div class="lp-lab" style="font-size:30px;font-weight:900">Write</div><div style="font-size:21px;color:#aaaaaa;font-weight:600">Make it legible</div></div></div><div class="lp-g" data-i="5"><div class="lp-node" style="position:absolute;left:374px;top:144px;width:76px;height:76px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;"><i class="fa-solid fa-scale-balanced"></i></div><div style="position:absolute;left:82px;top:152px;width:260px;text-align:right"><div class="lp-lab" style="font-size:30px;font-weight:900">Criticism</div><div style="font-size:21px;color:#aaaaaa;font-weight:600">Others attack it</div></div></div><div class="lp-center" style="position:absolute;left:420px;top:245px;width:340px;text-align:center"><div style="font-size:15px;letter-spacing:0.2em;color:#00e5ff;font-weight:700;text-transform:uppercase">Around the loop</div><div style="font-size:21px;color:#ddd;font-weight:700;line-height:1.25;margin-top:6px">Advising, teaching, service surround every turn</div></div></div></div>
Note:
This is the frame for the whole talk. A question, then prior art, then a hypothesis, then a test. After the test you write, you face criticism, and the criticism produces the next question. Whether you work on lemmas, ligands, lattices, or lineages, you recognize this loop. Notice the ring around it. Nobody runs this loop in isolation: we advise students, teach courses, referee papers, and sit on committees, and those duties compete for the same hours as the loop itself. I'll use this diagram as a map. In Act 1 we'll see where time and friction go today. In Act 2 we'll go stage by stage and ask three questions of each one: what is the situation today, what can AI do there, and what must you still verify. The loop is the constant, and the clock speed is the variable. AI does not add a seventh stage or remove one; it changes how fast we go around.

---

<div class="sl" data-id="today"><div class="trk"><span class="">The loop</span><span class="on">Today</span><span class="">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Today the loop gets the leftovers: <span class="accent">3%</span> of a weekday goes to primary research</h2><div class="grow" style="gap:40px">
<div style="zoom:0.95"><div style="text-align:left"><div style="font-size:17px;color:#888;font-weight:700;letter-spacing:0.12em;text-transform:uppercase;margin-bottom:6px;margin-left:244px">Share of a weekday's work</div><div style="display:flex;align-items:center;gap:14px;margin:10px 0"><div style="width:230px;text-align:right;font-size:22px;font-weight:700;color:#ddd">Teaching</div><div style="height:40px;width:525px;background:rgba(255,255,255,0.28);border-radius:4px;"></div><div style="font-size:24px;font-weight:900;color:#fff">35%</div></div><div style="display:flex;align-items:center;gap:14px;margin:10px 0"><div style="width:230px;text-align:right;font-size:22px;font-weight:700;color:#ddd">Meetings</div><div style="height:40px;width:255px;background:rgba(255,255,255,0.28);border-radius:4px;"></div><div style="font-size:24px;font-weight:900;color:#fff">17%</div></div><div style="display:flex;align-items:center;gap:14px;margin:10px 0"><div style="width:230px;text-align:right;font-size:22px;font-weight:700;color:#ddd">Email</div><div style="height:40px;width:195px;background:rgba(255,255,255,0.28);border-radius:4px;"></div><div style="font-size:24px;font-weight:900;color:#fff">13%</div></div><div style="display:flex;align-items:center;gap:14px;margin:10px 0"><div style="width:230px;text-align:right;font-size:22px;font-weight:700;color:#00e5ff">Primary research</div><div style="height:40px;width:45px;background:#00e5ff;border-radius:4px;box-shadow:0 0 18px rgba(0,229,255,0.6);"></div><div style="font-size:24px;font-weight:900;color:#00e5ff">3%</div></div><div style="display:flex;align-items:center;gap:14px;margin:10px 0"><div style="width:230px;text-align:right;font-size:22px;font-weight:700;color:#00e5ff">Manuscript writing</div><div style="height:40px;width:30px;background:#00e5ff;border-radius:4px;box-shadow:0 0 18px rgba(0,229,255,0.6);"></div><div style="font-size:24px;font-weight:900;color:#00e5ff">2%</div></div></div></div>
<div class="stack2">
<div><div class="big" style="font-size:58px">61<span style="font-size:30px"> h</span></div><div class="bigl">average reported work week</div></div>
<div><div class="big c" style="font-size:58px">42%</div><div class="bigl">of federally funded research time on administrative requirements</div></div>
<div><div class="big" style="font-size:58px">38</div><div class="bigl">working days to write one new grant proposal</div></div>
<div><div class="big" style="font-size:58px">100M+</div><div class="bigl">reviewer hours spent on peer review in 2020</div></div>
</div></div><div class="foot">Sources: Ziker 2014 (Boise State, preliminary, 30 faculty); FDP Faculty Workload Survey 2012; Herbert et al., BMJ Open 2013 (NHMRC); Aczel et al., Res. Integr. Peer Rev. 2021</div></div>
Note:
Before we talk about AI, let's look at how we work today. Ziker's 2014 study at Boise State followed 30 self-selected faculty over 166 days of 24-hour recall. It is preliminary and small, so treat it as a prompt, not a verdict. Faculty averaged 61 work hours a week. On weekdays, 35 percent went to teaching, 17 percent to meetings, 13 percent to email, 3 percent to primary research and 2 percent to manuscript writing; across the whole week Ziker puts research at about 17 percent. The 2012 Federal Demonstration Partnership survey found faculty estimating that 42 percent of their federally funded research time went to administrative requirements. Herbert and colleagues found a new proposal to Australia's NHMRC took on average 38 working days, with a 21 percent success rate. And Aczel and colleagues estimated reviewers spent over 100 million hours on peer review in 2020, probably an underestimate. The loop, the reason we became scientists, gets what is left over. That is the baseline AI has to improve on.

Sources: https://www.insidehighered.com/news/2014/04/09/research-shows-professors-work-long-hours-and-spend-much-day-meetings ; https://osp.od.nih.gov/wp-content/uploads/SMRB_May_2014_2012_Faculty_Workload_Survey_Research_Report.pdf ; https://doi.org/10.1136/bmjopen-2013-002800 ; https://doi.org/10.1186/s41073-021-00118-2

---

<div class="sl" data-id="discover"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="on">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Discover: AI widens the search, but you still judge what is <span class="accent">new</span> and worth asking</h2><div class="grow">
<div class="mx"><div class="mh"></div><div class="mh"><i class="fa-solid fa-clock-rotate-left"></i> Today</div><div class="mh ai"><i class="fa-solid fa-microchip"></i> With AI</div><div class="mh vf"><i class="fa-solid fa-shield-halved"></i> You still verify</div><div class="ms"><span class="mi"><i class="fa-solid fa-circle-question"></i></span>Question</div><div class="mt">Ideas from reading and talks; little protected thinking time</div><div class="ma">Brainstorms questions, hypotheses and counterexamples</div><div class="mv">Testable? Genuinely novel? Worth the effort?</div><div class="ms"><span class="mi"><i class="fa-solid fa-book-open"></i></span>Literature</div><div class="mt">Keyword searches miss papers that use other words</div><div class="ma">Semantic search maps papers by meaning</div><div class="mv">Open every cited paper yourself</div><div class="ms"><span class="mi"><i class="fa-solid fa-magnifying-glass"></i></span>Novelty</div><div class="mt">Absence "proven" by memory and keyword search</div><div class="ma">Searches across vocabularies and fields</div><div class="mv">Three phrasings, citation chasing, a neighbour-field colleague</div></div>
</div></div>
Note:
The first pillar is discovery: asking the question, finding the prior art and checking novelty. Read each row left to right. For questions, an assistant is a useful sparring partner: it can generate candidate questions, hypotheses and counterexamples far faster than we can, but choosing which ones are testable, new and worth a student's two years is still our job. For literature, semantic search finds papers by meaning rather than keywords, which catches work that used different words; but assistants can also produce plausible references that do not exist, so every cited paper gets opened. For novelty, the hardest of the three, the tool can search across vocabularies, but proving that something does not exist is intrinsically uncertain. The next slide shows why.

---

<div class="sl" data-id="novelty"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="on">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Deep dive: a change of <span class="accent">vocabulary</span> can hide prior work from any search</h2><div class="grow" style="flex-direction:column;zoom:1.12"><div style="display:flex;gap:20px;width:100%">
<div class="panel" style="flex:1"><div class="lab"><i class="fa-solid fa-magnifying-glass"></i>Query A · standard terms</div><div class="txt" style="font-size:22px">"Random-walk mean squared displacement"</div><div style="margin-top:8px;font-size:20px;color:#ddd;font-weight:700"><i class="fa-solid fa-check" style="color:#ddd"></i> Original paper found</div></div>
<div class="panel ai fragment" style="flex:1"><div class="lab"><i class="fa-solid fa-magnifying-glass"></i>Query B · neighbour field's terms</div><div class="txt" style="font-size:22px">"Variance growth of cumulative sums"</div><div style="margin-top:8px;font-size:20px;color:#00e5ff;font-weight:900"><i class="fa-solid fa-ban"></i> "No prior work found"</div></div></div>
<div class="take"><i class="fa-solid fa-triangle-exclamation"></i> "No prior work found" is a search result, not a fact</div><div class="disc"><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-atom"></i></div><div class="dn">Physics</div><div class="dx">Ising model vs lattice gas</div></div><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-flask"></i></div><div class="dn">Chemistry</div><div class="dx">Trade name vs IUPAC name</div></div><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-square-root-variable"></i></div><div class="dn">Math</div><div class="dx">Same lemma, different notation</div></div><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-dna"></i></div><div class="dn">Biology</div><div class="dx">Gene renamed across species</div></div></div></div></div>
Note:
Here's a small live demonstration, and I'd like you to run it with me. Take a classic result, diffusion: the mean squared displacement of a random walker grows linearly in time. Search for it in physics vocabulary and you get a hit immediately. Now describe the same result in a neighbouring field's vocabulary, for example the variance of the increments of a stochastic process scaling with time, which is how a mathematician or a quantitative finance person would say it. Run the same search and watch the hit vanish or sink far down the list. The result did not change; the words did. This is the vocabulary-shift false negative. So 'no prior work found' is a search result, not a fact about the world. Search at least three phrasings, borrow the neighbouring field's terms, and ask a colleague next door before you claim novelty.

---

<div class="sl" data-id="do"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="">Discover</span><span class="on">Do</span><span class="">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Do: AI drafts derivations, protocols and code, and <span class="accent">trust</span> rises only with checks</h2><div class="grow" style="flex-direction:column;gap:16px">
<div class="mx"><div class="mh"></div><div class="mh"><i class="fa-solid fa-clock-rotate-left"></i> Today</div><div class="mh ai"><i class="fa-solid fa-microchip"></i> With AI</div><div class="mh vf"><i class="fa-solid fa-shield-halved"></i> You still verify</div><div class="ms"><span class="mi"><i class="fa-solid fa-square-root-variable"></i></span>Derive</div><div class="mt">Pen-and-paper algebra; sign errors survive for weeks</div><div class="ma">Drafted steps, symbolic algebra, proof assistants</div><div class="mv">Limits, dimensions, special cases; formal proof when stakes demand</div><div class="ms"><span class="mi"><i class="fa-solid fa-flask-vial"></i></span>Experiment</div><div class="mt">Manual protocols, slow iteration</div><div class="ma">Experiment design, protocols, lab automation</div><div class="mv">Safety review and physical sanity checks</div><div class="ms"><span class="mi"><i class="fa-solid fa-wave-square"></i></span>Simulate</div><div class="mt">Hand-written code, silent bugs</div><div class="ma">Drafts simulation code and parameter sweeps</div><div class="mv">Reproduce an analytic result first</div><div class="ms"><span class="mi"><i class="fa-solid fa-chart-line"></i></span>Analyze</div><div class="mt">Ad hoc scripts, hard to rerun</div><div class="ma">Drafts pipelines, tests and plots</div><div class="mv">Pre-specify the analysis; rerun from raw data</div></div>
<div class="ev"><div class="evi"><div class="evn">688</div><div class="evt">experiments in 8 days by a mobile robotic chemist</div></div><div class="evi"><div class="evn">2</div><div class="evt">landmark proofs machine-checked: Kepler conjecture (2017), Liquid Tensor Experiment (2022)</div></div><div class="evi"><div class="evn">&gt;70%</div><div class="evt">of researchers had failed to reproduce another scientist's experiment</div></div></div>
</div><div class="foot">Sources: Burger et al., Nature 2020; Hales et al., Forum Math. Pi 2017; Lean community, 14 Jul 2022; Baker, Nature 2016</div></div>
Note:
The second pillar is doing the work: derivations, experiments, simulations and analysis. The pattern is the same in every row: the assistant drafts, and our trust should rise only as the draft passes checks. For derivations, the ladder runs from 'it reads plausibly', the weakest check, through dimensional analysis and limiting cases, to symbolic algebra and, strongest, a proof assistant. Formalization is real: Hales and colleagues published a formal proof of the Kepler conjecture in 2017, and the Liquid Tensor Experiment, formalizing a Clausen–Scholze theorem in Lean, was completed on 14 July 2022. For experiments, Burger and colleagues' mobile robotic chemist ran 688 experiments in 8 days and found photocatalyst mixtures about six times more active than the starting point; Boiko and colleagues showed an LLM-driven system planning and executing reactions through lab automation. Safety review stays human. For analysis, remember Baker's 2016 survey: more than 70 percent of researchers had failed to reproduce another scientist's experiments, so pre-specify the analysis and rerun it from raw data.

Sources: https://doi.org/10.1038/s41586-020-2442-2 ; https://doi.org/10.1038/s41586-023-06792-0 ; https://doi.org/10.1017/fmp.2017.1 ; https://leanprover-community.github.io/blog/posts/lte-final/ ; https://www.nature.com/articles/533452a ; https://doi.org/10.1080/00031305.2016.1154108

---

<div class="sl" data-id="simulation"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="">Discover</span><span class="on">Do</span><span class="">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Deep dive: an AI-written simulation must first reproduce a <span class="accent">known answer</span></h2><div class="grow" style="flex-direction:column;zoom:1.12"><div style="display:flex;gap:26px;width:100%;align-items:center">
<div style="flex:1;text-align:center"><svg width="620" height="330" viewBox="0 0 470 300"><line x1="60" y1="260.0" x2="450" y2="260.0" stroke="#555"/><line x1="60" y1="20" x2="60" y2="260.0" stroke="#555"/><line x1="60.0" y1="260.0" x2="450.0" y2="20.0" stroke="#bbbbbb" stroke-width="3" stroke-dasharray="8 6"/><circle cx="99.0" cy="235.1" r="6" fill="#00e5ff"/><circle cx="138.0" cy="209.3" r="6" fill="#00e5ff"/><circle cx="177.0" cy="184.9" r="6" fill="#00e5ff"/><circle cx="216.0" cy="164.2" r="6" fill="#00e5ff"/><circle cx="255.0" cy="138.6" r="6" fill="#00e5ff"/><circle cx="294.0" cy="112.2" r="6" fill="#00e5ff"/><circle cx="333.0" cy="91.4" r="6" fill="#00e5ff"/><circle cx="372.0" cy="74.0" r="6" fill="#00e5ff"/><circle cx="411.0" cy="56.1" r="6" fill="#00e5ff"/><circle cx="450.0" cy="35.7" r="6" fill="#00e5ff"/><text x="75.6" y="72.8" fill="#bbbbbb" font-size="18" font-family="Inter" font-weight="700">analytic: ⟨x²⟩ = 2Dt</text><text x="301.8" y="168.8" fill="#00e5ff" font-size="18" font-family="Inter" font-weight="700">simulated walkers</text><text x="265.0" y="292" fill="#888" font-size="15" font-family="Inter" text-anchor="middle">time steps</text><text x="18" y="140.0" fill="#888" font-size="15" font-family="Inter" text-anchor="middle" transform="rotate(-90 18 140.0)">mean squared displacement</text></svg><div class="src" style="margin-top:0">2,000 random walkers, simulated for this slide</div></div></div><div class="disc"><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-atom"></i></div><div class="dn">Physics</div><div class="dx">Random-walk MSD = 2Dt</div></div><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-flask"></i></div><div class="dn">Chemistry</div><div class="dx">DFT versus benchmark energies</div></div><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-square-root-variable"></i></div><div class="dn">Math</div><div class="dx">Small cases by brute force</div></div><div class="chip fragment fade-up"><div class="ic"><i class="fa-solid fa-dna"></i></div><div class="dn">Biology</div><div class="dx">Stochastic gene-expression models</div></div></div></div></div>
Note:
Simulation is where an assistant can save a student a week, because it will draft the code and the parameter sweeps in minutes. The danger is the silent bug: code that runs, produces a beautiful plot, and is wrong. My rule is that before you trust any new simulation, make it reproduce something you already know. I'll show a random-walk simulation next to its analytic answer, where the mean squared displacement should follow 2Dt in one dimension. If the slope of the simulated curve matches, you've earned some confidence; if it doesn't, you've saved yourself a retraction. The same habit transfers: in chemistry, compare DFT against benchmark energies; in math, brute-force small cases; in biology, check a stochastic model against its deterministic limit. Verification here is cheap, fast, and non-negotiable.

---

<div class="sl" data-id="serve"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="">Discover</span><span class="">Do</span><span class="on">Disseminate &amp; serve</span><span class="">So what</span></div><h2 class="t wide">Disseminate and serve: AI drafts faster, but funders and journals hold <span class="accent">you</span> accountable</h2><div class="grow" style="flex-direction:column;gap:14px">
<div class="mx-s"><div class="mx"><div class="mh"></div><div class="mh"><i class="fa-solid fa-clock-rotate-left"></i> Today</div><div class="mh ai"><i class="fa-solid fa-microchip"></i> With AI</div><div class="mh vf"><i class="fa-solid fa-shield-halved"></i> You still verify</div><div class="ms"><span class="mi"><i class="fa-solid fa-pen-nib"></i></span>Write</div><div class="mt">Draft after draft</div><div class="ma">Several critics that disagree; structure and notation</div><div class="mv">Every claim traces to data</div><div class="ms"><span class="mi"><i class="fa-solid fa-book"></i></span>Publish</div><div class="mt">Policy checked at submission</div><div class="ma">Versioned drafts; disclosure planned early</div><div class="mv">Read the target policy; disclose substantive use</div><div class="ms"><span class="mi"><i class="fa-solid fa-sack-dollar"></i></span>Grants</div><div class="mt">Weeks of drafting per proposal</div><div class="ma">Drafts sections; checks compliance</div><div class="mv">The ideas must be yours</div><div class="ms"><span class="mi"><i class="fa-solid fa-user-graduate"></i></span>Advise</div><div class="mt">Feedback on many drafts, serially</div><div class="ma">First-pass feedback, reading lists, code review</div><div class="mv">Students explain AI-assisted work aloud</div><div class="ms"><span class="mi"><i class="fa-solid fa-chalkboard-user"></i></span>Teach</div><div class="mt">Prep, grading, office hours</div><div class="ma">Problem variants, worked solutions, rubrics</div><div class="mv">Solve every generated problem yourself</div><div class="ms"><span class="mi"><i class="fa-solid fa-scale-balanced"></i></span>Review</div><div class="mt">Reports, committees, refereeing</div><div class="ma">Help only with non-confidential admin work</div><div class="mv">Never upload material under review</div></div></div>
<div class="ev"><div class="evi"><div class="evn">6</div><div class="evt">NIH applications per PI per year; substantially AI-developed applications are not considered original</div></div><div class="evi"><div class="evn">NIH · NSF</div><div class="evt">reviewers may not upload application or proposal content to generative AI tools</div></div></div>
</div><div class="foot">Sources: NIH NOT-OD-25-132, NOT-OD-23-149; NSF notice 14 Dec 2023; AI policies of Nature, Science, APS, arXiv, COPE</div></div>
Note:
The third pillar covers everything that turns results into papers and grants, plus the service and teaching that fill most of our week. In writing, use assistants as a panel of critics that disagree with one another; the critic that simply agrees with you teaches nothing, and every sentence with a number must trace to data you have seen. In publishing, the rules are converging but differ in detail: Nature Portfolio, Science, APS, arXiv and COPE all say AI cannot be an author, that substantive use should be disclosed, and that humans are accountable, so read the target policy before you start. Funders are explicit too. NIH's July 2025 notice says applications substantially developed by AI will not be considered the applicants' original ideas, and limits each PI to six applications a year, noting that AI tools enabled some PIs to submit more than 40 in one round. In advising and teaching, the assistant can give first-pass feedback and problem variants, but students should explain AI-assisted work aloud, and we should solve every generated problem ourselves. And in refereeing, NIH and NSF prohibit uploading application or proposal content to generative AI tools; assume anything under review is confidential.

Sources: https://grants.nih.gov/grants/guide/notice-files/NOT-OD-25-132.html ; https://grants.nih.gov/grants/guide/notice-files/NOT-OD-23-149.html ; https://www.nsf.gov/policies/ai/merit-review ; https://www.nature.com/nature-portfolio/editorial-policies/ai ; https://www.science.org/content/blog-post/change-policy-use-generative-ai-and-large-language-models ; https://journals.aps.org/authors/appropriate-use-ai-tools ; https://info.arxiv.org/help/moderation/index.html ; https://publicationethics.org/guidance/cope-position/authorship-and-ai-tools

---

<div class="sl" data-id="pitfalls"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="on">So what</span></div><h2 class="t wide">So what: generation is now cheap, so <span class="accent">verification</span> is the bottleneck</h2><div class="grow" style="gap:40px;zoom:1.1">
<div style="width:360px;text-align:left"><div style="display:flex;gap:28px"><div><div class="big c" style="font-size:80px">55%</div><div class="bigl">older model</div></div><div><div class="big" style="font-size:80px">18%</div><div class="bigl">newer model</div></div></div><div class="bigl" style="color:#ddd;margin-top:12px">of AI-generated citations were fabricated in one 2023 study</div></div>
<div class="cards" style="grid-template-columns:1fr 1fr;width:640px"><div class="card fragment fade-up hl"><div class="ch"><span class="ic"><i class="fa-solid fa-quote-right"></i></span>Hallucinated citations</div><div class="cb">Fabricated references; check every one</div></div><div class="card fragment fade-up"><div class="ch"><span class="ic"><i class="fa-solid fa-layer-group"></i></span>Volume over value</div><div class="cb">Some PIs sent 40+ NIH applications in one round</div></div><div class="card fragment fade-up"><div class="ch"><span class="ic"><i class="fa-solid fa-hourglass-half"></i></span>Checking does not shrink</div><div class="cb">More drafts mean more to verify</div></div><div class="card fragment fade-up"><div class="ch"><span class="ic"><i class="fa-solid fa-bolt"></i></span>Faster mistakes</div><div class="cb">Errors propagate at machine speed</div></div></div></div><div class="foot">Sources: Walters &amp; Wilder, Scientific Reports 2023 (636 citations, 42 topics; older models); NIH NOT-OD-25-132</div></div>
Note:
Four pitfalls to take home, and they all point the same way. First, hallucinated citations: Walters and Wilder found that 55 percent of citations from GPT-3.5 and 18 percent from GPT-4 were fabricated, across 636 citations on 42 topics. Those are older models, so don't quote them as today's rate; quote them as the reason to check. Second, volume over value: NIH noted that AI tools enabled some PIs to submit more than 40 applications in a single round, which is one reason it now caps applications at six per PI per year. Third, checking does not shrink: when drafts, code and figures arrive faster, there is simply more to verify. Fourth, faster mistakes: a wrong assumption now propagates through code, figures and text in an afternoon. Generation is cheap; verification is the bottleneck, and that is the skill to invest in.

Sources: https://www.nature.com/articles/s41598-023-41032-5 ; https://grants.nih.gov/grants/guide/notice-files/NOT-OD-25-132.html

---

<div class="sl" data-id="case"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="on">So what</span></div><h2 class="t wide">A human checkpoint at every stage still took one idea to a manuscript in <span class="accent">weeks</span></h2><div class="grow" style="flex-direction:column;zoom:1.2"><div style="display:flex;gap:8px;width:960px;align-items:flex-start"><div class="fragment fade-up" data-fragment-index="0" style="flex:1;text-align:center"><div style="width:76px;height:76px;border-radius:50%;background:#fff;color:#050510;margin:0 auto 12px;display:flex;align-items:center;justify-content:center;font-size:32px"><i class="fa-solid fa-circle-question"></i></div><div style="font-size:20px;font-weight:700;color:#ddd;line-height:1.25">Frame the question</div></div><div class="fragment" data-fragment-index="0" style="flex:none;display:flex;flex-direction:column;align-items:center;color:#ffd700;font-size:24px;padding-top:20px"><i class="fa-solid fa-user-check"></i><span style="font-size:12px;letter-spacing:0.1em;margin-top:4px">GATE</span></div><div class="fragment fade-up" data-fragment-index="1" style="flex:1;text-align:center"><div style="width:76px;height:76px;border-radius:50%;background:#fff;color:#050510;margin:0 auto 12px;display:flex;align-items:center;justify-content:center;font-size:32px"><i class="fa-solid fa-book-open"></i></div><div style="font-size:20px;font-weight:700;color:#ddd;line-height:1.25">Search prior art</div></div><div class="fragment" data-fragment-index="1" style="flex:none;display:flex;flex-direction:column;align-items:center;color:#ffd700;font-size:24px;padding-top:20px"><i class="fa-solid fa-user-check"></i><span style="font-size:12px;letter-spacing:0.1em;margin-top:4px">GATE</span></div><div class="fragment fade-up" data-fragment-index="2" style="flex:1;text-align:center"><div style="width:76px;height:76px;border-radius:50%;background:#fff;color:#050510;margin:0 auto 12px;display:flex;align-items:center;justify-content:center;font-size:32px"><i class="fa-solid fa-lightbulb"></i></div><div style="font-size:20px;font-weight:700;color:#ddd;line-height:1.25">Draft hypotheses</div></div><div class="fragment" data-fragment-index="2" style="flex:none;display:flex;flex-direction:column;align-items:center;color:#ffd700;font-size:24px;padding-top:20px"><i class="fa-solid fa-user-check"></i><span style="font-size:12px;letter-spacing:0.1em;margin-top:4px">GATE</span></div><div class="fragment fade-up" data-fragment-index="3" style="flex:1;text-align:center"><div style="width:76px;height:76px;border-radius:50%;background:#fff;color:#050510;margin:0 auto 12px;display:flex;align-items:center;justify-content:center;font-size:32px"><i class="fa-solid fa-flask-vial"></i></div><div style="font-size:20px;font-weight:700;color:#ddd;line-height:1.25">Run the tests</div></div><div class="fragment" data-fragment-index="3" style="flex:none;display:flex;flex-direction:column;align-items:center;color:#ffd700;font-size:24px;padding-top:20px"><i class="fa-solid fa-user-check"></i><span style="font-size:12px;letter-spacing:0.1em;margin-top:4px">GATE</span></div><div class="fragment fade-up" data-fragment-index="4" style="flex:1;text-align:center"><div style="width:76px;height:76px;border-radius:50%;background:#fff;color:#050510;margin:0 auto 12px;display:flex;align-items:center;justify-content:center;font-size:32px"><i class="fa-solid fa-pen-nib"></i></div><div style="font-size:20px;font-weight:700;color:#ddd;line-height:1.25">Draft manuscript</div></div><div class="fragment" data-fragment-index="4" style="flex:none;display:flex;flex-direction:column;align-items:center;color:#ffd700;font-size:24px;padding-top:20px"><i class="fa-solid fa-user-check"></i><span style="font-size:12px;letter-spacing:0.1em;margin-top:4px">GATE</span></div><div class="fragment fade-up" data-fragment-index="5" style="flex:1;text-align:center"><div style="width:76px;height:76px;border-radius:50%;background:#fff;color:#050510;margin:0 auto 12px;display:flex;align-items:center;justify-content:center;font-size:32px"><i class="fa-solid fa-scale-balanced"></i></div><div style="font-size:20px;font-weight:700;color:#ddd;line-height:1.25">Critique and revise</div></div></div>
<div class="fragment" style="margin-top:44px;display:flex;align-items:center;gap:14px;font-size:25px;font-weight:700;color:#fff"><i class="fa-solid fa-user-check gold" style="font-size:30px"></i>Human signed off every stage</div>
<div class="src">Idea to manuscript in weeks, not months · generic description of my recent workflow</div></div></div>
Note:
Let me ground this in one generic case from my own work. I'm deliberately not naming tools, papers, or systems. I took a research idea through to a complete manuscript in a matter of weeks, which for me was markedly faster than the same path used to take. The structure followed the loop exactly: frame the question, search the prior art, draft hypotheses, run the tests, draft the manuscript, then critique and revise. The important design choice was a human checkpoint at every stage. Before anything moved on, I reviewed it: did the cited papers exist, did the novelty claim survive several phrasings, did the code reproduce a known result, did each claim trace to data? Several times a checkpoint caught something that would have been embarrassing later. The speed came from the assistants, and the trustworthiness came from the gates. I'd happily trade one for the other only in the direction of keeping the gates.

---

<div class="sl" data-id="close"><div class="trk"><span class="">The loop</span><span class="">Today</span><span class="">Discover</span><span class="">Do</span><span class="">Disseminate &amp; serve</span><span class="on">So what</span></div><h2 class="t wide" style="font-size:52px">Same loop, <span class="accent">faster clock</span>, and you're still the one who <span class="accent">closes it</span></h2><div class="grow" style="flex-direction:column;gap:30px">
<div class="kick" style="margin:0">Five habits to start on Monday</div>
<div style="zoom:1.1"><div class="cards" style="grid-template-columns:repeat(5,1fr);width:950px"><div class="card" style="align-items:center;text-align:center;padding:22px 14px"><div style="font-size:44px;font-weight:900;color:#00e5ff">1</div><span style="width:58px;height:58px;border-radius:50%;background:#fff;color:#050510;display:flex;align-items:center;justify-content:center;font-size:26px"><i class="fa-solid fa-link"></i></span><div style="font-size:22px;font-weight:900;color:#fff;line-height:1.2">Verify citations</div><div class="cb">Open every source</div></div><div class="card" style="align-items:center;text-align:center;padding:22px 14px"><div style="font-size:44px;font-weight:900;color:#00e5ff">2</div><span style="width:58px;height:58px;border-radius:50%;background:#fff;color:#050510;display:flex;align-items:center;justify-content:center;font-size:26px"><i class="fa-solid fa-shuffle"></i></span><div style="font-size:22px;font-weight:900;color:#fff;line-height:1.2">Search 3+ phrasings</div><div class="cb">Beware false negatives</div></div><div class="card" style="align-items:center;text-align:center;padding:22px 14px"><div style="font-size:44px;font-weight:900;color:#00e5ff">3</div><span style="width:58px;height:58px;border-radius:50%;background:#fff;color:#050510;display:flex;align-items:center;justify-content:center;font-size:26px"><i class="fa-solid fa-code-branch"></i></span><div style="font-size:22px;font-weight:900;color:#fff;line-height:1.2">Provenance trail</div><div class="cb">git plus AI log</div></div><div class="card" style="align-items:center;text-align:center;padding:22px 14px"><div style="font-size:44px;font-weight:900;color:#00e5ff">4</div><span style="width:58px;height:58px;border-radius:50%;background:#fff;color:#050510;display:flex;align-items:center;justify-content:center;font-size:26px"><i class="fa-solid fa-book"></i></span><div style="font-size:22px;font-weight:900;color:#fff;line-height:1.2">Read policies first</div><div class="cb">Check venue rules</div></div><div class="card" style="align-items:center;text-align:center;padding:22px 14px"><div style="font-size:44px;font-weight:900;color:#00e5ff">5</div><span style="width:58px;height:58px;border-radius:50%;background:#fff;color:#050510;display:flex;align-items:center;justify-content:center;font-size:26px"><i class="fa-solid fa-lock"></i></span><div style="font-size:22px;font-weight:900;color:#fff;line-height:1.2">Protect confidentiality</div><div class="cb">No review uploads</div></div></div></div>
<div style="max-width:880px;font-size:23px;color:#dddddd;font-weight:600;font-style:italic;line-height:1.35">"The first principle is that you must not fool yourself, and you are the easiest person to fool." <span style="font-style:normal;font-size:16px;color:#888">Richard P. Feynman, Caltech, 1974</span></div>
</div></div>
Note:
Here are five habits you can adopt on Monday. One: verify every citation by opening the source, because a reference that looks right may not exist. Two: search with at least three phrasings, including a neighbouring field's vocabulary, before believing 'no prior work'. Three: keep a provenance trail, with git for the code and manuscript and a simple AI log recording what you asked and what you used, so that you can answer a disclosure question honestly months later. Four: read the target journal's or funder's policy before you start, not after you've written the paper. Five: protect confidentiality, meaning nothing under review and nothing unpublished goes into a tool you don't control. And a sixth, for advisors, which I mentioned earlier: have students explain AI-assisted sections aloud. None of these habits is exotic. They are the old habits of careful science, applied at a faster clock speed.

So let me close with the thesis. The research loop is centuries old: question, prior art, hypothesis, test, write, criticism, and the next question. AI is the newest instrument, and it makes each turn faster. But the stage where a claim becomes knowledge, where we decide whether it's true, whether it's new, and whether it's ours to put our name on, is still a human act. Feynman put it well in his 1974 Caltech address: 'The first principle is that you must not fool yourself, and you are the easiest person to fool.' Same loop, faster clock, and you're still the one who closes it. Thank you, and I'd love your questions.

Sources: https://calteches.library.caltech.edu/51/2/CargoCult.htm

---

<div class="sl" data-id="questions"><div class="divider-wrap"><i class="fa-solid fa-comments accent" style="font-size:64px;margin-bottom:16px"></i>
<h1 style="font-size:88px;font-weight:900">Questions<span class="accent">?</span></h1>
<div class="sub">Narahara Chari Dingari, Ph.D. · WPI Data Science</div>
<div class="qr-row">
<a class="qr-card" href="https://scholar.google.com/citations?user=dC24-QsAAAAJ"><span class="qr-box"><img src="images/qr-scholar.svg" alt="QR code: Google Scholar profile"></span><span class="qr-label"><i class="fa-solid fa-graduation-cap"></i> Google Scholar</span></a>
<a class="qr-card" href="https://www.researchgate.net/profile/Narahara-Chari-Dingari"><span class="qr-box"><img src="images/qr-researchgate.svg" alt="QR code: ResearchGate profile"></span><span class="qr-label"><i class="fa-brands fa-researchgate"></i> ResearchGate</span></a>
<a class="qr-card" href="https://www.linkedin.com/in/ncdingari"><span class="qr-box"><img src="images/qr-linkedin.svg" alt="QR code: LinkedIn profile"></span><span class="qr-label"><i class="fa-brands fa-linkedin"></i> LinkedIn</span></a>
</div></div></div>
Note:
Thank you. I'd love to hear your questions and your disagreements. To start the conversation, here are a few I'd welcome. Which stage of your own loop would you most like to shorten, and what would you need to see in order to trust the result? Where in your field is the vocabulary-shift problem worst, so that two communities describe the same result in different words? What should a department's policy look like for students' use of AI in theses and papers, and how should it handle disclosure? And what verification checks does your discipline already have, such as limiting cases, controls, or replication, that we should deliberately carry over to AI-assisted work? If you'd rather talk about a specific tool category, such as semantic search, symbolic algebra, proof assistants, or lab automation, I'm happy to go deeper there. I'm also glad to stay afterward and compare notes on what has worked, and what has gone wrong, in your own groups. The QR codes on this slide link to my Google Scholar, ResearchGate and LinkedIn pages. My arXiv papers and ORCID record are linked below for anyone who asks.

Profile links: https://scholar.google.com/citations?user=dC24-QsAAAAJ ; https://arxiv.org/search/?query=Narahara+Dingari&searchtype=author ; https://www.researchgate.net/profile/Narahara-Chari-Dingari ; https://orcid.org/0009-0006-9351-3375 ; https://www.linkedin.com/in/ncdingari
