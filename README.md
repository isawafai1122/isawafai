<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eğitim ve Teknoloji Portalı</title>
    <style>
        /* GENEL TASARIM AYARLARI */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        
        /* ÜST MENÜ (NAVBAR) */
        header {
            background-color: #2c3e50;
            color: #fff;
            padding: 20px;
            text-align: center;
        }
        
        nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        /* ANA GÖRSEL ALANI (HERO SECTION) */
        .hero {
            background-color: #ecf0f1;
            padding: 50px 20px;
            text-align: center;
        }

        .hero img {
            max-width: 100%;
            height: auto;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }

        /* HABERLER / KARTLAR ALANI */
        .container {
            max-width: 1000px;
            margin: 20px auto;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
        }

        .card {
            background: white;
            width: 300px;
            margin: 15px;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px); /* Üzerine gelince yukarı kalkar */
        }

        .card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .card-content {
            padding: 15px;
        }

        .card-title {
            font-size: 1.2em;
            margin-bottom: 10px;
            color: #2c3e50;
        }

        /* İLETİŞİM ALANI */
        .contact-section {
            background-color: #fff;
            max-width: 600px;
            margin: 30px auto;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        input, textarea {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border: 1px solid #ddd;
            border-radius: 4px;
            box-sizing: border-box; /* Kutunun taşmasını engeller */
        }

        button {
            background-color: #27ae60;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #219150;
        }

        footer {
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: white;
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <header>
        <h1>Geleceğin Yazılım Dünyası</h1>
        <nav>
            <a href="#">Ana Sayfa</a>
            <a href="#">Haberler</a>
            <a href="#">Eğitimler</a>
            <a href="#">İletişim</a>
        </nav>
    </header>

    <section class="hero">
        <h2>Hoşgeldiniz, Deneyimlemeye Başlayın</h2>
        <p>Buraya kendi büyük fotoğrafınızı koyabilirsiniz.</p>
        
        <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=800&q=80" alt="Ana Görsel">
    </section>

    <div class="container">
        
        <div class="card">
            <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=400&q=80" alt="Yazılım Resmi">
            <div class="card-content">
                <div class="card-title">Yazılım Dersleri</div>
                <p>Yeni başlayanlar için kodlama temelleri. HTML ve CSS öğrenerek kendi siteni kur.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1550751827-4bd374c3f58b?w=400&q=80" alt="Teknoloji Resmi">
            <div class="card-content">
                <div class="card-title">Siber Güvenlik</div>
                <p>İnternet dünyasında verilerinizi nasıl korursunuz? Güncel haberler burada.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?w=400&q=80" alt="Yapay Zeka Resmi">
            <div class="card-content">
                <div class="card-title">Yapay Zeka</div>
                <p>Geleceğin teknolojisi yapay zeka hayatımızı nasıl değiştiriyor?</p>
            </div>
        </div>

    </div>

    <section class="contact-section">
        <h3>Bize Ulaşın</h3>
        <p>Gemiye (Siteye) buradan mesaj gönderebilirsiniz:</p>
        <form>
            <label>Adınız:</label>
            <input type="text" placeholder="Adınızı yazın...">
            
            <label>Mesajınız:</label>
            <textarea rows="4" placeholder="Buraya mesajınızı yazın..."></textarea>
            
            <button type="button" onclick="alert('Mesajınız başarıyla gönderildi!')">Gönder</button>
        </form>
    </section>

    <footer>
        <p>© 2024 - Rüya Yazılım Geliştirme - Tüm Hakları Saklıdır.</p>
    </footer>

</body>
</html>
