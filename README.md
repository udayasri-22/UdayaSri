<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
    <style>
        /* Base styles to reset margins and set fonts */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f9;
        }

        /* Navigation Bar Styling */
        header {
            background-color: #2c3e50;
            color: #fff;
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        nav .logo {
            font-size: 1.5rem;
            font-weight: bold;
        }

        nav ul {
            list-style: none;
            margin: 0;
            padding: 0;
            display: flex;
        }

        nav ul li {
            margin-left: 20px;
        }

        nav ul li a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: #1abc9c;
        }

        /* Hero Banner Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://picsum.photos') no-repeat center center/cover;
            color: #fff;
            text-align: center;
            padding: 100px 20px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 20px;
        }

        .btn {
            display: inline-block;
            background-color: #1abc9c;
            color: #fff;
            padding: 10px 20px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background 0.3s;
        }

        .btn:hover {
            background-color: #16a085;
        }

        /* Content Section Layout */
        .container {
            max-width: 1100px;
            margin: 40px auto;
            padding: 0 20px;
        }

        .services {
            display: flex;
            gap: 20px;
            margin-top: 30px;
        }

        .card {
            background: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            flex: 1;
            text-align: center;
        }

        /* Footer Section */
        footer {
            background-color: #2c3e50;
            color: #fff;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <!-- Top Navigation -->
    <header>
        <nav>
            <div class="logo">MyWebsite</div>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#about">About</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Website Sections -->
    <main>
        <!-- Hero Section -->
        <section id="home" class="hero">
            <h1>Welcome to My Website</h1>
            <p>Building clean, responsive, and beautiful experiences.</p>
            <a href="#services" class="btn">Explore More</a>
        </section>

        <!-- Services Section -->
        <section id="services" class="container">
            <h2 style="text-align: center;">Our Services</h2>
            <div class="services">
                <div class="card">
                    <h3>Web Design</h3>
                    <p>Creating visually stunning layouts tailored perfectly to your target audience.</p>
                </div>
                <div class="card">
                    <h3>Development</h3>
                    <p>Writing fast, optimized, and modern web application structures.</p>
                </div>
                <div class="card">
                    <h3>SEO Optimization</h3>
                    <p>Optimizing your digital visibility so your site ranks high on search engine pages.</p>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="container" style="text-align: center; max-width: 800px;">
            <h2>About Us</h2>
            <p>We are dedicated to helping individuals and business owners establish their digital footprints. This simple page acts as a modern template using semantic HTML5 elements and embedded CSS styling basics.</p>
        </section>
    </main>

    <!-- Bottom Footer -->
    <footer>
        <p>&copy; 2026 MyWebsite. All rights reserved.</p>
    </footer>

</body>
</html>

