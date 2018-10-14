## Acceptatie test.

Om te checken of ons systeem zal voldoen aan de wensen van de klant heeft ons team een lijst met requirements opgesteld waaraan de applicatie zal moeten voldoen. Op basis hiervan gaan wij acceptatietests uitvoeren, die vervolgens gaan bepalen of het product wel of niet geaccepteerd kan worden door FestiSpec. Indien Klant wordt weggelaten, komt dit doordat dit dan tegelijkertijd een andere functie kan hebben en dan geldt de andere functie. Bij de functies gevolgd door een nummer geldt dit voor ieder nummer:


<table>
  <tr>
   <td>Scenario
   </td>
   <td>Omschrijving
   </td>
   <td>Uitvoerder(s)
   </td>
   <td>Verwachte resultaat
   </td>
   <td>Daadwerkelijke resultaat
   </td>
  </tr>
  <tr>
   <td>Een sollicitant gaat proberen te solliciteren.
   </td>
   <td>Sollicitant 1 gaat solliciteren.
   </td>
   <td>Sollicitant 1
   </td>
   <td>Sollicitant 1 heeft gesolliciteerd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen te solliciteren.
   </td>
   <td>&lt;uitvoerder&gt; gaat solliciteren.
   </td>
   <td>Inspecteur 1,
<p>
Operations-medewerker 1,
<p>
Sales-medewerker 1,
<p>
Manager 1
   </td>
   <td>&lt;Uitvoerder&gt; heeft niet gesolliciteerd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een manager gaat proberen een sollicitant uit te nodigen op gesprek.
   </td>
   <td>Manager 1 nodigt sollicitant 2 uit op gesprek.
   </td>
   <td>Manager 1
   </td>
   <td>Sollicitant 2 is uitgenodigd op gesprek
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een sollicitant uit te nodigen op gesprek.
   </td>
   <td>&lt;uitvoerder&gt; nodigt sollicitant 2 uit op gesprek.
   </td>
   <td>Inspecteur 1/
