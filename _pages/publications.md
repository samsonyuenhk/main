---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

<style>
/* ---------- Research page ----------
   No font-family anywhere: all type inherits from the site theme.
   One accent colour; change --accent to retint the page. */
.research {
  --accent: #2f5d8a;
  --line: #ebedef;
  --muted: #80868c;
}
.research p { margin: 0; }
.research h2 {
  margin: 2.6em 0 1em;
  font-weight: normal;
  letter-spacing: 0.01em;
  scroll-margin-top: 1.5em;
}

/* Section links */
.section-nav { display: flex; flex-wrap: wrap; gap: 0.3em 1.5em; font-size: 0.88em; }
.section-nav a { color: var(--muted); text-decoration: none; }
.section-nav a:hover { color: var(--accent); }

/* Book */
.book { display: flex; gap: 1.8em; align-items: flex-start; }
.book img { width: 130px; flex: 0 0 130px; }
.book-body { flex: 1; min-width: 0; }
.book-title { font-size: 1.1em; font-weight: bold; line-height: 1.4; }
.book-meta { color: var(--muted); font-size: 0.9em; margin: 0.2em 0 0.7em !important; }
.book .order { margin-top: 0.8em !important; font-size: 0.88em; }
.book .order a { margin-right: 1.2em; color: var(--accent); text-decoration: none; }
.book .order a:hover { text-decoration: underline; }

/* Award lines: plain, muted, italic */
.award { font-size: 0.85em; font-style: italic; color: var(--muted); }

/* Filters: plain text, active one underlined. Radio inputs drive them, so no script is needed. */
.pub-toolbar { margin-bottom: 0.5em; }
.filters { display: flex; flex-wrap: wrap; gap: 0.3em 1.3em; }
.f-radio { position: absolute; opacity: 0; width: 1px; height: 1px; pointer-events: none; }
.filter {
  font-size: 0.85em; cursor: pointer; margin: 0;
  padding: 0 0 2px; color: var(--muted); border-bottom: 1px solid transparent;
}
.filter .n { font-size: 0.85em; margin-left: 2px; opacity: 0.7; }
.filter:hover { color: inherit; }
.f-radio:checked + .filter { color: inherit; border-bottom-color: currentColor; }
.f-radio:focus-visible + .filter { outline: 2px solid var(--accent); outline-offset: 2px; }
.toolbar-row { display: flex; justify-content: space-between; gap: 1em; margin-top: 0.9em; }
.legend { font-size: 0.78em; color: var(--muted); }
.abstract-toggle {
  font: inherit; font-size: 0.78em; cursor: pointer; color: var(--muted);
  background: none; border: none; padding: 0;
}
.abstract-toggle:hover { color: var(--accent); }
.legend { margin-top: 0.2em !important; }

/* Year headings */
.year-head {
  font-size: 0.85em; font-weight: normal; color: var(--muted);
  margin: 2em 0 0.8em; padding-bottom: 0.3em; border-bottom: 1px solid var(--line);
}

