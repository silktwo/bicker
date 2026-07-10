# BickerSite

## Custom code

### Head Code

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-JEG1CWM0SC"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-JEG1CWM0SC');
</script>
```

### Footer code

```html
<style>
  .timeinword {
    position: fixed;
    z-index: -10;
  }

  @media screen and (max-width: 768px) {
    .timeinword {
      position: static;
    }
  }
</style>
```

## Home code

### Metadata

**Title:** Bickerstaff.346

**Description:** We are Bickerstaff – a creative agency driven by passion, responsibility, and bold ideas. Explore our projects and see how we bring brands to life

**Open Graph Title:** Bickerstaff | Responsible Creative Agency

**Open Graph Description:** Bickerstaff.346 is a creative agency focused on crafting meaningful products and delivering innovative ideas that drive results. Explore our portfolio and learn more about our vision for the future of creativity

## Custom page code (all pages)

### Before `</body>` tag

```html
<div id="timeinword" style="width: 80vw; height: auto; max-width: 200px; margin: auto;"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.0/p5.js"></script>
<script>
  let hoursInWords = ["twelve", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven"];
  let minutesInWords = ["", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven", 
                        "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"];
  let tensInWords = ["", "", "twenty", "thirty", "forty", "fifty"];

  let container;

  function setup() {
    container = document.getElementById('timeinword');
    
    let canvas = createCanvas(container.clientWidth, 24);
    canvas.parent(container);
    
    textAlign(CENTER, CENTER);
    textFont('Brunswick Grotesque');
    textSize(10);
    fill(0);
  }

  function draw() {
    clear();

    let h = hour();
    let m = minute();
    
    let hourWord = hoursInWords[h % 12];
    let minuteWord = getMinutesInWords(m);
    
    let timeString = "time is " + minuteWord + " past " + hourWord;
    
    if (m === 0) {
      timeString = "it's " + hourWord + " o'clock";
    } else if (m > 30) {
      let nextHour = hoursInWords[(h + 1) % 12];
      minuteWord = getMinutesInWords(60 - m);
      timeString = minuteWord + " to " + nextHour;
    }

    text(timeString, width / 2, height / 2);
  }

  function getMinutesInWords(m) {
    if (m < 20) {
      return minutesInWords[m];
    } else {
      let tens = floor(m / 10);
      let ones = m % 10;
      return tensInWords[tens] + (ones > 0 ? " " + minutesInWords[ones] : "");
    }
  }

  function windowResized() {
    resizeCanvas(container.clientWidth, 24);
  }
</script>
```

## Additional site versions

- `/o/previous-design.html`
- `/oo/old-origin.html`

## Logo

`bickerstaff logo.json` – use with `lottie-react`
