In onze code maken we gebruik van de visual studio standaard. Dit betekend dat we gebruik maken van de code guidelines van visual studio en en de format tool van visual studio (CTRL + K + D). 
https://github.com/dotnet/corefx/blob/master/Documentation/coding-guidelines/coding-style.md

De code style houdt in dat: 

1. We maken gebruik van [Allman style](http://en.wikipedia.org/wiki/Indent_style#Allman_style)  dit betekend dat alle **curly brackets** ( { } ) op een nieuwe lijn zitten. Bekijk de voorbeelden voor meer informatie. 
2.  We maken geen gebruik van 
3. We maken gebruik van `_camelCase` voor private velden en gebruiken `readonly` waar het kan. 
4. We maken gebruik van `PascalCasing` voor public properties functies en constants. 
5. We gebruiken **geen** gebruik van public fields. Maak hiervoor een propertie voorbeeld: ~~public string Naam;~~  wordt public string Naam { get; set; } 
6. Elke klasse moet een logische namespace hebben. 
7. Namespace imports moeten boven de klasse gespecificeerd worden.  
8. Probeer niet meer dan één lege regel te hebben in de code. 
9. Probeer geen random spaties in de code te hebben voorbeeld: `if(someVariable == 21)....`   (puntjes zijn spaties). 
10.   We maken alleen gebruik van `var` wanneer je uit de code makkelijk kan halen welke klasse de `var` is. 
11. Fields, properties moeten altijd aan de top van de klasse gedetineerd worden dus niet
12. Alle code **moet** in het Engels zijn dus geen Nederlandse naamgeving
```C#
public void DoSomething()
{
...
}
public string name { get; set; }
```

We maken ook gebruik van een automatische check door middel van de [.NET Codeformatter Tool](https://github.com/dotnet/codeformatter) als er code gecommit wordt die niet voldoet aan deze eisen wordt deze dan ook niet geaccepteerd en wordt aan de persoon die het gecommit heeft gevraagd om het te verbeteren. 

Tools om de je code te laten controlleren: 
[.NET Codeformatter Tool](https://github.com/dotnet/codeformatter) 
[Resharper]()   
