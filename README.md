<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Indian Website Company</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:#f5f8ff;
color:#333;
}

header{
background:linear-gradient(135deg,#0f172a,#1e3a8a,#2563eb);
color:white;
padding:18px 8%;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
z-index:1000;
box-shadow:0 10px 25px rgba(0,0,0,.2);
}

.logo{
font-size:28px;
font-weight:700;
}

nav a{
text-decoration:none;
color:white;
margin-left:25px;
font-weight:500;
transition:.3s;
}

nav a:hover{
color:#facc15;
}

.hero{
height:90vh;
display:flex;
justify-content:space-between;
align-items:center;
padding:0 8%;
background:linear-gradient(135deg,#2563eb,#3b82f6,#60a5fa);
color:white;
}

.hero-text{
width:55%;
}

.hero h1{
font-size:55px;
margin-bottom:20px;
}

.hero p{
font-size:18px;
line-height:1.8;
margin-bottom:30px;
}

.btn{
display:inline-block;
padding:15px 35px;
background:#facc15;
color:#111;
border-radius:50px;
font-weight:600;
text-decoration:none;
transition:.4s;
}

.btn:hover{
transform:translateY(-5px);
background:white;
}

.hero img{
width:420px;
animation:float 4s ease-in-out infinite;
}

@keyframes float{
50%{
transform:translateY(-20px);
}
}

section{
padding:80px 8%;
}

.title{
text-align:center;
font-size:40px;
margin-bottom:60px;
color:#1e3a8a;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:30px;
}

.card{
background:white;
padding:30px;
border-radius:20px;
box-shadow:0 15px 40px rgba(0,0,0,.08);
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
}

.card h3{
color:#2563eb;
margin-bottom:15px;
}

.card ul{
padding-left:18px;
line-height:2;
}

.stats{
background:#2563eb;
color:white;
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:30px;
text-align:center;
}

.stat{
padding:40px;
}

.stat h2{
font-size:50px;
color:#facc15;
}

.about{
display:grid;
grid-template-columns:1fr 1fr;
gap:50px;
align-items:center;
}

.about img{
width:100%;
border-radius:20px;
}

.about p{
font-size:17px;
line-height:1.9;
}

.contact{
display:grid;
grid-template-columns:1fr 1fr;
gap:40px;
}

.contact-box{
background:white;
padding:35px;
border-radius:20px;
box-shadow:0 15px 35px rgba(0,0,0,.08);
}

.contact-box h3{
margin-bottom:20px;
color:#2563eb;
}

.contact-box p{
margin:12px 0;
}

footer{
background:#0f172a;
color:white;
text-align:center;
padding:25px;
margin-top:40px;
}

@media(max-width:900px){

.hero{
flex-direction:column;
text-align:center;
height:auto;
padding:80px 8%;
}

.hero-text{
width:100%;
}

.hero img{
width:300px;
margin-top:40px;
}

.about,
.contact{
grid-template-columns:1fr;
}

.hero h1{
font-size:40px;
}

}

</style>

</head>
<body>

<header>

<div class="logo">Indian Website Company</div>

<nav>
<a href="#">Home</a>
<a href="#services">Services</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
</nav>

</header>

<section class="hero">

<div class="hero-text">

<h1>Building Digital Success for Your Business</h1>

<p>
We create beautiful websites, mobile apps, e-commerce solutions,
SEO strategies and custom software that help businesses grow online.
</p>

<a href="#contact" class="btn">Get Started</a>

</div>

<img src="https://images.unsplash.com/photo-1518770660439-4636190af475?w=800" alt="Technology">

</section>

<section id="services">

<h2 class="title">Our Services</h2>

<div class="cards">

<div class="card">
<h3>Website Development</h3>
<ul>
<li>Business Websites</li>
<li>Portfolio Websites</li>
<li>Landing Pages</li>
<li>Corporate Websites</li>
</ul>
</div>

<div class="card">
<h3>E-Commerce</h3>
<ul>
<li>Online Store</li>
<li>Payment Gateway</li>
<li>Inventory System</li>
<li>Shopping Cart</li>
</ul>
</div>

<div class="card">
<h3>Mobile Apps</h3>
<ul>
<li>Android Apps</li>
<li>iOS Apps</li>
<li>Flutter Apps</li>
<li>React Native</li>
</ul>
</div>

<div class="card">
<h3>Digital Marketing</h3>
<ul>
<li>SEO</li>
<li>Google Ads</li>
<li>Social Media</li>
<li>Email Marketing</li>
</ul>
</div>

</div>

</section>

<section class="stats">

<div class="stat">
<h2>10+</h2>
<p>Years Experience</p>
</div>

<div class="stat">
<h2>1000+</h2>
<p>Projects Completed</p>
</div>

<div class="stat">
<h2>500+</h2>
<p>Happy Clients</p>
</div>

<div class="stat">
<h2>20+</h2>
<p>Countries Served</p>
</div>

</section>

<section id="about">

<h2 class="title">About Us</h2>

<div class="about">

<img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=900" alt="Office">

<div>

<p>

Indian Website Company is a professional IT company based in Indore,
India. We specialize in website development, mobile applications,
e-commerce solutions, software development, SEO and digital marketing.

Our experienced developers and designers deliver secure, responsive,
fast and SEO-friendly websites that help businesses establish a strong
online presence.

</p>

</div>

</div>

</section>

<section id="contact">

<h2 class="title">Contact Us</h2>

<div class="contact">

<div class="contact-box">

<h3>Company Details</h3>

<p><b>📍 Location:</b> Indore, Madhya Pradesh, India</p>

<p><b>📧 Email:</b> info@indianwebsitecompany.com</p>

<p><b>📞 Phone:</b> +91 99937 37019</p>

<p><b>🌐 Website:</b> www.indianwebsitecompany.com</p>

<p><b>🕘 Working Hours:</b> Monday - Saturday<br>9:30 AM - 6:30 PM</p>

</div>

<div class="contact-box">

<h3>Why Choose Us?</h3>

<p>✔ Responsive Design</p>

<p>✔ Custom Software</p>

<p>✔ Mobile Friendly</p>

<p>✔ SEO Optimized</p>

<p>✔ Cloud Hosting</p>

<p>✔ SSL Security</p>

<p>✔ 24×7 Technical Support</p>

<p>✔ Affordable Pricing</p>

</div>

</div>

</section>

<footer>

<h3>Indian Website Company</h3>

<p>Website Development • Mobile Apps • Digital Marketing</p>

<br>

<p>© 2026 Indian Website Company. All Rights Reserved.</p>

</footer>

</body>
</html>
