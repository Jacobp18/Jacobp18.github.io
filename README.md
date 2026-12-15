# Jacobp18.github.io
This is my website that showcases who I am, my resume, and how you can get into contact with me. Thank you for visiting.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jacob P. | Portfolio</title>

  <style>
    :root {
      --green: #0f5132;
      --green-dark: #082d1e;
      --gold: #d4af37;
      --cream: #f7f4e8;
      --white: #ffffff;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--cream);
      background:
        radial-gradient(circle at top right, rgba(212, 175, 55, 0.18), transparent 30%),
        linear-gradient(135deg, var(--green-dark), var(--green));
    }

    .container {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .hero {
      max-width: 700px;
      text-align: center;
    }

    .name {
      color: var(--gold);
      font-size: clamp(3rem, 10vw, 6rem);
      line-height: 1;
      margin-bottom: 16px;
      letter-spacing: 2px;
    }

    .title {
      font-size: clamp(1.25rem, 4vw, 2rem);
      font-weight: 400;
      margin-bottom: 24px;
    }

    .description {
      max-width: 560px;
      margin: 0 auto 36px;
      font-size: 1.1rem;
      line-height: 1.7;
      color: rgba(247, 244, 232, 0.85);
    }

    .resume-button {
      display: inline-block;
      padding: 15px 28px;
      border: 2px solid var(--gold);
      border-radius: 999px;
      color: var(--green-dark);
      background: var(--gold);
      font-size: 1rem;
      font-weight: bold;
      text-decoration: none;
      transition: 0.25s ease;
    }

    .resume-button:hover {
      color: var(--gold);
      background: transparent;
      transform: translateY(-3px);
    }
  </style>
</head>

<body>
  <main class="container">
    <section class="hero">
      <h1 class="name">Jacob P.</h1>
      <h2 class="title">Developer &amp; Creator</h2>

      <p class="description">
        I build thoughtful digital experiences with clean code,
        strong design, and attention to detail.
      </p>

      <!-- Replace # with your resume file or URL -->
      <a class="resume-button" href="#" target="_blank" rel="noopener noreferrer">
        View My Resume
      </a>
    </section>
  </main>
</body>
</html>
