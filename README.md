<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Deepak K. P. | CSE Portfolio</title>
  <style>
    :root {
      --bg-primary: #0f172a;
      --bg-card: #1e293b;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --accent: #38bdf8;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background-color: var(--bg-primary);
      color: var(--text-main);
      line-height: 1.6;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      padding: 3rem 1rem;
      border-bottom: 1px solid var(--border);
      margin-bottom: 2.5rem;
    }

    header h1 {
      font-size: 2.5rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 0.5rem;
    }

    header .subtitle {
      color: var(--accent);
      font-size: 1.1rem;
      font-weight: 500;
      margin-bottom: 0.75rem;
    }

    header .tagline {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    section {
      margin-bottom: 3rem;
    }

    h2 {
      font-size: 1.5rem;
      margin-bottom: 1.25rem;
      color: var(--text-main);
      border-left: 4px solid var(--accent);
      padding-left: 0.75rem;
    }

    .card {
      background-color: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.5rem;
      margin-bottom: 1.25rem;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .card:hover {
      border-color: var(--accent);
      transform: translateY(-2px);
    }

    .card h3 {
      font-size: 1.2rem;
      margin-bottom: 0.5rem;
      color: var(--text-main);
    }

    .card p {
      color: var(--text-muted);
      font-size: 0.98rem;
      margin-bottom: 1rem;
    }

    .card p:last-child {
      margin-bottom: 0;
    }

    .btn-link {
      display: inline-block;
      color: var(--accent);
      text-decoration: none;
      font-weight: 600;
      font-size: 0.92rem;
    }

    .btn-link:hover {
      text-decoration: underline;
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.25rem;
    }

    .skill-list {
      list-style: none;
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    .skill-list li {
      padding: 0.35rem 0;
      border-bottom: 1px solid rgba(51, 65, 85, 0.5);
    }

    .skill-list li:last-child {
      border-bottom: none;
    }

    .contact-links {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .contact-btn {
      background-color: var(--bg-card);
      color: var(--text-main);
      border: 1px solid var(--border);
      padding: 0.75rem 1.25rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 500;
      transition: border-color 0.2s ease, color 0.2s ease;
    }

    .contact-btn:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    footer {
      text-align: center;
      color: var(--text-muted);
      font-size: 0.85rem;
      padding-top: 2rem;
      border-top: 1px solid var(--border);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Deepak K. P.</h1>
      <p class="subtitle">CSE Student (3rd Semester) &bull; REVA University, Bengaluru</p>
      <p class="tagline">Building solutions step-by-step | #100DaysOfCode</p>
    </header>

    <section id="about">
      <h2>About Me</h2>
      <div class="card">
        <p>
          I am a Computer Science and Engineering undergraduate at REVA University with a focus on core programming, data structures, and relational database design. Through coursework and lab modules, I practice tracing boundary cases in C and designing normalized SQL schemas. My current goal is to secure a software engineering internship where I can contribute to real-world backend and systems development.
        </p>
      </div>
    </section>

    <section id="projects">
      <h2>Projects &amp; Coursework (Activities 1–4)</h2>

      <div class="card">
        <h3>1. Hello World &amp; Git Fundamentals (<code>hello-world</code>)</h3>
        <p>
          Configured my local development workflow using Visual Studio Code, Git, and the MSYS2 UCRT64 GCC compiler. Initialized my first repository and practiced staging, committing, and pushing version-controlled code.
        </p>
        <a class="btn-link" href="https://github.com/your-username/hello-world" target="_blank" rel="noopener noreferrer">View Repository on GitHub &rarr;</a>
      </div>

      <div class="card">
        <h3>2. Pair-Programming Collaboration Log</h3>
        <p>
          Collaborated with a classmate using VS Code Live Share and GitHub branching workflows. Practiced dividing tasks, reviewing peer commits, resolving merge conflicts, and documenting debugging notes in a shared collaboration log.
        </p>
      </div>

      <div class="card">
        <h3>3. Data Structures &amp; Problem Solving (<code>leetcode-solutions</code>)</h3>
        <p>
          Built a structured repository of algorithmic and data-structure solutions alongside C implementations of circular queues, singly linked-list stacks, and binary search, complete with complexity and edge-case notes.
        </p>
        <a class="btn-link" href="https://github.com/your-username/leetcode-solutions" target="_blank" rel="noopener noreferrer">View Repository on GitHub &rarr;</a>
      </div>
    </section>

    <section id="skills">
      <h2>Technical Skills</h2>
      <div class="skills-grid">
        <div class="card">
          <h3>Languages</h3>
          <ul class="skill-list">
            <li>C (Pointers, Linked Lists, Stacks, Queues)</li>
            <li>Java (OOP Fundamentals)</li>
          </ul>
        </div>
        <div class="card">
          <h3>Databases</h3>
          <ul class="skill-list">
            <li>SQL (Joins, Views, Functions)</li>
            <li>RDBMS &amp; Functional Dependencies</li>
            <li>Normalization (1NF, 2NF, 3NF)</li>
          </ul>
        </div>
        <div class="card">
          <h3>Tools &amp; Workflow</h3>
          <ul class="skill-list">
            <li>Git, GitHub &amp; GitHub Pages</li>
            <li>VS Code (Live Share, GitLens)</li>
            <li>MSYS2 / GCC &amp; Linux CLI</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="contact">
      <h2>Contact</h2>
      <div class="contact-links">
        <a class="contact-btn" href="https://github.com/your-username" target="_blank" rel="noopener noreferrer">GitHub Profile</a>
        <a class="contact-btn" href="mailto:deepak.kp@example.com">Email Me</a>
      </div>
    </section>

    <footer>
      <p>&copy; 2026 Deepak K. P. &bull; Published via GitHub Pages</p>
    </footer>
  </div>
</body>
</html>
