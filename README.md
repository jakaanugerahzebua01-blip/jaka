<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Profil | Warkop Ono Niha</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #c4a484; 
            --dark: #1a120b;    
            --accent: #e67e22;  
            --text: #f5f5f5;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--dark);
            color: var(--text);
            margin: 0;
            line-height: 1.6;
        }

        /* --- Header sesuai request --- */
        #header {
            background-color: #111;
            padding: 20px;
            text-align: center;
            border-bottom: 2px solid var(--accent);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        #header h4 {
            margin: 0;
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            letter-spacing: 3px;
            color: var(--primary);
            text-transform: uppercase;
        }

        nav {
            margin-top: 10px;
        }

        nav a {
            color: var(--text);
            text-decoration: none;
            margin: 0 15px;
            font-weight: 500;
            text-transform: capitalize;
            transition: 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        /* --- Konten Profil --- */
        .hero-about {
            padding: 80px 10%;
            display: flex;
            align-items: center;
            gap: 50px;
            flex-wrap: wrap;
        }

        .image-container {
            flex: 1 1 400px;
        }

        .image-container img {
            width: 100%;
            border-radius: 20px;
            filter: grayscale(30%);
            transition: 0.5s;
        }

        .image-container img:hover {
            filter: grayscale(0%);
        }

        .text-container {
            flex: 1 1 400px;
        }

        .text-container h1 {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            color: var(--accent);
            margin-bottom: 20px;
        }

        .text-container p {
            font-size: 1.1rem;
            color: #ccc;
            margin-bottom: 20px;
        }

        .badge {
            display: inline-block;
            padding: 5px 15px;
            background: var(--accent);
            color: white;
            border-radius: 5px;
            font-weight: bold;
            margin-bottom: 15px;
        }

        footer {
            text-align: center;
            padding: 40px;
            background: #111;
            font-size: 0.9rem;
            color: #666;
        }

        @media (max-width: 768px) {
            .hero-about { text-align: center; padding: 40px 5%; }
        }
    </style>
</head>
<body>

  <header id="header">
    <h4>WARKOP ONO NIHA</h4>
    <br>
    <nav>
      <a href="index.html">home</a>
      <a href="contact.html">contact</a>
      <a href="profill.html">profill</a>
    </nav>
  </header>

  <section class="hero-about">
    <div class="image-container">
        <img src="https://images.unsplash.com/photo-1510591509098-f4fdc6d0ff04?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80" alt="Kopi Hitam Manis">
    </div>

    <div class="text-container">
        <span class="badge">Tentang Rasa</span>
        <h1>Ono niha Coffee</h1>
        <p>
            Di <strong>Warkop Ono Niha</strong>, kami percaya bahwa kopi hitam tidak harus menyiksa. 
            "Hitam Manis" adalah racikan andalan kami yang memadukan pekatnya biji kopi pilihan 
            dengan kelembutan gula aren lokal.
        </p>
        <p>
            Nama "Ono Niha" sendiri mencerminkan identitas dan keramahan kami. Kami menyajikan 
            setiap cangkir dengan dedikasi, memastikan Anda mendapatkan kafein yang cukup 
            sekaligus rasa manis yang menenangkan di setiap sesapan.
        </p>
        <p><i>"Pahit di awal, manis di ingatan."</i></p>
    </div>
  </section>

  <footer>
    &copy; 2026 Warkop Ono Niha. Diseduh dengan rasa bangga.
  </footer>

</body>
</html>
