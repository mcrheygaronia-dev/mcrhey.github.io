<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Portfolio Website</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #f5f5f5;
            scroll-behavior: smooth;
        }

        nav {
            background: #222;
            padding: 12px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        .section {
            padding: 60px 20px;
        }

        .hero {
            padding: 90px 20px;
            text-align: center;
            background: #4a90e2;
            color: white;
        }

        .btn {
            display: inline-block;
            margin-top: 15px;
            padding: 12px 25px;
            background: white;
            color: #4a90e2;
            font-weight: bold;
            border-radius: 5px;
            text-decoration: none;
        }

        .gallery {
            display: flex;
            gap: 15px;
            padding-top: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            flex: 1;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,.2);
        }

        .award-img {
            width: 100%;
            max-width: 200px;
            border-radius: 8px;
            margin-bottom: 10px;
        }

        .about-section {
            max-width: 700px;
            margin: auto;
            text-align: center;
        }

        .profile-pic {
            width: 150px;
            border-radius: 50%;
            margin-bottom: 15px;
        }

        form {
            max-width: 400px;
            margin: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        input, textarea {
            padding: 10px;
            border-radius: 6px;
            border: 1px solid #ccc;
        }

        button {
            padding: 12px;
            background: #4a90e2;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 16px;
        }

        footer {
            text-align: center;
            background: #222;
            color: white;
            padding: 10px;
            margin-top: 40px;
        }

        @media (max-width: 600px) {
            .gallery {
                flex-direction: column;
            }
        }
    </style>
</head>

<body>

<nav>
    <a href="#home">Home</a>
    <a href="#academics">Academics/Awards</a>
    <a href="#about">About Me</a>
    <a href="#contact">Contact</a>
</nav>

<!-- HOME SECTION -->
<section id="home" class="hero">
    <h1>Welcome to My Portfolio</h1>
    <p>Showcasing my achievements, skills, and projects.</p>
    <a class="btn" href="#about">Learn More</a>
</section>

<!-- ACADEMICS / AWARDS -->
<section id="academics" class="section">
    <h2 style="text-align:center;">Academic Achievements & Awards</h2>

    <div class="gallery">
        <div class="card">
            <img src="TLrGNMgl.jpg" class="award-img">
            <h3>Grade 12 With Honor</h3>
        </div>

        <div class="card">
            <img src="LHrG31kH.jpg" class="award-img">
            <h3>ICT Project</h3>
        </div>

        <div class="card">
            <img src="w3PF32Ig.jpg" class="award-img">
            <h3>Award in College</h3>
        </div>
    </div>
</section>

<!-- ABOUT ME -->
<section id="about" class="section">
    <div class="about-section">
        <img src="m9sYG9Dq.jpg" class="profile-pic" alt="My Photo">

        <h2>About Me</h2>
        <p>I am a dedicated Information Technology student focused on enhancing my skills in web development, software design, and modern digital tools.</p>

        <h3>Skills</h3>
        <ul style="text-align:left; display:inline-block;">
            <li>HTML, CSS, JavaScript</li>
            <li>Java & Python</li>
            <li>Basic UI/UX Design</li>
            <li>Database Management</li>
            <li>Object-Oriented Programming (OOP)</li>
            <li>Cloud Storage (Google Drive, OneDrive)</li>
            <li>Microsoft Office</li>
            <li>Computer Hardware Assembly</li>
        </ul>

        <h3>Education</h3>
        <div style="text-align:left; display:inline-block; line-height:1.8;">
            <p><strong>Elementary:</strong> Juana Bolivar Pinaflorida Elementary School</p>
            <p><strong>Secondary (Junior High):</strong> Pototan National Comprehensive High School</p>
            <p><strong>Senior High School:</strong> Pototan National Comprehensive High School</p>
            <p><strong>College:</strong> West Visayas State University - Pototan Campus</p>
        </div>
    </div>
</section>

<!-- CONTACT -->
<section id="contact" class="section">
    <h2 style="text-align:center;">Contact Me</h2>

    <form>
        <input type="text" placeholder="Jhon Mcrhey Garonia" required>
        <input type="email" placeholder="mcrheygaronia@gmail.com" required>
        <textarea placeholder="Your Message" rows="4" required></textarea>
        <button type="submit">Send Message</button>
    </form>

    <h3 style="text-align:center; margin-top:20px;">Social Links</h3>
    <p style="text-align:center;">
        <a href="https://www.facebook.com/mcrhey.garonia" target="_blank">Facebook</a> |
        <a href="https://www.instagram.com/kope_oreo/" target="_blank">Instagram</a>
    </p>
</section>

<footer>
    © 2025 My Portfolio Website
</footer>

</body>
</html>
