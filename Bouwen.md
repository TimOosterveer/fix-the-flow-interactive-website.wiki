Het bouwen van een interactie ging niet soepel, het eerste idee wat ik had was een checklist. Maar ik kwam er niet helemaal uit hoe ik dit ging doen. Daarom ben ik begonnen met een contact formulier dat doormiddel van een interactie naar beneden komt, ik toggle een class zodat het kaartje naar beneden komt en een andere class zodat de footer hoger wordt. 

Door workshop van Justus heb ik dat zo gedaan: 

```js

let contactForm = document.querySelector("form");
let button = document.querySelector("button");
let footer = document.querySelector("footer");

button.addEventListener("click", togglebutton);

function togglebutton() {
  contactForm.classList.toggle("toggle");
  footer.classList.toggle("footertransform");
}
```

```css

form {
  background-color: #c9b5b2;
  display: flex;
  flex-direction: column;
  color: var(--c-tekst);
  margin-top: -150rem;
  min-width: 22rem;
}

.toggle {
  transition-duration: 1s;
  transition-timing-function: ease-in-out;
  width: 20rem;
  margin: 0 auto;
}

```

***

Dit was niet het geen wat ik geschetst heb in de eerste week, daarom heb ik in week 2 en 3 veel tijd besteed in het uitzoeken van een checklist. Met hulp van Syd en Tolga heb ik het voor mekaar kunnen krijgen:

```js 

let progressionbar = document.querySelector("progress");
let allCheckboxes = document.querySelectorAll(".step");
let test = document.querySelector(".test");

if (allCheckboxes) {
  // zelfde alse een standaard eventlistener, veel korter!
  allCheckboxes.forEach((checkbox) => {
    checkbox.addEventListener("input", () => {
      // selecteert alle gecheckte checkboxes ELKE KEER dat een checkbox wordt geklikt (vandaar dat het in de foreach zit)
      let allChecked = document.querySelectorAll(".step:checked");
      // berekening van totaal percentage / totaal checboxes * aantal checkboxes "gechecked"
      let progression = (100 / allCheckboxes.length) * allChecked.length;
      // past de waarde van de progressie bar (vult op)
      progressionbar.setAttribute("value", progression);
    });
  });
}
```

```html 
          <progress value="0" max="100"></progress>

          <div class="progress-bar">
            <label class="checkbox">
              <input class="step input-1" type="checkbox" name="checkbox" />
              <input class="step input-2" type="checkbox" name="checkbox" />
              <input class="step input-3" type="checkbox" name="checkbox" />
              <input class="step input-4" type="checkbox" name="checkbox" />
              <input class="step input-5" type="checkbox" name="checkbox" />
              <input class="step input-6" type="checkbox" name="checkbox" />
              <input class="step input-7" type="checkbox" name="checkbox" />
              <input class="step input-8" type="checkbox" name="checkbox" />
            </label>
          </div>
```

***

Ik vind het nog lastig om goed om te gaan met js en snap er nog niet super veel van. Wil de komende tijd werken aan uitbreiden van mijn kennis in js.



