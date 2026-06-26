# Algebraacademy-
Coaching center 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Algebra Academy</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, sans-serif;
scroll-behavior:smooth;
}

body{
background:#f8f9fa;
color:#333;
}

header{
background:#003366;
padding:15px 50px;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
z-index:1000;
}

.logo{
color:#FFD700;
font-size:28px;
font-weight:bold;
}

nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-weight:bold;
}

nav a:hover{
color:#FFD700;
}

.hero{
background:linear-gradient(rgba(0,51,102,.8),rgba(0,51,102,.8)),
url('https://images.unsplash.com/photo-1509062522246-3755977927d7');
background-size:cover;
background-position:center;
height:90vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
color:white;
padding:20px;
}

.hero h1{
font-size:50px;
margin-bottom:15px;
}

.hero p{
font-size:20px;
max-width:700px;
}

.btn{
display:inline-block;
margin-top:20px;
padding:12px 25px;
background:#FFD700;
color:#003366;
font-weight:bold;
border-radius:5px;
text-decoration:none;
}

section{
padding:70px 10%;
}

.section-title{
text-align:center;
font-size:36px;
color:#003366;
margin-bottom:40px;
}

.about p{
text-align:center;
line-height:1.8;
font-size:18px;
}

.course-container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.course{
background:white;
padding:25px;
border-radius:10px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
text-align:center;
}

.course h3{
color:#003366;
margin-bottom:10px;
}

.form-container{
background:white;
padding:30px;
border-radius:10px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
max-width:700px;
margin:auto;
}

input, select, textarea{
width:100%;
padding:12px;
margin:10px 0;
border:1px solid #ccc;
border-radius:5px;
}

button{
background:#003366;
color:white;
padding:12px 20px;
border:none;
border-radius:5px;
cursor:pointer;
}

button:hover{
background:#002244;
}

.contact{
text-align:center;
}

.contact p{
margin:10px 0;
font-size:18px;
}

footer{
background:#003366;
color:white;
text-align:center;
padding:20px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
width:60px;
height:60px;
border-radius:50%;
display:flex;
justify-content:center;
align-items:center;
font-size:30px;
text-decoration:none;
box-shadow:0 5px 15px rgba(0,0,0,.3);
}

@media(max-width:768px){
header{
flex-direction:column;
}

nav{
margin-top:10px;
}

.hero h1{
font-size:36px;
}
}
</style>
</head>
<body>

<header>
<div class="logo">Algebra Academy</div>
<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#courses">Courses</a>
<a href="#admission">Admission</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero" id="home">
<h1>Welcome to Algebra Academy</h1>
<p>Quality Education for a Brighter Future. Expert Guidance in Mathematics, Science and Academic Excellence.</p>
<a href="#admission" class="btn">Apply Now</a>
</section>

<section id="about" class="about">
<h2 class="section-title">About Us</h2>
<p>
Algebra Academy is committed to providing high-quality education and
personalized learning experiences. Our experienced teachers help students
achieve academic success through innovative teaching methods and individual attention.
</p>
</section>

<section id="courses">
<h2 class="section-title">Our Courses</h2>

<div class="course-container">

<div class="course">
<h3>Mathematics</h3>
<p>Algebra, Geometry, Trigonometry and Exam Preparation.</p>
</div>

<div class="course">
<h3>Science</h3>
<p>Physics, Chemistry and Biology for school students.</p>
</div>

<div class="course">
<h3>English</h3>
<p>Grammar, Writing Skills and Spoken English.</p>
</div>

<div class="course">
<h3>Competitive Exams</h3>
<p>Foundation courses and entrance exam preparation.</p>
</div>

</div>
</section>

<section id="admission">
<h2 class="section-title">Student Registration Form</h2>

<div class="form-container">
<form>

<input type="text" placeholder="Student Name" required>

<input type="text" placeholder="Father's Name" required>

<input type="number" placeholder="Age" required>

<select required>
<option value="">Select Class</option>
<option>Class 1-5</option>
<option>Class 6-8</option>
<option>Class 9-10</option>
<option>Class 11-12</option>
</select>

<input type="tel" placeholder="Phone Number" required>

<input type="email" placeholder="Email Address">

<textarea rows="5" placeholder="Additional Information"></textarea>

<button type="submit">Submit Registration</button>

</form>
</div>
</section>

<section id="contact" class="contact">
<h2 class="section-title">Contact Us</h2>

<p>📍 Algebra Academy</p>
<p>📞 +91 9876543210</p>
<p>📧 algebraacademy@gmail.com</p>
<p>🕒 Monday - Saturday | 9 AM - 7 PM</p>

</section>

<footer>
<p>© 2026 Algebra Academy. All Rights Reserved.</p>
</footer>

<a href="https://wa.me/919876543210" class="whatsapp" target="_blank">
💬
</a>

</body>
</html>
