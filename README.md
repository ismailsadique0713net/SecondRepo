<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Proxy - Home</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #101323;
  color: white;
}
header {
  padding: 25px;
  text-align: center;
  background: #191f38;
  border-bottom: 2px solid #6575ff;
}
header h1 { font-size: 36px; margin: 5px; }
header p { color: #b9c2df; }
main {
  max-width: 900px;
  margin: 45px auto;
  padding: 20px;
}
h2 { color: #aab5ff; }
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 20px;
}
.card {
  background: #202944;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  border: 1px solid #39466b;
}
.card h3 { font-size: 23px; }
.card p { color: #c4cce0; }
a.button {
  display: inline-block;
  background: #6575ff;
  color: white;
  padding: 12px 20px;
  border-radius: 8px;
  text-decoration: none;
  margin-top: 12px;
  font-weight: bold;
}
a.button:hover { background: #8290ff; }
footer {
  text-align: center;
  padding: 30px;
  color: #929bb5;
}
</style>
</head>
<body>
<header>
  <h1>PROXY</h1>
  <p>Your gaming and entertainment homepage</p>
</header>
<main>
  <h2>Welcome!</h2>
  <p>Choose what you want to explore.</p>
  <div class="cards">
    <div class="card">
      <h3>▶ YouTube</h3>
      <p>Watch videos and explore YouTube.</p>
      <a class="button" href="https://www.youtube.com/" target="_blank">Open YouTube</a>
    </div>
    <div class="card">
      <h3>🎮 Browser Games</h3>
      <p>Explore games you can play in your browser.</p>
      <a class="button" href="https://www.crazygames.com/" target="_blank">Play Games</a>
    </div>
    <div class="card">
      <h3>⛏ Minecraft</h3>
      <p>Explore Minecraft and its official features.</p>
      <a class="button" href="https://www.minecraft.net/" target="_blank">Explore Minecraft</a>
    </div>
  </div>
</main>
<footer>Proxy Homepage | Made with GitHub</footer>
</body>
</html>
