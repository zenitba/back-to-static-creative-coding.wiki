# 1. Analyseren🔎

## Doelopdracht🎯
`Je leert hoe je met CSS en client-side JS creatieve oplossing voor de interface kan ontwerpen en maken.`

## Definitions of done ✅
*  Je hebt een creative-coding experiment ontworpen en gemaakt
*  Je hebt in de wiki van de leertaak je proces gedocumenteerd
*  Je hebt in de Readme van de leertaak de experimenten gepresenteerd

[Bekijk de website.](https://back-to-static-creative-coding-eta.vercel.app)

# 2. Ontwerp🎨

## Thema 👩🏾‍🎨
<img width="1037" alt="Schermafbeelding 2023-12-12 om 20 34 38" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/6d2c7e51-4caa-4d18-a373-46ca5ecae031">


## Inspiratie 👩🏾‍🎨

**Spookyy**

<img width="927" alt="Schermafbeelding 2023-12-12 om 20 41 56" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/cb484934-1607-424a-9c94-da9e1a9be0f5">

<img width="924" alt="Schermafbeelding 2023-12-12 om 20 42 33" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/5830a504-2a60-443a-8b06-2c4164492d77">

**Brutalism**

<img width="924" alt="Schermafbeelding 2023-12-13 om 13 46 16" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/2c290e43-fdb5-4ee3-8fcc-d9f1c43f811d">

<img width="924" alt="Schermafbeelding 2023-12-13 om 13 47 27" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/fce1fb6c-5e86-49b6-b87d-8787b57ecb67">

**Bronnen**

>https://www.youtube.com/watch?v=52tQqP0T14U

>https://codemyui.com/tag/halloween/

>https://dev.to/therickedge/spooky-halloween-css-animations-39mk

>https://nl.pinterest.com

## Breakdown schets🎨


<img width="409" alt="Schermafbeelding 2023-12-12 om 21 16 32" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/873247a4-4a40-4b33-ba1b-6728edb5a941">


<img width="608" alt="Schermafbeelding 2023-12-12 om 21 15 57" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/c6d30d84-f0ff-4f92-a4c7-071961759a57">


# 3. Bouwen🛠



**Ik begon met het opzetten van de HTML-structuur voor de spinanimatie. Ik creëerde een div met de klasse .spider om alle elementen van de spin te bevatten.**
```html 

  <!-- De spider-animatie -->
  <div
    class="spider"
  >
    <!-- Het spinnenweb -->
    <div
      class="spiderweb"
    ></div>

    <!-- Het lichaam van de spin -->
    <div
      class="body"
    >
      <!-- De ogen van de spin -->
      <div
        class="eye left"
      ></div>
      <div
        class="eye right"
      ></div>
    </div>

    <!-- De poten van de spin -->
    <div
      class="legs left"
    >
      <div
        class="leg"
      ></div>
      <div
        class="leg"
      ></div>
      <div
        class="leg"
      ></div>
    </div>
    <div
      class="legs right"
    >
      <div
        class="leg"
      ></div>
      <div
        class="leg"
      ></div>
      <div
        class="leg"
      ></div>
    </div>
  </div>
```
**Vervolgens ging ik naar de CSS en heb ik elk deel van de spin vormgegeven, zoals het lichaam, de ogen en de poten**
```css
.spider .body {
}
/* Stijl voor de ogen van de spin */
.spider .body .eye {
}
/* Stijl voor de poten van de spin */
.spider .legs .leg {
}
```
**Voor de animaties maakte ik gebruik van keyframes. Zo creëerde ik de wieg-animatie voor de spin en de beweging van de ogen.**
```css
/* Animatie voor het wiegen van de spin */
@keyframes swing {
}

/* Animatie voor het kijken van de ogen van de spin */
@keyframes look {
}
```
Voor de lopende tekst
```html
  <marquee
    width="100%"
    direction="left"
  >
    <span
      >EEN NIEUWE
      GENERATIE
      HYDROLGEN</span
    >
    <span
      >CONCREET OP
      WATER EN BODEM</span
    >
    <span
      >WIJ ZIJN
      SPATWATER</span
    >
  </marquee>
```
## Feedback

* buiten het project werken 
* brutaliasm toepassen

<img width="1440" alt="d" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/b847b20b-19ea-4015-8d5f-b1349d6581ec">
