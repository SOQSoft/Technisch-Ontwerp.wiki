![I will not write messy code](https://i1.wp.com/thecuriousdev.org/wp-content/uploads/2017/12/messy-code.gif?fit=657%2C352&ssl=1)

# Inleiding:

[0 GÉÉN nederlandse woorden in de source code](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#0-g%C3%89%C3%89n-nederlandse-woorden-in-de-source-code)

[1. Style guidelines](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#1-style-guidelines)

* [1.1 Tabs & Indenting](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#11-tabs--indenting)

* [1.2 Bracing](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#12-bracing)

* [1.3 Single line statements](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#13-single-line-statements)

* [1.4 Spacing](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#14-spacing)

* [1.5 benamingen](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#15-benamingen)

[2 Reformat tools](https://github.com/SOQSoft/Technisch-Ontwerp/wiki/Coding-Guidelines#2-reformat-tools)

# 0. GÉÉN nederlandse woorden in de source code
Alleen engels is toegestaan in de sourcecode, dit verhoogd de leesbaarheid van de code
# 1. Style guidelines
## 1.1 Tabs & Indenting
Tab characters (\0x09) worden **niet** gebruikt in code. Alle indentation binnen code word gedaan d.m.v **4 spaties**

## 1.2 Bracing
Open braces staan altijd op het begin van de lijn na een statement. de content binnen de braces wordt ook indented door 4 spaties Bijvoorbeeld:
```c#
if (someExpression)
{
   DoSomething();
}
else
{
   DoSomethingElse();
}
```
"case" statements zien er zo uit:
```c#
switch (someExpression)
{

   case 0:
      DoSomething();
      break;

   case 1:
      DoSomethingElse();
      break;

   case 2:
      {
         int n = 1;
         DoAnotherThing(n);
      }
      break;
}
```
Braces mogen nooit als optioneel worden beschouwd zelfs voor single statements worden braces gebruikt. Dit verhoogd de leesbaarheid en de onderhoudbaarheid van de code

```c#
for (int i=0; i<100; i++) { DoSomething(i); }
```

## 1.3 Single line statements
Single line statements kunnen braces bevatten die beginnen en eindigen op dezelfde lijn

```c#
public class Foo
{
   int bar;

   public int Bar
   {
      get { return bar; }
      set { bar = value; }
   }

}
```
## 1.4 Spacing
Spaces verhoogt de leesbaarheid van de code door het verminderen van code density

Hieronder enkele voorbeelden:

### Gebruik één spatie na iedere comma van een functie argument

Goed:
```c#
Console.In.Read(myChar, 0, 1);
```
Fout:
```c#
Console.In.Read(myChar,0,1);
```

### Gebruik géén spaties na openingshaakjes en functie argumenten

Goed:
```c#
CreateFoo(myChar, 0, 1)
```
Fout:
```c#
CreateFoo( myChar, 0, 1 )
```

### Gebruik géén spaties tussen een functienaam en de openings haakjes (Als je dit doet krijg je een baksteen door je raam)

Goed:
```c#
CreateFoo()
```
Fout:
```c#
CreateFoo ()
```

### Gebruik géén spaties tussen blokhaken

Goed:
```c#
x = dataArray[index];
```
Fout:
```c#
x = dataArray[ index ];
```

### Gebruik één spatie voor flow control statements

Goed:
```c#
while (x == y)
```
Fout:
```c#
while(x==y)
```
### Gebruik één spatie voor en na een comparison operators

Goed:
```c#
if (x == y)
```
Fout:
```c#
if (x==y)
```

## 1.5 benamingen
* Gebruik géén Hongaarse notatie
* Gebruik géén prefix voor member variables(m_,s_,i_, etc.)
* Gebruik een prefix variabel voor een private variable (` private string _fooBar `)
* Gebruik camelCasing voor member variables
* Gebruik camelCasing voor parameters
* Gebruik camelCasing voor local variables
* Gebruik PascalCasing voor function, property, event en class names
* Gebruik de prefix "I" voor interfaces
* Gebruik géén prefix voor enums, classes of delegates

de reden voor deze regels (geen hongaarse notering, geen prefix voor member variables, etc.) is om er voor te zorgen dat de source code consistent blijft, en als extraatje blijft de code goed leesbaar

# 2 Reformat tools
Wij maken gebruik van [ReSharper](https://www.jetbrains.com/resharper/)