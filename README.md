<!DOCTYPE html>
<!--
  Lab 5 Capstone - Online Learning Platform
  Name: Akshat Agarwal | Roll No: 2601730260
  BTech. CS AIML Section-B | K.R. Mangalam University
  Faculty: Gaurav Sir
-->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Inkwell Academy | Online Learning</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <a class="skip-link" href="#main">Skip to main content</a>

  <!-- Header -->
  <header>
    <a class="logo" href="#home">Inkwell Academy</a>
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="#courses">Courses</a></li>
        <li><a href="#testimonials">Testimonials</a></li>
        <li><a href="#pricing">Pricing</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main id="main">
    <!-- Hero -->
    <section class="hero" id="home">
      <div class="hero-text">
        <h1>Learn new skills online</h1>
        <p>Live classes, expert mentors and real projects. Start your free trial today.</p>
        <a class="btn" href="#courses">Browse Courses</a>
      </div>
      <img src="images/hero-learning.svg" alt="Student learning on a laptop with a progress chart">
    </section>

    <!-- Courses (Grid) -->
    <section id="courses">
      <h2>Popular Courses</h2>
      <div class="grid">
        <article class="card">
          <img src="images/course-web-development.svg" alt="Web development course banner">
          <h3>Web Development</h3>
          <p>Learn HTML, CSS and JavaScript to build websites.</p>
          <ul>
            <li>8 weeks</li>
            <li>Beginner level</li>
          </ul>
        </article>
        <article class="card">
          <img src="images/course-data-science.svg" alt="Data science course banner">
          <h3>Data Science</h3>
          <p>Analyse data and create charts using Python.</p>
          <ul>
            <li>10 weeks</li>
            <li>Intermediate level</li>
          </ul>
        </article>
        <article class="card">
          <img src="images/course-ui-ux-design.svg" alt="UI UX design course banner">
          <h3>UI/UX Design</h3>
          <p>Design apps and websites that are easy to use.</p>
          <ul>
            <li>6 weeks</li>
            <li>Beginner level</li>
          </ul>
        </article>
      </div>
    </section>

    <!-- Testimonials -->
    <section id="testimonials" class="light">
      <h2>What Students Say</h2>
      <div class="grid">
        <article class="card">
          <img class="avatar" src="images/avatar-amara.svg" alt="Amara R.">
          <p>"I had never coded before. Now I build my own websites."</p>
          <strong>Amara R.</strong>
        </article>
        <article class="card">
          <img class="avatar" src="images/avatar-diego.svg" alt="Diego M.">
          <p>"The mentor feedback was clear and helpful."</p>
          <strong>Diego M.</strong>
        </article>
        <article class="card">
          <img class="avatar" src="images/avatar-priya.svg" alt="Priya S.">
          <p>"Weekly deadlines kept me on track while working."</p>
          <strong>Priya S.</strong>
        </article>
      </div>
    </section>

    <!-- Pricing -->
    <section id="pricing">
      <h2>Pricing Plans</h2>
      <div class="grid">
        <article class="card">
          <h3>Starter</h3>
          <p class="price">$0 / month</p>
          <ul>
            <li>3 free lessons</li>
            <li>Community forum</li>
          </ul>
        </article>
        <article class="card featured">
          <h3>Pro</h3>
          <p class="price">$29 / month</p>
          <ul>
            <li>All courses</li>
            <li>Live classes</li>
            <li>Certificate</li>
          </ul>
        </article>
        <article class="card">
          <h3>Teams</h3>
          <p class="price">$99 / month</p>
          <ul>
            <li>5 seats</li>
            <li>Progress dashboard</li>
          </ul>
        </article>
      </div>
    </section>

    <!-- Contact form + aside -->
    <section id="contact" class="light">
      <h2>Contact Us</h2>
      <div class="contact-wrap">
        <form action="#" method="post">
          <label for="name">Name</label>
          <input type="text" id="name" name="name" placeholder="Your name" required>

          <label for="email">Email</label>
          <input type="email" id="email" name="email" placeholder="you@example.com" required>

          <label for="course">Course</label>
          <select id="course" name="course">
            <option>Web Development</option>
            <option>Data Science</option>
            <option>UI/UX Design</option>
          </select>

          <label for="message">Message</label>
          <textarea id="message" name="message" rows="4" placeholder="Write your message" required></textarea>

          <button class="btn" type="submit">Send</button>
        </form>

        <aside>
          <h3>Need help?</h3>
          <p>Email: hello@inkwell.example</p>
          <p>Phone: +91 12345 67890</p>
          <p>We reply within one working day.</p>
        </aside>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer>
    <p>&copy; 2026 Inkwell Academy | Made by Akshat Agarwal (2601730260)</p>
    <ul class="social">
      <li><a href="#" aria-label="Facebook"><svg viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" d="M14 8V6c0-.6.4-1 1-1h2V2h-3c-2.200 0-4 1.800-4 4v2H7v3h3v9h4v-9h3l1-3z"/></svg></a></li>
      <li><a href="#" aria-label="Twitter"><svg viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" d="M22 5.800c-.7.300-1.500.500-2.300.600.800-.5 1.500-1.300 1.800-2.200-.8.500-1.700.800-2.600 1a4 4 0 0 0-6.900 3.600C8.700 8.600 5.700 7 3.700 4.500a4 4 0 0 0 1.200 5.400c-.7 0-1.300-.2-1.800-.5 0 2 1.400 3.600 3.200 4-.6.200-1.200.2-1.800.1.500 1.600 2 2.800 3.700 2.800A8 8 0 0 1 2 18.100 11.300 11.300 0 0 0 8.100 20c7.500 0 11.700-6.300 11.400-12 .8-.6 1.500-1.300 2-2.200z"/></svg></a></li>
      <li><a href="#" aria-label="LinkedIn"><svg viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" d="M4 9h4v11H4zM6 3.500a2.200 2.200 0 1 1 0 4.400 2.200 2.200 0 0 1 0-4.400zM10 9h3.800v1.600c.6-1 1.900-1.900 3.800-1.900 3.600 0 4.400 2.300 4.400 5.400V20h-4v-5.200c0-1.300 0-2.900-1.800-2.900s-2.100 1.400-2.100 2.800V20h-4z"/></svg></a></li>
    </ul>
  </footer>
</body>
</html>