<p>
Operations-medewerker 1/
<p>
Sales-medewerker 1/
<p>
Klant 1/
<p>
Sollicitant 1
   </td>
   <td>Sollicitant 2 is niet uitgenodigd op gesprek.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een manager gaat proberen een sollicitant aan te nemen.
   </td>
   <td>Manager 1 neemt sollicitant 2 aan.
   </td>
   <td>Manager 1
   </td>
   <td>Sollicitant 2 is aangenomen.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een sollicitant aan te nemen.
   </td>
   <td>&lt;uitvoerder&gt; neemt sollicitant 2 aan.
   </td>
   <td>Inspecteur 1/ Operations-medewerker 1/ Sales-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>Sollicitant 2 is niet aangenomen.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Operations-medewerker gaat proberen een nieuwe template aan te maken.
   </td>
   <td>Operations-medewerker 1 maakt een nieuwe template aan.
   </td>
   <td>Operations-medewerker 1
   </td>
   <td>Een nieuwe template is aangemaakt.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een nieuwe template aan te maken.
   </td>
   <td>&lt;uitvoerder&gt; maakt een nieuwe template aan.
   </td>
   <td>Manager 1/ Inspecteur 1/ Sales-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>Er is geen nieuwe template aangemaakt.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Operations-medewerker gaat proberen een template op te halen.
   </td>
   <td>Operations-medewerker 1 haalt een template op.
   </td>
   <td>Operations-medewerker 1
   </td>
   <td>De template is opgehaald.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een template op te halen.
   </td>
   <td>&lt;uitvoerder&gt; haalt een template op.
   </td>
   <td>Manager 1/ Inspecteur 1/ Sales-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De template is niet opgehaald.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Operations-medewerker gaat proberen een template te wijzigen.
   </td>
   <td>Operations-medewerker 1 wijzigt een template.
   </td>
   <td>Operations-medewerker 1
   </td>
   <td>De template is gewijzigd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een template te wijzigen.
   </td>
   <td>&lt;uitvoerder&gt; wijzigt een template.
   </td>
   <td>Manager 1/ Inspecteur 1/ Sales-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De template is niet gewijzigd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Sales-medewerker gaat proberen een nieuwe opdracht aan te maken.
   </td>
   <td>Sales-medewerker 1 maakt een nieuwe opdracht aan.
   </td>
   <td>Sales-medewerker 1
   </td>
   <td>Een nieuwe opdracht is aangemaakt.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een nieuwe opdracht aan te maken.
   </td>
   <td>&lt;uitvoerder&gt; maakt een nieuwe opdracht aan.
   </td>
   <td>Manager 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>Er is geen nieuwe opdracht aangemaakt.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Sales-medewerker gaat proberen een offerte op te stellen.
   </td>
   <td>Sales-medewerker 1 stelt een offerte op.
   </td>
   <td>Sales-medewerker 1
   </td>
   <td>De offerte is opgesteld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een offerte op te stellen.
   </td>
   <td><uitvoerder> stelt een offerte op.
   </td>
   <td>Manager 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De offerte is opgesteld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Sales-medewerker gaat proberen een opdracht te verwerken tot een inspectie.
   </td>
   <td>Sales-medewerker 1 verwerkt een opdracht tot een inspectie
   </td>
   <td>Sales-medewerker 1
   </td>
   <td>De opdracht is verwerkt tot een inspectie.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een opdracht te verwerken tot een inspectie.
   </td>
   <td>&lt;uitvoerder&gt; verwerkt de opdracht tot een inspectie.
   </td>
   <td>Manager 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De opdracht is niet verwerkt tot een inspectie.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Sales-medewerker gaat proberen een inspectie te annuleren
   </td>
   <td>Sales-medewerker 1 annuleert een inspectie
   </td>
   <td>Sales-medewerker 1
   </td>
   <td>De inspectie is geannuleerd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een inspectie te annuleren.
   </td>
   <td>&lt;uitvoerder&gt; annuleert een inspectie.
   </td>
   <td>Manager 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De inspectie is geannuleerd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Sales-medewerker gaat proberen een factuur op te stellen.
   </td>
   <td>Sales-medewerker 1 stelt een factuur op.
   </td>
   <td>Sales-medewerker 1
   </td>
   <td>De factuur is opgesteld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een factuur op te stellen.
   </td>
   <td><uitvoerder> stelt een factuur op.
   </td>
   <td>Manager 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De factuur is opgesteld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Sales-medewerker gaat proberen een festival rapport te maken.
   </td>
   <td>Sales-medewerker 1 maakt een festival rapport.
   </td>
   <td>Sales-medewerker 1
   </td>
   <td>Het festival rapport is aangemaakt.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een festival rapport aan te maken.
   </td>
   <td>&lt;uitvoerder&gt; maakt een festival rapport aan.
   </td>
   <td>Manager 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>Het festival rapport is niet opgesteld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een manager gaat proberen een rapportage op te vragen.
   </td>
   <td>Manager 1 vraagt een rapportage op.
   </td>
   <td>Manager 1
   </td>
   <td>De rapportage is opgehaald.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een rapportage op te vragen
   </td>
   <td><uitvoerder> vraagt een rapportage op.
   </td>
   <td>Sales-medewerker 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De rapportage is niet opgehaald.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Operations-medewerker gaat proberen een inspecteur in te plannen.
   </td>
   <td>Operations-medewerker 1 plant een inspecteur in.
   </td>
   <td>Operations-medewerker 1
   </td>
   <td>De inspecteur is ingepland.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een inspecteur in te plannen.
   </td>
   <td>&lt;uitvoerder&gt; plant de inspecteur in.
   </td>
   <td>Manager 1/ Inspecteur 1/ Sales-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De inspecteur is niet ingepland.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;medewerker&gt; gaat zich proberen ziek te melden.
   </td>
   <td>&lt;medewerker&gt; meldt zich ziek.
   </td>
   <td>Manager 1/ Inspecteur 1/ Sales-medewerker 1/ Operations-medewerker 1
   </td>
   <td>De &lt;medewerker&gt; heeft zich ziek gemeld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een klant gaat zich proberen ziek te melden.
   </td>
   <td>Klant 1 meldt zich ziek.
   </td>
   <td>Klant 1
   </td>
   <td>De klant heeft zich niet ziek gemeld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een operations-medewerker gaat proberen vervanging te regelen voor een <medewerker>.
   </td>
   <td>Operations-medewerker 1 regelt vervanging voor <medewerker>.
   </td>
   <td>Operations-medewerker 1
   </td>
   <td>De &lt;medewerker&gt; is vervangen door <andere medewerker met dezelfde functie>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen vervanging te regelen voor een <medewerker>
   </td>
   <td>&lt;uitvoerder&gt; regelt vervanging voor <medewerker>
   </td>
   <td>Sales-medewerker 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De &lt;medewerker&gt; is niet vervangen.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Operations-medewerker gaat proberen een wijziging in de gegevens van een inspecteur door te voeren.
   </td>
   <td>Operations-medewerker 1 voert wijziging van de gegevens van Inspecteur 1 door in het systeem.
   </td>
   <td>Operations medewerker 1
   </td>
   <td>De wijziging van de gegevens van de inspecteur zijn doorgevoerd in het systeem.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een wijziging in de gegevens van een inspecteur door te voeren.
   </td>
   <td>&lt;uitvoerder&gt; voert de wijziging van de gegevens van Inspecteur 1 door in het systeem.
   </td>
   <td>Sales-medewerker 1/ Inspecteur 2/ Manager 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De wijziging van de gegevens van de inspecteur zijn niet doorgevoerd in het systeem.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een verzoek te versturen om zijn gegevens te wijzigen.
   </td>
   <td>&lt;medewerker&gt; verstuurt een verzoek om zijn gegevens te wijzigen
   </td>
   <td>Sales-medewerker 1/ Inspecteur 1/ Operations-medewerker 1/ Manager 1/ Sollicitant 1/ Klant 1
   </td>
   <td>Het verzoek om de gegevens van de <medewerker> te wijzigen is verstuurd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;medewerker&gt; gaat proberen zijn beschikbaarheid op te geven.
   </td>
   <td><medewerker> geeft zijn beschikbaarheid op.
   </td>
   <td>Sales-medewerker 1/ Inspecteur 1/ Operations-medewerker 1/ Manager 1/ Sollicitant 1
   </td>
   <td>De <medewerker> heeft zijn beschikbaarheid opgegeven.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een klant gaat proberen zijn beschikbaarheid op te geven.
   </td>
   <td>Klant 1 geeft zijn beschikbaarheid op.
   </td>
   <td>Klant 1
   </td>
   <td>De klant heeft zijn beschikbaarheid niet opgegeven.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een inspecteur gaat proberen een inspectie uit te voeren.
   </td>
   <td>Inspecteur 1 voert een inspectie uit.
   </td>
   <td>Inspecteur 1
   </td>
   <td>De inspecteur heeft de inspectie uitgevoerd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een inspectie uit te voeren.
   </td>
   <td>&lt;uitvoerder&gt; voert een inspectie uit.
   </td>
   <td>Sales-medewerker 1/ Manager 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De &lt;uitvoerder&gt; heeft de inspectie niet uitgevoerd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een inspecteur gaat proberen een vraag te beantwoorden.
   </td>
   <td>Inspecteur 1 beantwoordt een vraag.
   </td>
   <td>Inspecteur 1
   </td>
   <td>De inspecteur heeft de vraag beantwoord.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een vraag te beantwoorden.
   </td>
   <td>&lt;uitvoerder&gt; beantwoordt een vraag.
   </td>
   <td>Sales-medewerker 1/ Manager 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De &lt;uitvoerder&gt; heeft de vraag niet beantwoord.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een inspecteur gaat proberen een ingevulde vragenlijst te verzenden.
   </td>
   <td>Inspecteur 1 verzendt een ingevulde vragenlijst.
   </td>
   <td>Inspecteur 1
   </td>
   <td>De inspecteur heeft de ingevulde vragenlijst verzonden.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een ingevulde vragenlijst te verzenden.
   </td>
   <td>&lt;uitvoerder&gt; verzendt een ingevulde vragenlijst.
   </td>
   <td>Sales-medewerker 1/ Manager 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De &lt;uitvoerder&gt; heeft de ingevulde vragenlijst niet verzonden.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een inspecteur gaat proberen een antwoord te wijzigen.
   </td>
   <td>Inspecteur 1 wijzigt een antwoord.
   </td>
   <td>Inspecteur 1
   </td>
   <td>De inspecteur heeft het antwoord gewijzigd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een antwoord te wijzigen.
   </td>
   <td>&lt;uitvoerder&gt; wijzigt een antwoord.
   </td>
   <td>Sales-medewerker 1/ Manager 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De &lt;uitvoerder&gt; heeft het antwoord niet gewijzigd.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;medewerker&gt; gaat proberen zich beter te melden.
   </td>
   <td>&lt;medewerker&gt; meldt zich beter.
   </td>
   <td>Sales-medewerker 1/ Inspecteur 1/ Operations-medewerker 1/ Manager 1/ Sollicitant 1
   </td>
   <td>De &lt;medewerker&gt; heeft zich beter gemeld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een klant gaat proberen zich beter te melden.
   </td>
   <td>Klant 1 meldt zich beter.
   </td>
   <td>Klant 1
   </td>
   <td>De klant heeft zich niet beter gemeld.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een Sales-medewerker gaat proberen een nieuwe klant aan te maken.
   </td>
   <td>Sales-medewerker 1 maakt een nieuwe klant aan.
   </td>
   <td>Sales-medewerker 1
   </td>
   <td>De nieuwe klant is aangemaakt.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Een &lt;uitvoerder&gt; gaat proberen een nieuwe klant aan te maken.
   </td>
   <td>&lt;uitvoerder&gt; maakt een nieuwe klant aan.
   </td>
   <td>Manager 1/ Inspecteur 1/ Operations-medewerker 1/ Klant 1/ Sollicitant 1
   </td>
   <td>De nieuwe klant is niet aangemaakt.
   </td>
   <td>
   </td>
  </tr>
