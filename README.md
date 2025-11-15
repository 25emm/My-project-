/* styles.css - Shared Styles for Explore Rubaga Website (polished + responsive) */

/* Basic Reset & Global Styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root{
    --green: #2c5e1a;
    --green-dark: #1e3f12;
    --gold: #ffd700;
    --muted: #666;
    --bg: #f4f4f4;
    --max-width: 1200px;
    --radius: 8px;
}

html,body{
    height:100%;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    color: #222;
    background: var(--bg);
    -webkit-font-smoothing:antialiased;
}

.container {
    width: 94%;
    max-width: var(--max-width);
    margin: 0 auto;
    padding: 20px 0;
}

/* Header & Navigation */
header {
    background: var(--green);
    color: #fff;
    position: sticky;
    top: 0;
    z-index: 50;
    box-shadow: 0 2px 6px rgba(0,0,0,0.08);
}

nav .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    padding: 0 8px;
}

.logo {
    font-size: 1.35rem;
    font-weight: 700;
    letter-spacing: 0.2px;
}

.nav-links {
    list-style: none;
    display: flex;
    gap: 1rem;
    align-items: center;
}

.nav-links a {
    color: #fff;
    text-decoration: none;
    padding: 0.6rem 0.8rem;
    border-radius: 6px;
    transition: background 0.18s, color 0.18s;
    font-weight: 600;
}

.nav-links a:hover,
.nav-links a:focus {
    background: rgba(255,255,255,0.07);
    outline: none;
}

.nav-links a.active {
    background: rgba(255,215,0,0.12);
    color: var(--gold);
}

/* Mobile menu button */
.menu-toggle {
    display: none;
    background: transparent;
    border: none;
    color: #fff;
    font-size: 1.1rem;
    cursor: pointer;
}

/* Hero */
.hero {
    background-image: linear-gradient(rgba(28,69,16,0.45), rgba(28,69,16,0.45)), url('images/hero.jpg');
    background-size: cover;
    background-position: center;
    color: #fff;
    padding: 60px 0;
    border-radius: 0 0 16px 16px;
}

.hero .lead {
    max-width: 700px;
    margin-bottom: 1rem;
    font-size: 1.2rem;
}

/* Main Content Area */
main { padding: 30px 0; }

/* Cards */
.card {
    background: #fff;
    border-radius: var(--radius);
    padding: 1rem;
    box-shadow: 0 6px 18px rgba(0,0,0,0.06);
}

/* Footer */
footer {
    background: #222;
    color: #fff;
    text-align: center;
    padding: 1.2rem 0;
    margin-top: 2rem;
}

/* Buttons */
.btn {
    display: inline-block;
    background: var(--green);
    color: #fff;
    padding: 0.55rem 1.2rem;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    text-decoration: none;
    font-weight: 600;
    transition: transform 0.12s, background 0.18s;
}

.btn:hover, .btn:focus { transform: translateY(-2px); background: var(--green-dark); }

/* Forms */
.form-group { margin-bottom: 1rem; }
.form-group label { display:block; font-weight:600; margin-bottom:0.45rem; color:var(--muted); }
.form-group input,
.form-group textarea,
.form-group select {
    width:100%;
    padding:0.75rem;
    border:1px solid #e4e4e4;
    border-radius:6px;
    font-size:0.95rem;
}

/* Gallery Grid */
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 15px;
    margin-top: 20px;
}
.gallery-item {
    border-radius: var(--radius);
    overflow: hidden;
    background:#fff;
    box-shadow: 0 6px 14px rgba(0,0,0,0.06);
}
.gallery-item img {
    width: 100%;
    height: 170px;
    object-fit: cover;
    display:block;
    transition: transform 0.28s ease;
}
.gallery-item:hover img,
.gallery-item:focus-within img { transform: scale(1.04); }

/* Simple lightbox */
.lightbox {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.85);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 200;
    padding: 20px;
}
.lightbox img { max-width: 95%; max-height: 85%; border-radius: 8px; }

/* Responsive behavior */
@media (max-width: 900px){
    .nav-links { display: none; flex-direction: column; position: absolute; right: 16px; top: 64px; background: var(--green); padding: 12px; border-radius: 8px; min-width: 180px; box-shadow:0 10px 24px rgba(0,0,0,0.12); }
    .nav-links.show { display:flex; }
    .menu-toggle { display: inline-block; }
    .hero { padding: 40px 0; border-radius: 0 0 10px 10px; }
}

/* Focus + accessibility */
a:focus, button:focus, input:focus, textarea:focus { outline: 3px solid rgba(45,120,45,0.18); outline-offset: 2px; }

/* small screens */
@media (max-width: 480px){
    .hero .lead { font-size: 1rem; }
    .nav-links { top: 56px; right: 8px; }
    .gallery-item img { height: 140px; }
} ml# My-project-
