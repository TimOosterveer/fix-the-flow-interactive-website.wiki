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