</table>




**Technische Test**

Om zo snel mogelijk te weten wanneer wij kunnen beginnen met het uitvoeren van de acceptatietesten schrijven wij aan de voorhand een aantal technische testen. Ons team gaat hierbij gedurende de bouw unittests gaan schrijven. Hierop volgend gaan wij losse modules (onafhankelijke componenten) testen. Vervolgens gaat ons team het geheel van deze modules testen en controleert ons team of het product aan de requirements voldoet. Daarna kunnen we de acceptatietesten uitvoeren.

Voor het schrijven van de unittests zal ons team voor de belangrijkste methodes 1 of meer testscenario's schrijven. Het aantal testscenario's is hierbij afhankelijk van hoeveel voorwaarden de methode heeft. Bovendien gaan wij hierbij ook controleren of de methode voldoet  aan alle coding-guidelines.

Dit gaat dan dus gevolgd door het testen van de individuele klassen of ze werken en of ze voldoen aan onze verwachtingen. Ons team heeft besloten om hiervoor te kiezen omdat we dan meer zekerheid hebben dat het geheel van de klassen aan de wensen van de klant voldoet.

Dit wordt vervolgens gevolgd door het functionele testen, gebaseerd op bovenstaande acceptatie testen.

Indien er ergens gedurende onze testprotocollen iets fout is gegaan keren wij terug naar het schrijven van de code en gaan we de unittests herschrijven en/of aanvullen, dit is afhankelijk van wat voor probleem er is opgetreden.




