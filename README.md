# Ceren_OK
too many OKs

<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Ceren_Ok</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  overflow-x: hidden;
}

h1 {
  text-align: center;
  margin-top: 35px;
  font-size: 32px;
}

#wall {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
  padding: 20px;
}

.ok {
  background: white;
  border: 1px solid #ccc;
  border-radius: 9px;
  padding: 13px 22px;
  font-size: 18px;
  font-weight: bold;
  color: #222;
  box-shadow: 0 2px 5px #0002;
}

#close {
  position: fixed;
  top: 12px;
  right: 12px;
  z-index: 5;
  border: none;
  border-radius: 50%;
  width: 43px;
  height: 43px;
  background: #222;
  color: white;
  font-size: 24px;
  cursor: pointer;
}

#overlay {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 10;
  background: rgba(0,0,0,.65);
  padding: 15px;
  align-items: center;
  justify-content: center;
}

#popup {
  background: white;
  border-radius: 18px;
  width: 100%;
  max-width: 420px;
  max-height: 85vh;
  overflow-y: auto;
  padding: 22px;
  text-align: center;
  box-shadow: 0 10px 40px #0005;
}

#popup h2 {
  margin-top: 0;
}

#popupContent {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
  margin: 20px 0;
}

.popupOK {
  padding: 12px 18px;
  border: 0;
  border-radius: 8px;
  background: #eee;
  font-weight: bold;
  font-size: 16px;
}

#more {
  border: none;
  background: #222;
  color: white;
  padding: 14px 25px;
  border-radius: 9px;
  font-size: 16px;
  cursor: pointer;
}
</style>
</head>

<body>

<button id="close" aria-label="Fenster öffnen">×</button>

<h1>Willkommen bei Ceren_Ok</h1>
<p style="text-align:center">
  Hier gibt es eigentlich nicht viel zu sehen.
</p>

<div id="wall"></div>

<div id="overlay">
  <div id="popup">
    <h2>OK?</h2>
    <p>Du wolltest doch etwas schließen?</p>
    <div id="popupContent"></div>
    <button id="more">Noch mehr OK</button>
    <p id="counter"></p>
    <button id="done" style="border:0;background:none;color:#777;padding:12px;cursor:pointer">
      Fenster schließen
    </button>
  </div>
</div>

<script>
const wall = document.getElementById("wall");
const overlay = document.getElementById("overlay");
const popupContent = document.getElementById("popupContent");
const counter = document.getElementById("counter");

let count = 0;

function addOK(container, amount, popup = false) {
  for (let i = 0; i < amount; i++) {
    const btn = document.createElement("button");
    btn.textContent = "OK";
    btn.className = popup ? "popupOK" : "ok";

    if (popup) {
      btn.onclick = () => {
        count++;
        counter.textContent = "Du hast " + count + " OKs angeklickt.";
        addOK(popupContent, 3, true);
      };
    } else {
      btn.onclick = () => openPopup();
    }

    container.appendChild(btn);
  }
}

function openPopup() {
  overlay.style.display = "flex";
  count++;
  counter.textContent = "OK Nummer " + count;
  addOK(popupContent, 12, true);
}

document.getElementById("close").onclick = openPopup;

document.getElementById("more").onclick = () => {
  addOK(popupContent, 15, true);
  count++;
  counter.textContent = "Es werden immer mehr OKs. Gesamt: " + count;
};

document.getElementById("done").onclick = () => {
  overlay.style.display = "none";
  popupContent.innerHTML = "";
  addOK(wall, 30);
};

// Startseite: viele OKs
addOK(wall, 90);
</script>

</body>
</html>
