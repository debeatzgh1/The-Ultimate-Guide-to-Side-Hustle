<!-- Floating Button -->
<style>
  #quizLauncher {
    position: fixed;
    right: 50px;
    bottom: 50%;
    transform: translateY(50%);
    background: #2563eb;
    color: #fff;
    border-radius: 50%;
    width: 55px;
    height: 55px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 15px;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0,0,0,0.25);
    z-index: 9999;
    transition: 0.3s ease;
  }
  #quizLauncher:hover {
    background: #1d4ed8;
    transform: translateY(50%) scale(1.05);
  }

  /* MODAL */
  .iframeModal-bg {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(0,0,0,0.6);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 99999;
    animation: fadeIn 0.3s ease;
  }

  @keyframes fadeIn {
    from {opacity: 0;} to {opacity: 1;}
  }

  .iframeModal-box {
    background: #fff;
    width: 90%;
    height: 90%;
    border-radius: 14px;
    overflow: hidden;
    position: relative;
    box-shadow: 0 8px 25px rgba(0,0,0,0.3);
    animation: pop 0.3s ease;
  }

  @keyframes pop {
    from {transform: scale(0.85);} 
    to {transform: scale(1);}
  }

  .iframeModal-box iframe {
    width: 100%;
    height: 100%;
    border: none;
  }

  .closeModal {
    position: absolute;
    top: 10px;
    right: 10px;
    background: #ef4444;
    color: #fff;
    border: none;
    padding: 6px 12px;
    border-radius: 6px;
    cursor: pointer;
    z-index: 9999;
    font-size: 14px;
  }
</style>

<div id="quizLauncher">Kit</div>

<!-- Modal HTML -->
<div class="iframeModal-bg" id="quizModal">
  <div class="iframeModal-box">
    <button class="closeModal" onclick="closeQuizModal()">Close</button>
    <iframe src="https://debeatzgh1.github.io/Side-hustle-starter-kit-/"></iframe>
  </div>
</div>

<!-- Script -->
<script>
  const launcher = document.getElementById("quizLauncher");
  const modal = document.getElementById("quizModal");

  launcher.onclick = () => {
    modal.style.display = "flex";
  };

  function closeQuizModal() {
    modal.style.display = "none";
  }
</script>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Side Hustle Mastery Hub</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f8fafc;
      color: #111827;
    }
    header {
      text-align: center;
      padding: 2rem 1rem;
      background: linear-gradient(135deg, #2563eb, #22c55e);
      color: white;
    }
    header h1 {
      font-size: 2rem;
      margin-bottom: 0.5rem;
    }
    header p {
      font-size: 1rem;
      opacity: 0.9;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
      padding: 2rem;
      max-width: 1200px;
      margin: auto;
    }
    .card {
      background: white;
      border-radius: 1rem;
      overflow: hidden;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      transition: transform 0.2s;
    }
    .card:hover { transform: translateY(-5px); }
    .card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }
    .card-content {
      padding: 1rem;
    }
    .card-content h3 {
      margin: 0.5rem 0;
      font-size: 1.2rem;
    }
    .card-content p {
      font-size: 0.95rem;
      color: #4b5563;
      margin-bottom: 1rem;
    }
    .btn {
      display: inline-block;
      padding: 0.6rem 1.2rem;
      background: #2563eb;
      color: white;
      text-decoration: none;
      border-radius: 0.5rem;
      font-size: 0.9rem;
      transition: background 0.2s;
    }
    .btn:hover { background: #1d4ed8; }

    /* iframe viewer */
    #viewer {
      display: none;
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0,0,0,0.7);
      z-index: 1000;
    }
    #viewer iframe {
      width: 90%;
      height: 80%;
      margin: 5% auto;
      display: block;
      border: none;
      border-radius: 1rem;
      background: white;
    }
    #close-btn {
      position: absolute;
      top: 20px;
      right: 30px;
      background: #ef4444;
      color: white;
      padding: 0.6rem 1rem;
      border-radius: 0.5rem;
      cursor: pointer;
      font-weight: bold;
    }

    /* Floating Button */
    #fab {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #22c55e;
      color: white;
      font-size: 1.5rem;
      border: none;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      cursor: pointer;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
      z-index: 1001;
    }
  </style>
