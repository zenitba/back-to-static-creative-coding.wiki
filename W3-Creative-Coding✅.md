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

<img width="740" alt="Schermafbeelding 2023-12-19 om 19 57 31" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/1c7b2fc1-0aff-4ff7-8ae6-196f10534c45">

## Inspiratie 👩🏾‍🎨

<img width="750" alt="Schermafbeelding 2024-01-09 om 21 07 47" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/2c1b81ea-e343-4980-baa5-958881111f81">

<img width="745" alt="Schermafbeelding 2024-01-09 om 21 08 52" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/1c04b107-47b3-4b2b-8d28-8c4c9d0b7d81">

## Breakdown schets🎨

# 3. Bouwen🛠

## Bouwfase 👩🏾‍💻

Ik heb kleuren gebruikt die je vaak ziet bij holografische dingen. Denk aan die glanzende, veranderende kleuren die er futuristisch uitzien. Zo'n kleurenpalet geeft een gevoel alsof het uit de toekomst komt.
```css
body {
	  height: 100vh; 
	  /* Gradient background with animation */
	  background: linear-gradient(
		-45deg,
		#ee00ff35,
		#00ff3736,
		#00eaff37,
		#ff006a37
	  );
	  background-size: 400% 400%; 
	  animation: gradient 15s ease infinite; 
	  overflow: hidden; 
	  text-align: center; 
	  font-size: 3rem; 
	}
  
	/* Keyframes for gradient animation */
	@keyframes gradient {
	  0% {
		background-position: 0% 50%;
	  }
	  50% {
		background-position: 100% 50%;
	  }
	  100% {
		background-position: 0% 50%;
	  }
	}
```

De 3D titel animatie:
1. **Teks position:**
   - Ik heb ze ingesteld als blokken in plaats van lijnen met `display: block;`, wat betekent dat ze zich elk op een aparte regel bevinden.
   - Om een subtiele schaduw achter de tekst te creëren, heb ik een schaduweffect toegevoegd met `text-shadow: 0 0 10px #9f9f9f;`.
   - Ook heb ik de grootte van de tekst aangepast met `font-size: 5rem;` en de kleur ervan ingesteld op wit met `color: rgb(255, 255, 255);`.

2. **Animatie-effect:**
   - Voor het animatie-effect heb ik een animatie genaamd `cross-fade-blur` gemaakt en aan de `<span>`-elementen gekoppeld met `animation-name: cross-fade-blur;`.
   - Deze animatie duurt 4 seconden (`animation-duration: 4s;`) en herhaalt zich continu (`animation-iteration-count: infinite;`).

3. **Animatie-details:**
   - De `@keyframes cross-fade-blur` sectie bevat de specifieke stappen van de animatie.
   - Het begint met de tekst die onzichtbaar is (`opacity: 0;`) en vervaagd is (`filter: blur(1rem);`). Ook maak ik een kleine beweging en rotatie.
   - Vervolgens wordt de tekst geleidelijk zichtbaar (`opacity: 1;`) en verdwijnt de vervaagde look om helder te worden.
   - Tegen het einde van de animatie vervaagt de tekst weer en beweegt deze omhoog voordat het opnieuw begint.

De `animation-delay` op de `span:nth-child()`-regels zorgt ervoor dat elk `<span>`-element op een ander moment begint met de animatie, waardoor een golfachtig effect ontstaat waarbij elke letter op een iets ander tijdstip verschijnt en verdwijnt. Dit alles samen geeft een dynamische en golvende uitstraling aan de tekst.


De golvende effecten: 

1. **Positionering:**
   - De div met class "wave" is absoluut gepositioneerd (`position: absolute;`) en gebruikt de eigenschappen `width` en `height` met een waarde van `250vw`, waardoor een groot golvend gebied ontstaat dat buiten de originele container valt.

2. **Vorm en stijl van de golfelementen:**
   - De golfelementen hebben een golvende, afgeronde vorm gekregen door het gebruik van `border-radius: 38% 42%;` en een box-shadow die het golvende effect versterkt.

3. **Transformations en animatie:**
   - De eigenschap `transform-origin: 50% 50%;` plaatst het draaipunt van de transformatie in het midden van de golfelementen.
   - De rotatie van de golfelementen wordt bereikt door de `@keyframes spin` animatie, die een 360 graden rotatie geeft. Deze animatie is continu (`infinite`) en lineair (`linear`).

<img width="1435" alt="Schermafbeelding 2024-01-31 om 13 56 54" src="https://github.com/zenitba/back-to-static-creative-coding/assets/112856019/64f569db-08c1-4494-b788-3798827db160">
