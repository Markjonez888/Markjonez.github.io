<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Guardians of Earth — Environmental Conservation</title>
  <meta name="description" content="Learn about environmental conservation: problems, science, practical actions, projects, and resources to get involved." />
  <meta name="author" content="Your Name" />

  <!--
    Single-file website: HTML + CSS + JS
    - Accessible semantic structure
    - Responsive layout (mobile-first)
    - Lightweight animations and form validation
    - Comments explain how to customize
  -->

  <style>
    :root{
      --accent:#0b6b4f;
      --muted:#6b7280;
      --bg:#f7faf9;
      --card:#ffffff;
      --glass: rgba(255,255,255,0.7);
      --radius:14px;
      --max-width:1100px;
      --container-padding:1rem;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:linear-gradient(180deg,#f4fbf6 0%, #eef6f3 100%);
      color:#0f172a;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
      padding:2rem 1rem;
      display:flex;justify-content:center;
    }

    .wrap{width:100%;max-width:var(--max-width);}

    header{
      display:flex;align-items:center;justify-content:space-between;gap:1rem;margin-bottom:1.25rem;
    }
    .brand{display:flex;align-items:center;gap:0.75rem;text-decoration:none;color:inherit}
    .logo{width:48px;height:48px;border-radius:10px;background:var(--accent);display:grid;place-items:center;color:white;font-weight:700}
    nav{display:flex;gap:0.5rem;align-items:center}
    .navlink{background:transparent;border:0;padding:0.4rem 0.6rem;border-radius:8px;color:var(--muted);text-decoration:none;font-weight:600}
    .navlink:hover{color:var(--accent)}

    .hero{
      background:linear-gradient(90deg, rgba(11,107,79,0.08), rgba(11,107,79,0.03));
      border-radius:var(--radius);
      padding:1.25rem;
      display:grid;grid-template-columns:1fr;gap:1rem;align-items:center;margin-bottom:1rem;
    }
    @media(min-width:880px){
      .hero{grid-template-columns:1fr 360px}
    }

    .hero h1{margin:0;font-size:1.6rem}
    .hero p{margin:0;color:var(--muted)}

    .card{background:var(--card);border-radius:12px;padding:1rem;box-shadow:0 6px 20px rgba(16,24,40,0.06)}
    .muted{color:var(--muted)}

    .grid{display:grid;gap:1rem}
    @media(min-width:880px){
      .twocol{grid-template-columns:1fr 360px}
    }

    section{margin-bottom:1rem}

    .stats{display:flex;gap:0.75rem;flex-wrap:wrap}
    .stat{flex:1 1 120px;padding:0.75rem;border-radius:10px;background:linear-gradient(180deg,rgba(0,0,0,0.02),transparent)}
    .stat strong{display:block;font-size:1.1rem}

    h2{margin:0 0 0.5rem 0}

    ul.clean{padding-left:1rem;margin:0}

    .cta-btn{display:inline-block;padding:0.6rem 0.9rem;border-radius:10px;background:var(--accent);color:white;text-decoration:none;font-weight:700}
    .secondary{background:transparent;border:1px solid rgba(16,24,40,0.06);color:var(--accent);padding:0.5rem 0.7rem;border-radius:10px}

    footer{font-size:0.9rem;color:var(--muted);text-align:center;padding:1rem 0}

    /* Resources list */
    .resources{display:grid;grid-template-columns:1fr;gap:0.5rem}
    @media(min-width:720px){.resources{grid-template-columns:repeat(2,1fr)}}

    /* Contact form */
    form{display:grid;gap:0.5rem}
    input,textarea,select{padding:0.6rem;border-radius:8px;border:1px solid rgba(2,6,23,0.06);font-size:0.95rem}
    button[type="submit"]{padding:0.6rem;border-radius:10px;border:0;background:var(--accent);color:white;font-weight:700}

    /* small helpers */
    .pill{display:inline-block;background:var(--glass);padding:0.25rem 0.5rem;border-radius:999px;font-weight:700}
    .tag{font-size:0.85rem;color:var(--muted)}

  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <a class="brand" href="#">
        <div class="logo" aria-hidden>GE</div>
        <div>
          <div style="font-weight:800">Guardians of Earth</div>
          <div class="tag">Protect • Restore • Inspire</div>
        </div>
      </a>

      <nav aria-label="Main navigation">
        <a class="navlink" href="#about">About</a>
        <a class="navlink" href="#how">How to Help</a>
        <a class="navlink" href="#projects">Projects</a>
        <a class="navlink" href="#resources">Resources</a>
        <a class="navlink" href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section class="hero" aria-labelledby="hero-heading">
        <div>
          <h1 id="hero-heading">Learn — Act — Protect: Practical environmental conservation</h1>
          <p class="muted">This site explains the major environmental challenges, the science behind them, and clear steps you can take personally and in your community to make a difference.</p>

          <div style="margin-top:0.85rem;display:flex;gap:0.6rem;flex-wrap:wrap">
            <a class="cta-btn" href="#how">Get Started</a>
            <a class="secondary" href="#projects">See Projects</a>
          </div>

          <div style="margin-top:1rem" class="stats">
            <div class="stat"><span class="tag">Focus areas</span><strong>Climate • Biodiversity • Water</strong></div>
            <div class="stat"><span class="tag">Tools</span><strong>Reduce • Reuse • Restore</strong></div>
          </div>
        </div>

        <aside class="card" aria-label="Quick tips">
          <h3 style="margin-top:0">Quick tips</h3>
          <ol class="muted">
            <li>Reduce single-use plastic — switch to reusable bottles and bags.</li>
            <li>Eat more plants — small changes reduce emissions.</li>
            <li>Volunteer locally — plant trees, clean rivers, help an NGO.</li>
            <li>Learn & share — talk to friends and family about conservation.</li>
          </ol>
        </aside>
      </section>

      <section class="twocol grid">
        <div>
          <article id="about" class="card">
            <h2>About environmental conservation</h2>
            <p class="muted">Environmental conservation is the practice of protecting ecosystems, biodiversity, and natural resources so they can support life now and for the future. It combines science, policy, community action, and everyday choices.</p>

            <h3 style="margin-top:1rem">Core principles</h3>
            <ul class="clean muted">
              <li><strong>Protection:</strong> Prevent damage to habitats and species.</li>
              <li><strong>Restoration:</strong> Repair degraded ecosystems (e.g., reforestation, wetland restoration).</li>
              <li><strong>Sustainable use:</strong> Meet human needs while keeping natural systems healthy.</li>
            </ul>

            <h3 style="margin-top:1rem">Major challenges</h3>
            <ul class="clean muted">
              <li>Climate change and rising temperatures</li>
              <li>Habitat loss and species extinction</li>
              <li>Pollution (air, water, soil, plastics)</li>
              <li>Freshwater scarcity</li>
            </ul>

            <p class="muted" style="margin-top:0.8rem">Understanding the science helps design better solutions — conservation is both local (your neighborhood) and global (international agreements).</p>
          </article>

          <article id="how" class="card" style="margin-top:1rem">
            <h2>How you can help — practical actions</h2>
            <p class="muted">Actions are grouped so you can pick what fits your life — personal habits, community action, or advocacy.</p>

            <h4>At home</h4>
            <ul class="clean muted">
              <li>Cut energy use: switch to LEDs, unplug chargers, insulate your home.</li>
              <li>Conserve water: fix leaks, use low-flow taps, collect rainwater for gardening where safe.</li>
              <li>Reduce waste: compost food scraps, recycle correctly, avoid single-use plastics.</li>
            </ul>

            <h4 style="margin-top:0.6rem">In your community</h4>
            <ul class="clean muted">
              <li>Join or organize clean-ups and tree-planting events.</li>
              <li>Support local conservation groups and farmers practicing regenerative agriculture.</li>
              <li>Educate others — run workshops or school projects.</li>
            </ul>

            <h4 style="margin-top:0.6rem">Policy & advocacy</h4>
            <ul class="clean muted">
              <li>Vote for policies and leaders that prioritize the environment.</li>
              <li>Write to local officials about parks, pollution, or sustainable planning.</li>
              <li>Support fair climate policies that consider both people and nature.</li>
            </ul>

          </article>
        </div>

        <aside class="card">
          <h3>Featured project</h3>
          <p class="muted">Community River Revival — volunteers monitor water quality, remove trash, and restore native plants along a 3 km stretch of river.</p>

          <div style="margin-top:1rem">
            <h4 class="tag">Volunteer roles</h4>
            <ul class="clean muted">
              <li>Water sampling & data logging</li>
              <li>Litter removal & safety coordination</li>
              <li>Native species planting</li>
            </ul>
          </div>

          <div style="margin-top:1rem">
            <h4 class="tag">Impact</h4>
            <p class="muted">Improved biodiversity, cleaner water for local communities, and educational programs for schools.</p>
          </div>

          <div style="margin-top:1rem">
            <a class="cta-btn" href="#contact">Join the project</a>
          </div>
        </aside>
      </section>

      <section id="projects" class="card">
        <h2>Project ideas you can start</h2>
        <ol class="muted">
          <li><strong>Neighborhood native garden:</strong> Convert a small public strip or school yard to native plants to support pollinators.</li>
          <li><strong>Home energy audit:</strong> Run simple checks for drafts, insulation, and lighting; share results with neighbors.</li>
          <li><strong>Zero-waste challenge:</strong> A month-long community challenge to reduce single-use items.</li>
        </ol>
      </section>

      <section id="resources" class="card">
        <h2>Resources & further reading</h2>
        <p class="muted">Reliable sources to learn more. (Replace with region-specific orgs when relevant.)</p>
        <div class="resources">
          <div>
            <h4>Organizations</h4>
            <ul class="clean muted">
              <li>Local environmental NGOs and community groups</li>
              <li>National parks and wildlife services</li>
            </ul>
          </div>

          <div>
            <h4>Education</h4>
            <ul class="clean muted">
              <li>Online courses about ecology and climate science</li>
              <li>Books and documentaries on conservation (look for up-to-date editions)</li>
            </ul>
          </div>

          <div>
            <h4>Tools</h4>
            <ul class="clean muted">
              <li>Carbon footprint calculators</li>
              <li>Water-saving guides and native plant databases</li>
            </ul>
          </div>

          <div>
            <h4>Local action</h4>
            <ul class="clean muted">
              <li>Contact your city council for tree-planting permits</li>
              <li>Find community science projects (e.g., bird counts, water monitoring)</li>
            </ul>
          </div>
        </div>
      </section>

      <section id="contact" class="card">
        <h2>Contact / Get involved</h2>
        <p class="muted">Fill this quick form to sign up as a volunteer or ask a question. This example uses client-side validation only — for a real site you'll want a server endpoint to receive messages securely.</p>

        <form id="contactForm" onsubmit="return handleSubmit(event)">
          <label for="name">Full name</label>
          <input id="name" name="name" type="text" required aria-required="true" placeholder="Your full name" />

          <label for="email">Email</label>
          <input id="email" name="email" type="email" required placeholder="you@example.com" />

          <label for="role">I want to:</label>
          <select id="role" name="role">
            <option>Volunteer</option>
            <option>Partner</option>
            <option>Donate</option>
            <option>Ask a question</option>
          </select>

          <label for="message">Message</label>
          <textarea id="message" name="message" rows="4" placeholder="A short message..." required></textarea>

          <div style="display:flex;gap:0.5rem;align-items:center">
            <button type="submit">Send</button>
            <button type="button" class="secondary" onclick="resetForm()">Reset</button>
          </div>

          <div id="formResult" aria-live="polite" style="margin-top:0.6rem;color:var(--muted)"></div>
        </form>

      </section>

    </main>

    <footer>
      <div class="muted">© <span id="year"></span> Guardians of Earth. Built for learning and community action.</div>
    </footer>

  </div>

  <script>
    // Small interactive bits
    document.getElementById('year').textContent = new Date().getFullYear();

    function handleSubmit(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('message').value.trim();
      if(!name || !email || !msg){
        showResult('Please fill all required fields.');
        return false;
      }
      // Basic email check
      if(!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email)){
        showResult('Please enter a valid email address.');
        return false;
      }

      // In this static example we just show a success message. Replace this with a fetch() to your server endpoint.
      showResult('Thanks, ' + name.split(' ')[0] + '! Your message has been recorded locally. (In a real site this would be sent to a server.)', true);
      // Optionally store form in localStorage for demonstration
      const submissions = JSON.parse(localStorage.getItem('goe_submissions') || '[]');
      submissions.push({name,email,msg,time:new Date().toISOString()});
      localStorage.setItem('goe_submissions', JSON.stringify(submissions));
      // clear the form
      e.target.reset();
      return false;
    }

    function showResult(text, success){
      const el = document.getElementById('formResult');
      el.textContent = text;
      el.style.color = success ? 'green' : 'crimson';
    }

    function resetForm(){
      document.getElementById('contactForm').reset();
      showResult('Form cleared.');
    }

    // Accessibility: allow keyboard "skip to content" (can be added if desired)

  </script>
</body>
</html>
