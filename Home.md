# Schets 1
![Ui Events 1](https://user-images.githubusercontent.com/43402897/207450171-8626cc85-8807-4ce5-b17a-fb197d1a1e41.png)

Dit element bevat een click eventlistener.
Na het klikken op dit element verandert het element van kleur en draait het 360 graden.

Hierbij maak ik gebruik van de volgende css code:
`transform: rotate(360deg)` , `color: red` en `border-color: red`

En de volgende JavaScript code: 
`rotate.addEventListener('click', rotateHandler)`

# Schets 2
![Ui Events 2](https://user-images.githubusercontent.com/43402897/207450219-13c55d5f-899e-4bb3-bac3-483d6d68ebca.png)

Dit element bevat een click eventlistener.
Na het klikken op dit element verandert het element van size en kleur.

Hierbij maak ik gebruik van de volgende css code:
`transform: scale(1.5)` en `color: rebeccapurple`

En de volgende JavaScript code: 
`scale.addEventListener('click', scaleHandler)`

# Schets 3
![Ui Events 3](https://user-images.githubusercontent.com/43402897/207450233-80ff844a-ea57-4597-ae78-85edc03beab6.png)

Dit element bevat een click eventlistener.
Na het klikken op dit element verandert de positie van het element op de Y as samen met de kleur.

Hierbij maak ik gebruik van de volgende css code:
`transform: translateY(6rem)` en `color: orange`

En de volgende JavaScript code: 
`translateY.addEventListener('click', translateYHandler)`

# Schets 4
![Ui Events 4](https://user-images.githubusercontent.com/43402897/207450240-2fc8ca81-f6b5-4915-94e8-9a8283c5f554.png)

Dit element bevat een click eventlistener.
Na het klikken op dit element verandert de positie van het element op de X as samen met de kleur.

Hierbij maak ik gebruik van de volgende css code:
`transform: translateX(-16rem)` en `color: orange`

En de volgende JavaScript code: 
`translateX.addEventListener('click', translateXHandler)`

# Schets 5
![Ui Events 5](https://user-images.githubusercontent.com/43402897/207450260-ac19bba5-dd18-4700-b152-87dcc8229eec.png)

Dit element bevat een keydown eventlistener.
Na het klikken op een toets verandert de positie van het element op de Y as, draait het element 360 graden rond en verandert het van kleur.

Hierbij maak ik gebruik van de volgende css code:
`transform: translateY(6rem)` , `transform: rotate(360deg)` en `color: green`

En de volgende JavaScript code: 
`keydown.addEventListener('keydown', keydownHandler)`

# Schets 6
![Ui Events 6](https://user-images.githubusercontent.com/43402897/207450265-b8b9eeb0-e7bb-42d0-b643-8f15a17391ae.png)

Dit element bevat een keyup eventlistener.
Na het loslaten van een toets verandert de positie van het element op de X as samen met de kleur.

Hierbij maak ik gebruik van de volgende css code:
`transform: translateX(-24rem)` en `color: hotpink`

En de volgende JavaScript code: 
`keyup.addEventListener('keyup', keyupHandler)`

# Schets 7
![Ui Events 7](https://user-images.githubusercontent.com/43402897/207450271-e1616b2d-19e4-40fb-8755-34b9f646bab2.png)

Dit element bevat een mousedown/mouseup eventlistener.
Na het klikken op dit element voor langer dan 2 seconden, verandert de positie van het element op de Y as en verandert de kleur constant volgens de kleuren van de regenboog.

Hierbij maak ik gebruik van de volgende css code:
`transform: translateY(24rem)` en `color: red`

En de volgende JavaScript code: 

`longpress.addEventListener('mousedown', function () {
  timeout = setTimeout(function () {
    longpressHandler();
  }, 2000);
});`

&

`longpress.addEventListener('mouseup', function () {
  clearTimeout(timeout);
});`

# Schets 8
![Ui Events 8](https://user-images.githubusercontent.com/43402897/207450281-d6f03446-650c-4fce-bf45-6fd99fbfded1.png)

Dit element bevat een deviceorientation eventlistener.
Na het draaien van het device verandert de positie van het element op de Y as, komt er een rotate op het element en wordt de kleur rood.

Hierbij maak ik gebruik van de volgende css code:
`transform: translateY(16rem)` , `transform: rotate(-180deg)` en `color: red`

En de volgende JavaScript code: 
`if (window.DeviceOrientationEvent) {
  window.addEventListener('deviceorientation', orientationHandler)
  deviceRotate.addEventListener('animationend', orientationHandler)
}`

# Schets 9
![Ui Events 9](https://user-images.githubusercontent.com/43402897/207450290-5e5bf04b-f0d3-43b1-a17e-ccd28b51fc20.png)

Dit element bevat een dblclick eventlistener.
Na het dubbelklikken op dit element draait het element rond en wordt de kleur rood.

Hierbij maak ik gebruik van de volgende css code:
`transform: rotate(180deg)` en `color: red`

En de volgende JavaScript code: 
`doubleClick.addEventListener('dblclick', doubleClickHandler)`

# Schets 10
![Ui Events 10](https://user-images.githubusercontent.com/43402897/207450303-600cf8e2-d677-4426-b544-46fc1b82be4b.png)

Dit element bevat een focus eventlistener.
Na het selecteren van dit element met TAB verandert de scale van het element, draait het element rond en wordt de kleur groen.

Hierbij maak ik gebruik van de volgende css code:
`transform: scale(1.5)` , `transform: rotate(180deg)` en `color: green`

En de volgende JavaScript code: 
`focus.addEventListener('focus', focusHandler)`

