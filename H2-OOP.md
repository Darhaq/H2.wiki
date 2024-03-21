## 11. Eleven kan skelne mellem override og overload af metoder.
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
    // Overriding the MakeSound method of the base class
    public override void MakeSound()
    {
        Console.WriteLine("Hunden gør.");
    }

    // Overloading the MakeSound method with a different signature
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
        ((Dog)specificDog).MakeSound("knurre"); // Calls the overloaded MakeSound method of the Dog class

        // Output:
        // Dyret giver en generisk lyd
        // Hunden gør.
        // Hunden knurre.
    }
}
```