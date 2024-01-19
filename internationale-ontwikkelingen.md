In deze blogpost wordt enthousiast verteld over het succesvol bouwen van een Web AI-toepassing die machine learning modellen direct op het apparaat van de gebruiker draait, zonder afhankelijk te zijn van de cloud. Het benadrukt de voordelen van dit ontwerp voor gebruikersprivacy, prestaties en kostenbesparing.

Echter, er wordt een uitdaging besproken: het consistent automatiseren van browser testing met geselecteerde hardware, met name TensorFlow.js-modellen die op zowel CPU als GPU kunnen werken.

Het artikel deelt problemen die ze tegenkwamen bij het opzetten van een consistente testomgeving met GPU's en legt uit hoe ze deze oplosten. Het benadrukt het belang van consistentie bij het vergelijken van machine learning modelprestaties over tijd en biedt handige tips voor ontwikkelaars, niet alleen voor Web AI, maar ook voor web gaming en graphics.

De auteurs delen hun automatiseringstoolbox, waaronder een Linux-gebaseerde Google Colab notebook, NVIDIA T4- of V100-GPU's, Chrome met WebGPU-ondersteuning en Puppeteer voor browserautomatisering.

Het artikel geeft een stapsgewijze handleiding voor het opzetten van de testomgeving, inclusief het controleren van hardwareversnelling in Chrome en het oplossen van problemen met WebGPU-detectie.

Ten slotte delen ze hun onderzoeksproces, inclusief problemen met GPU-detectie, het belang van de juiste drivers en de voordelen van correct geconfigureerd Headless Chrome met Puppeteer.

De auteurs concluderen dat, met het toenemende gebruik van Web AI, de behoefte aan het testen van browsergebaseerde AI-modellen in een echte browseromgeving toeneemt, en dat de combinatie van Headless Chrome en Puppeteer hierbij helpt om consistente en betrouwbare resultaten te waarborgen. Ze moedigen lezers aan om hun gedetailleerde handleiding uit te proberen en feedback te delen op sociale media. Het artikel sluit af met dankbetuigingen aan het Chrome-team voor hun hulp bij het oplossen van technische problemen.


https://developer.chrome.com/blog/supercharge-web-ai-testing#what's-automation 