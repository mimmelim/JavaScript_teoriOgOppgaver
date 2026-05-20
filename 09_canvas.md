// denne er KI-generert. sjekk gjennom, ta bort mye og stram opp innholdet!

# JavaScript Canvas – En enkel introduksjon

## Hva er Canvas?

`<canvas>` er et område i en nettside der vi kan tegne med JavaScript.

Tenk på det som et digitalt tegneark:

* Du kan tegne figurer
* Lage spill
* Lage animasjoner
* Tegne bilder
* Flytte objekter rundt

Canvas brukes ofte til:

* Spill
* Interaktive nettsider
* Animasjoner
* Simuleringer
* Tegneprogrammer

---

# Hvordan fungerer Canvas?

Først lager vi et canvas-element i HTML.

```html
<canvas id="myCanvas" width="500" height="300"></canvas>
```

Dette lager et tegneområde som er:

* 500 piksler bredt
* 300 piksler høyt

Deretter bruker vi JavaScript for å tegne.

```html
<script>
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
</script>
```

## Hva betyr dette?

| Kode               | Forklaring                      |
| ------------------ | ------------------------------- |
| `getElementById()` | Finner canvas-elementet         |
| `getContext("2d")` | Starter et 2D-tegneområde       |
| `ctx`              | Et kort navn for tegneverktøyet |

---

# Tegne en firkant

```html
<script>
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.fillStyle = "blue";
ctx.fillRect(50, 50, 100, 100);
</script>
```

## Hva skjer her?

| Kode                            | Forklaring             |
| ------------------------------- | ---------------------- |
| `fillStyle`                     | Velger farge           |
| `fillRect(x, y, bredde, høyde)` | Tegner en fylt firkant |

Denne firkanten:

* Starter på x = 50
* Starter på y = 50
* Er 100 piksler bred
* Er 100 piksler høy

---

# Tegne en sirkel

```html
<script>
ctx.beginPath();
ctx.arc(250, 150, 50, 0, Math.PI * 2);
ctx.fillStyle = "red";
ctx.fill();
</script>
```

## Forklaring

| Kode          | Forklaring               |
| ------------- | ------------------------ |
| `beginPath()` | Starter en ny figur      |
| `arc()`       | Lager en sirkel          |
| `fill()`      | Fyller figuren med farge |

---

# Tegne en linje

```html
<script>
ctx.beginPath();
ctx.moveTo(0, 0);
ctx.lineTo(300, 200);
ctx.stroke();
</script>
```

## Forklaring

| Kode       | Forklaring         |
| ---------- | ------------------ |
| `moveTo()` | Flytter "blyanten" |
| `lineTo()` | Tegner en linje    |
| `stroke()` | Viser linjen       |

---

# Vanlige figurer du kan lage

## Firkant

```javascript
ctx.fillRect(20, 20, 100, 100);
```

## Sirkel

```javascript
ctx.arc(100, 100, 50, 0, Math.PI * 2);
```

## Linje

```javascript
ctx.moveTo(0, 0);
ctx.lineTo(100, 100);
```

## Tekst

```javascript
ctx.font = "30px Arial";
ctx.fillText("Hei!", 50, 50);
```

## Bilde

```javascript
const img = new Image();
img.src = "cat.png";

img.onload = function() {
    ctx.drawImage(img, 0, 0);
};
```

---

# Hvordan lage animasjon

Animasjon betyr at vi tegner noe mange ganger veldig raskt.

Vanligvis:

1. Sletter vi skjermen
2. Flytter objektet litt
3. Tegner på nytt
4. Gjentar

---

# Enkel animasjon – flyttende firkant

```html
<canvas id="myCanvas" width="500" height="300"></canvas>

<script>
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

let x = 0;

function animate() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    ctx.fillStyle = "green";
    ctx.fillRect(x, 100, 50, 50);

    x += 2;

    requestAnimationFrame(animate);
}

animate();
</script>
```

---

# Hva skjer i animasjonen?

| Kode                      | Forklaring                 |
| ------------------------- | -------------------------- |
| `clearRect()`             | Sletter skjermen           |
| `x += 2`                  | Flytter firkanten          |
| `requestAnimationFrame()` | Kjører animasjonen på nytt |

---

# Hvordan styre med tastatur

Vi kan bruke tastaturet til å flytte objekter.

```javascript
document.addEventListener("keydown", function(event) {
    if (event.key === "ArrowRight") {
        x += 10;
    }
});
```

## Hva betyr dette?

| Kode         | Forklaring                   |
| ------------ | ---------------------------- |
| `keydown`    | Når en tast trykkes          |
| `event.key`  | Hvilken tast som ble trykket |
| `ArrowRight` | Høyre piltast                |

---

# Fullt mini-eksempel

Dette programmet:

* Tegner en spiller
* Lar spilleren bevege seg
* Oppdaterer skjermen

```html
<!DOCTYPE html>
<html>
<head>
    <title>Canvas Spill</title>
</head>
<body>

<canvas id="gameCanvas" width="600" height="400"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let playerX = 100;
let playerY = 100;

function drawPlayer() {
    ctx.fillStyle = "blue";
    ctx.fillRect(playerX, playerY, 50, 50);
}

function gameLoop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    drawPlayer();

    requestAnimationFrame(gameLoop);
}

// Tastaturstyring

document.addEventListener("keydown", function(event) {

    if (event.key === "ArrowRight") {
        playerX += 10;
    }

    if (event.key === "ArrowLeft") {
        playerX -= 10;
    }

    if (event.key === "ArrowUp") {
        playerY -= 10;
    }

    if (event.key === "ArrowDown") {
        playerY += 10;
    }
});

gameLoop();
</script>

</body>
</html>
```

---

# Viktige ting å huske

## Canvas bruker koordinater

```text
(0,0)
```

Starter alltid øverst til venstre.

* X går mot høyre
* Y går nedover

---

# Vanlige feil

## Glemmer å hente context

```javascript
const ctx = canvas.getContext("2d");
```

## Glemmer å slette skjermen i animasjon

```javascript
ctx.clearRect(0, 0, canvas.width, canvas.height);
```

## Skrive feil ID på canvas

```html
<canvas id="myCanvas"></canvas>
```

Må være samme navn i JavaScript.

---

# Oppgaver

## Oppgave 1 – Tegn et ansikt

Lag:

* Et stort hode (sirkel)
* To øyne
* En munn

Prøv å bruke forskjellige farger.

---

## Oppgave 2 – Flytt en figur

Lag en firkant som:

* Kan flyttes med piltastene
* Ikke går utenfor skjermen

Ekstra utfordring:

* Endre farge når spilleren beveger seg

---

## Oppgave 3 – Lag et mini-spill

Lag et spill der:

* Spilleren er en firkant
* Et objekt faller ned fra toppen
* Spilleren må unngå objektet

Tips:

* Bruk variabler for posisjon
* Oppdater skjermen med `requestAnimationFrame()`
* Sjekk kollisjon med `if`

---

# Videre utfordringer

Når du kan dette, kan du prøve:

* Lage plattformspill
* Lage pong
* Lage snake
* Lage paint-program
* Legge til lyd
* Bruke bilder som figurer
* Lage partikkel-effekter

---

# Oppsummering

Canvas er en kraftig måte å lage grafikk og spill med JavaScript.

Du har lært:

✅ Hvordan lage canvas

✅ Hvordan tegne figurer

✅ Hvordan animasjon fungerer

✅ Hvordan bruke tastatur

✅ Hvordan lage en enkel spill-loop

Neste steg er å eksperimentere og bygge egne små prosjekter.