</head>
<body>
  <header>
    <h1>💼 Side Hustle Mastery Hub</h1>
    <p>Discover proven strategies, tools, and ideas to start your side hustle journey 🚀</p>
  </header>

  <div class="container">
    <!-- About Side Hustle -->
    <div class="card">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/graphic-of-a-dollar-sign-surrounded-by-arrows-representing-the-flow-of-money-business-investment-and-cash-flow-management-free-vector5266954029753921767.jpg" alt="About">
      <div class="card-content">
        <h3>About Side Hustles</h3>
        <p>Learn what side hustles are, why they matter, and how they can transform your financial journey.</p>
        <a href="#" class="btn" onclick="openViewer()">Read More</a>
      </div>
    </div>

    <!-- Five Proven Hustles -->
    <div class="card">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/colourbox601334131914364379634907011.jpg" alt="Five Hustles">
      <div class="card-content">
        <h3>Five Proven AI Side Hustles</h3>
        <p>Explore 5 AI-powered side hustles you can start today with low investment and high earning potential.</p>
        <a href="#" class="btn" onclick="openViewer()">Discover Ideas</a>
      </div>
    </div>

    <!-- Side Hustle Tools -->
    <div class="card">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/money-dollar-with-arrow-icon-in-flat-style-exchange-rate-money-illustration-with-long-shadow-financial-strategy-business-concept-vector7383134852786119321.jpg" alt="Tools">
      <div class="card-content">
        <h3>Side Hustle Tools</h3>
        <p>Find the essential tools and platforms you need to set up and grow your online business.</p>
        <a href="#" class="btn" onclick="openViewer()">Explore Tools</a>
      </div>
    </div>

    <!-- Ideas & Privacy -->
    <div class="card">
      <img src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/minimalistbusinessiconthemealaptopwithdollarsignsorgrowtharrows4197483127374475983.jpg" alt="Ideas">
      <div class="card-content">
        <h3>Side Hustle Ideas & Data Privacy</h3>
        <p>Browse creative side hustle opportunities while learning how to protect your data and online presence.</p>
        <a href="#" class="btn" onclick="openViewer()">Get Ideas</a>
      </div>
    </div>
  </div>

  <!-- Floating Button -->
  <button id="fab" onclick="openViewer()">➕</button>

  <!-- Iframe Viewer -->
  <div id="viewer">
    <span id="close-btn" onclick="closeViewer()">✖ Close</span>
    <iframe src=""></iframe>
  </div>

  <script>
    const viewer = document.getElementById('viewer');
    const iframe = viewer.querySelector('iframe');
    const targetURL = "https://debeatzgh1.github.io/The-Ultimate-Guide-to-Side-Hustle/";

    function openViewer() {
      iframe.src = targetURL;
      viewer.style.display = 'block';
    }
    function closeViewer() {
      iframe.src = "";
      viewer.style.display = 'none';
    }
  </script>
</body>
</html>




