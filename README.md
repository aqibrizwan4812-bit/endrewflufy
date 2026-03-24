<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FireFlx Store</title>

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Poppins", sans-serif;
        }

        body {
            background: linear-gradient(140deg, #0d0d0f, #13131a, #0d0d10);
            color: #fff;
            overflow-x: hidden;
        }

        /* ====================================================
           NAVBAR
        ==================================================== */
        nav {
            position: fixed;
            width: 100%;
            padding: 16px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 255, 255, 0.04);
            backdrop-filter: blur(14px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.09);
            z-index: 10;
        }

        nav h1 {
            font-size: 24px;
            font-weight: 700;
            background: linear-gradient(90deg, #5cc9ff, #8a61ff, #ff3bd4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        nav a {
            color: #ffffffd9;
            margin-left: 15px;
            font-size: 14px;
            transition: 0.25s;
        }

        nav a:hover {
            color: white;
        }

        /* ====================================================
           HERO SECTION
        ==================================================== */
        header {
            padding-top: 120px;
            padding-bottom: 80px;
            padding-left: 30px;
            padding-right: 30px;
            text-align: center;
        }

        header h2 {
            font-size: 45px;
            line-height: 1.2;
            background: linear-gradient(90deg, #5cc9ff, #8e5eff, #ff3bd4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        header p {
            margin-top: 15px;
            opacity: 0.8;
            font-size: 16px;
            max-width: 550px;
            margin-left: auto;
            margin-right: auto;
        }

        header .btn {
            margin-top: 25px;
            padding: 12px 20px;
            background: linear-gradient(90deg, #5cc9ff, #8e5eff);
            color: #0d0d0d;
            font-weight: 700;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(110, 70, 255, 0.6);
            transition: 0.3s;
            display: inline-block;
        }

        header .btn:hover {
            transform: scale(1.05);
        }

        /* ====================================================
           PRODUCT SECTION
        ==================================================== */
        .section-title {
            margin: 40px auto 20px;
            width: fit-content;
            font-size: 26px;
            background: linear-gradient(90deg, #5cc9ff, #8e5eff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
            padding: 0 25px 70px;
        }

        .card {
            background: rgba(255, 255, 255, 0.05);
            padding: 20px;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            text-align: center;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-6px);
            box-shadow: 0 12px 30px rgba(70, 40, 200, 0.35);
        }

        .card h3 {
            font-size: 18px;
        }

        .price {
            margin-top: 10px;
            font-size: 20px;
            color: #5cc9ff;
            font-weight: 600;
        }

        .buy-btn {
            margin-top: 12px;
            padding: 10px;
            background: linear-gradient(90deg, #5cc9ff, #8e5eff);
            color: #000;
            border-radius: 8px;
            font-weight: 600;
            display: block;
            transition: 0.3s;
        }

        .buy-btn:hover {
            transform: scale(1.05);
        }

        /* ====================================================
           DISCORD BUTTON
        ==================================================== */
        .discord-join {
            display: inline-block;
            margin: 20px auto 60px;
            padding: 14px 24px;
            background: linear-gradient(90deg, #5865F2, #4da3ff);
            border-radius: 12px;
            color: white;
            font-size: 17px;
            font-weight: 600;
            transition: 0.3s;
        }

        .discord-join:hover {
            transform: scale(1.08);
        }

        /* ====================================================
           FOOTER
        ==================================================== */
        footer {
            padding: 18px;
            text-align: center;
            opacity: 0.7;
            background: #0c0c0f;
            font-size: 14px;
        }

        footer span {
            background: linear-gradient(90deg, #5cc9ff, #8e5eff, #ff3bd4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* ====================================================
           RESPONSIVE FIXES
        ==================================================== */
        @media (max-width: 768px) {
            header h2 {
                font-size: 32px;
            }
            nav h1 {
                font-size: 20px;
            }
        }

        @media (max-width: 480px) {
            header {
                padding-top: 110px;
            }
            header h2 {
                font-size: 28px;
            }
            .products {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>

    <!-- NAV -->
    <nav>
        <h1>FireFlx Store</h1>
        <div>
            <a href="#">Home</a>
            <a href="#products">Stock</a>
            <a href="https://dsc.gg/firenox-territory">Discord</a>
        </div>
    </nav>

    <!-- HERO -->
    <header>
        <h2>Your Trusted Premium Discord Marketplace</h2>
        <p>Professional, clean, and secure platform for selling digital goods, Nitro, services & more.</p>
        <a class="btn" href="#products">Browse Stock</a>
    </header>

    <!-- PRODUCTS -->
    <div class="section-title">🔥 Premium Stock</div>

    <div class="products" id="products">
        <div class="card">
            <h3>OwO Coins</h3>
            <p class="price">₹250 / 1M</p>
            <a class="buy-btn" href="https://dsc.gg/firenox-territory">Buy Now</a>
        </div>

        <div class="card">
            <h3>Nitro Basic</h3>
            <p class="price">₹120 / each</p>
            <a class="buy-btn" href="https://dsc.gg/firenox-territory">Buy Now</a>
        </div>

        <div class="card">
            <h3>Nitro Boost</h3>
            <p class="price">₹220 / each</p>
            <a class="buy-btn" href="https://dsc.gg/firenox-territory">Buy Now</a>
        </div>

        <div class="card">
            <h3>Custom Services</h3>
            <p class="price">₹99+</p>
            <a class="buy-btn" href="https://dsc.gg/firenox-territory">Buy Now</a>
        </div>
    </div>

    <!-- DISCORD BUTTON -->
    <center>
        <a class="discord-join" href="https://dsc.gg/firenox-territory">Join Discord Server</a>
    </center>

    <!-- FOOTER -->
    <footer>
        Made by <span>CodersWeb</span> — All Rights Reserved © 2025
    </footer>

</body>
</html>
