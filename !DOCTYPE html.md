<!DOCTYPE html>  
<html>  
<head>  
<title>Jacoub Portfolio</title>  
  
<style>  
body{  
    background-color:#121212;  
    color:white;  
    font-family:Arial, sans-serif;  
    margin:0;  
    text-align:center;  
    padding:50px 20px;  
    scroll-behavior: smooth;  
}  
  
h1{  
    font-size:50px;  
    margin-bottom:10px;  
}  
  
h2{  
    font-size:24px;  
    color:#aaaaaa;  
    margin-bottom:30px;  
}  
  
button{  
    background-color:#4f46e5;  
    color:white;  
    border:none;  
    padding:12px 25px;  
    border-radius:8px;  
    font-size:16px;  
    cursor:pointer;  
    margin:5px;  
    transition: transform 0.3s;  
}  
  
button:hover{  
    transform: translateY(-3px);  
}  
  
/* Skills Section */  
#skills{  
    margin-top:80px;  
}  
  
.skills-container{  
    display:flex;  
    flex-wrap:wrap;  
    justify-content:center;  
    gap:20px;  
    margin-top:30px;  
}  
  
.skill-card{  
    background-color:#1e1e1e;  
    padding:20px;  
    border-radius:10px;  
    min-width:150px;  
    max-width:200px;  
    transition: transform 0.3s;  
}  
  
.skill-card:hover{  
    transform: translateY(-5px);  
}  
  
.skill-card h3{  
    margin-top:0;  
    margin-bottom:10px;  
    font-size:18px;  
    color:#4f46e5;  
}  
  
.skill-card p{  
    margin:0;  
    font-size:14px;  
    color:#cccccc;  
}  
  
/* Projects Section */  
#projects{  
    margin-top:80px;  
}  
  
.projects-container{  
    display:flex;  
    flex-wrap:wrap;  
    justify-content:center;  
    gap:20px;  
    margin-top:30px;  
}  
  
.project-card{  
    background-color:#1e1e1e;  
    padding:20px;  
    border-radius:10px;  
    min-width:200px;  
    max-width:250px;  
    transition: transform 0.3s;  
}  
  
.project-card:hover{  
    transform: translateY(-5px);  
}  
  
.project-card h3{  
    margin-top:0;  
    margin-bottom:10px;  
    font-size:18px;  
    color:#4f46e5;  
}  
  
.project-card p{  
    margin:0;  
    font-size:14px;  
    color:#cccccc;  
}  
  
/* Experience Section */  
#experience{  
    margin-top:80px;  
}  
  
.experience-container{  
    display:flex;  
    flex-direction:column;  
    align-items:center;  
    gap:20px;  
    margin-top:30px;  
}  
  
.experience-card{  
    background-color:#1e1e1e;  
    padding:20px;  
    border-radius:10px;  
    max-width:500px;  
    transition: transform 0.3s;  
}  
  
.experience-card:hover{  
    transform: translateY(-5px);  
}  
  
.experience-card h3{  
    margin-top:0;  
    margin-bottom:10px;  
    color:#4f46e5;  
}  
  
.experience-card span{  
    color:#cccccc;  
    font-size:14px;  
}  
  
.experience-card ul{  
    text-align:left;  
    margin-top:10px;  
    color:#cccccc;  
    font-size:14px;  
}  
  
/* Services Section */  
#services{  
    margin-top:80px;  
}  
  
.services-container{  
    display:flex;  
    flex-wrap:wrap;  
    justify-content:center;  
    gap:20px;  
    margin-top:30px;  
}  
  
.service-card{  
    background-color:#1e1e1e;  
    padding:20px;  
    border-radius:10px;  
    min-width:200px;  
    max-width:250px;  
    text-align:center;  
    transition: transform 0.3s;  
}  
  
.service-card:hover{  
    transform: translateY(-5px);  
}  
  
.service-card p{  
    color:#4f46e5;  
    font-size:16px;  
    margin:0;  
}  
  
/* Career Objective Section */  
#career{  
    margin-top:80px;  
}  
  
#career p{  
    max-width:600px;  
    margin:20px auto;  
    color:#cccccc;  
    font-size:16px;  
}  
  
/* Contact Section */  
#contact{  
    margin-top:80px;  
}  
  
#contact form input, #contact form textarea{  
    padding:10px;  
    border-radius:5px;  
    border:none;  
}  
  
#contact form button{  
    background-color:#4f46e5;  
    color:white;  
    border:none;  
    padding:12px;  
    border-radius:5px;  
    font-size:16px;  
    cursor:pointer;  
    transition: transform 0.3s;  
}  
  
#contact form button:hover{  
    transform: translateY(-3px);  
}  
  
