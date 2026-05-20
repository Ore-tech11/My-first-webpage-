<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Community Energy Management</title>
  <style>
    :root {
      --bg-color: linear-gradient(135deg, #ff9a9e, #fad0c4, #fbc2eb, #a6c1ee);
      --text-color: #333;
      --header-bg: #ffffffaa;
      --nav-bg: #ffffff55;
      --card-bg: rgba(255,255,255,0.7);
      --accent-color: #00aaff;
    }

    body.dark {
      --bg-color: linear-gradient(to right, #0f2027, #203a43, #2c5364);
      --text-color: #fff;
      --header-bg: #1b1b2f;
      --nav-bg: #162447;
      --card-bg: rgba(255,255,255,0.1);
      --accent-color: #00ffcc;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      background: var(--bg-color);
      color: var(--text-color);
      transition: all 0.5s ease;
    }

    header {
      background: var(--header-bg);
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2.5em;
      color: var(--accent-color);
    }
    nav {
      display: flex;
      justify-content: center;
      background: var(--nav-bg);
      padding: 10px;
    }
    nav a {
      color: var(--text-color);
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      color: var(--accent-color);
    }
    .container {
      padding: 20px;
    }
    .report-section, .tips-section {
      background: var(--card-bg);
      padding: 20px;
      border-radius: 10px;
      margin-bottom: 20px;
      transition: background 0.5s ease;
    }
    .report-section h2, .tips-section h2 {
      color: var(--accent-color);
    }
    form input, form select, form textarea {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 5px;
      border: none;
    }
    form button {
      background: var(--accent-color);
      color: #000;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
    }
    form button:hover {
      opacity: 0.8;
    }
    footer {
      background: var(--header-bg);
      text-align: center;
      padding: 15px;
      margin-top: 20px;
    }
    .theme-toggle {
      position: fixed;
      top: 15px;
      right: 15px;
      background: var(--accent-color);
      border: none;
      padding: 10px 15px;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <header>
    <h1>Community Energy Management System</h1>
    <p>Connecting Residents to Smarter Energy Solutions</p>
  </header>

  <button class="theme-toggle" id="themeToggle">🌙 Dark Mode</button>

  <nav>
    <a href="#report">Report Fault</a>
    <a href="#tips">Energy Tips</a>
    <a href="#about">About</a>
  </nav>

  <div class="container">
    <!-- Report Section -->
    <div class="report-section" id="report">
      <h2>Report an Issue</h2>
      <form id="reportForm">
        <label for="phase">Select Phase:</label>
        <select id="phase" required>
          <option value="">--Choose Phase--</option>
          <option value="Phase 1">Phase 1</option>
          <option value="Phase 2">Phase 2</option>
          <option value="Phase 3">Phase 3</option>
        </select>

        <label for="issue">Issue Type:</label>
        <select id="issue" required>
          <option value="">--Choose Issue--</option>
          <option value="Fault">Fault</option>
          <option value="Low Voltage">Low Voltage</option>
          <option value="Fallen Electric Pole">Fallen Electric Pole</option>
          <option value="Spark/Fire Harzard">Spark/Fire Hazard</option>
          <option value="Illegal Connection">Illegal Connection</option>
          <option value="Bad Cable">Bad Cable</option>
          <option value="Transformer Fault">Transformer Fault</option>
          <option value="Others">Others</option>
        </select>

        <label for="details">Details:</label>
        <textarea id="details" rows="4" placeholder="Describe the issue..." required></textarea>

        <button type="submit">Submit Report</button>
      </form>
      <p id="reportMessage"></p>
    </div>

    <!-- Energy Tips Section -->
    <div class="tips-section" id="tips">
      <h2>Energy Saving Tips</h2>
      <ul>
        <li>Switch off appliances when not in use.</li>
        <li>Use energy-efficient bulbs and devices.</li>
        <li>Report illegal connections to prevent overload.</li>
        <li>Encourage community awareness about safe energy use.</li>
      </ul>
    </div>

    <!-- About Section -->
    <div class="tips-section" id="about">
      <h2>About</h2>
      <p>This platform empowers residents to actively participate in managing community energy systems. By reporting faults and sharing tips, we create a safer, smarter, and more sustainable environment.</p>
    </div>
  </div>

  <footer>
    <p>&copy; 2026 Community Energy Management | Powered by Residents</p>
  </footer>

  <script>
    const form = document.getElementById('reportForm');
    const message = document.getElementById('reportMessage');
    const themeToggle = document.getElementById('themeToggle');

    form.addEventListener('submit', function(e) {
      e.preventDefault();
      const phase = document.getElementById('phase').value;
      const issue = document.getElementById('issue').value;
      const details = document.getElementById('details').value;

      message.innerHTML = `✅ Report submitted successfully! <br> Phase: ${phase} <br> Issue: ${issue} <br> Details: ${details}`;
      form.reset();
    });

    themeToggle.addEventListener('click', () => {
      document.body.classList.toggle('dark');
      if (document.body.classList.contains('dark')) {
        themeToggle.textContent = "☀️ Light Mode";
      } else {
        themeToggle.textContent = "🌙 Dark Mode";
      }
    });
  </script>
</body>
</html>
