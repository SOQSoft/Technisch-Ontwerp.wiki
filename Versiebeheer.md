# Versiebeheer
Voor het versiebeheer gebruikt Q Soft de richtlijnen van _Semantic Versioning_. Dit is de standaard voor begrijpelijke en “Machine-readable” versie nummering.

## Pre Alpha (0)
Wanneer een applicatie wordt ontwikkeld start deze altijd bij versie 0.

## Alpha & Beta (0.x.y)
Na versie 0 wordt het versienummer 0.0.1 wanneer de applicatie backwards compatible is met versie 0, zoniet dan wordt het versie 0.1.0. 

(Wanneer versie 0.9 wordt bereikt gaat het gewoon verder naar 0.10, 0.11, 0.12, ...)

## Release candidates (1.0.0-foo)
Net voordat de 1e versie van de applicatie officieel gereleased wordt, moeten de applicatie getest worden d.m.v “release candidates”. elke aanduiding kan hiervoor gebruikt worden, maar 1.0.0-alpha.1 of 1.0.0-rc.1 zijn de meest voorkomende aanduidingen voor een pre-release versie.

## Officiële release (1.0.0)
Vanaf dit punt is de applicatie officieel gereleased, vanaf hier wordt Semantic Versioning pas echt aangehouden.

## Patch releases (1.0.y)
Dit zijn updates van versie 1.0.0 waarbij iedereen aangeraden wordt hier zo snel mogelijk naar te upgraden. omdat bij een patch release geen wijzigingen zijn aangebracht in de API.

## Minor release (1.x.0)
Wanneer de API van de applicatie wordt gewijzigd in een “backwards-compatible” manier, wordt het minor versienummer verhoogd, dit kan ook gebeuren wanneer er substantiële wijzigingen worden doorgevoerd. Dit wordt net zolang aangehouden totdat de applicatie niet meer backwards compatible is met de vorige versie.



## Second major release en daar voorbij (2.0.0, 3.0.0, ...)
Wanneer er een wijziging in de applicatie komt, waardoor de applicatie niet meer backwards compatible is met hoe mensen gebruik maken van de API, wordt het major versienummer verhoogd.

Hierna worden zowel applicatie 1.x.y als 2.x.y in de lucht gehouden totdat iedereen geupgrade is naar versie 2.x.y of wanneer er besloten wordt de stoppen met het supporten van versie 1.x.y.

## Development versies van de second major release (2.0.0-0.x.y)
Optioneel: Wanneer er nieuwe development versies komen van een major release wordt dit aangeduid met 0.x.y op dezelfde manier als hoe het gebeurd met de pre release versie.

## Second major release candidates (2.0.0-rc.1)
Ook voor versie 2.0.0 wordt dezelfde release candidate aanduiding aangehouden.

