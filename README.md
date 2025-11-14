<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Portfolio</title>
    <style>
      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
      }

      body {
        font-family: Arial, sans-serif;
        line-height: 1.6;
        background-color: #f4f4f4;
        color: #333;
      }

      header {
        background-color: #333;
        color: white;
        padding: 15px 20px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        position: sticky;
        top: 0;
        z-index: 1000;
      }

      .logo {
        font-size: 1.5em;
        font-weight: bold;
      }

      nav ul {
        list-style: none;
        display: flex;
      }

      nav ul li {
        margin-left: 20px;
      }

      nav ul li a {
        color: white;
        text-decoration: none;
        padding: 5px 10px;
        transition: background-color 0.3s;
      }

      nav ul li a:hover {
        background-color: #555;
        border-radius: 5px;
      }

      .content-section {
        padding: 60px 20px;
        margin: 20px auto;
        max-width: 900px;
        background-color: white;
        border-radius: 8px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
      }

      .hero {
        background-color: #10c8f7;
        color: white;
        text-align: center;
        padding: 100px 20px;
        margin: 0;
      }

      .hero h1 {
        font-size: 3em;
        margin-bottom: 10px;
      }

      .hero p {
        font-size: 1.2em;
      }

      h2 {
        color: #15b8f8;
        border-bottom: 2px solid #ccc;
        padding-bottom: 10px;
        margin-bottom: 20px;
      }

      .skills-list span {
        display: inline-block;
        background-color: #e0e0e0;
        color: #333;
        padding: 8px 15px;
        margin: 5px;
        border-radius: 20px;
        font-size: 0.9em;
        font-weight: bold;
      }

      footer {
        text-align: center;
        padding: 20px;
        background-color: #333;
        color: white;
        margin-top: 40px;
      }
      .profile-photo {
        text-align: center;
        margin-bottom: 25px;
      }
      .profile-photo img {
        width: 200px;
        height: 200px;
        object-fit: cover;
        border-radius: 50%;
        border: 5px solid #007bff;
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
      }
      #home {
        height: 400px;
        margin: 0px;

        padding: 0px;
      }
    </style>
  </head>
  <body>
    <header>
      <div class="logo">My Portfolio</div>
      <nav>
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#education">Education & Skills</a></li>
          <li><a href="#contact">Contact Me</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="profile-photo">
          <img src="Profile pic.webp" alt="Tanuj Profile Pic" />
        </div>
        <h1>Hi, I'm Tanuj</h1>
        <p>Welcome to my portfolio!</p>
        <p>I have a interest in coding , technologies,web developing</p>
      </section>

      <section id="about" class="content-section">
        <h2>About Me</h2>
        <p>My Goal is to become a successful coder.</p>
        <p>
          Example: I love learning new technologies and solving problems with
          code. My goal is to build user-friendly and efficient websites.
        </p>
      </section>

      <section id="education" class="content-section">
        <h2>Education & Skills</h2>

        <h3>Education</h3>
        <ul>
          <li>
            Pursuing Btech degree in Cse from delhi technology university .
            Currently iam in !st Year
          </li>
          <li>Pass out of ch.Baldev singh School in 2024</li>
        </ul>

        <h3>Skills</h3>
        <div class="skills-list">
          <span>HTML</span>
          <span>CSS</span>
          <span>C Language</span>
          <span>Corporate</span>
        </div>
      </section>

      <section id="contact" class="content-section">
        <h2>Contact Me</h2>
        <p>Email:Tanujkhokher@gmail.com</p>
        <p>LinkedIn: #http/linkdin/tanujkhokher123.com</p>
      </section>
    </main>

    <footer>
      <p>&copy; 2025 Tanujkhokher. All rights reserved.</p>
    </footer>
  </body>
</html>
