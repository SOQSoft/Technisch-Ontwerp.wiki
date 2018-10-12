# Architecture diagram
![design](https://raw.githubusercontent.com/SOQSoft/Technisch-Ontwerp/master/macro_level_design.svg?sanitize=true)



# Sofware patronen

## singleton pattern
Een object waarvan er in het complete applicatiegeheugen maar een bestaat.

```csharp

public sealed class Singleton
{
    private static Singleton instance = null;
    private static readonly object padlock = new object();

    Singleton()
    {
    }

    public static Singleton Instance
    {
        get
        {
            lock (padlock)
            {
                if (instance == null)
                {
                    instance = new Singleton();
                }
                return instance;
            }
        }
    }
} 
```
[bron](http://csharpindepth.com/Articles/General/Singleton.aspx)

## Factory pattern
Een factory is een klasse die vanuit een waarde, een speciaal voorgedefinieerd object aanmaakt. Het wordt vaak gebruikt bij klassen die veel verschillende properties en of subklasses heeft.

```csharp
using System;

class Program
{
    abstract class Position
    {
        public abstract string Title { get; }
    }

    class Manager : Position
    {
        public override string Title
        {
            get
            {
                return "Manager";
            }
        }
    }

    class Clerk : Position
    {
        public override string Title
        {
            get
            {
                return "Clerk";
            }
        }
    }

    class Programmer : Position
    {
        public override string Title
        {
            get
            {
                return "Programmer";
            }
        }
    }

    static class Factory
    {
        /// <summary>
        /// Decides which class to instantiate.
        /// </summary>
        public static Position Get(int id)
        {
            switch (id)
            {
                case 0:
                    return new Manager();
                case 1:
                case 2:
                    return new Clerk();
                case 3:
                default:
                    return new Programmer();
            }
        }
    }
``` 
[Bron](https://www.dotnetperls.com/factory)
## mvvm

Model view view model is een patroon dat gebruikt word om het model van de view te scheiden en de viewlogica van de view te scheiden zodat de view alleen nog maar de template met de aangeleverde waarden bevat. meer informatie staat [hier](https://blogs.msdn.microsoft.com/msgulfcommunity/2013/03/13/understanding-the-basics-of-mvvm-design-pattern/) beschreven