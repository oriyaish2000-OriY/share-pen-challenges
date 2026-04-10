<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Challenges — Share-Pen</title>
  <meta name="description" content="Writing challenges that build habit, grow your audience, and reward your craft. Join thousands of writers competing daily.">
  <link rel="stylesheet" href="css/style.css">
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>✒️</text></svg>">
  <style>
    /* PAGE HERO */
    .page-hero {
      padding: 140px 0 80px;
      position: relative;
      overflow: hidden;
      background: var(--bg-main);
    }

    .page-hero-content { position: relative; z-index: 2; }

    /* FILTER TABS */
    .filter-tabs {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 40px;
    }

    .filter-tab {
      padding: 8px 20px;
      border-radius: 30px;
      font-size: 14px;
      font-weight: 500;
      background: var(--bg-glass);
      border: 1px solid var(--border);
      color: var(--text-secondary);
      cursor: pointer;
      transition: var(--transition);
    }

    .filter-tab:hover, .filter-tab.active {
      background: var(--ink-dim);
      border-color: var(--ink);
      color: var(--ink-light);
    }

    /* CHALLENGE FULL CARD */
    .challenge-card {
      padding: 28px;
      display: flex;
      flex-direction: column;
      gap: 16px;
      transition: var(--transition);
    }

    .challenge-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
    }

    .challenge-emoji { font-size: 48px; line-height: 1; flex-shrink: 0; }

    .challenge-card h3 { font-size: 20px; font-weight: 700; margin-bottom: 6px; }
    .challenge-card p  { font-size: 14px; color: var(--text-secondary); line-height: 1.6; }

    .challenge-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      padding: 16px;
      background: rgba(255,255,255,0.02);
      border-radius: var(--radius-md);
      border: 1px solid var(--border);
    }

    .c-stat { text-align: center; }
    .c-stat-val { font-family: var(--font-mono); font-size: 20px; font-weight: 700; color: var(--text-primary); }
    .c-stat-key { font-size: 11px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1px; margin-top: 2px; }

    .challenge-rewards {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .reward-pill {
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 6px 12px;
      background: var(--gold-dim);
      border: 1px solid rgba(255,209,102,0.25);
      border-radius: 20px;
      font-size: 13px;
      color: var(--gold);
      font-weight: 600;
    }

    /* FEATURED CHALLENGE BANNER */
    .featured-banner {
      background: linear-gradient(135deg, rgba(108,99,255,0.2), rgba(0,212,170,0.1));
      border: 1px solid rgba(108,99,255,0.3);
      border-radius: var(--radius-xl);
      padding: 48px;
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 40px;
      align-items: center;
      position: relative;
      overflow: hidden;
      margin-bottom: 64px;
    }

    @media (max-width: 768px) {
      .featured-banner { grid-template-columns: 1fr; }
    }

    .featured-banner h2 { font-size: 36px; font-weight: 700; margin: 12px 0; }
    .featured-banner p  { color: var(--text-secondary); font-size: 16px; max-width: 500px; line-height: 1.7; }

    .featured-right { text-align: center; min-width: 200px; }

    /* WEEKLY PROMPTS */
    .prompt-card {
      padding: 24px;
      border-left: 3px solid var(--ink);
    }

    .prompt-day {
      font-family: var(--font-mono);
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: var(--ink-light);
      margin-bottom: 8px;
    }

    .prompt-text {
      font-family: var(--font-serif);
      font-size: 18px;
      font-style: italic;
      color: var(--text-primary);
      line-height: 1.5;
    }

    /* HALL OF FAME */
    .hof-card {
      padding: 24px;
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .hof-rank {
      font-family: var(--font-mono);
      font-size: 28px;
      font-weight: 700;
      min-width: 50px;
      color: var(--text-muted);
    }

    .hof-rank.gold   { color: var(--gold); }
    .hof-rank.silver { color: #a8a8b3; }
    .hof-rank.bronze { color: #cd7f32; }

    .hof-info { flex: 1; }
    .hof-name { font-weight: 700; font-size: 16px; }
    .hof-piece { color: var(--text-secondary); font-size: 13px; font-style: italic; margin-top: 2px; }
    .hof-stats { font-family: var(--font-mono); font-size: 12px; color: var(--text-muted); margin-top: 4px; }

    /* PARTICIPATION GRAPH (CSS-only) */
    .activity-graph {
      display: flex;
      align-items: flex-end;
      gap: 4px;
      height: 60px;
      padding: 8px 0;
    }

    .activity-bar {
      flex: 1;
      border-radius: 3px 3px 0 0;
      background: var(--ink-dim);
      border: 1px solid rgba(108,99,255,0.2);
      transition: background 0.2s;
    }

    .activity-bar:hover { background: var(--ink); }
    .activity-bar.high   { background: rgba(108,99,255,0.6); }
    .activity-bar.peak   { background: var(--ink); }
  </style>
</head>
<body>

<nav>
  <div class="nav-inner">
    <a href="index.html" class="nav-logo">
      <div class="logo-icon">✒️</div>
      <span>Share<em>-Pen</em></span>
    </a>
    <div class="nav-links">
      <a href="index.html">Home</a>
      <a href="challenges.html" class="active">Challenges</a>
      <a href="creators.html">Creators</a>
      <a href="programs.html">Programs</a>
      <a href="leaderboard.html">Leaderboard</a>
    </div>
    <div class="nav-cta">
      <button class="btn btn-outline btn-sm" data-action="signup">Sign In</button>
      <button class="btn btn-primary btn-sm" data-action="signup">Start Writing →</button>
    </div>
    <button class="hamburger"><span></span><span></span><span></span></button>
  </div>
</nav>

<!-- PAGE HERO -->
<section class="page-hero">
  <div class="hero-bg">
    <div class="hero-grid"></div>
    <div class="hero-orb orb-1"></div>
    <div class="hero-orb orb-2"></div>
  </div>
  <div class="container page-hero-content">
    <div class="hero-eyebrow" style="display:inline-flex;align-items:center;gap:10px;background:rgba(108,99,255,0.1);border:1px solid rgba(108,99,255,0.3);border-radius:30px;padding:8px 18px;font-size:13px;font-family:var(--font-mono);color:var(--ink-light);margin-bottom:24px;">
      🔥 24 Active Challenges · 50K+ Writers
    </div>
    <h1 class="heading-xl" style="margin-bottom:20px;">
      Challenge Your <span class="text-gradient">Craft</span>
    </h1>
    <p style="font-size:19px;color:var(--text-secondary);max-width:600px;line-height:1.7;">
      Daily prompts, epic streaks, global sprints, and seasonal campaigns.
      Every challenge is a chance to write something that matters.
    </p>
  </div>
</section>

<!-- MAIN CONTENT -->
<div class="container" style="padding-top:64px;padding-bottom:100px;">

  <!-- FEATURED ACTIVE CHALLENGE -->
  <div class="featured-banner fade-in">
    <div class="hero-orb" style="width:400px;height:400px;background:var(--ink);right:-100px;top:-100px;opacity:0.1;position:absolute;"></div>
    <div style="position:relative;z-index:1;">
      <span class="badge badge-live">● LIVE RIGHT NOW</span>
      <h2>🔥 The Write Streak — January 2026</h2>
      <p>31 days. 31 prompts. Write at least 100 words every day and join the biggest writing challenge on the internet. Don't break the streak.</p>
      <div style="display:flex;gap:20px;margin:24px 0;flex-wrap:wrap;">
        <div><div style="font-family:var(--font-mono);font-size:28px;font-weight:700;color:var(--ink-light);">12,847</div><div style="font-size:12px;color:var(--text-muted);text-transform:uppercase;letter-spacing:1px;">Active Writers</div></div>
        <div style="width:1px;background:var(--border);"></div>
        <div><div style="font-family:var(--font-mono);font-size:28px;font-weight:700;color:var(--teal);">Day 23</div><div style="font-size:12px;color:var(--text-muted);text-transform:uppercase;letter-spacing:1px;">Today's Day</div></div>
        <div style="width:1px;background:var(--border);"></div>
        <div><div style="font-family:var(--font-mono);font-size:28px;font-weight:700;color:var(--gold);">8</div><div style="font-size:12px;color:var(--text-muted);text-transform:uppercase;letter-spacing:1px;">Days Remaining</div></div>
      </div>
      <div style="display:flex;gap:12px;flex-wrap:wrap;">
        <button class="btn btn-primary" data-action="join-challenge" data-challenge="Write Streak">🔥 Join Now — Free</button>
        <button class="btn btn-outline">See Today's Prompt</button>
      </div>
    </div>
    <div class="featured-right">
      <div style="font-size:80px;animation:float 3s ease-in-out infinite;display:block;margin-bottom:16px;">🔥</div>
      <div style="font-family:var(--font-mono);font-size:14px;color:var(--text-muted);">Ends in:</div>
      <div class="countdown" style="justify-content:center;margin-top:8px;" id="streak-countdown">
        <div class="countdown-unit"><span class="countdown-num">08</span><div class="countdown-label">Days</div></div>
        <div class="countdown-sep">:</div>
        <div class="countdown-unit"><span class="countdown-num">14</span><div class="countdown-label">Hrs</div></div>
        <div class="countdown-sep">:</div>
        <div class="countdown-unit"><span class="countdown-num">22</span><div class="countdown-label">Min</div></div>
        <div class="countdown-sep">:</div>
        <div class="countdown-unit"><span class="countdown-num">47</span><div class="countdown-label">Sec</div></div>
      </div>
    </div>
  </div>

  <!-- TODAY'S PROMPT -->
  <div style="margin-bottom:64px;">
    <h2 class="heading-md" style="margin-bottom:24px;">Today's Prompt <span style="font-family:var(--font-mono);font-size:16px;color:var(--text-muted);">— Day 23</span></h2>
    <div class="card prompt-card fade-in" style="max-width:700px;">
      <div class="prompt-day">Write Streak · January 23, 2026</div>
      <div class="prompt-text">"Write about what you would say if you weren't afraid."</div>
      <div style="display:flex;gap:12px;margin-top:20px;align-items:center;">
        <button class="btn btn-primary" data-action="signup">Write My Response →</button>
        <span style="font-size:13px;color:var(--text-muted);">4,209 writers responded today</span>
      </div>
    </div>
  </div>

  <!-- FILTER TABS -->
  <div class="filter-tabs" data-target="challenges-grid">
    <button class="filter-tab active" data-tab="all">All Challenges</button>
    <button class="filter-tab" data-tab="live">🔴 Live</button>
    <button class="filter-tab" data-tab="upcoming">📅 Upcoming</button>
    <button class="filter-tab" data-tab="seasonal">🌍 Seasonal</button>
    <button class="filter-tab" data-tab="weekly">⚡ Weekly</button>
    <button class="filter-tab" data-tab="sponsored">💰 Sponsored</button>
  </div>

  <!-- CHALLENGES GRID -->
  <div class="grid-3" style="margin-bottom:80px;" id="challenges-grid">

    <div class="card challenge-card fade-in border-gradient" data-category="live">
      <div class="challenge-top">
        <div class="challenge-emoji">🔥</div>
        <span class="badge badge-live">● LIVE</span>
      </div>
      <div>
        <h3>The Write Streak</h3>
        <p>31-day daily writing challenge. One prompt per day, 100 words minimum. Build the habit that changes everything.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">12.8K</div><div class="c-stat-key">Writers</div></div>
        <div class="c-stat"><div class="c-stat-val">8</div><div class="c-stat-key">Days Left</div></div>
        <div class="c-stat"><div class="c-stat-val">74%</div><div class="c-stat-key">Completion</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">🏆 1yr Free Pro</div>
        <div class="reward-pill">🥇 Featured Profile</div>
      </div>
      <div class="difficulty" data-level="2" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Medium</span>
      </div>
      <button class="btn btn-primary" style="justify-content:center;" data-action="join-challenge" data-challenge="Write Streak">Join Challenge →</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="weekly">
      <div class="challenge-top">
        <div class="challenge-emoji">⚡</div>
        <span class="badge badge-ink">WEEKLY</span>
      </div>
      <div>
        <h3>#500Sprint</h3>
        <p>Write a complete story or essay in exactly 500 words. Precision, craft, power. Community votes for the winner.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">3.2K</div><div class="c-stat-key">Submitted</div></div>
        <div class="c-stat"><div class="c-stat-val">2d</div><div class="c-stat-key">Left</div></div>
        <div class="c-stat"><div class="c-stat-val">500</div><div class="c-stat-key">Words</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">🏆 6mo Free Ink</div>
        <div class="reward-pill">📖 Anthology Feature</div>
      </div>
      <div class="difficulty" data-level="1" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Beginner</span>
      </div>
      <button class="btn btn-primary" style="justify-content:center;" data-action="join-challenge" data-challenge="#500Sprint">Join Challenge →</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="upcoming">
      <div class="challenge-top">
        <div class="challenge-emoji">💌</div>
        <span class="badge badge-gold">UPCOMING · FEB 1</span>
      </div>
      <div>
        <h3>#LoveLetter Challenge</h3>
        <p>Write a love letter to something unexpected — your city, your fear, a stranger you'll never meet. Runs Feb 1–14.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">8.5K</div><div class="c-stat-key">Registered</div></div>
        <div class="c-stat"><div class="c-stat-val">14</div><div class="c-stat-key">Days</div></div>
        <div class="c-stat"><div class="c-stat-val">$500</div><div class="c-stat-key">Prize</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">💰 $500 Cash</div>
        <div class="reward-pill">🌐 Global Feature</div>
      </div>
      <div class="difficulty" data-level="1" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Beginner</span>
      </div>
      <button class="btn btn-outline" style="justify-content:center;" data-action="join-challenge" data-challenge="#LoveLetter">Notify Me →</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="seasonal">
      <div class="challenge-top">
        <div class="challenge-emoji">🌍</div>
        <span class="badge badge-teal">MAY · SEASONAL</span>
      </div>
      <div>
        <h3>#MotherTongue</h3>
        <p>Write in your mother tongue or native language. Celebrate linguistic diversity. Every language is a different way to see the world.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">34</div><div class="c-stat-key">Languages</div></div>
        <div class="c-stat"><div class="c-stat-val">28d</div><div class="c-stat-key">Duration</div></div>
        <div class="c-stat"><div class="c-stat-val">80+</div><div class="c-stat-key">Countries</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">📚 Print Anthology</div>
        <div class="reward-pill">🌍 Global Feature</div>
      </div>
      <div class="difficulty" data-level="2" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Medium</span>
      </div>
      <button class="btn btn-outline" style="justify-content:center;" data-action="join-challenge" data-challenge="#MotherTongue">Register →</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="sponsored">
      <div class="challenge-top">
        <div class="challenge-emoji">✍️</div>
        <div>
          <span class="badge badge-gold">SPONSORED</span>
          <div style="font-size:11px;color:var(--text-muted);margin-top:4px;font-family:var(--font-mono);">by Moleskine</div>
        </div>
      </div>
      <div>
        <h3>Handwritten to Digital</h3>
        <p>Write by hand, photograph it, transcribe and publish on Share-Pen. Celebrate analog roots of writing. Moleskine notebooks for winners.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">4.1K</div><div class="c-stat-key">Entries</div></div>
        <div class="c-stat"><div class="c-stat-val">21d</div><div class="c-stat-key">Left</div></div>
        <div class="c-stat"><div class="c-stat-val">Free</div><div class="c-stat-key">Entry</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">🎁 Moleskine Kit ($200)</div>
        <div class="reward-pill">🏆 1yr Pro</div>
      </div>
      <div class="difficulty" data-level="1" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Beginner</span>
      </div>
      <button class="btn btn-primary" style="justify-content:center;" data-action="join-challenge" data-challenge="Handwritten">Join Challenge →</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="seasonal">
      <div class="challenge-top">
        <div class="challenge-emoji">👻</div>
        <span class="badge badge-coral">OCT · HORROR</span>
      </div>
      <div>
        <h3>#HorrorInk</h3>
        <p>Scare us in under 200 words. The most chilling micro-horror stories on the internet, curated and read by voice actors. Returns October.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">28K</div><div class="c-stat-key">Last Year</div></div>
        <div class="c-stat"><div class="c-stat-val">200</div><div class="c-stat-key">Word Max</div></div>
        <div class="c-stat"><div class="c-stat-val">Oct</div><div class="c-stat-key">Returns</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">🎙️ Voice Actor Reading</div>
        <div class="reward-pill">👻 Horror Anthology</div>
      </div>
      <div class="difficulty" data-level="1" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Beginner</span>
      </div>
      <button class="btn btn-outline" style="justify-content:center;">Coming Oct 2026</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="seasonal">
      <div class="challenge-top">
        <div class="challenge-emoji">📚</div>
        <span class="badge badge-ink">NOV · FLAGSHIP</span>
      </div>
      <div>
        <h3>NaNoSharing Month</h3>
        <p>Write 50,000 words in November. The world's biggest writing challenge comes home to Share-Pen with built-in tools, accountability rooms, and community.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">50K</div><div class="c-stat-key">Words Goal</div></div>
        <div class="c-stat"><div class="c-stat-val">30</div><div class="c-stat-key">Days</div></div>
        <div class="c-stat"><div class="c-stat-val">Nov</div><div class="c-stat-key">Annual</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">📖 Complete Novel Draft</div>
        <div class="reward-pill">🏆 Agent Intro Prize</div>
      </div>
      <div class="difficulty" data-level="4" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Epic</span>
      </div>
      <button class="btn btn-outline" style="justify-content:center;">Pre-Register →</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="weekly">
      <div class="challenge-top">
        <div class="challenge-emoji">📝</div>
        <span class="badge badge-ink">WEEKLY · THU</span>
      </div>
      <div>
        <h3>The Edit Challenge</h3>
        <p>We give you a badly written paragraph. You rewrite it to be brilliant. Every Thursday. Craft in the details. Community judges the best rewrite.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">1.8K</div><div class="c-stat-key">Entries</div></div>
        <div class="c-stat"><div class="c-stat-val">4d</div><div class="c-stat-key">Left</div></div>
        <div class="c-stat"><div class="c-stat-val">Open</div><div class="c-stat-key">Entry</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">⚡ Ink Points</div>
        <div class="reward-pill">📌 Homepage Feature</div>
      </div>
      <div class="difficulty" data-level="2" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Medium</span>
      </div>
      <button class="btn btn-primary" style="justify-content:center;" data-action="join-challenge" data-challenge="Edit Challenge">Enter Now →</button>
    </div>

    <div class="card challenge-card fade-in border-gradient" data-category="seasonal">
      <div class="challenge-top">
        <div class="challenge-emoji">🎭</div>
        <span class="badge badge-teal">JULY · SEASONAL</span>
      </div>
      <div>
        <h3>30-Day Genre Swap</h3>
        <p>Week 1: Fiction. Week 2: Poetry. Week 3: Journalism. Week 4: Screenplay. Discover you're more versatile than you think.</p>
      </div>
      <div class="challenge-stats">
        <div class="c-stat"><div class="c-stat-val">4</div><div class="c-stat-key">Genres</div></div>
        <div class="c-stat"><div class="c-stat-val">30d</div><div class="c-stat-key">Duration</div></div>
        <div class="c-stat"><div class="c-stat-val">July</div><div class="c-stat-key">Starts</div></div>
      </div>
      <div class="challenge-rewards">
        <div class="reward-pill">🎭 Genre Master Badge</div>
        <div class="reward-pill">📖 Anthology Spot</div>
      </div>
      <div class="difficulty" data-level="3" style="margin-bottom:4px;">
        <div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div><div class="diff-dot"></div>
        <span style="font-size:12px;color:var(--text-muted);margin-left:6px;font-family:var(--font-mono);">Hard</span>
      </div>
      <button class="btn btn-outline" style="justify-content:center;">Pre-Register →</button>
    </div>

  </div>

  <!-- HALL OF FAME -->
  <div style="margin-bottom:80px;">
    <h2 class="heading-md" style="margin-bottom:8px;">🏆 Hall of Fame</h2>
    <p style="color:var(--text-secondary);margin-bottom:32px;font-size:15px;">The greatest challenge submissions of all time, voted by the community.</p>

    <div style="display:flex;flex-direction:column;gap:12px;max-width:800px;">
      <div class="card hof-card fade-in">
        <div class="hof-rank gold">#1</div>
        <div class="avatar" style="width:52px;height:52px;font-size:20px;background:linear-gradient(135deg,#ffd166,#e6be5e);">A</div>
        <div class="hof-info">
          <div class="hof-name">Amara Osei</div>
          <div class="hof-piece">"A Love Letter to My Silence" — #LoveLetter Challenge</div>
          <div class="hof-stats">47,200 reads · 3,841 reactions · Write Streak Champion 2025</div>
        </div>
        <span class="badge badge-gold">★ Legend</span>
      </div>

      <div class="card hof-card fade-in">
        <div class="hof-rank silver">#2</div>
        <div class="avatar" style="width:52px;height:52px;font-size:20px;background:linear-gradient(135deg,#6c63ff,#a29bfe);">M</div>
        <div class="hof-info">
          <div class="hof-name">Marcus Silva</div>
          <div class="hof-piece">"Five Hundred Words About the End of the World" — #500Sprint</div>
          <div class="hof-stats">29,100 reads · 2,204 reactions · Sprint Champion 2025</div>
        </div>
        <span class="badge badge-ink">★ Master Pen</span>
      </div>

      <div class="card hof-card fade-in">
        <div class="hof-rank bronze">#3</div>
        <div class="avatar" style="width:52px;height:52px;font-size:20px;background:linear-gradient(135deg,#00d4aa,#00b894);">L</div>
        <div class="hof-info">
          <div class="hof-name">Ling Wei</div>
          <div class="hof-piece">"诗 / Poem" — #MotherTongue (Mandarin)</div>
          <div class="hof-stats">18,800 reads · 1,992 reactions · Multilingual Record</div>
        </div>
        <span class="badge badge-teal">★ Global Voice</span>
      </div>
    </div>
  </div>

  <!-- WEEKLY PROMPTS CALENDAR -->
  <div>
    <h2 class="heading-md" style="margin-bottom:8px;">📅 Weekly Prompt Calendar</h2>
    <p style="color:var(--text-secondary);margin-bottom:32px;font-size:15px;">Three writing touchpoints every week. Build the habit one prompt at a time.</p>
    <div class="grid-3">
      <div class="card prompt-card fade-in">
        <div class="prompt-day">Every Monday — The Weekly Prompt</div>
        <div class="prompt-text">"A fresh prompt every Monday morning to start your writing week."</div>
        <div style="margin-top:16px;font-size:13px;color:var(--text-muted);">8:00 AM · All timezones</div>
      </div>
      <div class="card prompt-card fade-in" style="border-left-color:var(--teal);">
        <div class="prompt-day" style="color:var(--teal);">Every Thursday — The Edit Challenge</div>
        <div class="prompt-text">"We give you bad writing. You make it brilliant. Craft lives in the rewrite."</div>
        <div style="margin-top:16px;font-size:13px;color:var(--text-muted);">8:00 AM · All timezones</div>
      </div>
      <div class="card prompt-card fade-in" style="border-left-color:var(--coral);">
        <div class="prompt-day" style="color:var(--coral);">Every Sunday — Read & Respond</div>
        <div class="prompt-text">"Read a fellow writer's piece. Write your response. Writing is a conversation."</div>
        <div style="margin-top:16px;font-size:13px;color:var(--text-muted);">8:00 AM · All timezones</div>
      </div>
    </div>
  </div>

</div>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="index.html" class="nav-logo"><div class="logo-icon">✒️</div><span>Share<em>-Pen</em></span></a>
        <p>The complete home for every writer. Write with purpose. Share with the world.</p>
      </div>
      <div class="footer-col"><h4>Platform</h4><a href="challenges.html">Challenges</a><a href="creators.html">Creators</a><a href="programs.html">Pricing</a><a href="leaderboard.html">Leaderboard</a></div>
      <div class="footer-col"><h4>Writers</h4><a href="#">Fiction Guild</a><a href="#">Poetry Circle</a><a href="#">Non-Fiction</a><a href="#">Screenwriting</a></div>
      <div class="footer-col"><h4>Company</h4><a href="#">About</a><a href="#">Blog</a><a href="#">Press Kit</a><a href="#">Careers</a></div>
    </div>
    <div class="footer-bottom">
      <p>© 2026 Share-Pen. Write with Purpose.</p>
    </div>
  </div>
</footer>

<div class="modal-overlay" id="modal-signup">
  <div class="modal" style="position:relative;">
    <div style="text-align:center;margin-bottom:32px;">
      <div style="font-size:48px;margin-bottom:16px;">✒️</div>
      <h2 style="font-size:28px;margin-bottom:8px;">Join the Challenge</h2>
      <p style="color:var(--text-secondary);">Create your free account to start writing.</p>
    </div>
    <form style="display:flex;flex-direction:column;gap:14px;">
      <input class="input-field" type="email" placeholder="Email address">
      <input class="input-field" type="password" placeholder="Create password">
      <button class="btn btn-primary" style="justify-content:center;">🔥 Join for Free</button>
    </form>
    <button data-action="close-modal" style="position:absolute;top:20px;right:20px;background:none;color:var(--text-muted);font-size:20px;">✕</button>
  </div>
</div>

<div class="toast-container"></div>
<script src="js/app.js"></script>
</body>
</html>
