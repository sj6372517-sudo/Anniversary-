<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Marriage Anniversary</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;}

body{
font-family:Arial,sans-serif;
background:linear-gradient(135deg,#ff0844,#ffb199);
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
}

.card{
width:90%;
max-width:420px;
background:white;
border-radius:20px;
overflow:hidden;
box-shadow:0 0 25px rgba(0,0,0,.4);
animation:zoom 2s infinite alternate;
text-align:center;
}

img{
width:100%;
display:block;
}

h1{
color:#ff0055;
padding:15px 10px 5px;
font-size:30px;
}

h2{
color:#d1005d;
font-size:25px;
margin-bottom:10px;
}

p{
padding:0 20px 20px;
font-size:18px;
line-height:1.7;
color:#444;
}

.footer{
background:#ff0055;
color:white;
padding:12px;
font-size:18px;
}

@keyframes zoom{
from{transform:scale(1);}
to{transform:scale(1.03);}
}

.heart{
position:absolute;
font-size:25px;
animation:float 6s linear infinite;
}

@keyframes float{
0%{transform:translateY(100vh);opacity:0;}
100%{transform:translateY(-120px);opacity:1;}
}
</style>
</head>

<body>

<div class="card">

<img src="IMG_2793~2-min.jpg">

<h1>💖 Happy Marriage Anniversary 💖</h1>

<h2>Dear Bhai ❤️ Dear Bhabhi</h2>

<p>
May your love grow stronger with every passing year. ❤️<br><br>

Wishing you both endless happiness, joy, health and togetherness.

🌹 Happy Anniversary! 🌹
</p>

<div class="footer">
With ❤️ Love — Saurabh
</div>

</div>

<script>
function heart(){
let h=document.createElement("div");
h.className="heart";
h.innerHTML="❤️";
h.style.left=Math.random()*100+"vw";
h.style.fontSize=(20+Math.random()*25)+"px";
h.style.animationDuration=(3+Math.random()*4)+"s";
document.body.appendChild(h);
setTimeout(()=>h.remove(),7000);
}
setInterval(heart,300);
</script>

</body>
</html>