<style>
/* 1. RESET & VARIABLES */
:root {
  --dd-bg: #1a1c1e; /* Deep Dark */
  --dd-text: #f0f6fc;
  --dd-accent: #1877F2; /* Facebook Blue */
  --dd-border: rgba(240, 246, 252, 0.1);
  --dd-font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

/* 2. MAIN CONTAINER (SLIM-FIT & FLOATING) */
.dd-banner-container {
  position: fixed;
  top: 10px; /* Slight offset for modern float */
  left: 50%;
  transform: translateX(-50%);
  width: 92%;
  max-width: 900px;
  height: 40px; /* Slim height */
  background-color: var(--dd-bg);
  background-image: radial-gradient(at 10% 10%, rgba(24, 119, 242, 0.15) 0px, transparent 50%),
                    radial-gradient(at 90% 90%, rgba(240, 246, 252, 0.05) 0px, transparent 50%);
  border: 1px solid var(--dd-border);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 10px 0 15px;
  z-index: 999999; /* Ensure topmost */
  box-shadow: 0 10px 25px rgba(0,0,0,0.4);
  overflow: hidden;
  transition: all 0.3s ease;
  font-family: var(--dd-font);
}

.dd-banner-container:hover {
  border-color: var(--dd-accent);
  box-shadow: 0 10px 30px rgba(24, 119, 242, 0.2);
  transform: translateX(-50%) translateY(-2px);
}

/* 3. LEFT SECTION (BRAND & SLIDER) */
.dd-left {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  overflow: hidden;
}

.dd-brand {
  color: var(--dd-accent);
  font-size: 16px;
  display: flex;
  align-items: center;
}

/* AUTO-SLIDE TEXT LOGIC */
.dd-slider-box {
  flex: 1;
  height: 20px;
  overflow: hidden;
  position: relative;
}

.dd-slider-content {
  display: flex;
  flex-direction: column;
  animation: ddTextSlide 12s cubic-bezier(0.645, 0.045, 0.355, 1) infinite;
}

.dd-slider-content span {
  height: 20px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--dd-text);
  display: flex;
  align-items: center;
  white-space: nowrap;
}

.dd-highlight { color: var(--dd-accent); font-weight: 800; }

@keyframes ddTextSlide {
  0%, 20% { transform: translateY(0); }             /* Intro */
  25%, 45% { transform: translateY(-20px); }        /* Recommend 1 */
  50%, 70% { transform: translateY(-40px); }        /* Recommend 2 */
  75%, 95% { transform: translateY(-60px); }        /* Action */
  100% { transform: translateY(0); }                /* Reset loop */
}

/* 4. RIGHT SECTION (ACTION BUTTON) */
.dd-right {
  display: flex;
  align-items: center;
}

.dd-join-btn {
  background-color: var(--dd-accent);
  color: #ffffff;
  border: none;
  padding: 5px 12px;
  border-radius: 6px;
  font-size: 10px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  gap: 6px;
  text-decoration: none;
}

.dd-join-btn:hover {
  background-color: #ffffff;
  color: #1877F2;
  transform: scale(1.05);
}

/* 5. MOBILE OPTIMIZATION */
@media (max-width: 600px) {
  .dd-banner-container { width: 96%; top: 5px; height: 36px; padding: 0 8px; }
  .dd-brand { font-size: 14px; }
  .dd-slider-content span { font-size: 9px; }
  .dd-join-btn { padding: 4px 8px; font-size: 9px; }
  .dd-btn-text { display: none; } /* Show only icon on mobile */
  .dd-join-btn i { font-size: 12px; margin: 0; }
}
</style>

<div class='dd-banner-container'>
  <div class='dd-left'>
    <div class='dd-brand'>
      <i class='fab fa-facebook-square'></i>
    </div>
    <div class='dd-slider-box'>
      <div class='dd-slider-content'>
        <span>Official Community: <strong class='dd-highlight'>&quot;Digital Dynamo&quot;</strong></span>
        <span>Recommended: Amplify our tech insights in the group.</span>
        <span>Deepen the discussion: Join the <strong class='dd-highlight'>Dynamo</strong> network.</span>
        <span>Action Required: Tap &#39; Join discuss &#39; to deepen Research.</span>
      </div>
    </div>
  </div>
  <div class='dd-right'>
    <a class='dd-join-btn' href='https://github.com/debeatzgh1/Debeatzgh-Collaborators-Hub/discussions/15' target='_blank'>
      <i class='fas fa-users'></i> <span class='dd-btn-text'>Contact support</span>
    </a>
  </div>
</div>

<script src='https://kit.fontawesome.com/0f6c123a31.js' crossorigin='anonymous'></script>
