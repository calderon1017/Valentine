#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Ana 💖 Be My Valentine</title>  
  
  <style>  
    body {  
      margin: 0;  
      height: 100vh;  
      background: linear-gradient(135deg, #ff69b4, #ffb6c1);  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      font-family: 'Arial', sans-serif;  
      overflow: hidden;  
    }  
  
    .card {  
      background: rgba(255, 255, 255, 0.25);  
      backdrop-filter: blur(12px);  
      padding: 40px;  
      border-radius: 25px;  
      box-shadow: 0 15px 40px rgba(0,0,0,0.25);  
      max-width: 420px;  
      text-align: center;  
      color: white;  
      z-index: 2;  
    }  
  
    h1 {  
      font-size: 2.5rem;  
      margin-bottom: 10px;  
    }  
  
    p {  
      font-size: 1.2rem;  
      margin-bottom: 20px;  
    }  
  
    img {  
      width: 100%;  
      border-radius: 20px;  
      margin-bottom: 20px;  
    }  
  
    button {  
      padding: 12px 25px;  
      font-size: 1.1rem;  
      border: none;  
      border-radius: 30px;  
      cursor: pointer;  
      margin: 10px;  
      transition: transform 0.2s;  
      position: relative;  
    }  
  
    .yes {  
      background: #ff1493;  
      color: white;  
    }  
  
    .no {  
      background: white;  
      color: #ff1493;  
      position: absolute;  
    }  
  
    button:hover {  
      transform: scale(1.1);  
    }  
  
    #response {  
      margin-top: 25px;  
      font-size: 1.4rem;  
      animation: pop 0.5s ease-in-out;  
    }  
  
    @keyframes pop {  
      0% { transform: scale(0); }  
      100% { transform: scale(1); }  
    }  
  
    .heart {  
      position: absolute;  
      color: #ff1493;  
      font-size: 20px;  
      animation: floatUp 6s linear infinite;  
      opacity: 0.8;  
    }  
  
    @keyframes floatUp {  
      0% {  
        transform: translateY(100vh) scale(1);  
        opacity: 1;  
      }  
      100% {  
        transform: translateY(-10vh) scale(1.5);  
        opacity: 0;  
      }  
    }  
  </style>  
</head>  
<body>  
  
  <!-- Background Music -->  
  <audio autoplay loop>  
    <source src="hey-there-delilah.mp3" type="audio/mpeg">  
  </audio>  
  
  <div class="card">  
    <h1>Ana 💕</h1>  
  
    <!-- Your photo -->  
    <img src="photo.jpg" alt="Us 💖">  
  
    <p>  
      From the little moments to the big ones,<br>  
      everything feels better with you.  
    </p>  
  
    <h2>Will you be my Valentine? 💘</h2>  
  
    <button class="yes" onclick="yesClick()">Yes 💖</button>  
    <button class="no" id="noBtn">No 🙃</button>  
  
    <div id="response"></div>  
  </div>  
  
  <script>  
    function yesClick() {  
      document.getElementById("response").innerHTML =  
        "YAYYYY 🥰💞 I love you Ana. I can’t wait to spend Valentine’s Day with you 😛";  
    }  
  
    const noBtn = document.getElementById("noBtn");  
  
    noBtn.addEventListener("mouseover", () => {  
      const x = Math.random() * 260 - 130;  
      const y = Math.random() * 220 - 110;  
      noBtn.style.transform = `translate(${x}px, ${y}px)`;  
    });  
  
    function createHeart() {  
      const heart = document.createElement("div");  
      heart.className = "heart";  
      heart.innerHTML = "💗";  
      heart.style.left = Math.random() * 100 + "vw";  
      heart.style.fontSize = Math.random() * 20 + 15 + "px";  
      document.body.appendChild(heart);  
  
      setTimeout(() => {  
        heart.remove();  
      }, 6000);  
    }  
  
    setInterval(createHeart, 300);  
  </script>  
  
</body>  
</html>  