#contact a{  
    color:#4f46e5;  
    margin:0 10px;  
}  
  
footer{  
    margin-top:50px;  
    padding:20px;  
    color:#aaaaaa;  
    background-color:#1e1e1e;  
}  
  
</style>  
</head>  
<body>  
  
<!-- Hero Section -->  
<h1 id="top">Jacoub Malak Fawzy</h1>  
<h2>Aspiring Programmer & Content Creator</h2>  
  
<button onclick="document.getElementById('projects').scrollIntoView({behavior:'smooth'});">  
  View Projects  
</button>  
  
<button onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'});">  
  Contact Me  
</button>  
  
<!-- Skills Section -->  
<section id="skills">  
    <h2>Skills</h2>  
    <div class="skills-container">  
        <div class="skill-card">  
            <h3>Programming</h3>  
            <p>HTML, CSS, JavaScript, AI Concepts</p>  
        </div>  
        <div class="skill-card">  
            <h3>Video Editing</h3>  
            <p>Adobe Premiere (Basic), Storytelling</p>  
        </div>  
        <div class="skill-card">  
            <h3>Soft Skills</h3>  
            <p>Patience, Teamwork, Discipline</p>  
        </div>  
    </div>  
</section>  
  
<!-- Projects Section -->  
<section id="projects">  
    <h2>Projects</h2>  
    <div class="projects-container">  
        <div class="project-card">  
            <h3>AI Chatbot Prototype</h3>  
            <p>Developed a basic AI-powered chatbot for practice and learning.</p>  
        </div>  
        <div class="project-card">  
            <h3>Portfolio Website</h3>  
            <p>Personal single-page responsive website showcasing skills and projects.</p>  
        </div>  
        <div class="project-card">  
            <h3>Short Film Editing</h3>  
            <p>Edited and produced videos for friends and small clients.</p>  
        </div>  
    </div>  
</section>  
  
<!-- Experience Section -->  
<section id="experience">  
    <h2>Experience</h2>  
    <div class="experience-container">  
        <div class="experience-card">  
            <h3>Independent Projects</h3>  
            <span>Freelance Developer & Editor | 2023–Present</span>  
            <ul>  
                <li>Managed personal and small client projects from start to finish</li>  
                <li>Gained practical experience in coding, debugging, and video production</li>  
            </ul>  
        </div>  
        <div class="experience-card">  
            <h3>Content Creation for Friends</h3>  
            <span>Video Editor | 2022–Present</span>  
            <ul>  
                <li>Produced and structured video content for YouTube and social media</li>  
                <li>Applied storytelling and editing techniques to improve viewer engagement</li>  
            </ul>  
        </div>  
    </div>  
</section>  
  
<!-- Services Section -->  
<section id="services">  
    <h2>Services</h2>  
    <div class="services-container">  
        <div class="service-card">  
            <p>Web Development (HTML, CSS, JS)</p>  
        </div>  
        <div class="service-card">  
            <p>Video Editing & Content Creation</p>  
        </div>  
        <div class="service-card">  
            <p>Freelance Project Consultation</p>  
        </div>  
        <div class="service-card">  
            <p>AI & Tech Experimentation Projects</p>  
        </div>  
    </div>  
</section>  
  
<!-- Career Objective Section -->  
<section id="career">  
    <h2>Career Objective</h2>  
    <p>  
        To establish a professional freelancing career while developing impactful programming and content creation projects, ultimately launching a successful YouTube channel that merges technology and creativity.  
    </p>  
</section>  
  
<!-- Contact Section -->  
<section id="contact">  
    <h2>Contact Me</h2>  
    <form action="https://formspree.io/f/xzdaozqp" method="POST" style="max-width:400px; margin:20px auto; display:flex; flex-direction:column; gap:10px;">  
        <input type="text" name="name" placeholder="Your Name" required>  
        <input type="email" name="email" placeholder="Your Email" required>  
        <textarea name="message" placeholder="Your Message" rows="4" required></textarea>  
        <button type="submit">Send Message</button>  
    </form>  
    <div style="margin-top:20px;">  
        <a href="https://www.instagram.com/jacoub_._malak?igsh=bjJyemVpMWNpcG5n" target="_blank">Instagram</a>  
        <a href="https://www.youtube.com/@Hekayetmakan-22" target="_blank">YouTube</a>  
        <a href="#" target="_blank">LinkedIn</a>  
        <a href="#" target="_blank">GitHub</a>  
    </div>  
</section>  
  
<!-- Footer -->  
<footer>  
    &copy; 2026 Jacoub Malak Fawzy. <a href="#top">Back to top</a>  
</footer>  
  
</body>  
</html>  
