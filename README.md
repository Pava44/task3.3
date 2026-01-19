<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Professional Profile Website</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:Arial, Helvetica, sans-serif;
    background:#f4f4f4;
    color:#333;
}


header{
    display:flex;                 
    /* Enables Flexbox */

    justify-content:space-between; 
    /* Logo left, menu right */

    align-items:center;            
    /* Vertical center */

    padding:15px 40px;
    background:#222;
}

.logo{
    color:#fff;
    font-size:22px;
    font-weight:bold;
}

nav{
    display:flex;                 
    /* Horizontal menu */

    gap:20px;                     
    /* Space between links */

    flex-wrap:wrap;               
    /* Wrap on small screens */
}

nav a{
    color:#fff;
    text-decoration:none;
    font-weight:500;
}


.hero{
    display:flex;
    justify-content:center;
    align-items:center;
    height:60vh;
    background:#333;
    color:white;
    text-align:center;
}

/* ================= SKILLS SECTION ================= */
.skills{
    padding:40px;
    text-align:center;
}

.skill-list{
    display:flex;
    justify-content:center;
    align-items:center;
    flex-wrap:wrap;               
    /* Moves items to next line */

    gap:15px;
    margin-top:20px;
}

.skill{
    background:#222;
    color:white;
    padding:10px 20px;
    border-radius:20px;
}

/* ================= PROJECT CARDS ================= */
.projects{
    padding:40px;
    text-align:center;
}

.card-container{
    display:flex;
    justify-content:center;
    align-items:stretch;
    flex-wrap:wrap;               
    /* Responsive wrapping */

    gap:25px;
    margin-top:30px;
}

.card{
    background:white;
    width:280px;
    padding:20px;
    border-radius:8px;
    box-shadow:0 0 12px rgba(0,0,0,0.1);
}

/* ================= FOOTER ================= */
footer{
    background:#222;
    color:white;
    text-align:center;
    padding:15px;
}
</style>
</head>

<body>

<!-- ================= NAVBAR ================= -->
<header>
    <div class="logo">MyProfile</div>
    <nav>
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Skills</a>
        <a href="#">Projects</a>
        <a href="#">Contact</a>
    </nav>
</header>

<!-- ================= HERO ================= -->
<section class="hero">
    <div>
        <h1>Hello, I'm a Web Developer</h1>
        <p>Building responsive real-world websites using Flexbox</p>
    </div>
</section>

<!-- ================= SKILLS ================= -->
<section class="skills">
    <h2>Skills</h2>
    <div class="skill-list">
        <div class="skill">HTML</div>
        <div class="skill">CSS</div>
        <div class="skill">Flexbox</div>
        <div class="skill">JavaScript</div>
        <div class="skill">Responsive Design</div>
    </div>
</section>

<!-- ================= PROJECTS ================= -->
<section class="projects">
    <h2>Projects</h2>
    <div class="card-container">
        <div class="card">
            <h3>Portfolio Website</h3>
            <p>Professional personal website using Flexbox.</p>
        </div>
        <div class="card">
            <h3>Landing Page</h3>
            <p>Modern responsive landing page.</p>
        </div>
        <div class="card">
            <h3>Profile Page</h3>
            <p>Clean UI profile design.</p>
        </div>
    </div>
</section>


<footer>
    <p>© 2026 MyProfile | All Rights Reserved</p>
</footer>

</body>
</html>
