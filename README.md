
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VOID CLIENT | Official Website</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  background: #08060d;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 7%;
  background: #100b19;
  border-bottom: 1px solid #7025a8;
  position: sticky;
  top: 0;
  z-index: 10;
}

.logo {
  color: #c45cff;
  font-size: 25px;
  font-weight: 900;
  letter-spacing: 2px;
  text-shadow: 0 0 15px #a020f0;
}

nav {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

nav a {
  color: #ddd;
  text-decoration: none;
  font-size: 13px;
}

nav a:hover {
  color: #ce7bff;
}

.hero {
  min-height: 78vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 50px 20px;
  background:
    radial-gradient(ellipse at center,
    #35104f 0%, #130b20 40%, #08060d 75%);
}

.hero h1 {
  font-size: clamp(45px, 10vw, 85px);
  color: #d18aff;
  text-shadow: 0 0 15px #a020f0,
               0 0 40px #7b20b5;
  letter-spacing: 5px;
}

.hero p {
  color: #c7b6d5;
  margin: 20px 0 30px;
  max-width: 500px;
  line-height: 1.7;
}

.btn {
  display: inline-block;
  background: #a020f0;
  color: white;
  padding: 13px 25px;
  border-radius: 7px;
  text-decoration: none;
  font-weight: bold;
  border: 1px solid #d18aff;
  box-shadow: 0 0 15px #7025a8;
  cursor: pointer;
}

.btn:hover {
  background: #7b20b5;
}

section {
  padding: 75px 8%;
  text-align: center;
}

section h2 {
  font-size: 32px;
  color: #d18aff;
  margin-bottom: 20px;
}

.description {
  color: #bbaac9;
  line-height: 1.8;
  max-width: 650px;
  margin: auto;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
  margin-top: 35px;
}

.card {
  background: #130d1c;
  border: 1px solid #64218d;
  border-radius: 12px;
  padding: 30px 20px;
  box-shadow: 0 0 15px #250d38;
}

.card h3 {
  color: #d18aff;
  margin-bottom: 15px;
}

.card p {
  color: #bbaac9;
  line-height: 1.6;
  margin-bottom: 20px;
}

.price {
  font-size: 30px;
  font-weight: bold;
  color: white;
  margin: 15px 0;
}

.account-box {
  max-width: 500px;
  margin: 30px auto 0;
  padding: 30px;
  border: 1px solid #64218d;
  background: #130d1c;
  border-radius: 12px;
}

.account-box p {
  color: #bbaac9;
  line-height: 1.7;
  margin-bottom: 20px;
}

footer {
  text-align: center;
  padding: 25px;
  background: #100b19;
  color: #9886a8;
  border-top: 1px solid #64218d;
  font-size: 13px;
}

@media(max-width: 600px) {
  header {
    flex-direction: column;
    gap: 15px;
  }

  nav {
    justify-content: center;
    gap: 13px;
  }

  nav a {
    font-size: 12px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">VOID CLIENT</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#downloads">Downloads</a>
    <a href="#about">About</a>
    <a href="#premium">Premium</a>
    <a href="#account">Account</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>VOID CLIENT</h1>
  <p>
    Enter a new world of Minecraft customisation.
    Discover community content, resource packs
    and useful modifications.
  </p>
  <a href="#downloads" class="btn">EXPLORE DOWNLOADS</a>
</div>

<section id="downloads">
  <h2>DOWNLOADS</h2>
  <p class="description">
    Explore our upcoming collection of Minecraft
    modifications and customisation content.
  </p>

  <div class="cards">
    <div class="card">
      <h3>Mods</h3>
      <p>Discover useful community-made Minecraft mods.</p>
      <button class="btn" onclick="comingSoon()">COMING SOON</button>
    </div>

    <div class="card">
      <h3>Resource Packs</h3>
      <p>Find new textures and visual styles for your game.</p>
      <button class="btn" onclick="comingSoon()">COMING SOON</button>
    </div>

    <div class="card">
      <h3>Customisation</h3>
      <p>Explore new ways to customise your Minecraft experience.</p>
      <button class="btn" onclick="comingSoon()">COMING SOON</button>
    </div>
  </div>
</section>

<section id="about">
  <h2>ABOUT VOID CLIENT</h2>
  <p class="description">
    VOID CLIENT is a Minecraft customisation project
    built around creativity, community and discovery.
    Our goal is to make finding useful game content
    simple and accessible.
  </p>
</section>

<section id="premium">
  <h2>PREMIUM MEMBERSHIP</h2>
  <p class="description">
    A premium area for future exclusive features
    and community benefits.
  </p>

  <div class="cards">
    <div class="card">
      <h3>VOID PREMIUM</h3>
      <div class="price">Coming Soon</div>
      <p>Premium features are still being developed.</p>
      <button class="btn" onclick="comingSoon()">COMING SOON</button>
    </div>
  </div>
</section>

<section id="account">
  <h2>YOUR ACCOUNT</h2>

  <div class="account-box">
    <h3>JOIN VOID CLIENT</h3>
    <p>
      Account registration and login are not connected yet.
      We're preparing a secure account system.
    </p>
    <button class="btn" onclick="comingSoon()">REGISTER</button>
    <button class="btn" onclick="comingSoon()">LOGIN</button>
  </div>
</section>

<footer>
  <p>© 2026 VOID CLIENT. All rights reserved.</p>
  <p>Independent Minecraft community project.
  Not affiliated with Mojang or Microsoft.</p>
</footer>

<script>
function comingSoon() {
  alert("This feature is coming soon to VOID CLIENT!");
}
</script>

</body>
</html>
