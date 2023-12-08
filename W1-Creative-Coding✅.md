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

<img width="964" alt="Schermafbeelding 2023-12-05 om 20 23 28" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/480a84ff-eb0e-4876-99ea-b1f7b838d7a0">

## Inspiratie 👩🏾‍🎨
<img width="1267" alt="Schermafbeelding 2023-12-05 om 20 25 02" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/2aa15c69-7393-4d7c-8ad8-57fdd48dc3f7">


<img width="1260" alt="Schermafbeelding 2023-12-08 om 10 51 42" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/4d2d6393-622e-4beb-bf6d-3467704d5419">

## Wireflow🎨

<img width="421" alt="Schermafbeelding 2023-12-05 om 20 52 06" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/5423a045-048d-41ff-a983-825ddf491552">

## Breakdown schets🎨

<img width="435" alt="Schermafbeelding 2023-12-05 om 20 51 16" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/8ed3d1d3-fd47-4020-b8d1-2031a3132c3f">

# 3. Bouwen🛠

## Bouwfase 👩🏾‍💻

![4Sei](https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/9c790827-1278-4358-8f27-1bcb6efd0d00)

**In de body een id gemaakt voor de loader**
```ejs
<body data-sveltekit-preload-data="hover">
	<div style="display: contents">%sveltekit.body%</div>
	<div id="preloader"></div>
```
**Styling van de loader**

```css
 /*loader */
#preloader{
    background: #E5EFF1 url(assets/loader.gif) no-repeat center center;
    background-size: 25%;
    width: 100%;
    height: 100vh;
    position: fixed;
    z-index: 100;
}
```

**JS gekoppeld aan de loader waneer de data ingehaald is is de loader niet meer zichtbaar.**

``` js

/* loader */
var loader = document.getElementById("preloader");
window.addEventListener("load", function(){
  loader.style.display = "none";
})
```
**Bronnen**

>https://www.youtube.com/watch?v=GFkorypkXsQ

>https://loading.io/css/

>https://nl.pinterest.com

>https://cssloaders.github.io

## Error

Door de website heen wordt veel gebruik gemaakt van z-index waardoor de loader niet op de eerste laag zit van de website.

## Usertest 👩🏾‍🔬

[Bekijk de usertest](https://github.com/zenitba/back-to-static-creative-coding/issues/1)

## Feedback

Afgelopen woensdag heb ik mijn werk gepresenteerd aan mijn medestudenten hier zijn de tips en tops.

**Tips**

Volgende keer de concept niet letterlijk nemen.

misschien een leuke twist erbij doen zoals smiley om het nog afwul te maken.

**Tops**

Leuke pageloader jammer dat hij snel weg gaat:(

ik heb de loader ook aan mijn teamgenoten gepresenteerd en we zijn het met elkaar eens dat we de loader kunnen gebruiken voor de leertaak alleen inplaats van een angry punk kunnen we een waterdruppel doen.

<img width="322" alt="Schermafbeelding 2023-12-08 om 11 38 49" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/d6323c74-9ff1-4405-9863-afc4c28bf0c8">
