# SUPRISE-VAISHUU-BBY-
HAPPY BDY MY GURL 😽
<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Vaishuuuuuu 🥹🫵🏻</title>
<style>
body {margin:0; padding:0; font-family:'Poppins', sans-serif; background: linear-gradient(135deg, #ff9a9e, #fad0c4); text-align:center; color:#fff; overflow-x:hidden;}
h1{font-size:3rem;margin-bottom:10px;}
p{font-size:1.3rem; max-width:700px; margin:10px auto;}
.heart{font-size:4rem; animation:pulse 1.2s infinite;}
@keyframes pulse{0%{transform:scale(1);}50%{transform:scale(1.2);}100%{transform:scale(1);}}
.photo-box{margin-top:30px;}
img{width:260px;height:260px;object-fit:cover;border-radius:20px;box-shadow:0 4px 20px rgba(0,0,0,0.3);}
.footer{margin-top:40px;font-size:1rem;opacity:0.8;}
#giftBox{margin-top:40px; cursor:pointer; transition:0.4s;}
#surpriseMsg{display:none;margin-top:30px;font-size:1.6rem;font-weight:600;color:#fff; line-height:1.6;}
@keyframes fall{0%{transform:translateY(-50px) translateX(0);opacity:1;}100%{transform:translateY(700px) translateX(20px);opacity:0;}}
.star,.sparkle{position:fixed;top:-50px;font-size:20px;animation:fall linear infinite; z-index:9999;}
</style>
</head>
<body>
<div class="container">
<div class="heart">❤️</div>
<h1>Happy Birthday, Vaishuuuuuu! 🥹🫵🏻</h1>
<p>Every moment with you feels like a beautiful chapter in the story of my life. You are the softness in my days, the calm in my storms, and the warmth in every heartbeat.</p>
<div class="photo-box"><img src="https://via.placeholder.com/260" alt="Your Photo Here"></div>
<div id="giftBox"><img src="https://cdn-icons-png.flaticon.com/512/3523/3523063.png" width="180"><p style="color:#fff;font-size:1.2rem;">Tap to Open Your Surprise 🎁</p></div>
<div id="surpriseMsg">🩷 Vaishuuuuuu, you are my most precious gift from the universe 🩷</div>
<div class="footer">Made with ❤️ just for you</div>
</div>
<script>
function createFallingElements(){const shapes=['✨','⭐','💫','🌟']; const el=document.createElement('div'); el.className=Math.random()>0.5?'star':'sparkle'; el.innerHTML=shapes[Math.floor(Math.random()*shapes.length)]; el.style.left=Math.random()*window.innerWidth+'px'; el.style.animationDuration=(2+Math.random()*3)+'s'; document.body.appendChild(el); setTimeout(()=>{el.remove();},5000);}
setInterval(createFallingElements,250);
const gift=document.getElementById('giftBox'); const msg=document.getElementById('surpriseMsg');
gift.onclick=function(){gift.style.transform='scale(0) rotate(20deg)'; setTimeout(()=>{gift.style.display='none'; msg.style.display='block';},400);}
</script>
</body>
</html>
