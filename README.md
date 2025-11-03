# Moha-parfum
Des parfumés uniques et des watches elagances
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MohaParfum - متجر العطور</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f5f5f5;
            color: #333;
            direction: rtl;
        }
        header {
            background-color: #000;
            color: #fff;
            padding: 20px;
            text-align: center;
        }
        nav {
            display: flex;
            justify-content: center;
            background-color: #222;
        }
        nav a {
            color: #fff;
            padding: 15px 20px;
            text-decoration: none;
        }
        nav a:hover {
            background-color: #444;
        }
        .hero {
            text-align: center;
            padding: 50px 20px;
            background-image: url('hero-image.jpg'); /* ضع صورة العطر هنا */
            background-size: cover;
            background-position: center;
            color: #fff;
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .hero h1 {
            font-size: 3em;
            margin: 0;
        }
        .products {
            padding: 40px 20px;
            text-align: center;
        }
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        .product {
            background-color: #fff;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        .product img {
            max-width: 100%;
            height: auto;
        }
        .product h3 {
            margin: 10px 0;
        }
        .product p {
            color: #666;
        }
        .product button {
            background-color: #000;
            color: #fff;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            border-radius: 4px;
        }
        .product button:hover {
            background-color: #444;
        }
        footer {
            background-color: #000;
            color: #fff;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>
<body>
    <header>
        <h1>MohaParfum</h1>
        <p>متجر العطور الفاخرة</p>
    </header>
    <nav>
        <a href="#home">الرئيسية</a>
        <a href="#products">المنتجات</a>
        <a href="#about">حولنا</a>
        <a href="#contact">اتصل بنا</a>
    </nav>
    <section class="hero" id="home">
        <div>
            <h1>اكتشف عطورنا الفريدة</h1>
            <p>عطور عالية الجودة لكل مناسبة</p>
        </div>
    </section>
    <section class="products" id="products">
        <h2>منتجاتنا</h2>
        <div class="product-grid">
            <div class="product">
                <img src="perfume1.jpg" alt="عطر 1">
                <h3>عطر الورد</h3>
                <p>وصف العطر هنا. رائحة زهرية جميلة.</p>
                <button>اشترِ الآن</button>
            </div>
            <div class="product">
                <img src="perfume2.jpg" alt="عطر 2">
                <h3>عطر الخشب</h3>
                <p>وصف العطر هنا. رائحة خشبية دافئة.</p>
                <button>اشترِ الآن</button>
            </div>
            <div class="product">
                <img src="perfume3.jpg" alt="عطر 3">
                <h3>عطر الحمضيات</h3>
                <p>وصف العطر هنا. رائحة منعشة.</p>
                <button>اشترِ الآن</button>
            </div>
        </div>
    </section>
    <footer id="contact">
        <p>&copy; 2023 MohaParfum. جميع الحقوق محفوظة.</p>
        <p>اتصل بنا: info@mohaparfum.com</p>
    </footer>
</body>
</html>
