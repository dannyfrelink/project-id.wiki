## Onderzoek Sam
Na wat onderzoek zijn we samen tot de conclusie gekomen dat GSAP het beste hulpmiddel is voor wat wij willen bereiken met ons project. En dan heb ik het specifiek over de plugin Scrolltrigger. Na het doornemen van de documentatie van Scrolltrigger, kwam ik erachter dat _scrub_ het gene is wat Danny en ik nodig hebben om de animatie te linken aan de activiteit van het scrollen. Om scrub te begrijpen heb ik hier de documentatie over gelezen en heb ik hier meerdere tutorials over gevolgd op youtube.

**Bronnen:**
- GreenSock. (z.d.). ScrollTrigger. greensok.com. Geraadpleegd op 10 januari 2022, van https://greensock.com/docs/v3/Plugins/ScrollTrigger
- The Code Creative. (2020, 7 november). Scroll Trigger Tutorial - 4 - Scrub [Video]. YouTube. https://www.youtube.com/watch?v=SCfZBtedicw
- DesignCourse. (2020, 11 juni). GSAP’s NEW ScrollTrigger Plugin! - Tutorial [Video]. YouTube. https://www.youtube.com/watch?v=ygcEKd0RIGg


## Onderzoek Danny

**Werken met GSAP:**

Om aan de slag te gaan met GSAP in jouw code kan je voor 3 opties kiezen, namelijk het toevoegen via CDN, NPM of als ZIP. Persoonlijk spreken de CDN en NPM optie mij het meeste aan en vandaar dat ik deze even toelicht. Om GSAP via CDN toe te voegen aan jouw bestand, maak je gebruikt van een _<script>_ tag. Vervolgens voeg je aan de _src_ attribute de volgende link toe: `https://cdnjs.cloudflare.com/ajax/libs/gsap/3.9.1/gsap.min.js`. Wanneer je ervoor kiest om GSAP met NPM toe te voegen, kan je simpelweg de volgende regel in jouw terminal schrijven: `npm install gsap`. Greensock raadt zelf aan om de CDN versie te gebruiken, omdat deze het breedst is en erg snel werkt.

Vervolgens ben ik gaan kijken naar hetgeen wat wij het meest gaan gebruiken, namelijk _ScrollTrigger_. Hiervoor ben ik meerdere voorbeelden gaan bekijken om meer te leren over hoe het werkt. Wat wij met _ScrollTrigger_ willen bereiken, is het animeren van onze one-pager door middel van een scroll. Door dit te gebruiken kan je aangeven wanneer een animatie geactiveerd, gestopt, vervolgd of terug gekeerd moet worden. Zoals Sam hierboven al aangeeft, is _scrub_ een handige tool om hierop toe te passen om de animaties soepel te laten verlopen. Het lijkt mij ook wel interessant om _snapping_ en _pinning_ toe te voegen aan onze code. Dit zorgt ervoor dat je vastgezet wordt op een frame als je tot een bepaald punt scrolt. Zo kunnen we misschien de scroll tijdelijk stoppen, wanneer je vast zit op een frame, zodat er eerst een click moet plaatsvinden om de scroll weer te activeren.

**Bronnen:**

- GreenSock. (2019, 1 november). Getting Started with GSAP. greensok.com. Geraadpleegd op 10 januari 2022, van https://greensock.com/get-started/
- GreenSock. (z.d.). The standard for modern web animation. greensok.com. Geraadpleegd op 10 januari 2022, van https://greensock.com/
- GreenSock. (z.d.). ScrollTrigger. greensok.com. Geraadpleegd op 10 januari 2022, van https://greensock.com/docs/v3/Plugins/ScrollTrigger