# Testdata

Onderstaande testdata gaan wij gebruiken om onze tests uit te kunnen voeren. Hierbij vult ons team bij de gegevens willekeurige data in.

Inspecteur 1,



*   InsNr: 	1
*   Naam:				Stijn Smulders
*   Adres:				Onderwijsboulevard 215, 's-Hertogenbosch
*   Postcode 			5223 DE
*   Email: 				[stijnsmulders@avans.nl](mailto:stijnsmulders@avans.nl) 
*   Telefoon:			(+31)6 1234 5678
*   Datum van certificering:	09-27-2016
*   Geldig tot:			09-26-2018
*   IBAN:				NL**************
*   Wachtwoord:			********

Inspecteur 2,



*   InsNr: 				2
*   Naam:				Erik Kuijpers
*   Adres:				Onderwijsstraat 188, Eindhoven
*   Postcode 			0000 AA
*   Email: 				[erikkuijpers@avans.nl](mailto:erikkuijpers@avans.nl) 
*   Telefoon:			(+31)6 8765 4321
*   Datum van certificering:	09-27-2016
*   Geldig tot:			09-26-2018
*   IBAN:				NL**************
*   Wachtwoord:			********

Klant 1,



*   KlantNr: 			1
*   Naam:				Michiel de Vries
*   Email:				[mdevries@pinkpop.nl](mailto:mdevries@pinkpop.nl)
*   Telefoon:			(+31)6 9573 4859
*   Rol:				Sales Manager
*   Notities:			Extra contact in Maart 2016.

                        Koffie afspraak verzet.

