<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Masum171 - আমার গল্পের সংগ্রহ</title>
    <style>
        /* Global Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            color: #333;
            line-height: 1.6;
        }
        
        a {
            text-decoration: none;
            color: #2c3e50;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background: linear-gradient(135deg, #6e8efb, #a777e3);
            color: white;
            padding: 2rem 0;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        .logo {
            font-size: 2.5rem;
            font-weight: bold;
            margin-bottom: 1rem;
        }
        
        .tagline {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        
        /* Navigation */
        nav {
            background-color: #2c3e50;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .nav-links {
            display: flex;
            list-style: none;
        }
        
        .nav-links li {
            padding: 1rem;
        }
        
        .nav-links a {
            color: white;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        .nav-links a:hover {
            color: #a777e3;
        }
        
        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            color: white;
            cursor: pointer;
        }
        
        /* Main Content */
        .main-content {
            display: flex;
            margin: 2rem 0;
        }
        
        .posts {
            flex: 2;
            margin-right: 2rem;
        }
        
        .sidebar {
            flex: 1;
        }
        
        /* Post Card */
        .post-card {
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            margin-bottom: 2rem;
            overflow: hidden;
            transition: transform 0.3s;
        }
        
        .post-card:hover {
            transform: translateY(-5px);
        }
        
        .post-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        
        .post-content {
            padding: 1.5rem;
        }
        
        .post-title {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }
        
        .post-meta {
            color: #7f8c8d;
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }
        
        .post-excerpt {
            margin-bottom: 1rem;
        }
        
        .read-more {
            display: inline-block;
            background: #6e8efb;
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            font-weight: 500;
            transition: background 0.3s;
        }
        
        .read-more:hover {
            background: #5a7bf0;
        }
        
        /* Sidebar Widgets */
        .widget {
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            padding: 1.5rem;
            margin-bottom: 2rem;
        }
        
        .widget-title {
            font-size: 1.2rem;
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid #f1f1f1;
        }
        
        .category-list, .recent-posts {
            list-style: none;
        }
        
        .category-list li, .recent-posts li {
            padding: 0.5rem 0;
            border-bottom: 1px solid #f1f1f1;
        }
        
        .category-list li:last-child, .recent-posts li:last-child {
            border-bottom: none;
        }
        
        /* Footer */
        footer {
            background: #2c3e50;
            color: white;
            padding: 3rem 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin-bottom: 2rem;
        }
        
        .footer-section {
            flex: 1;
            min-width: 250px;
            margin-bottom: 1.5rem;
        }
        
        .footer-section h3 {
            margin-bottom: 1rem;
            font-size: 1.2rem;
        }
        
        .copyright {
            padding-top: 1.5rem;
            border-top: 1px solid #34495e;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                flex-direction: column;
                width: 100%;
            }
            
            .nav-links.active {
                display: flex;
            }
            
            .mobile-menu {
                display: block;
                padding: 1rem;
            }
            
            .main-content {
                flex-direction: column;
            }
            
            .posts {
                margin-right: 0;
                margin-bottom: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header Section -->
    <header>
        <div class="container">
            <div class="logo">Masum171</div>
            <div class="tagline">আমার গল্প, আমার অনুভূতি</div>
        </div>
    </header>
    
    <!-- Navigation -->
    <nav>
        <div class="container nav-container">
            <div class="mobile-menu">☰</div>
            <ul class="nav-links">
                <li><a href="#">হোম</a></li>
                <li><a href="#">গল্প</a></li>
                <li><a href="#">কবিতা</a></li>
                <li><a href="#">আমার সম্পর্কে</a></li>
                <li><a href="#">যোগাযোগ</a></li>
            </ul>
        </div>
    </nav>
    
    <!-- Main Content -->
    <div class="container">
        <div class="main-content">
            <!-- Posts Section -->
            <div class="posts">
                <article class="post-card">
                    <img src="https://source.unsplash.com/random/600x400?story" alt="Post Image" class="post-image">
                    <div class="post-content">
                        <h2 class="post-title">আমার প্রথম ভ্রমণের অভিজ্ঞতা</h2>
                        <div class="post-meta">প্রকাশিত: ১৫ জুন, ২০২৩ | বিভাগ: ভ্রমণ</div>
                        <p class="post-excerpt">সেই শীতের সকালে যখন প্রথমবারের মতো বন্ধুদের সাথে সেন্ট মার্টিন যাওয়ার সিদ্ধান্ত নিলাম, তখন জানতাম না কি অপূর্ব অভিজ্ঞতার মুখোমুখি হতে যাচ্ছি...</p>
                        <a href="#" class="read-more">পূর্ণ গল্প পড়ুন</a>
                    </div>
                </article>
                
                <article class="post-card">
                    <img src="https://source.unsplash.com/random/600x400?poem" alt="Post Image" class="post-image">
                    <div class="post-content">
                        <h2 class="post-title">অন্তরের কথা</h2>
                        <div class="post-meta">প্রকাশিত: ২ মে, ২০২৩ | বিভাগ: কবিতা</div>
                        <p class="post-excerpt">ঝরোখা খুলে দাও অন্তরের, দেখো না কি লুকিয়ে আছে ভেতরে... নীরবতা যত বলে, শব্দের চেয়ে অনেক বেশি, শুনতে কি পাও তুমি আমার মনের গভীরে?</p>
                        <a href="#" class="read-more">পূর্ণ কবিতা পড়ুন</a>
                    </div>
                </article>
                
                <article class="post-card">
                    <img src="https://source.unsplash.com/random/600x400?thought" alt="Post Image" class="post-image">
                    <div class="post-content">
                        <h2 class="post-title">একাকীত্বের সৌন্দর্য</h2>
                        <div class="post-meta">প্রকাশিত: ১০ এপ্রিল, ২০২৩ | বিভাগ: চিন্তাভাবনা</div>
                        <p class="post-excerpt">আমরা অনেকেই একাকীত্বকে ভয় পাই। কিন্তু এই একাকীত্বই যখন আপন হয়ে ওঠে, তখন এর মধ্যে লুকিয়ে থাকা শান্তি ও সৃজনশীলতার জগৎ আবিষ্কার করি...</p>
                        <a href="#" class="read-more">পূর্ণ লেখা পড়ুন</a>
                    </div>
                </article>
            </div>
            
            <!-- Sidebar -->
            <div class="sidebar">
                <div class="widget">
                    <h3 class="widget-title">বিভাগসমূহ</h3>
                    <ul class="category-list">
                        <li><a href="#">সব গল্প</a></li>
                        <li><a href="#">ভ্রমণ</a></li>
                        <li><a href="#">কবিতা</a></li>
                        <li><a href="#">চিন্তাভাবনা</a></li>
                        <li><a href="#">ব্যক্তিগত</a></li>
                        <li><a href="#">সমাজ</a></li>
                    </ul>
                </div>
                
                <div class="widget">
                    <h3 class="widget-title">সাম্প্রতিক পোস্ট</h3>
                    <ul class="recent-posts">
                        <li><a href="#">আমার প্রথম ভ্রমণের অভিজ্ঞতা</a></li>
                        <li><a href="#">অন্তরের কথা</a></li>
                        <li><a href="#">একাকীত্বের সৌন্দর্য</a></li>
                        <li><a href="#">শৈশবের স্মৃতি</a></li>
                        <li><a href="#">নদী পারের গল্প</a></li>
                    </ul>
                </div>
                
                <div class="widget">
                    <h3 class="widget-title">আমার সম্পর্কে</h3>
                    <p>আমি মাসুম, একজন গল্পপ্রেমী মানুষ। আমার চারপাশের অভিজ্ঞতা, অনুভূতি আর চিন্তাভাবনা শেয়ার করতেই এই ব্লগের সূচনা।</p>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Masum171</h3>
                    <p>আমার গল্প, আমার অনুভূতি শেয়ারের একটি প্ল্যাটফর্ম</p>
                </div>
                
                <div class="footer-section">
                    <h3>লিংক</h3>
                    <ul>
                        <li><a href="#">হোম</a></li>
                        <li><a href="#">গল্প</a></li>
                        <li><a href="#">কবিতা</a></li>
                        <li><a href="#">যোগাযোগ</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <h3>যোগাযোগ</h3>
                    <p>ইমেইল: contact@masum171.com</p>
                    <div class="social-links">
                        <a href="#">ফেসবুক</a> | 
                        <a href="#">টুইটার</a> | 
                        <a href="#">ইনস্টাগ্রাম</a>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                &copy; 2023 Masum171. সর্বস্বত্ব সংরক্ষিত।
            </div>
        </div>
    </footer>
    
    <!-- JavaScript -->
    <script>
        // Mobile Menu Toggle
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            document.querySelector('.nav-links').classList.toggle('active');
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
