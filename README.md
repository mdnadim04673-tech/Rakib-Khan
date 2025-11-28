<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Diamond Packages — My Site</title>
  <style>
    :root{
      --bg: #000;
      --card-bg: #0b0b0b;
      --accent: #ffd400;
      --text: #fff;
      --muted: #ccc;
      --radius: 16px;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: 'Segoe UI', Roboto, Arial, sans-serif;
      background: radial-gradient(circle at 10% 10%, rgba(255,212,0,0.06), transparent 10%), #050505;
      color:var(--text);
      -webkit-font-smoothing:antialiased;
    }
    .container{
      max-width:1100px;
      margin:30px auto;
      padding:20px;
    }
    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      margin-bottom:18px;
    }
    .brand{
      display:flex;align-items:center;gap:12px;
    }
    .logo{
      width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,#ffc107,#ffea00);display:flex;align-items:center;justify-content:center;color:#000;font-weight:700
    }
    h1{margin:0;font-size:20px}
    p.lead{margin:0;color:var(--muted)}

    /* grid */
    .grid{
      display:grid;
      grid-template-columns:repeat(auto-fill,minmax(220px,1fr));
      gap:18px;
    }
    .card{
      background:var(--card-bg);
      border-radius:var(--radius);
      padding:16px;
      text-align:center;
      position:relative;
      box-shadow: 0 6px 18px rgba(255,200,0,0.12), inset 0 0 0 2px rgba(255,215,0,0.06);
      border:1px solid rgba(255,200,0,0.08);
      overflow:hidden;
    }
    .glow{
      position:absolute;inset:-3px;border-radius:inherit;padding:3px;
      background:linear-gradient(180deg, rgba(255,215,0,0.18), rgba(255,140,0,0.06));
      filter:blur(12px);opacity:0.9;z-index:0;
    }
    .card > *{position:relative;z-index:1}
    .thumb{height:86px;display:flex;align-items:center;justify-content:center;margin-bottom:10px}
    .thumb img{max-width:100%;max-height:76px;border-radius:8px}
    .title{font-weight:700;font-size:20px;margin-bottom:8px}
    .price{font-size:18px;background:rgba(255,255,255,0.03);padding:8px 10px;border-radius:8px;display:inline-block;margin-bottom:12px}
    .buy{
      display:inline-block;padding:12px 20px;border-radius:12px;background:var(--accent);color:#000;font-weight:700;text-decoration:none;margin-top:6px
    }
    .links{
      display:flex;gap:10px;flex-wrap:wrap;justify-content:flex-end;align-items:center
    }
    .small{font-size:13px;color:var(--muted)}

    .bottom-bar{position:fixed;left:16px;right:16px;bottom:16px;display:flex;justify-content:space-between;gap:12px;align-items:center}
    .pill{background:linear-gradient(90deg,#00c853,#00e676);padding:10px 14px;border-radius:999px;color:#002b1a;font-weight:700}

    .admin{margin-top:14px;background:#111;padding:12px;border-radius:10px;color:var(--muted);font-size:13px}
    code{background:#000;border:1px solid rgba(255,255,255,0.04);padding:3px 6px;border-radius:6px;color:var(--muted)}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">DM</div>
        <div>
          <h1>Diamond Packages</h1>
          <p class="lead">তোমার ইউটিউব ও গ্রুপ লিংকসহ প্যাকেজগুলো</p>
        </div>
      </div>
      <div class="links">
        <a id="youtubeBtn" class="buy" href="https://www.youtube.com/" target="_blank">YouTube</a>
        <a id="groupBtn" class="buy" href="https://www.facebook.com/groups/" target="_blank">Group</a>
      </div>
    </header>

    <main>
      <div class="grid" id="packagesGrid"></div>

      <div class="admin">
        <strong>Admin:</strong> দাম ও লিংক পরিবর্তন করতে পেজের নিচে থাকা <code>config</code> অংশে নতুন মান বসান।
      </div>
    </main>
  </div>

  <div class="bottom-bar">
    <div class="small">© তোমার সাইট • Designed by ChatGPT</div>
    <div class="pill">Live</div>
  </div>

  <script>
    const config = {
      youtube: 'https://www.youtube.com/',
      group: 'https://www.facebook.com/groups/',

      seller: 'Rk Rakib Khan',
      payment: {
        bkash1: '01755152498',
        bkash2: '01303920931',
        nagad: '01303920931'
      },

      packages: [
        { id: 1, name: '10 Diamonds', diamonds: 10, price: 30 },
        { id: 2, name: '20 Diamonds', diamonds: 20, price: 60 },
        { id: 3, name: '30 Diamonds', diamonds: 30, price: 90 },
        { id: 4, name: '40 Diamonds', diamonds: 40, price: 120 },
        { id: 5, name: '50 Diamonds', diamonds: 50, price: 150 },
        { id: 6, name: '60 Diamonds', diamonds: 60, price: 180 }
      ]
    };

    const grid = document.getElementById('packagesGrid');
    const youtubeBtn = document.getElementById('youtubeBtn');
    const groupBtn = document.getElementById('groupBtn');

    youtubeBtn.href = config.youtube;
    groupBtn.href = config.group;

    function renderPackages(){
      grid.innerHTML = ''; 
      config.packages.forEach(pkg => {
        const card = document.createElement('div');
        card.className = 'card';

        card.innerHTML = `
          <div class="glow"></div>
          <div class="thumb"><img src="https://i.ibb.co/0F8vY1s/sample-imo.png" alt="thumb"></div>
          <div class="title">${pkg.name}</div>
          <div class="price">৳ ${pkg.price}</div>
          <a class="buy" href="#" onclick="buyPackage(${pkg.id})">Buy</a>
        `;

        grid.appendChild(card);
      });
    }

    function buyPackage(id){
      const p = config.packages.find(x=>x.id===id);
      if(!p) return alert('Package not found');

      alert(`Seller: ${config.seller}
Payment Method:
Bkash 1: ${config.payment.bkash1}
Bkash 2: ${config.payment.bkash2}
Nagad: ${config.payment.nagad}

Package: ${p.name}
Price: ৳ ${p.price}

Send Money ➜ তারপর TXN ID পাঠাও।`);
    }

    renderPackages();
  </script>
</body>
</html>
