# I-am-Really-Sorry-
<!DOCTYPE html>
<html>
<head>
<title>I'm Sorry Jenika ❤️</title>

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:#800000; /* Maroon background */
    font-family:Arial;
    text-align:center;
    overflow:hidden;
}

.box{
    background:white;
    padding:40px;
    border-radius:20px;
    width:350px;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
}

h1{
    color:#ff4d6d;
}

p{
    color:#fff; /* Make text white for maroon background */
    font-size:16px;
}

button{
    padding:12px 25px;
    border:none;
    border-radius:25px;
    background:#ff4d6d;
    color:white;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    background:#ff2e57;
}

.heart{
    position:absolute;
    color:red;
    font-size:20px;
    animation:fall 6s linear infinite;
}

@keyframes fall{
    0%{transform:translateY(-100px);}
    100%{transform:translateY(100vh);}
}
</style>

</head>

<body>

<div class="box">
<h1>I'm Sorry Jenika ❤️</h1>

<p>
Jenika, I know I hurt you.  
I said things when I was angry that I should never have said.  
Deleting our chats was also wrong, and I regret it deeply.  

You mean a lot to me and I hate that I caused you pain.  
I truly want to be better and treat you the way you deserve.  

Please forgive me. 💔
</p>

<button onclick="forgive()">Forgive Me?</button>
</div>

<script>
function forgive(){
alert("Thank you for reading this Jenika ❤️ I truly mean it.");
}

for(let i=0;i<20;i++){
let heart=document.createElement("div");
heart.className="heart";
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.animationDuration=(3+Math.random()*5)+"s";
document.body.appendChild(heart);
}
</script>

</body>
</html>