*   Facturen:			432423423

                        31235rr534


                        4234235345




Sollicitant 1,



*   SlcNr: 				1
*   Naam:				Bob Jacobs
*   Adres:				Molendijk 9, Weert
*   Postcode 			6004 PT
*   Email: 				[bobjacobs@avans.nl](mailto:bobjacobs@avans.nl) 
*   Telefoon:			(+31)6 1827 3645
*   IBAN:				NL**************
*   CV:				drive.google.com/*/CVBobJacobs.pdf

Sollicitant 2,



*   SlcNr: 				2
*   Naam:				Pietje Puk
*   Adres:				Onderwijsstraat 344a, Eindhoven
*   Postcode 			9999 AA
*   Email: 				[pietjepuk@avans.nl](mailto:pietjepuk@avans.nl) 
*   Telefoon:			(+31)6 8172 6354
*   IBAN:				NL**************
*   CV:				dropbox.com/*/CVPietjePuk.docx

Operations-medewerker 1,



*   OpsNr: 			1
*   Naam:				Tim Houten
*   Adres:				Onderwijsstraat 144d, Eindhoven
*   Postcode 			0004 AD
*   Email: 				[Tim Houten@avans.nl](mailto:Tim%20Houten@avans.nl) 
*   Telefoon:			(+31)6 86427531
*   Datum van certificering:	09-27-2016
*   Geldig tot:			09-26-2018
*   IBAN:				NL**************
*   Wachtwoord:			********

Sales-medewerker 1,



*   SlsNr: 				1
*   Naam:				Stan Pietjes
*   Adres:				Onderwijslaan, Amsterdam
*   Postcode 			7212 QR
*   Email: 				[stanpietjes@avans.nl](mailto:stanpietjes@avans.nl) 
*   Telefoon:			(+31)6 8527 4163
*   Datum van certificering:	09-27-2016
*   Geldig tot:			09-26-2018
*   IBAN:				NL**************
*   Wachtwoord:			********



Manager 1,



*   MgrNr:				1
*   Naam:				Piet Welling
*   Adres:				Onderwijslaan 783, Nijmegen
*   Postcode 			5231 AD
*   Email: 				[pietwelling@avans.nl](mailto:pietwelling@avans.nl) 
*   Telefoon:			(+31)6 3614 7258
*   Datum van certificering:	09-27-2016
*   Geldig tot:			09-26-2018
*   IBAN:				NL**************
*   Wachtwoord:			********
