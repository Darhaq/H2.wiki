# 11. Eleven kan skelne mellem override og overload af metoder.
```csharp
using System;

public class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("Dyret giver en generisk lyd.");
    }
}

public class Dog : Animal
{
    // Overriding af MakeSound-metoden for basisklassen
    public override void MakeSound()
    {
        Console.WriteLine("Hunden gør.");
    }

    // Overloading af MakeSound-metoden med en anden signatur
    public void MakeSound(string specificSound)
    {
        Console.WriteLine($"Hunden {specificSound}.");
    }
}

class Program
{
    static void Main(string[] args)
    {
        Animal genericAnimal = new Animal();
        Animal specificDog = new Dog();

        genericAnimal.MakeSound(); // Kalder MakeSound-metoden i Animal-klassen
        specificDog.MakeSound();   // Kalder den overridet MakeSound-metode i Dog-klassen
        ((Dog)specificDog).MakeSound("knurre"); // Kalder den overloadet MakeSound-metode i Dog-klassen

        // Output:
        // Dyret giver en generisk lyd
        // Hunden gør.
        // Hunden knurre.
    }
}
```

# 12. Eleven kan begrunde valget af "access modifiers"/virkefelter.
![image](https://github.com/Darhaq/H2/assets/116630093/f36b5db7-9215-41fe-a5cc-39f8cfe3afb3)

![image](https://github.com/Darhaq/H2/assets/116630093/39fb9840-d550-42da-9bb2-2d98141a17ab)

**Interface (IFruit):**

**Public Access Modifier:** Interfacet **'IFruit'** er offentligt tilgængeligt, hvilket betyder, at det kan bruges af andre klasser i og uden for din nuværende kodebase.

**Private Access Modifier for Fields (Name og Price):** Felterne Name og Price i mine frugtklasser er markeret som private. Dette begrænser adgangen til disse felter kun inden for klassen selv.

**Klasser (Apple, Banana, Orange):**

**Public Access Modifier for Properties/klasser (Name og Price og de forskellige frugter):** Egenskaberne Name og Price er offentligt tilgængelige, hvilket betyder, at de kan læses og skrives af andre klasser. Dette giver eksterne klasser mulighed for at få adgang til og manipulere disse egenskaber, hvilket er hensigtsmæssigt i dette tilfælde, da vi ønsker at give adgang til oplysninger om frugten.

# 13. Eleven kan oprette og implementere et selvudviklet interface.
```csharp
internal interface IFruit
{
    string Name { get; set; }
    double Price { get; set; }
    void SpeakName();
}
```

```csharp
public class Apple : IFruit
{
    public Apple(String n, double p)
    {
        Name = n;
        Price = p;
    }
    public string Name { get; set; }
    public double Price { get; set; }

    public void SpeakName()
    {
        Console.WriteLine($"My name is: {Name}");
    }
}
```

# 14. Eleven kan benytte funktion pointer/callback.
```csharp
using System;

public class Program
{
    public static void Main(string[] args)
    {
        // Kald af en metode, der tager en callback-funktion som parameter
        ProcessData("Hello World", DisplayMessage);
    }

    // Metode der tager en callback-funktion som parameter
    public static void ProcessData(string data, Action<string> callback)
    {
        // Gør noget med data
        string processedData = data.ToUpper();

        // Kald callback funktionen med det behandlede data
        callback(processedData);
    }

    // Callback funktionen, som vil blive kaldt af ProcessData
    public static void DisplayMessage(string message)
    {
        Console.WriteLine("The processed data is: " + message);
    }
}
```

I dette eksempel er **DisplayMessage**-metoden sendt som en callback til **ProcessData**-metoden, og **ProcessData**-metoden kalder derefter denne callback med det behandlede data. Når du kører dette program, vil du se outputtet:

Output:

**The processed data is: HELLO WORLD**

# 15. Eleven kan udarbejde UML klassediagrammer.

Følgende er min initiale UML klassediagram for min dating app der viser et oversigt af forskellige klasser samt et login og register model plus relation mellem de forskellige klasser:

![image](https://github.com/Darhaq/H2/assets/116630093/330b7764-ed9d-48e3-80a2-000576796227)

