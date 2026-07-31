<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portofolio Kreatif - Karya Saya</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #fff;
        }

        nav {
            background: rgba(0,0,0,0.2);
            padding: 15px;
            text-align: center;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 100;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: 500;
            transition: 0.3s;
        }

        nav a:hover {
            color: #ffd700;
        }

        .hero {
            padding: 120px 20px 60px;
            text-align: center;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 700px;
            margin: 0 auto;
            opacity: 0.95;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
        }

        section {
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(10px);
            padding: 30px;
            margin-bottom: 30px;
            border-radius: 16px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.1);
        }

        section h2 {
            color: #ffd700;
            margin-bottom: 20px;
            padding-bottom: 8px;
            border-bottom: 2px solid rgba(255,255,255,0.2);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .card {
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 12px;
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            background: rgba(255,255,255,0.2);
        }

        form input, form textarea {
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            border: none;
            border-radius: 8px;
            background: rgba(255,255,255,0.9);
            color: #333;
            font-size: 1rem;
        }

        form button {
            background: #ffd700;
            color: #333;
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
            transition: 0.3s;
        }

        form button:hover {
            background: #ffed4e;
        }

        footer {
            text-align: center;
            padding: 20px;
            margin-top: 20px;
            font-size: 0.95rem;
            opacity: 0.8;
        }

        @media (max-width: 600px) {
            .hero h1 { font-size: 2rem; }
            nav a { margin: 0 8px; font-size: 0.9rem; }
        }
    </style>
</head>
<body>

    <nav>
        <a href="#beranda">Beranda</a>
        <a href="#tentang">Tentang</a>
        <a href="#karya">Karya</a>
        <a href="#kontak">Kontak</a>
    </nav>

    <div class="hero" id="beranda">
        <h1>✨ Selamat Datang di Karya Saya</h1>
        <p>Tempat berbagi ide, kreativitas, dan proyek bermanfaat yang saya buat dengan sepenuh hati</p>
    </div>

    <div class="container">
        <section id="tentang">
            <h2>👤 Tentang Saya</h2>
            <p>Halo! Saya seorang pecinta teknologi dan kreativitas. Saya suka belajar hal baru, membuat desain, menulis kode, dan menghasilkan karya yang bermanfaat bagi orang lain.</p>
            <p style="margin-top:10px;">Saya selalu berpegang pada prinsip: <strong>belajar, berkarya, dan berbagi dengan cara yang baik.</strong> 💡</p>
        </section>

        <section id="karya">
            <h2>🚀 Proyek & Karya</h2>
            <div class="grid">
                <div class="card">
                    <h3>🌐 Website Sederhana</h3>
                    <p>Halaman web yang responsif dan tampilannya menarik untuk berbagai keperluan.</p>
                </div>
                <div class="card">
                    <h3>📱 Aplikasi Sederhana</h3>
                    <p>Alat bantu sehari-hari yang memudahkan pekerjaan tanpa iklan berbahaya.</p>
                </div>
                <div class="card">
                    <h3>🎨 Desain & Karya Seni</h3>
                    <p>Karya visual yang dibuat dengan kreativitas dan penuh rasa tanggung jawab.</p>
                </div>
            </div>
        </section>

        <section id="kontak">
            <h2>📩 Hubungi Saya</h2>
            <p>Jika ingin bekerja sama atau bertukar ide, silakan kirim pesan di bawah ini:</p>
            <form>
                <input type="text" placeholder="Nama Kamu" required>
                <input type="email" placeholder="Email Kamu" required>
                <textarea rows="4" placeholder="Pesan kamu..."></textarea>
                <button type="submit">Kirim Pesan</button>
            </form>
        </section>
    </div>

    <footer>
        © 2026 Karya Kreatif — Dibuat dengan ❤️ dan sepenuhnya legal & aman
    </footer>

</body>
</html>
