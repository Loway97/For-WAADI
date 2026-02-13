<!DOCTYPE html>
<html>
<head>
<title>For Waad ❤️</title>
<style>
body {
  text-align: center;
  font-family: Arial;
  background-color: #ffe6f0;
  margin-top: 100px;
}
button {
  padding: 15px 25px;
  font-size: 20px;
  margin: 10px;
  cursor: pointer;
}
#yesBtn {
  background-color: #ff4da6;
  color: white;
}
#noBtn {
  position: absolute;
}
</style>
</head>
<body>

<h1>Will you be my Valentine, Waad? 💖</h1>

<button id="yesBtn" onclick="yesClicked()">Yes 💕</button>
<button id="noBtn" onmouseover="moveNo()">No 😅</button>

<script>
function yesClicked() {
  document.body.innerHTML = "<h1>I love you forever, Waad 💍❤️</h1>";
}

function moveNo() {
  let btn = document.getElementById("noBtn");
  btn.style.top = Math.random() * window.innerHeight + "px";
  btn.style.left = Math.random() * window.innerWidth + "px";
}
</script>

</body>
</html>
