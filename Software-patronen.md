# Sofware patronen

## Singleton pattern
Een object waarvan er in het complete applicatiegeheugen maar een bestaat.

```csharp

public sealed class Singleton
{
    private static Singleton _instance = null;
    private static readonly object _padlock = new object();

    Singleton()
    {
    }

    public static Singleton Instance
    {
        get
        {
            lock (_padlock)
            {
                if (_instance == null)
                {
                    _instance = new Singleton();
                }
                return _instance;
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
                break;
                case 1:
                break;
                case 2:
                    return new Clerk();
                break;
                case 3:
                default:
                    return new Programmer();
                break;
            }
        }
    }
``` 
[Bron](https://www.dotnetperls.com/factory)
## mvvm

Model view view model is een patroon dat gebruikt word om het model van de view te scheiden en de viewlogica van de view te scheiden zodat de view alleen nog maar de template met de aangeleverde waarden bevat. meer informatie staat [hier](https://blogs.msdn.microsoft.com/msgulfcommunity/2013/03/13/understanding-the-basics-of-mvvm-design-pattern/) beschreven


## Repository pattern

Repository pattern verlegd de verantwoordelijkheid van data opslag naar een locatie. Met als gevolg dat de logica code los gemaakt kan worden van de query code. Deze splitsing zorgt ook voor een betere onderhoudbaarheid van de code

```csharp
public interface Repository<T> {

    List<T> readAll();

    T read(Criteria criteria);

    T create(T entity);

    T update(T entity);

    T delete(T entity);

}
```

## Dependency Injection

Dependency injection verlegd de verantwoordelijkheid van het aanmaken van de klasses

```csharp
public void setService(Service service) {
    // Save the reference to the passed-in service inside this client.
    this.service = service;
}
```

## MVC

Dit geeft een goede scheiding van verantwoordelijkheden
