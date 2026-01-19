# Rohit97111<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rohit</title>
    <style>
        /* Basic Reset */
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background-color: #f8f9fa; color: #333; line-height: 1.6; }
        a { text-decoration: none; color: inherit; }

        /* Navbar */
        nav { background-color: #0d6efd; padding: 1rem 2rem; display: flex; justify-content: space-between; align-items: center; color: #fff; }
        nav .logo { font-size: 1.5rem; font-weight: bold; }
        nav ul { display: flex; gap: 1.5rem; list-style: none; }
        nav ul li:hover { text-decoration: underline; cursor: pointer; }

        /* Hero Section */
        .hero { display: flex; flex-direction: column; justify-content: center; align-items: center; height: 80vh; background: #e9f2ff; text-align: center; padding: 2rem; }
        .hero h1 { font-size: 3rem; margin-bottom: 1rem; }
        .hero p { font-size: 1.2rem; max-width: 600px; }

        /* About Section */
        .about { padding: 4rem 2rem; max-width: 900px; margin: auto; }
        .about h2 { font-size: 2rem; margin-bottom: 1rem; text-align: center; color: #0d6efd; }
        .about p { text-align: center; font-size: 1.1rem; margin-bottom: 1rem; }

        /* Portfolio Section */
        .portfolio { background: #f1f3f5; padding: 4rem 2rem; max-width: 1000px; margin: auto; }
        .portfolio h2 { font-size: 2rem; margin-bottom: 2rem; text-align: center; color: #0d6efd; }
        .projects { display: flex; flex-wrap: wrap; gap: 2rem; justify-content: center; }
        .project { background: #fff; padding: 1.5rem; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); width: 250px; text-align: center; }
        .project h3 { margin-bottom: 0.5rem; color: #0d6efd; }
        .project p { font-size: 0.95rem; }

        /* Contact Section */
        .contact { padding: 4rem 2rem; text-align: center; }
        .contact h2 { font-size: 2rem; margin-bottom: 1rem; color: #0d6efd; }
        .contact p { margin-bottom: 1rem; }
        .contact a { color: #0d6efd; font-weight: bold; }

        /* Footer */
        footer { background: #0d6efd; color: #fff; text-align: center; padding: 1rem; }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav>
        <div class="logo">Rohit</div>
        <ul>
            <li>Home</li>
            <li>About</li>
            <li>Portfolio</li>
            <li>Contact</li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Hi, I'm Rohit</h1>
        <p>Welcome to my personal website. Here you can see my projects, skills, and contact info. Let's connect and create something amazing!</p>
    </section>

    <!-- About Section -->
    <section class="about">
        <h2>About Me</h2>
        <p>I am Rohit, a passionate learner and explorer. I love coding, solving problems, and building cool projects. I believe in continuous growth and learning.</p>
    </section>

    <!-- Portfolio Section -->
    <section class="portfolio">
        <h2>My Projects</h2>
        <div class="projects">
            <div class="project">
                <h3>Project 1</h3>
                <p>Short description of project 1. Technologies used: HTML, CSS, JS.</p>
            </div>
            <div class="project">
                <h3>Project 2</h3>
                <p>Short description of project 2. Technologies used: React, Tailwind.</p>
            </div>
            <div class="project">
                <h3>Project 3</h3>
                <p>Short description of project 3. Technologies used: Python, Flask.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact">
        <h2>Contact Me</h2>
        <p>Email: <a href="mailto:rohiteamil@example.com">rohitemail@example.com</a></p>
        <p>LinkedIn: <a href="https://www.linkedin.com/in/rohit/" target="_blank">linkedin.com/in/rohit</a></p>
    </section>

    <!-- Footer -->
    <footer>
        &copy; 2026 Rohit. All rights reserved.
    </footer>

</body>
</html>