/* Entries */
.pub-list { list-style: none; margin: 0; padding: 0; }
.pub { margin: 0 0 1.4em; line-height: 1.5; }
.pub-title { font-weight: bold; line-height: 1.4; }
.pub-title a { color: inherit; text-decoration: none; }
.pub-title a:hover { color: var(--accent); }
.pub-authors, .pub-venue { font-size: 0.9em; }
.pub-venue { color: var(--muted); }
.me { font-weight: bold; }
.award { margin-top: 0.1em !important; }
.pub-meta { margin-top: 0.25em; font-size: 0.78em; color: var(--muted); }
.chip { color: var(--accent) !important; text-decoration: none !important; margin-right: 1em; }
.chip:hover { text-decoration: underline !important; }
.tags { color: #a3a8ad; }

/* Abstracts */
details.abstract { margin-top: 0.2em; }
details.abstract > summary {
  display: inline-block; cursor: pointer; list-style: none;
  font-size: 0.78em; color: var(--muted);
}
details.abstract > summary::-webkit-details-marker { display: none; }
details.abstract > summary:hover { color: var(--accent); }
details.abstract > summary::after { content: " +"; }
details.abstract[open] > summary::after { content: " −"; }
details.abstract .abstract-body {
  margin: 0.5em 0 0.3em; padding-left: 1em; border-left: 1px solid var(--line);
  font-size: 0.9em; line-height: 1.7; max-width: 46em;
}

/* Compact lists */
.pub-list.compact .pub { font-size: 0.92em; margin-bottom: 0.9em; }
.pub-title-inline { font-weight: bold; }
.pub-title-inline a { color: inherit; text-decoration: none; }
.pub-title-inline a:hover { color: var(--accent); }
.section-note { font-size: 0.88em; color: var(--muted); margin: -0.5em 0 1em !important; }
.lang { color: var(--muted); }

.pub[hidden], .year-head[hidden], .pub-list[hidden] { display: none; }

@media (max-width: 600px) {
  .book { flex-direction: column; }
  .book img { width: 110px; flex: 0 0 auto; }
}

/* Book endorsements */
.praise { margin: 1.8em 0 0; }
.praise-head { font-size: 0.78em; color: var(--muted); letter-spacing: 0.04em; text-transform: uppercase; margin-bottom: 0.8em !important; }
.research blockquote.praise-q {
  margin: 0 0 1.2em; padding: 0 0 0 1em; border-left: 1px solid var(--line);
  font-style: normal; font-size: 0.92em; line-height: 1.7; color: inherit;
}
.praise-q p { margin: 0; }
.praise-by { font-size: 0.85em; color: var(--muted); margin-top: 0.35em !important; }
.praise-more > summary {
  display: inline-block; cursor: pointer; list-style: none; font-size: 0.78em; color: var(--muted);
}
.praise-more > summary::-webkit-details-marker { display: none; }
.praise-more > summary:hover { color: var(--accent); }
.praise-more > summary::after { content: " +"; }
.praise-more[open] > summary::after { content: " −"; }
.praise-more[open] > summary { margin-bottom: 1em; }

/* Theme filters (pure CSS, no script needed) */
.research:has(#f-mob:checked) .pub[data-themes]:not([data-themes~="mob"]) { display: none; }
.research:has(#f-mob:checked) .year-group:not(:has(.pub[data-themes~="mob"])) { display: none; }
.research:has(#f-vio:checked) .pub[data-themes]:not([data-themes~="vio"]) { display: none; }
.research:has(#f-vio:checked) .year-group:not(:has(.pub[data-themes~="vio"])) { display: none; }
.research:has(#f-aut:checked) .pub[data-themes]:not([data-themes~="aut"]) { display: none; }
.research:has(#f-aut:checked) .year-group:not(:has(.pub[data-themes~="aut"])) { display: none; }
.research:has(#f-state:checked) .pub[data-themes]:not([data-themes~="state"]) { display: none; }
.research:has(#f-state:checked) .year-group:not(:has(.pub[data-themes~="state"])) { display: none; }
.research:has(#f-mig:checked) .pub[data-themes]:not([data-themes~="mig"]) { display: none; }
.research:has(#f-mig:checked) .year-group:not(:has(.pub[data-themes~="mig"])) { display: none; }
.research:has(#f-opn:checked) .pub[data-themes]:not([data-themes~="opn"]) { display: none; }
.research:has(#f-opn:checked) .year-group:not(:has(.pub[data-themes~="opn"])) { display: none; }
.research:has(#f-hlth:checked) .pub[data-themes]:not([data-themes~="hlth"]) { display: none; }
.research:has(#f-hlth:checked) .year-group:not(:has(.pub[data-themes~="hlth"])) { display: none; }
.research:has(#f-dig:checked) .pub[data-themes]:not([data-themes~="dig"]) { display: none; }
.research:has(#f-dig:checked) .year-group:not(:has(.pub[data-themes~="dig"])) { display: none; }
</style>

<div class="research" markdown="0">

<nav class="section-nav" aria-label="Sections">
  <a href="#books">Books</a>
  <a href="#articles">Journal articles</a>
  <a href="#chapters">Chapters &amp; edited volume</a>
  <a href="#policy">Policy &amp; current affairs</a>
  {% if author.googlescholar %}<a class="scholar" href="{{ author.googlescholar }}">Google Scholar ↗</a>{% endif %}
</nav>

<h2 id="books">Books</h2>

<article class="book">
  <img src="https://assets.cambridge.org/97810094/45856/cover/9781009445856.jpg" alt="Cover of The Making of Leaderful Mobilization" loading="lazy">
  <div class="book-body">
    <p class="book-title">The Making of Leaderful Mobilization: Power and Contention in Hong Kong</p>
    <p class="book-meta">With Edmund W. Cheng · Cambridge Studies in Contentious Politics · Cambridge University Press, 2025</p>
    <p class="award">*Co-winner, 2026 Best Book Award, Democracy and Autocracy Section, American Political Science Association</p>
    <p class="award">*Co-winner, 2026 Distinguished Contribution to Scholarship (Book) Award, Political Sociology Section, American Sociological Association</p>
    <details class="abstract"><summary>About the book</summary><div class="abstract-body">The past few decades saw the transformation of Hong Kong from a liberal enclave to a revolutionary crucible. <em>The Making of Leaderful Mobilization</em> takes you through the evolution of protests in this restive city, where ordinary citizens gradually emerged as the protagonists of contention in place of social movement organizations. The book presents a theory of mediated threat that illuminates how threat perceptions fueled shifting forms of mobilization – from brokered mobilization where organizations played guiding roles to leaderful mobilization driven by peer collaboration among the masses. Bringing together event analysis, opinion polls, interviews, and social media data, this book provides a thorough and methodical anatomy of Hong Kong’s contentious politics. It unveils the processes and mechanisms of collective action that likely prevailed in many contemporary social movements worldwide. Our temporal approach also uncovers the multiple pathways reshaping hybrid regimes, underscoring their resilience and fragility.</div></details>
    <p class="order">
      <a href="https://www.cambridge.org/9781009445856">Cambridge University Press</a>
      <a href="https://doi.org/10.1017/9781009445832">Cambridge Core (online)</a>
      <!-- TODO add Amazon link: <a href="">Amazon</a> -->
    </p>
  </div>
</article>

<div class="praise">
  <p class="praise-head">Endorsements</p>
  <blockquote class="praise-q"><p>This outstanding multi-method study of the evolving character of Hong Kong’s repeated waves of protest lays forth a new understanding of how threats influence the organizational forms that movements assume. Masterfully researched and skilfully analysed, this study will be of great interest to scholars of both social movements and authoritarian politics.</p><p class="praise-by">Mark R. Beissinger, Henry W. Putnam Professor of Politics, Princeton University</p></blockquote><blockquote class="praise-q"><p>In their capacious new book, Cheng and Yuen join a new transnational generation – including names like Benjamin Abrams, Santiago Anria, Philip Ayoub, Diana Fu, Neil Ketchley, and Dana Moss – whose work addresses fundamental theoretical issues through deeply place-based investigations. Their book advances a creative concept of movement leadership — “leaderful mobilization” — between the tired duality of spontaneity and elite control found in classical movement studies. They demonstrate how — through the capacity of informal leaders to motivate masses of citizens — the movement held the state at bay for months. It should have both a deep and a broad influence in the study of contentious politics.</p><p class="praise-by">Sidney Tarrow, Maxwell Upson Professor of Government, Cornell University</p></blockquote>
  <details class="praise-more"><summary>More endorsements</summary><blockquote class="praise-q"><p>This valuable book, grounded in extensive empirical research, illuminates the characteristics of a ‘leaderful’ format. It explains how large numbers of protesters collectively exercise leadership simultaneously, as well as the relational mechanisms involved.</p><p class="praise-by">Donatella della Porta, Professor of Political Science, Scuola Normale Superiore</p></blockquote><blockquote class="praise-q"><p>How did Hong Kong people mobilize en masse without leaders to challenge a powerful authoritarian state? Drawing on eight years of on-the-ground research, this book theorizes a leaderful form of mass mobilization that challenges conventional understandings. The authors capture what it means for protestors to “be water” and its implications for contemporary leaderless social movements.</p><p class="praise-by">Diana Fu, Associate Professor of Political Science, University of Toronto</p></blockquote><blockquote class="praise-q"><p>Using quantitative and qualitative methods, Cheng and Yuen meticulously account for how spontaneous self-mobilization of citizens has generated several large-scale protests in Hong Kong in recent years. It is a book to be appreciated by social movement scholars around the world. Their pathbreaking discovery of the dynamics of leaderful mobilization helps us understand why massive protests could still erupt as they did under authoritarian regimes.</p><p class="praise-by">Ho-fung Hung, Henry M. and Elizabeth P. Wiesenfeld Professor in Political Economy, Johns Hopkins University</p></blockquote><blockquote class="praise-q"><p><em>The Making of Leaderful Mobilization</em> is a great example of a widely anticipated volume that more than lives up to the very high expectations that many people in a field had for it. For years now, Cheng and Yuen have been steadily producing some insightful articles and book chapters on varied aspects of protest in Hong Kong. Their book not only pulls together the key strands from those pioneering publications in a beautifully clear way, but also brings in important new data and arguments. The result is a major contribution to both Hong Kong Studies and Social Movement Studies. I was eagerly awaiting this book – and it proves well worth the wait.</p><p class="praise-by">Jeffrey Wasserstrom, Chancellor’s Professor of History, UC Irvine</p></blockquote></details>
</div>

<h2 id="articles">Peer-reviewed journal articles</h2>

<div class="pub-toolbar">
  <div class="filters" role="radiogroup" aria-label="Filter articles by research theme">
    <input type="radio" name="pub-theme" id="f-all" class="f-radio" checked><label for="f-all" class="filter">All <span class="n">41</span></label><input type="radio" name="pub-theme" id="f-mob" class="f-radio"><label for="f-mob" class="filter">Contentious politics <span class="n">17</span></label><input type="radio" name="pub-theme" id="f-vio" class="f-radio"><label for="f-vio" class="filter">Protest violence <span class="n">5</span></label><input type="radio" name="pub-theme" id="f-aut" class="f-radio"><label for="f-aut" class="filter">Civic resilience <span class="n">6</span></label><input type="radio" name="pub-theme" id="f-state" class="f-radio"><label for="f-state" class="filter">State power <span class="n">8</span></label><input type="radio" name="pub-theme" id="f-mig" class="f-radio"><label for="f-mig" class="filter">Migration &amp; diaspora <span class="n">3</span></label><input type="radio" name="pub-theme" id="f-opn" class="f-radio"><label for="f-opn" class="filter">Public opinion <span class="n">7</span></label><input type="radio" name="pub-theme" id="f-hlth" class="f-radio"><label for="f-hlth" class="filter">Public health <span class="n">7</span></label><input type="radio" name="pub-theme" id="f-dig" class="f-radio"><label for="f-dig" class="filter">Digital politics <span class="n">5</span></label>
  </div>
  <div class="toolbar-row">
    <span class="legend">* corresponding author</span>
    <button type="button" class="abstract-toggle" data-open="false">Expand all abstracts</button>
  </div>
</div>

<section class="year-group" data-year="2026">
<h3 class="year-head">2026</h3>
<ol class="pub-list">
<li class="pub" data-year="2026" data-themes="mig aut">
  <p class="pub-title"><a href="https://doi.org/10.1186/s40878-026-00561-4">Cold Feet on Foreign Soil? How Repressive Threats Shape Migrants’ Political Engagement</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Yao-tai Li</p>
  <p class="pub-venue"><em>Comparative Migration Studies</em>, 2026.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1186/s40878-026-00561-4">DOI</a><span class="tags">Migration &amp; diaspora · Civic resilience</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">How do repressive threats in countries of origin influence migrants’ political participation after migration to new countries? While migrating to new countries is often assumed to provide opportunities for political voice, this study reveals a more complex picture. Drawing on survey data from Ukrainian, Polish, and Argentinian migrants in Western democracies, we examine how repressive threats in their home countries continue to shape political engagement across borders. We distinguish between experienced threats (negative consequences of protest participation at home) and perceived threats (awareness of repression at home). We find that repressive threats generally increase migrants’ diasporic political participation in host countries. However, the mechanisms diverge over time. While the mobilizing effect of experienced threats fades as migrants settle, the effect of perceived threats significantly increases. Furthermore, a list experiment reveals that migrants factor arrest risk into their thinking about home-country protest significantly more than non-migrants who remain there; and this effect is driven specifically by perceived threats. Overall, the findings show that repressive threats at home remain crucial to the political calculus of migrants. Rather than escaping repressive threats, migrants carry them, which in turn shape their political engagement.</div></details>
</li>
<li class="pub" data-year="2026" data-themes="mig aut">
  <p class="pub-title"><a href="https://doi.org/10.1177/01979183251409759">Loyal to What and Whom? Relational Loyalty and Migration Politics under Democratic Backsliding</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Gary Tang</p>
  <p class="pub-venue"><em>International Migration Review</em>, 2026.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1177/01979183251409759">DOI</a><span class="tags">Migration &amp; diaspora · Civic resilience</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">What prompts citizens to stay or leave when political conditions deteriorate in their homeland? Traditional theories suggest that loyalty to one's homeland encourages individuals to stay rather than emigrate. Yet, there is limited empirical research examining how specific forms of loyalty influence emigration decision-making. This article analyzes loyalty through a relational lens, focusing on the ideological distance citizens perceive between themselves and others in their political community, rather than their degree of attachment to an identity or political entity. We use the concept of relational loyalty and argue that it plays a role in shaping citizens’ emigration decision-making. Drawing on a survey of pro-democracy protesters in Hong Kong, we find that individuals who perceive themselves as more committed to liberal democratic values than the average citizen are more likely to have formulated concrete emigration plans. However, this perceived value disparity has limited predictive power in determining mere emigration intentions or actual emigration. These results demonstrate that while divergences in political values can influence politically-motivated emigration, their impact varies across different stages of the emigration decision-making process. Our study contributes to the widely used exit-voice framework and deepens our understanding of emigration dynamics among pro-democracy constituencies within authoritarian contexts.</div></details>
</li>
<li class="pub" data-year="2026" data-themes="dig opn">
  <p class="pub-title">Cultivating Digital Citizenship in a Datafied Age: Survey and Experimental Evidence from Hong Kong</p>
  <p class="pub-authors">Kevin K. W. Ip &amp; <span class="me">Samson Yuen</span>*</p>
  <p class="pub-venue"><em>Big Data &amp; Society</em> 13(4), 2026.</p>
  
  <div class="pub-meta"><span class="tags">Digital politics · Public opinion</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">How can individuals function as active participants in a datafied society? What skills or capacities do they need? This study examines two aspects of digital citizenship in a datafied society—data literacy and data efficacy—using a mixed-methods design in Hong Kong. Based on an original survey (N = 3279), we find that younger, more educated, and politically dissatisfied individuals demonstrate higher data literacy, and that diverse and frequent digital engagement predicts data literacy. A randomized controlled trial (RCT; N = 624), combined with post-RCT focus groups, further tested the effect of two interventions in improving data literacy and efficacy: informational exposure via a chat messaging app and face-to-face deliberation through a workshop. Both interventions modestly improved data literacy among participants, particularly in the participatory aspect. However, only informational exposure significantly enhanced participants’ data efficacy, while deliberation unexpectedly reduced it. These findings tentatively suggest that informational exposure may be a promising and scalable strategy for strengthening data literacy and efficacy, while deliberative participation appears to heighten critical awareness at the cost of short-term confidence. Our exploratory study underscores the need to design data education programs that balance competence and critical awareness to foster digital citizenship.</div></details>
</li>
<li class="pub" data-year="2026" data-themes="vio opn">
  <p class="pub-title"><a href="https://doi.org/10.1177/07388942261454708">Turning a Blind Eye? Understanding Citizens’ Tolerance for Protester Violence</a></p>
  <p class="pub-authors">Sooyeon Kang &amp; <span class="me">Samson Yuen</span>*</p>
  <p class="pub-venue"><em>Conflict Management and Peace Science</em>. Online first, 2026.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1177/07388942261454708">DOI</a><span class="tags">Protest violence · Public opinion</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">When do ordinary citizens find protester violence permissible? Although research shows that public support for protests typically decreases when protesters use violent tactics, we argue that certain situations elicit greater toleration or endorsement of such tactics among bystanders. We examine the question with a preregistered survey experiment that randomizes protester tactics, police responses, and issue frames, while distinguishing between respondents’ private and public attitudes toward protesters’ actions. Our findings show that citizens are more likely to endorse protester violence—neither privately nor publicly criticizing protesters—when it follows police repression than when police remain restrained, as it elicits moral justification for violent tactics. Conversely, when citizens support protesters’ goals, they are somewhat more likely to tolerate violence—withholding public criticism despite private disapproval—although this effect is less pronounced. The results show how state repression can convert latent criticism into tacit acceptance, showing how people can sometimes “turn a blind eye” to protester violence. The distinction between public and private attitudes toward contentious political actions helps explain why violent flanks sometimes thrive despite prevailing norms favoring non-violence, and cautions policymakers against aggressive policing that may backfire by legitimizing violent escalation.</div></details>
</li>
<li class="pub" data-year="2026" data-themes="vio mob">
  <p class="pub-title"><a href="https://doi.org/10.1093/jopres/xjaf013">Braking Bad: How Internal Brakes Restrain Violent Tactics in Leaderless Protests</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Journal of Peace Research</em> 63(1): 41–54, 2026.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1093/jopres/xjaf013">DOI</a><span class="tags">Protest violence · Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">How do protesters restrain their use of violent tactics in leaderless and decentralized mass protests? While existing research highlights the role of leaders and movement organizations in enforcing nonviolent discipline, we lack understanding of how protester violence is regulated from within protest movements in the absence of centralized leadership. This article addresses this puzzle through a case study of Hong Kong's Anti-Extradition Movement of 2019. Through content and descriptive statistical analysis of LIHKG, an influential online discussion forum widely used by protesters during the movement, I examine the discursive strategies protesters employed to restrain violent escalation through the construction of “internal brakes”—discursive reasonings that aim to establish normative boundaries around the tactical use of violence. In addition to describing the basic characteristics of these internal brakes, I identify four subtypes based on their normative logic: proportionality, conditionality, consequentiality, and moral sanity. By analyzing how these brakes emerged and operated in relation to various forms of protester violence during the movement, I demonstrate that their salience varied depending on contextual factors including the target scope, predictability, and severity of the violence they aimed to restrain. The findings contribute to the contentious politics literature by developing a novel theoretical framework for understanding self-regulation mechanisms in leaderless and decentralized movements that experience tactical radicalization.</div></details>
</li>
<li class="pub" data-year="2026" data-themes="mob">
  <p class="pub-title"><a href="https://doi.org/10.1111/pops.70147">Group Identification and Contribution Guilt Predict Political Consumerism</a></p>
  <p class="pub-authors">Jack W. Klein, Ka Wan Chan, <span class="me">Samson Yuen</span> &amp; Christian S. Chan</p>
  <p class="pub-venue"><em>Political Psychology</em> 47(3): e70147, 2026.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1111/pops.70147">DOI</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Participation in ideologically motivated boycotts and buycotts (i.e., political consumerism) represents an increasingly important form of collective action. However, relatively few studies have investigated this phenomenon, and little is known about its psychological predictors. We tested whether group-based psychological constructs—group identification and contribution guilt (i.e., guilt arising from the perception of having insufficient contribution to a cause)—predicted political consumerism in the context of the 2019–2020 Hong Kong protests. Study 1, a large two-wave prospective study (N = 6014), found that identification with the radical faction of the protest movement and contribution guilt predicted future participation in boycotts and buycotts. Likewise, Study 2, a pre-registered daily diary study (N = 110), found that identification with the protest movement and contribution guilt regarding political consumerism significantly predicted actual political consumerism behavior. Together, this research provides ecologically valid evidence that group identification and contribution guilt are important predictors of political consumerism.</div></details>
</li>
</ol>
</section>
<section class="year-group" data-year="2025">
<h3 class="year-head">2025</h3>
<ol class="pub-list">
<li class="pub" data-year="2025" data-themes="aut opn">
  <p class="pub-title">Echoes of Silence: How Social Influence Fosters Self-Censorship under Democratic Backsliding</p>
  <p class="pub-authors"><span class="me">Samson Yuen</span>* &amp; Francis L. F. Lee</p>
  <p class="pub-venue"><em>Democratization</em> 32(5): 1213–1238, 2025.</p>
  
  <div class="pub-meta"><span class="tags">Civic resilience · Public opinion</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Self-censorship is a ubiquitous phenomenon in authoritarian regimes. Despite the abundance of research empirically identifying its prevalence in such contexts, little is known about how self-censorship spreads among ordinary citizens, especially under democratic backsliding and authoritarian onset. This article argues that social influence plays a pivotal role in shaping individuals’ decision to self-censor. Based on a cross-sectional survey of pro-democracy protesters in Hong Kong following the introduction of a national security law in 2020, we find that respondents are more likely to exercise self-censorship in their daily lives when they (1) have received cautionary reminders from family members and peers or (2) have more acquaintances who are self-censoring. Further analysis indicates that both effects – known as direct persuasion and observational learning, respectively – are partially mediated by respondents’ risk perception and emotional reactions. The findings show that multiple mechanisms could be at work to effectuate self-censorship, challenging the notion that self-censorship is induced merely by the “self”. By highlighting the role of social influences, this study shed lights on the micro-foundation of authoritarianism and reveals how self-censorship reproduces and diffuses during democratic backsliding.</div></details>
</li>
<li class="pub" data-year="2025" data-themes="aut mob">
  <p class="pub-title"><a href="https://doi.org/10.1080/14742837.2025.2481050">Protest Memories and Individual Persistence: Examining Participants’ Intention to Remember a Movement under Democratic Backsliding</a></p>
  <p class="pub-authors">Francis L. F. Lee, <span class="me">Samson Yuen</span> &amp; Gary Tang</p>
  <p class="pub-venue"><em>Social Movement Studies</em>. Online first, 2025.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/14742837.2025.2481050">DOI</a><span class="tags">Civic resilience · Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Researchers have paid increasing attention to the movement-memory nexus and recognized the role memories play in sustaining movement continuity. This article focuses on the role of individuals’ intention to remember in the movement abeyance process. Defined as a subjective emphasis on the need to remember a protest movement for the purpose of preserving the movement’s legacy and significance into the future, intention to remember is posited as part of a cluster of mutually reinforcing beliefs, attitudes, and behavior that sustain individual movement engagement in times of abeyance. Empirical analysis of a survey of participants in Hong Kong’s Anti-ELAB Movement, conducted three years after the protests ended, supports the arguments by showing that intention to remember positively relates to persistent actions, movement evaluation, collective efficacy, and collective identification. Nonetheless, intention to remember is related only to recall of protest events involving violence against protesters, but not to recall of peaceful protest events.</div></details>
</li>
<li class="pub" data-year="2025" data-themes="aut">
  <p class="pub-title"><a href="https://doi.org/10.1080/00472336.2024.2424173">Adaptation and Resilience: How Pro-Democracy Protesters Respond to Autocratisation in Hong Kong</a></p>
  <p class="pub-authors">Francis L. F. Lee, <span class="me">Samson Yuen</span> &amp; Gary Tang</p>
  <p class="pub-venue"><em>Journal of Contemporary Asia</em> 55(5): 801–821, 2025.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/00472336.2024.2424173">DOI</a><span class="tags">Civic resilience</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Since the end of the Anti-Extradition Law Amendment Bill (Anti-ELAB) protests, Hong Kong has experienced rapid autocratisation. While many pro-democracy citizens had opted for exit and emigrated, even more had stayed. How do pro-democracy citizens in Hong Kong respond to the political changes? In what ways do they adapt to the new political environment? And to what extent are they holding onto their values and beliefs? To answer such questions, this article develops the concept of adaptive resilience, compares it with other possible responses to autocratisation, and specifies an approach to empirically differentiate among the various responses. It then utilises a survey of the Anti-ELAB protesters conducted in February 2023 to demonstrate the presence of adaptive resilience among this group of pro-democracy citizens. Specifically, former protesters exhibited a significant degree of adaptation to the changing political reality. Yet, adaptation is associated with critical judgments, pro-democracy values, value-expressive behaviours, the Hongkonger identity, and intention to remember the Anti-ELAB protests. The analysis also illustrates the role of social support – represented by social trust, network homogeneity, and frequency of social gatherings – in building adaptive resilience. Implications of the findings on democratic resilience in Hong Kong are discussed.</div></details>
</li>
<li class="pub" data-year="2025" data-themes="mig">
  <p class="pub-title"><a href="https://doi.org/10.1080/14631369.2025.2551704">Citizens in Transit: Diasporic Citizenship and Hong Kong BNO Migrants in the UK</a></p>
  <p class="pub-authors">Kitty Ho, <span class="me">Samson Yuen</span>* &amp; Gary Tang</p>
  <p class="pub-venue"><em>Asian Ethnicity</em>, 2025.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/14631369.2025.2551704">DOI</a><span class="tags">Migration &amp; diaspora</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Research on diasporic citizenship focused on how migrants engage in transnational activism in their home and host countries. However, this research has overlooked the critical question of how migrants develop their practices of diasporic citizenship, particularly during the early stages of resettlement. This article addresses this gap by examining the citizenship practices of Hong Kong BN(O) migrants in the U.K, and argues that their past experiences in homeland and the political opportunity structures are key factors shaping their diasporic citizenship. Drawing on focus groups, we demonstrate that these migrants, despite paying attention to homeland affairs, have refrained from collective mobilization due to low political efficacy and fear of transnational repression. However, rather than becoming politically inactive, they have adopted individualized strategies to transplant their civic aspirations from their homeland. These include building a distinct Hongkonger identity, branding themselves as ‘good’ immigrants, and exercising their voting rights. Our findings provide nuanced understanding of the formative stage of migrants’ sense of diasporic citizenship.</div></details>
</li>
</ol>
</section>
<section class="year-group" data-year="2023">
<h3 class="year-head">2023</h3>
<ol class="pub-list">
<li class="pub" data-year="2023" data-themes="hlth">
  <p class="pub-title"><a href="https://doi.org/10.1016/j.vaccine.2023.08.068">When to Be Vaccinated? What to Consider? Modelling Decision-Making and Time Preference for COVID-19 Vaccine through a Conjoint Experiment</a></p>
  <p class="pub-authors">Ricci P. H. Yue, Bobo H. P. Lau, S. M. Ng, Cecilia L. W. Chan &amp; <span class="me">Samson Yuen</span>*</p>
  <p class="pub-venue"><em>Vaccine</em> 41(42): 6300–6308, 2023.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1016/j.vaccine.2023.08.068">DOI</a><span class="tags">Public health</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">How do citizens choose COVID-19 vaccines, and when do they wish to be vaccinated? A choice-based conjoint experiment was conducted in Hong Kong to examine factors that shape citizens’ preference toward COVID-19 vaccines and their time preference to be vaccinated, which is overlooked in extant literature. Results suggest people are most concerned about vaccines’ efficacy and severe side-effects, and that cash incentives are not useful in enhancing vaccine appeal. The majority of respondents show low intention for immediate vaccination, and many of them want to delay their vaccination. Further analysis shows that their time preference is shaped more by respondent characteristics than vaccine attributes. In particular, confidence in the vaccine, trust in government, and working in high-risk professions are associated with earlier timing for vaccine uptake. Meanwhile, forced COVID testing would delay vaccination. The findings offer a novel view in understanding how people decide whether and when to receive new vaccines, which have pivotal implications for a head start of any mass vaccination programs.</div></details>
</li>
<li class="pub" data-year="2023" data-themes="mob aut">
  <p class="pub-title"><a href="https://doi.org/10.1086/725129">Groundwork for Democracy? Community Activism and Movement Abeyance in Post-Handover Hong Kong</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; John C. H. Mok</p>
  <p class="pub-venue"><em>The China Journal</em> 90: 78–105, 2023.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1086/725129">DOI</a><span class="tags">Contentious politics · Civic resilience</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Studies on Hong Kong’s contentious politics have focused primarily on the high tides of mobilization. Scant attention is paid to what became of the intense mobilizations following their decline. This article spotlights the “abeyance” politics of community activism, in which activists sought to make territorial communities an arena of social and political participation in quieter times after mass mobilizations. Drawing on the concept of abeyance from political sociology, we argue that community activism served as “abeyance structures” after the mass mobilizations in the early 2010s, a major protest cycle preceding the 2019 anti-extradition movement. Based on mixed methods and original data, we argue that these abeyance structures not only allowed activists to maintain their political engagement but also gave rise to various practices of “lived citizenship” in territorial communities. These practices produced a changing sense of political subjectivity among citizens, establishing a more grounded notion of democracy that emphasizes their participation in local affairs and social entitlements. Our findings aim to enrich the literature on movement abeyance and provide a nuanced understanding of political activism in Hong Kong beyond street politics.</div></details>
</li>
<li class="pub" data-year="2023" data-themes="vio">
  <p class="pub-title"><a href="https://doi.org/10.1177/00220027231154451">Tolerant Solidarity with Violent Protesters: Evidence from a Survey Experiment</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Journal of Conflict Resolution</em> 67(9): 1731–1756, 2023.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1177/00220027231154451">DOI</a><!-- TODO add URL: <a class="chip" href="">Appendix</a> --><!-- TODO add URL: <a class="chip" href="">Replication data</a> --><!-- TODO add URL: <a class="chip" href="">R code</a> --><span class="tags">Protest violence</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Conventional wisdom holds that violent protests alienate the public. But violence could also create tactical disagreement among protesters and weaken their unity. So, to what extent does protesters’ use of violence erode intra-movement cohesion? This article argues that protesters can preserve cohesion by falsifying their private moral preferences and restraining themselves from public denunciation, an act which I characterize as ‘tolerant solidarity’. Based on a survey experiment on participants of Hong Kong’s 2019 protests, I examine how their private and public preferences toward violence change in response to three divisive conditions: protesters taking the initiative, violence causing physical harm, and violence targeting counter-protesters. Results show while these divisive conditions make respondents more likely to morally disapprove violence, the effects are weaker in their support for public denunciation, an indication that their private preferences are partially concealed. Findings contribute to the study of contentious politics by advancing a more complex understanding of movement cohesion when protester violence is involved.</div></details>
</li>
<li class="pub" data-year="2023" data-themes="vio">
  <p class="pub-title"><a href="https://doi.org/10.1111/pops.12933">Understanding Non-Normative Civil Resistance under Repression: Evidence from Hong Kong and Chile</a></p>
  <p class="pub-authors">Mengyao Li, Aya Adra, <span class="me">Samson Yuen</span>, Salvador Vargas Salfate, Ka-Ming Chan &amp; Anna Baumert</p>
  <p class="pub-venue"><em>Political Psychology</em>, 2023.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1111/pops.12933">DOI</a><span class="tags">Protest violence</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The present research examined the psychological processes underlying engagement in non-normative forms of resistance and the role of repression. We conducted two studies in the contexts of two distinct social movements, both characterized by high levels of repression— the Anti-Extradition Law Amendment Bill Movement in Hong Kong and the “Chilean Spring” protests of 2019–2020. First, we tested whether non-normative resistance was motivated by (1) moralization of non-normative actions (moralization hypothesis), (2) perceived low efficacy of normative actions and lack of hope (nothing-to-lose hypothesis), or (3) perceived efficacy of non-normative actions in achieving movement goals (strategic choice hypothesis). Our results provided converging evidence for the moralization and strategic choice hypotheses, but not the nothing-to-lose hypothesis. Furthermore, we proposed and provided evidence for a model of movement escalation, whereby experiences of police violence predicted stronger willingness to engage in future non-normative actions via heightened motivations for non-normative resistance and increased risk perceptions. Taken together, these findings illuminate that repression in the form of coercive police violence may be ineffective in quelling social unrest. Rather, it can contribute to the radicalization of protesters. Potential boundary conditions and cross-contextual generalizability of the current results are discussed.</div></details>
</li>
<li class="pub" data-year="2023" data-themes="state">
  <p class="pub-title"><a href="https://doi.org/10.1017/gov.2021.39">Institutional Foundation of Countermobilization: Elites and Pro-Regime Grassroots Organizations in Post-Handover Hong Kong</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Government and Opposition</em> 58(2): 316–337, 2023.</p>
  <p class="award">Shortlisted, ICAS 2023 Best Article Prize on Global Hong Kong Studies</p>
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1017/gov.2021.39">DOI</a><span class="tags">State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Countermobilization has been a common strategy for autocrats to counteract the threat of opposition. Although the use of countermobilization has drawn scholarly attention, research on the mechanisms that enable countermobilization remains limited. This article underscores the role of political institutions in allowing autocrats to carry out countermobilization through incentivizing elites to serve as a bridge between the state and the masses. Focusing on the case of Hong Kong, where pro-government countermobilization is rising along with pro-democracy challenges against the hybrid regime, the article argues that countermobilization is enabled because societal elites are incentivized through political institutions to organize the masses and develop mobilization capacity through grassroots organizations. Using original elite biographical data and organizational data, the article shows that elites with more ties with grassroots organizations are more likely to remain in office in the Chinese People's Political Consultative Conference. The findings offer an institutionalist explanation of how authoritarian rulers enact countermobilization by leveraging elite intermediaries and their grassroots networks.</div></details>
</li>
<li class="pub" data-year="2023" data-themes="mob dig">
  <p class="pub-title"><a href="https://doi.org/10.1080/14742837.2021.2011189">Instagram Networks and Social Capital: Teenage Activism in Hong Kong’s Anti-Extradition Bill Movement</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Gary Tang</p>
  <p class="pub-venue"><em>Social Movement Studies</em> 22(5–6): 706–727, 2023.</p>
  <p class="award">Honourable Mention, Britta Baumgarten Memorial Prize</p>
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/14742837.2021.2011189">DOI</a><span class="tags">Contentious politics · Digital politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The extensive participation of secondary school students was one of the features that characterized Hong Kong’s Anti-Extradition Law Amendment Bill Movement . Lacking the power and resources enjoyed by adults, how do these teenagers organize protest actions? While recent scholarship focuses on how recent youth activism is facilitated by the prevalent use of social media, this article argues that digitally-based, informal social movement groups formed by student activists played a crucial role in unleashing teenage youth’s social capital. By activating their schools’ alumni networks, school reputation and joint-school ties, these digitally-based groups initiated a wide array of collective actions that mobilized scores of teenagers. However, despite forming a decentralized structure, these groups were unequal in terms of their mobilization power. Reputable schools with strong alumni networks and joint-school linkages are more capable of shaping movement narratives and mobilizing territory-wide protest actions. In contrast, schools with weaker social capital are more likely to organize actions with neighbouring schools within local districts and rely on external help. Our findings contribute to social movement studies by demonstrating how teenage youth engage in protests and how informal, Internet-initiated protest organizations play a crucial role in shaping movement dynamics.</div></details>
</li>
</ol>
</section>
<section class="year-group" data-year="2022">
<h3 class="year-head">2022</h3>
<ol class="pub-list">
<li class="pub" data-year="2022" data-themes="mob">
  <p class="pub-title"><a href="https://doi.org/10.1017/S0305741022000236">Total Mobilisation from Below: Abeyance Networks, Threats and Emotions in Hong Kong’s Freedom Summer</a></p>
  <p class="pub-authors">Edmund W. Cheng, <span class="me">Samson Yuen</span>*, Francis L. F. Lee &amp; Gary Tang</p>
  <p class="pub-venue"><em>The China Quarterly</em> 251: 629–659, 2022.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1017/S0305741022000236">DOI</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">This article examines the origins and dynamics of an extraordinary wave of protests in Hong Kong in 2019–2020. Despite lacking visible political opportunities and organizational resources, the protest movement drew resilient, mass participation unparalleled in the city's history and much of the world. Drawing from original on-site surveys and online datasets, we conceptualize the Anti-Extradition Law Amendment Bill Movement as a form of “total mobilization from below.” The totality of the mobilization depended on a set of interactive mechanisms: abeyant civil society networks concealed after the 2014 Umbrella Movement were activated by threats over extradition and institutional decay, whereas affective ties developed through conflicts and mutual assistance were amplified by digital communication. The movement's characteristics in terms of protest scale, mobilizing structure, use of alternative spaces, and group solidarity are examined. The spasmodic moments of mobilization are explained by a nexus of network building that took place in an unreceptive environment and at a critical juncture. The roles of threats and emotions in mass mobilizations are also analysed.</div></details>
</li>
<li class="pub" data-year="2022" data-themes="mob">
  <p class="pub-title"><a href="https://doi.org/10.1177/00811750211071130">Surveying Spontaneous Mass Protests: Mixed-Mode Sampling in Hong Kong’s Anti-Extradition Bill Movement</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span>, Gary Tang, Francis L. F. Lee &amp; Edmund W. Cheng</p>
  <p class="pub-venue"><em>Sociological Methodology</em> 52(1): 75–102, 2022.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1177/00811750211071130">DOI</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Protest survey is a standard tool for scholars to understand protests. However, although protest survey methods are well established, the occurrence of spontaneous and leaderless protests has created new challenges for researchers. Not only do their unpredictable occurrences hinder planning, their fluidity also creates problems in obtaining representative samples. This article addresses these challenges based on our research during Hong Kong’s Anti-Extradition Law Amendment Bill Movement. We propose a mixed-mode sampling method combining face-to-face survey and smartphone-based online survey (onsite and post hoc), which can maximize sample sizes while ensuring representativeness in a cost-effective manner. Test results indicate that key variables from the survey modes are not statistically different in a consistent manner, except for age. Our findings show mixed-mode sampling can better capture protesters’ characteristics in contemporary protests and is replicable in other contexts.</div></details>
</li>
<li class="pub" data-year="2022" data-themes="opn hlth">
  <p class="pub-title"><a href="https://doi.org/10.1111/bjso.12529">Pandemic Vulnerability, Policy Feedback and Support for Immigration: Evidence from Asia</a></p>
  <p class="pub-authors">Siu-yau Lee, <span class="me">Samson Yuen</span>, Nick H. K. Or, Edmund W. Cheng &amp; Ricci P. H. Yue</p>
  <p class="pub-venue"><em>British Journal of Social Psychology</em> 61(4): 1124–1143, 2022.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1111/bjso.12529">DOI</a><span class="tags">Public opinion · Public health</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Past studies have shown that disease threat increases people's hostility towards immigrants. However, in our survey (N = 9571) conducted in five advanced Asian economies during the outbreak of COVID-19, we found that COVID-19 vulnerability was positively associated with support for immigration. Drawing on insight from policy feedback theories, we propose that the positive association is caused by the presence of widespread border crossing restrictions, which have changed the meaning and cost implications of COVID-19. As the outbreak expands, the pandemic has become not just a threat to people's health but also a barrier to globalization. Consequently, people who are worried about the disease may see globalization processes, including migration, as signs of pandemic relief. We find supportive evidence in our analysis. First, the positive association between COVID-19 vulnerability and support for immigration is more salient among respondents who considered restrictions on international travel to be stringent. Second, the positive association between COVID-19 vulnerability and immigration attitude was mediated by perceived economic threat from the pandemic and contribution by immigrants towards the containment of the pandemic. These findings suggest that disease control measures adopted at the global level may alter certain widely accepted effects of disease threat on immigration attitudes.</div></details>
</li>
<li class="pub" data-year="2022" data-themes="hlth opn">
  <p class="pub-title"><a href="https://doi.org/10.1016/j.puhe.2022.03.013">Understanding the Societal Factors of Vaccine Acceptance and Hesitancy: Evidence from Hong Kong</a></p>
  <p class="pub-authors">Bobo H. P. Lau, <span class="me">Samson Yuen</span>, Ricci P. H. Yue &amp; Karen A. Grépin</p>
  <p class="pub-venue"><em>Public Health</em> 207: 39–45, 2022.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1016/j.puhe.2022.03.013">DOI</a><span class="tags">Public health · Public opinion</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Vaccination is considered to be an important public health strategy for controlling the COVID-19 pandemic. Besides subjective evaluations of the vaccine and the health threat, societal factors have been seen as crucial to vaccination decisions. Based on a socioecological perspective, this study examines the role of societal factors in COVID-19 vaccine hesitancy in Hong Kong. An online survey was fielded between 25 and 28 June 2021, collecting 2753 complete responses. Multinomial logistic regression was conducted to examine how subjective evaluations of the vaccine (summarised by the 5C model – Confidence, Collective responsibility, Constraints, Complacency and Calculation), threat perception, interpersonal influences and institutional trust contribute to explaining three types of decision – acceptant (vaccinated, scheduled or indicated ‘Yes’), hesitant (unvaccinated and indicated ‘Maybe’ on intention) and resistant (unvaccinated and indicated ‘No’). A total of 43.2%, 21.7% and 35.1% of respondents were acceptant, hesitant and resistant. Although the 5C model remained useful in explaining vaccination decisions, respondents were heavily influenced by the decisions of their family, although they were less influenced by friends. Second, respondents tended to accept the vaccine when they had a weaker perception that the act is supportive of the government and were less resistant if they had stronger institutional trust. Under the low-incidence and low-trust environment such as Hong Kong, vaccination decisions are heavily influenced by family's decision and the perception of vaccination as socially and politically desirable. Our findings highlight the importance of a nuanced conception of interpersonal and political influence towards vaccine acceptance/hesitancy.</div></details>
</li>
</ol>
</section>
<section class="year-group" data-year="2021">
<h3 class="year-head">2021</h3>
<ol class="pub-list">
<li class="pub" data-year="2021" data-themes="vio mob opn">
  <p class="pub-title"><a href="https://doi.org/10.1080/00472336.2021.1910330">Dynamics of Tactical Radicalization and Public Receptiveness in Hong Kong’s Anti-Extradition Bill Movement</a></p>
  <p class="pub-authors">Francis L. F. Lee, Edmund W. Cheng, Gary Tang, <span class="me">Samson Yuen</span> &amp; Hai Liang</p>
  <p class="pub-venue"><em>Journal of Contemporary Asia</em> 52(3): 429–451, 2021.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/00472336.2021.1910330">DOI</a><span class="tags">Protest violence · Contentious politics · Public opinion</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The Anti-Extradition Law Amendment Bill (Anti-ELAB) movement in Hong Kong was marked by a significant degree of tactical radicalisation in its first six months. Yet the movement also succeeded in maintaining a high degree of solidarity and public support. This article explains how tactical radicalisation and public receptiveness toward radical actions was achieved. It does this by drawing upon protest onsite survey data, public opinion poll data, analysis of digital media contents and field observations. Theoretically, it combines a relational approach with an emphasis on the role of discursive negotiation. The article first reconstructs the trend of movement radicalisation in Hong Kong since the late 2000s. It then examines the interactional dynamics that drove the process of radicalisation along multiple pathways during the first six months of the Anti-ELAB movement. The articulation of justifications and discursive negotiation of collective restraints is then examined. Overall, the analysis reconstructs the process of stepwise and constrained radicalisation in the Anti-ELAB movement. General theoretical implications of the analysis are discussed.</div></details>
</li>
<li class="pub" data-year="2021" data-themes="hlth">
  <p class="pub-title"><a href="https://doi.org/10.1080/14650045.2020.1863791">Of Mad Cows and Dead Pigs: Negotiating Food Safety and Sovereignty in Taiwan</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Karita Kan</p>
  <p class="pub-venue"><em>Geopolitics</em> 27(5): 1552–1573, 2021.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/14650045.2020.1863791">DOI</a><span class="tags">Public health</span></div>
  
</li>
<li class="pub" data-year="2021" data-themes="mob dig">
  <p class="pub-title"><a href="https://doi.org/10.1017/S146810992100030X">Solidarity in Diversity: Online Petitions and Collective Identity in Hong Kong’s Anti-Extradition Bill Movement</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Kin-long Tong</p>
  <p class="pub-venue"><em>Japanese Journal of Political Science</em> 22(4): 215–232, 2021.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1017/S146810992100030X">DOI</a><span class="tags">Contentious politics · Digital politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Collective identity is a key catalyst of protest mobilization. How does collective identity come into existence among strangers with diverse backgrounds, especially in movements without a centralized leadership? Although collective identity is often seen as something constructed by movement organizations or out of established networks, we describe a more bottom-up and decentralized process in which movement collective identity is created through the horizontal mobilization of intermediate identities, which leverage pre-existing social identifications to induce commitment among individuals. Focusing on Hong Kong's Anti-Extradition Bill Movement of 2019, we argue that online petitions against the controversial bill created intermediate group identities among myriad social groups, such as alumni, professions, hobby groups, and residential communities. These intermediate identities provided rich discursive resources for previously disconnected individuals to collectively perceive the threat of the bill and see the obligation to act, which, in turn, shaped a strong collective identity early on in the protests. Our findings may help contribute to a more nuanced understanding of collective identity formation in contemporary leaderless movements.</div></details>
</li>
<li class="pub" data-year="2021" data-themes="mob">
  <p class="pub-title"><a href="https://doi.org/10.1111/socf.12744">Disciplining Student Activism: Secondary Schools as Sites of Political Struggle during Mass Protests</a></p>
  <p class="pub-authors">Kin-long Tong &amp; <span class="me">Samson Yuen</span>*</p>
  <p class="pub-venue"><em>Sociological Forum</em> 36(1): 984–1004, 2021.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1111/socf.12744">DOI</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Throughout history, student activism has been a powerful force in promoting social and political changes. During the process, schools—serving in part as an institution of social control—often become a site of contestation, where student activists may clash with the school authorities when mobilizing their peers and fighting for protest goals. Focusing on Hong Kong’s Anti-Extradition Bill Movement, which saw extensive participation among secondary school students, this article examines how secondary schools in a non-democratic context dealt with campus protests and how student activists negotiated space for dissent. Based on an on-site survey on student protesters and semi-structured interviews with teachers and student activists, we demonstrate how schools attempted to de-politicize the campus through spontaneously expanding their “hidden curriculum,” particularly by creating and repurposing school rules in the face of mounting student activism. In turn, progressive teachers and students developed innovative tactics to negotiate or circumvent these ad hoc school rules. Our findings contribute to the field of sociology of education and contentious politics by exploring the politics of school rules and the complex relationship between schools, teachers, and students during social movements.</div></details>
</li>
<li class="pub" data-year="2021" data-themes="mob dig">
  <p class="pub-title"><a href="https://doi.org/10.1080/1369118X.2021.1877772">Affordances, Movement Dynamics, and LIHKG as a Centralized Communication Platform in the 2019 Hong Kong Protests</a></p>
  <p class="pub-authors">Francis L. F. Lee, Edmund W. Cheng, Gary Tang, <span class="me">Samson Yuen</span> &amp; Hai Liang</p>
  <p class="pub-venue"><em>Information, Communication &amp; Society</em>, 2021.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/1369118X.2021.1877772">DOI</a><span class="tags">Contentious politics · Digital politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Much contemporary social mobilization is digitally enabled. Digital media may provide the communication platforms on which supporters deliberate movement goals, share information, discuss tactics, and generate discourses in response to ongoing happenings. Yet digital media’s capability to serve these functions should depend on platform-specific affordances and movement dynamics. Based on such premises, this article examines how the online forum LIHKG became the central communication platform in the Anti-Extradition Bill Movement in Hong Kong. Empirically, digital media and content analysis data help establish the forum’s prominence during the first few months of the movement, while analyses of protest onsite survey data show how the use of LIHKG systematically related to several movement-related attitudes among the protesters. The article highlights the affordances and movement dynamics that allow the forum to play the role. It contributes to understanding the factors that shape the role and impact of digital media platforms in social mobilization.</div></details>
</li>
<li class="pub" data-year="2021" data-themes="state">
  <p class="pub-title"><a href="https://doi.org/10.1177/0097700420934093">Native-Place Networks and Political Mobilization: The Case of Post-Handover Hong Kong</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Modern China</em> 47(5): 510–539, 2021.</p>
  <p class="award">ICAS 2021 Best Article Prize on Global Hong Kong Studies · Academy of Hong Kong Studies 2021 Outstanding Paper Award</p>
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1177/0097700420934093">DOI</a><span class="tags">State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Native-place associations have played an indispensable role in the global migration of ethnic Chinese. Although there has been growing attention to their political role in advancing the Chinese state’s interests, few studies have looked into how they are organized and how they operate vis-à-vis the state. This article focuses on post-handover Hong Kong, where native-place associations, despite their long presence, are still growing in number and sophistication after the 1997 handover. It posits that native-place associations there are forming a “cultural nexus” through which the Chinese state fosters political mobilization in support of its interests and policies. Based on an original set of event and biographical data, it shows that native-place associations are consolidating into a massive network connected by power-seeking elites. It also demonstrates how these associations seek to renew the significance of native-place and national identities. The findings point to how native-place associations may serve as a powerful cultural space for the Chinese state to project its influence offshore.</div></details>
</li>
<li class="pub" data-year="2021" data-themes="opn hlth">
  <p class="pub-title"><a href="https://doi.org/10.1080/17457289.2021.1924732">Risk Perceptions, Anxiety and the Future of International Trade: A Cross-National Study of Public Trade Preferences in Asia under COVID-19</a></p>
  <p class="pub-authors">Nick Or, Edmund W. Cheng, Ricci P. H. Yue &amp; <span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Journal of Elections, Public Opinion and Parties</em> 31(1): 26–40, 2021.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/17457289.2021.1924732">DOI</a><span class="tags">Public opinion · Public health</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The COVID-19 pandemic has stalled the world’s economic activities and obscures the future of economic and trade. Many observers concern that the pandemic would result in growing protectionist attitudes in trade. This article provides one of the first systematic assessments to examine the impact of the COVID-19 pandemic on the public’s trade preferences. Using original cross-national surveys in six key and highly integrated economies in Asia – Hong Kong, Japan, Singapore, South Korea, Taiwan, and Thailand – we found that most people support establishing closer trade relationships with foreign countries. However, most people prefer to buy more domestic products than foreign products. We test a behavioural model of trade preferences to understand the psychological impacts of COVID-19 pandemic. Consistent with prior studies, we found that a greater level of anxiety is negatively associated with support for trade and foreign product preference, after controlling for the effects of ethnocentrism, education and other socioeconomic factors. Job and health insecurities reduced public preference for buying more foreign products, but it stimulated more support for trade with other countries. This study contributes to the behavioural theory of international political economy and sheds light on the future of economic globalization.</div></details>
</li>
<li class="pub" data-year="2021" data-themes="hlth state">
  <p class="pub-title"><a href="https://doi.org/10.1080/17441692.2021.1877769">A Tale of Two City-States: A Comparison of the State-Led vs Civil Society-Led Responses to COVID-19 in Singapore and Hong Kong</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span>, Edmund W. Cheng, Nick Or, Karen A. Grépin, King-wa Fu, Ka Chun Yung &amp; Ricci P. H. Yue</p>
  <p class="pub-venue"><em>Global Public Health</em> 16(8–9): 1283–1303, 2021.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/17441692.2021.1877769">DOI</a><span class="tags">Public health · State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The East Asian experience in tackling COVID-19 has been highly praised, but this high-level generalisation neglects variation in pandemic response measures adopted across countries as well as the socio-political factors that shaped them. This paper compares the early pandemic response in Singapore and Hong Kong, two Asian city-states of similar sizes, a shared history of SARS, and advanced medical systems. Although both were able to contain the virus, they did so using two very different approaches. Drawing upon data from a cross-national, probability sample Internet survey conducted in May 2020 as well as media and mobility data, we argue that the different approaches were the result of the relative strength of civil society vs. the state at the outset of the outbreak. In protest-ridden Hong Kong, low governmental trust bolstered civil society, which focused on self-mobilisation and community mutual-help. In Singapore, a state-led response model that marginalised civil society brought early success but failed to stem an outbreak among its segregated migrant population. Our findings show that an active civil society is pivotal to effective outbreak response and that trust in government may not have been as important as a factor in these contexts.</div></details>
</li>
</ol>
</section>
<section class="year-group" data-year="2020">
<h3 class="year-head">2020</h3>
<ol class="pub-list">
<li class="pub" data-year="2020" data-themes="state">
  <p class="pub-title"><a href="https://www.jstor.org/stable/48610604">Deepening the State: The Dynamics of China’s United Front Work in Post-Handover Hong Kong</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Edmund W. Cheng</p>
  <p class="pub-venue"><em>Communist and Post-Communist Studies</em> 53(4): 136–154, 2020.</p>
  
  <div class="pub-meta"><a class="chip" href="https://www.jstor.org/stable/48610604">JSTOR</a><span class="tags">State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">United front work has long been an important tool through which the Chinese Communist
Party exercises political influence in Hong Kong. While existing works have revealed the history, actors, and impact of united front work in this semi-autonomous city, few studies have focused on its changing structure and objectives in the post-handover period. Using publicly available reports and an original event dataset, we show that united front work has involved a steady organizational proliferation of social organizations coupled with their increasingly frequent interaction with the mainland authorities and the Hong Kong government. We argue that united front work has become more decentralized and multilayered in its structure and that its objective has been shifting from elite co-optation to proactive countermobilization against pro-democracy threats. Our findings indicate that state power in post-handover Hong Kong does not solely belong to governmental institutions; it is increasingly exercised through an extensive network comprising multiple state and social actors.</div></details>
</li>
<li class="pub" data-year="2020" data-themes="mob">
  <p class="pub-title"><a href="https://www.jstor.org/stable/48610599">Five Demands and (Not Quite) Beyond</a></p>
  <p class="pub-authors">Francis L. F. Lee, Edmund W. Cheng, <span class="me">Samson Yuen</span> &amp; Gary Tang</p>
  <p class="pub-venue"><em>Communist and Post-Communist Studies</em> 53(4): 22–40, 2020.</p>
  
  <div class="pub-meta"><a class="chip" href="https://www.jstor.org/stable/48610599">JSTOR</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">This article examines the Anti-Extradition Bill (Anti-ELAB) Movement and uses claim making and claim transformation as a window to look at ideological struggle in Hong Kong. The analysis recounts the emergence of a specific configuration of movement claims: the supplementation of the moderate “Five Demands” with the abstract slogan “Revolution of Our Times” and other, more radical demands. The development of the configuration is explained by the strategic interactions among movement actors, the state, and perceived political opportunities. The configuration is also treated as symptomatic of the situation in which “One Country, Two Systems” has lost its legitimacy and independence remains a perceived impossibility.</div></details>
</li>
<li class="pub" data-year="2020" data-themes="state">
  <p class="pub-title"><a href="https://www.jstor.org/stable/26959857">Delivering Services in China’s Fragmented Local State: The Procurement of Social Work NGOs in Guangzhou</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>China Review</em> 20(4): 159–188, 2020.</p>
  
  <div class="pub-meta"><a class="chip" href="https://www.jstor.org/stable/26959857">JSTOR</a><span class="tags">State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Local states in China are increasingly active in delivering social services through formal collaborations with NGOs. However, existing studies tend to treat the local state as a unitary actor, concealing how the dynamics of its different institutional layers shape NGO behavior. Focusing on the government procurement of social work NGOs in Guangzhou through case studies, this article analyzes how different local state institutions in the administrative hierarchy influence NGOs through disparate policy imperatives. While Street Offices consider NGOs as “administrative arms,” the municipal government aims to cultivate their professional capacity for invigorating community services. Although NGOs manipulate such dynamics to prolong survival, these strategies in turn embed them in the local state and shape them into acquiescent service providers. The findings suggest that China’s top-down community governance reforms through NGOs is circumscribed by misaligned policy objectives and wide demographic variation across neighborhoods. They also caution us from seeing state-NGO collaborations as a sign of an expanding civil society..</div></details>
</li>
<li class="pub" data-year="2020" data-themes="state">
  <p class="pub-title"><a href="https://doi.org/10.24043/isj.110">Between High Autonomy and Sovereign Control in a Subnational Island Jurisdiction: The Paradox of Hong Kong under ‘One Country, Two Systems’</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Edmund W. Cheng</p>
  <p class="pub-venue"><em>Island Studies Journal</em> 15(1): 131–150, 2020.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.24043/isj.110">DOI</a><span class="tags">State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Hong Kong’s ‘One Country, Two Systems’ formula has been hailed as an unprecedented political experiment in the People’s Republic of China (PRC) for how it formulates a semi-autonomous jurisdiction within a unitary, single-party state. While the formula has remained constitutionally valid two decades after its implementation, it has been trapped in a tense relationship in actual practice. This article considers the city as a subnational island jurisdiction (SNIJ) and examines its scope for autonomy within and under an authoritarian sovereign state. It argues that the PRC’s central government, prompted by the city’s rising pro-democracy activism and its nascent pro-independence force, has put intensifying emphasis on the ‘one country’ principle by blurring the boundaries between the offshore enclave and the mainland through economic integration, connective infrastructures and legal harmonization. As a result, there is an increasingly blurred line between the ‘two systems’, structured and fostered by the enormous cross-border capital and people flow, although at times moderated and slowed down by local capitalist imperatives and social activism to resist homogenization. Our findings suggest that the contestation between autonomy and sovereign control cannot be read in purely constitutional terms but must be considered within the changing socioeconomic and legal context.</div></details>
</li>
<li class="pub" data-year="2020" data-themes="dig">
  <p class="pub-title"><a href="https://doi.org/10.3390/ijerph17020633">Politically Motivated Internet Addiction: Relationship among Online Information Exposure, Internet Addiction, FOMO, Psychological Well-Being, and Radicalism in a Massive Political Turbulence</a></p>
  <p class="pub-authors">Gary Tang, Eva P. W. Hung, Christopher H. K. Au-Yeung &amp; <span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>International Journal of Environmental Research and Public Health</em> 17(2): 633, 2020.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.3390/ijerph17020633">DOI</a><span class="tags">Digital politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">This research examines the mediating role of the tendency for Internet addiction, fear of missing out (FOMO), and psychological well-being in the relationship between online exposure to movement-related information and support for radical actions. A questionnaire survey that targets tertiary students was conducted during the Anti-Extradition Law Amendment Bill (Anti-ELAB) Movement (N = 290). The findings reveal the mediating effect of Internet addiction and depression on the main relationship. These findings enrich the literature of political communication by addressing the political impact of Internet use beyond digital architecture. From the perspective of psychology, this research echoes the literature that concerns depression symptoms driven by a protest environment. Radical political attitudes driven by depression during protests should also be concerned based on the findings of this survey.</div></details>
</li>
<li class="pub" data-year="2020" data-themes="mob">
  <p class="pub-title"><a href="https://www.jstor.org/stable/26838911">Hong Kong’s Summer of Uprising: From Anti-Extradition to Anti-Authoritarian Protests</a></p>
  <p class="pub-authors">Francis L. F. Lee, <span class="me">Samson Yuen</span>, Gary Tang &amp; Edmund W. Cheng</p>
  <p class="pub-venue"><em>China Review</em> 19(4): 1–32, 2020.</p>
  
  <div class="pub-meta"><a class="chip" href="https://www.jstor.org/stable/26838911">JSTOR</a><span class="tags">Contentious politics</span></div>
  
</li>
</ol>
</section>
<section class="year-group" data-year="2019">
<h3 class="year-head">2019</h3>
<ol class="pub-list">
<li class="pub" data-year="2019" data-themes="mob">
  <p class="pub-title"><a href="https://doi.org/10.17813/1086-671X-24-4-419">Memory in Movement: Collective Identity and Memory Contestation in Hong Kong’s Tiananmen Vigils</a></p>
  <p class="pub-authors">Edmund W. Cheng &amp; <span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Mobilization: An International Quarterly</em> 24(4): 419–437, 2019.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.17813/1086-671X-24-4-419">DOI</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Collective memory shapes collective identity in social movements, yet the cultural process of transforming collective memory into collective identity and actions is anything but linear. While preserving an established historical narrative can maintain movement solidarity, this process is actively contested by multiple actors, which may weaken solidarity and disrupt mobilization. Why does the memory process facilitate collective identity building at one point but not another? What accounts for its success and failure in mobilizing through memories? This article studies the three-decade commemoration of the 1989 Tiananmen protests in Hong Kong to unpack the memory making in movements. We argue that collective-identity building is shaped by the interaction between the repository of memories and the repertoires expressing them. Although the performative repertoire of the vigil has long bestowed moral power to memories of the Tiananmen crackdown, this repertoire is contested by competing repertoires, even though the memory itself is not disputed. Our findings highlight the performative and filtering role of repertoires in reproducing collective memory. They also reveal a dynamic and nuanced relationship between collective memory and identity, especially the mediating factors at work.</div></details>
</li>
<li class="pub" data-year="2019" data-themes="mob">
  <p class="pub-title"><a href="https://doi.org/10.4000/chinaperspectives.8044">Explaining Localism in Post-Handover Hong Kong: An Eventful Approach</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Sanho Chung</p>
  <p class="pub-venue"><em>China Perspectives</em> 3: 19–29, 2019.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.4000/chinaperspectives.8044">DOI</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The pro-democracy movement in post-handover Hong Kong had long been an intense struggle between the hybrid regime and pro-democracy civil society. Since the early 2010s, a new political force, broadly known as the localists, has entered the political domain through a series of protest events and elections. However, just as they gained a foothold in politics, the hybrid regime swiftly moved in to clamp down on the nascent movement to keep them out of the political system. What explains the ebbs and flows of Hong Kong’s localist movement? This essay posits that localism is not an inevitable product of the macro-structural socio-political process, but an amalgam of ideas and action logics assembled sequentially through events and discursive constructions. We argue that localism first emerged through the interplay between anti‑mainlandisation protests and both online and intellectual discourse, and officially ascended to the political stage after the Umbrella Movement. Despite their meteoric rise, localists’ militant actions have allowed the hybrid regime to marginalise the nascent force through legal and non-legal repression, which has in turn created a “divided structure of contestation” among the opposition.</div></details>
</li>
</ol>
</section>
<section class="year-group" data-year="2018">
<h3 class="year-head">2018</h3>
<ol class="pub-list">
<li class="pub" data-year="2018" data-themes="mob">
  <p class="pub-title"><a href="https://doi.org/10.1080/14742837.2018.1434501">Contesting Middle-Class Civility: Place-Based Collective Identity in Hong Kong’s Occupy Mongkok</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Social Movement Studies</em> 17(4): 393–407, 2018.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/14742837.2018.1434501">DOI</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The global wave of popular protests since 2011 has highlighted the importance of place to contentious politics. Focusing on Hong Kong’s Umbrella Movement, this article analyzes how place, when dramatized by the practice of protest camping, shapes collective identity formation and contestation. By examining the Mongkok protest camp, I argue that the symbolic meanings being attributed to the place have shaped a collective identity distinctive from other local protests. This place-based collective identity was constituted by two dimensions: a tactical dimension that advocated militant actions against the police and counter-protesters; and an associational dimension that sought to identify with the grassroots in political activism. While its formation helped to galvanize protesters’ solidarity at the early stage of the movement, the two dimensions gradually generated intensive conflicts, which eventually weakened solidarity and the movement claims.</div></details>
</li>
<li class="pub" data-year="2018" data-themes="mob">
  <p class="pub-title"><a href="https://cup.cuhk.edu.hk/chinesepress/journal/HKS1.1/HKS1.1_7-25.pdf">Rethinking Contentious Politics in Hong Kong: Change and Continuity</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Edmund W. Cheng</p>
  <p class="pub-venue"><em>Hong Kong Studies</em> 1(1): 7–25, 2018.</p>
  <p class="award">Lead article of the inaugural issue</p>
  <div class="pub-meta"><a class="chip" href="https://cup.cuhk.edu.hk/chinesepress/journal/HKS1.1/HKS1.1_7-25.pdf">PDF</a><span class="tags">Contentious politics</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Despite sustaining enviable economic growth after its Handover to China, Hong Kong has witnessed an increasingly contentious society where citizens have continued to protest for their political freedoms. This article is an attempt to rethink the ways of studying popular contention in a subnational, hybrid context, focusing on the case of Hong Kong. How has Hong Kong’s long trajectory of popular protests, despite not being able to bring about institutional changes, reshaped the dynamics and contours of political participation? Departing from what we will identify as the structural-functionalist and neo-institutionalist approaches, we propose to deploy a bottom–up, movement-oriented approach—what we call the “movement field” approach—to identify how state, non-state and quasi-state actors interact to operate between different issues of activism, adopt various contentious practices, and transcend established boundaries of contention. We aim to identify new analytical levers for revealing the neglected dimensions of the city’s contentious politics and for identifying the interplay between their changes and continuities. Our aim is to reveal the impetus and mechanisms for social-political changes in an open society dictated by increasingly authoritarian protocols, and to offer new conceptual and methodological directions that might yield a more profound and nuanced understanding of contentious politics both in and beyond Hong Kong.</div></details>
</li>
<li class="pub" data-year="2018" data-themes="state">
  <p class="pub-title"><a href="https://doi.org/10.1080/10670564.2018.1410976">Negotiating Service Activism in China: The Impact of NGOs’ Institutional Embeddedness in the Local State</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>Journal of Contemporary China</em> 27(111): 406–427, 2018.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1080/10670564.2018.1410976">DOI</a><span class="tags">State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The rise of government procurement has transformed the associational landscape in China. In many localities, local states have launched procurement programs to collaborate with NGOs, which in turn provide social services to community residents. While it has been argued that government funding shapes NGOs into compliant service providers, this article contends that state-funded NGOs are able to engage in advocacy through service delivery, a strategy known as ‘service activism’. By examining three NGOs in Guangdong Province, this article argues that NGOs’ success in service activism is determined by their degree of institutional embeddedness in the local state and the nature of their advocacy strategies. While both strongly or weakly embedded relationships can weaken the impact of advocacy, progressive strategies in sensitive issue areas can weaken collaboration and draw repression.</div></details>
</li>
<li class="pub" data-year="2018" data-themes="hlth">
  <p class="pub-title"><a href="https://doi.org/10.1177/0920203X18769217">Visceral Politics: Food and Risk in China–Taiwan Relations</a></p>
  <p class="pub-authors">Karita Kan &amp; <span class="me">Samson Yuen</span></p>
  <p class="pub-venue"><em>China Information</em> 32(3): 443–462, 2018.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1177/0920203X18769217">DOI</a><span class="tags">Public health</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">The globalization of food systems has led to the increased circulation of food risks across national boundaries. While there is a rich literature on the domestic risk politics of food safety in China, much less attention has been given to the external dimension of China’s food safety issues and how these interplay with relations in the international arena. This article examines the visceral politics of food and risk in China–Taiwan relations. Drawing on the scandal of the export of tainted milk products from China to Taiwan in 2008 and the ongoing food safety debates surrounding the implementation of the Cross-Strait Economic Cooperation Framework Agreement, we argue that perceptions of and responses to food risks cannot be considered in isolation from the political, economic and social context of cross-strait relations where different state, societal and media actors interact in the construction of risks. Rather than being a purely technical matter of safety assessment, the identification, representation and management of food risks are shown to be a social process that is contested at all times.</div></details>
</li>
</ol>
</section>
<section class="year-group" data-year="2017">
<h3 class="year-head">2017</h3>
<ol class="pub-list">
<li class="pub" data-year="2017" data-themes="state">
  <p class="pub-title"><a href="https://doi.org/10.1177/0032321716674024">Neither Repression nor Concession? A Regime’s Attrition against Mass Protests</a></p>
  <p class="pub-authors"><span class="me">Samson Yuen</span> &amp; Edmund W. Cheng</p>
  <p class="pub-venue"><em>Political Studies</em> 65(3): 611–630, 2017.</p>
  
  <div class="pub-meta"><a class="chip" href="https://doi.org/10.1177/0032321716674024">DOI</a><span class="tags">State power</span></div>
  <details class="abstract"><summary>Abstract</summary><div class="abstract-body">Protest activists employ various strategies to challenge regimes, and regimes deploy multifaceted tactics to respond to such challenges. Existing studies on regime protest responses focus on repression and concession, but little attention is devoted to toleration, which is often regarded as government inaction. Drawing on primary sources and interviews, this article analyses regime responses to Hong Kong’s Umbrella Movement to expand the conceptualisation of toleration. First, it demonstrates that regimes adapt multiple strategies to protesters’ reactions rather than adhering to a single response. Second, it shows that toleration, other than ignoring protests, entails proactive tactics that we summarise as attrition. While ‘tolerating’ street occupation, the regime sought to eliminate political opportunities by maintaining elite cohesion, increase participation costs by mobilising countermovements and bolster legitimacy by leveraging the court as a revered institution. This new conceptual distinction thus captures regime innovation in counteracting protests and broadens the typology of regime responses.</div></details>
</li>
</ol>
</section>

<h2 id="chapters">Book chapters &amp; edited volume</h2>
<ol class="pub-list compact">
<li class="pub simple">Edmund W. Cheng &amp; <span class="me">Samson Yuen</span>. 2021. <span class="pub-title-inline">Anti-Extradition Movement.</span> In David A. Snow, Donatella della Porta &amp; Bert Klandermans (eds.), <em>The Wiley-Blackwell Encyclopedia of Social and Political Movements</em>. Malden, MA: Wiley.</li>
<li class="pub simple">Chi-shun Fong &amp; <span class="me">Samson Yuen</span>. 2021. <span class="pub-title-inline">Movement Leadership in an Era of Connective Action: A Study of Hong Kong’s Student-Led Umbrella Movement.</span> In Lorenzo Cini, Donatella della Porta &amp; César Guzmán-Concha (eds.), <em>Student Movements in Late Neoliberalism</em>. Cham: Palgrave Macmillan.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. 2019. <span class="pub-title-inline">Transgressive Politics in Occupy Mongkok.</span> In Ching Kwan Lee &amp; Ming Sing (eds.), <em>Take Back Our Future: An Eventful Sociology of the Hong Kong Umbrella Movement</em>. Ithaca, NY: Cornell University Press.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. 2019. <span class="pub-title-inline">From Repression to Attrition: State Responses towards the Umbrella Movement.</span> In Ngok Ma &amp; Edmund W. Cheng (eds.), <em>The Umbrella Movement: Civil Resistance and Contentious Space in Hong Kong</em>. Amsterdam: Amsterdam University Press.</li>
<li class="pub simple">Edmund W. Cheng &amp; <span class="me">Samson Yuen</span> (eds.). 2018. <span class="pub-title-inline">The Epoch of Social Movement: Trajectory of Contentious Politics in Hong Kong 社運年代：香港抗爭政治的軌跡.</span> Hong Kong: Chinese University of Hong Kong Press. <span class="lang">(in Chinese)</span></li>
</ol>

<h2 id="policy">Policy &amp; current affairs</h2>
<ol class="pub-list compact">
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6807">Friend or Foe? The Diminishing Space of China’s Civil Society</a></span> <em>China Perspectives</em> 3: 51–56, 2015.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6731">Becoming a Cyber Power: China’s Cybersecurity Upgrades and Its Consequences</a></span> <em>China Perspectives</em> 2: 53–58, 2015.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6656">Hong Kong after the Umbrella Movement: An Uncertain Future for ‘One Country Two Systems’</a></span> <em>China Perspectives</em> 1: 49–53, 2015.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6587">Taming the ‘Foreign Tigers’: China’s Anti-Trust Crusade against Multinational Companies</a></span> <em>China Perspectives</em> 4: 53–59, 2014.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6542">Disciplining the Party: Xi Jinping’s Anti-Corruption Campaign and Its Limits</a></span> <em>China Perspectives</em> 3: 41–47, 2014.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6491">Under the Shadow of China: Beijing’s Policy towards Hong Kong and Taiwan in Comparative Perspective</a></span> <em>China Perspectives</em> 2: 69–76, 2014.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6403">China’s New Rural Land Reform? Assessment and Prospects</a></span> <em>China Perspectives</em> 1: 61–65, 2014.</li>
<li class="pub simple"><span class="me">Samson Yuen</span>. <span class="pub-title-inline"><a href="https://doi.org/10.4000/chinaperspectives.6325">Debating Constitutionalism in China: Dreaming of a Liberal Turn</a></span> <em>China Perspectives</em> 4: 67–72, 2013.</li>
</ol>

</div>

<script>
(function () {
  var root = document.querySelector('.research');
  if (!root) return;
  var t = root.querySelector('.abstract-toggle');
  if (!t) return;
  t.addEventListener('click', function () {
    var open = t.dataset.open === 'true';
    root.querySelectorAll('details.abstract').forEach(function (d) {
      if (d.offsetParent !== null || d.closest('.book')) d.open = !open;
    });
    t.dataset.open = String(!open);
    t.textContent = open ? 'Expand all abstracts' : 'Collapse all abstracts';
  });
})();
</script>
