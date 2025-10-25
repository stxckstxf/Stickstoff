<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Elite Car Dev – Performance trifft Innovation</title>
  <style>
    body {
      margin: 0;
      font-family: 'Roboto', sans-serif;
      background-color: #0d0d0d;
      color: #fff;
      line-height: 1.6;
    }

    header {
      background: url('https://images.unsplash.com/photo-1502877338535-766e1452684a') center/cover no-repeat;
      height: 80vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: #fff;
    }

    header h1 {
      font-size: 3em;
      font-family: 'Orbitron', sans-serif;
      text-transform: uppercase;
      letter-spacing: 3px;
      margin: 0;
    }

    header p {
      font-size: 1.2em;
      max-width: 600px;
      margin-top: 1rem;
    }

    section {
      padding: 60px 10%;
    }

    h2 {
      font-family: 'Orbitron', sans-serif;
      color: #e50914;
      text-transform: uppercase;
      margin-bottom: 20px;
      font-size: 2em;
      text-align: center;
    }

    .specializations, .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }

    .card {
      background: #1a1a1a;
      padding: 20px;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.4);
      transition: transform 0.3s ease;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 30px;
      margin-top: 30px;
    }

    .project {
      background: #111;
      padding: 20px;
      border-radius: 15px;
      text-align: center;
    }

    .project img {
      width: 100%;
      border-radius: 10px;
      margin-bottom: 15px;
    }

    footer {
      text-align: center;
      padding: 40px 10%;
      background: #111;
      color: #aaa;
      font-size: 0.9em;
    }

    a {
      color: #e50914;
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 2em;
      }
      header p {
        font-size: 1em;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Elite Car Dev</h1>
    <p>Performance trifft Innovation – Car Development auf Elite-Level.</p>
  </header>

  <section id="about">
    <h2>Über mich</h2>
    <p>
      Mein Name ist <strong>[Dein Name]</strong>, auch bekannt als <strong>Elite Car Dev</strong>.<br>
      Ich arbeite an der Schnittstelle zwischen <strong>Automotive Engineering</strong>, <strong>Softwareentwicklung</strong> und <strong>Design</strong>.<br>
      Meine Leidenschaft ist es, Fahrzeuge digital und real zu perfektionieren – von Aerodynamik-Simulationen bis zu Motortuning-Prototypen.
    </p>

    <div class="specializations">
      <div class="card">🚘 3D-Car-Modelling & Rendering</div>
      <div class="card">⚙️ ECU-Tuning & Performance Engineering</div>
      <div class="card">💻 Fahrzeug-Software & KI-Simulation</div>
      <div class="card">🧠 UX-Design für Fahrzeug-Interfaces</div>
    </div>
  </section>

  <section id="projects">
    <h2>Projekte</h2>
    <p>Einblicke in meine aktuellen und vergangenen Projekte im Bereich Car Development:</p>

    <div class="projects">
      <div class="project">
        <img src="https://images.unsplash.com/photo-1525609004556-c46c7d6cf023" alt="Cyber GT Concept">
        <h3>Cyber GT Concept</h3>
        <p>3D-Konzept eines vollelektrischen Sportwagens mit adaptivem Fahrverhalten.</p>
      </div>
      <div class="project">
        <img src="https://images.unsplash.com/photo-1605559424843-9e4bcb06e8ef" alt="Elite Engine ECU">
        <h3>Elite Engine ECU</h3>
        <p>Software-Tuning für optimierte Leistung und Verbrauch.</p>
      </div>
      <div class="project">
        <img src="https://images.unsplash.com/photo-1533473359331-0135ef1b58bf" alt="SimDrive XR">
        <h3>SimDrive XR</h3>
        <p>Virtuelle Fahrzeugtests und Simulationen in Unreal Engine.</p>
      </div>
    </div>
  </section>

  <section id="services">
    <h2>Dienstleistungen</h2>
    <p>Ich biete maßgeschneiderte Car-Dev-Leistungen für Unternehmen, Rennteams und Privatkunden:</p>

    <div class="services">
      <div class="card">🚗 Fahrzeug-Design & 3D-Visualisierung</div>
      <div class="card">⚙️ ECU-Remapping / Performance-Tuning</div>
      <div class="card">🧩 Prototyp-Simulation in Unreal / Unity</div>
      <div class="card">🤖 KI-gestützte Diagnosetools</div>
    </div>
  </section>

  <section id="contact">
    <h2>Kontakt</h2>
    <p>Du willst ein Projekt starten oder mehr erfahren? Schreib mir direkt:</p>
    <p>
      📧 <a href="mailto:deine@email.de">deine@email.de</a><br>
      📱 Instagram: <a href="https://instagram.com/EliteCarDev" target="_blank">@EliteCarDev</a><br>
      🌐 LinkedIn / Portfolio: <a href="#">[Link einfügen]</a>
    </p>
  </section>

  <footer>
    <p>© 2025 Elite Car Dev – All Rights Reserved</p>
  </footer>

</body>
</html>
