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

# 16. Eleven kan designe en simpel domænemodel baseret på best practice.

Det er næsten det samme som et UML klassediagram så hvis man kan udarbejde den ene så kan man designe det andet.

# 17. Eleven kan redegøre for betydningen af løs kobling og afhængigheder mellem moduler.

**Løs kobling:**

Jeg har adskilt UI-komponenter som Razor-sider fra min forretningslogik og datalaget. For eksempel er mine Razor-sider (Create.razor, Delete.razor, osv.) adskilt fra mine services og datamodeller.

![image](https://github.com/Darhaq/H2/assets/116630093/f31f2e90-f513-4aa9-861a-9cd40716de2f)

Brugen af Dependency Injection (DI) i Razor-siderne, f.eks. @inject, gør det muligt at indsætte afhængigheder fra tjenester i komponenterne, hvilket løser koblingen mellem dem.

![image](https://github.com/Darhaq/H2/assets/116630093/562d70e4-b944-4044-aaf4-cbc335351b5e)

Jeg har oprettet en UserService, der håndterer brugerrelaterede operationer. Dette adskiller logikken for brugerhåndtering fra UI-laget, hvilket er et skridt i retning af løs kobling.

![image](https://github.com/Darhaq/H2/assets/116630093/e7013dd9-1054-4c29-adc0-42b529ebdf51)

![image](https://github.com/Darhaq/H2/assets/116630093/6bbe7ac1-e543-48db-9cb2-7091ab6eb2c6)

**Afhængigheder mellem moduler:**

Jeg har afhængigheder mellem Razor-sider og tjenester som UserService og DbContext. Dette tillader Razor-siderne at bruge tjenesterne til at udføre operationer som login, oprettelse og visning af brugere.
Der er en afhængighed mellem databaselaget (DbContext) og datamodeller som Person, City osv. Dette tillader DbContext at udføre CRUD-operationer på databasen ved hjælp af EF Core.

# 18. Eleven kan udføre asynkron programmering med threads, herunder anvende forskellige thread klasser.

```csharp
using System.Threading.Tasks;

public class UserService
{
    public async Task<bool> LoginUserAsync(string username, string password)
    {
        // Simulerer en asynkron loginoperation, f.eks. en databaseforespørgsel
        await Task.Delay(1000); // Simulerer en forsinkelse på 1 sekund

        // Simulerer en succesfuld login
        return true;
    }
}

public class LoginModel
{
    private readonly UserService _userService;

    public LoginModel(UserService userService)
    {
        _userService = userService;
    }

    public async Task<bool> LoginAsync(string username, string password)
    {
        // Kalder den asynkrone loginmetode i UserService
        return await _userService.LoginUserAsync(username, password);
    }
}
```

# 19. Eleven kan redegøre for grundlæggende problemstilling med Thread Safety og Atomic State.

**Thread Safety:**

* Thread Safety refererer til evnen af en softwarekomponent til at fungere korrekt, når den bruges af flere tråde samtidigt. Hvis en komponent er trådsikker, betyder det, at dens adfærd forbliver korrekt, selv når flere tråde samtidigt forsøger at bruge den.
* Problemer med trådsikkerhed opstår normalt, når flere tråde forsøger at ændre delt tilstand på samme tid, hvilket kan føre til uforudsigelige resultater eller inkonsistente data.

**Atomic State:**

* Atomicitet refererer til udeleligheden af en operation, hvilket betyder at operationen udføres som en enkelt, udelelig enhed. Hvis en operation er atomisk, vil den enten blive udført fuldstændigt eller ikke overhovedet, uden at nogen tråde kan se den i en delvis udført tilstand.
* I multitrådede miljøer er det vigtigt, at operationer, der ændrer delt tilstand, er atomiske for at undgå race conditions, hvor flere tråde forsøger at ændre den samme tilstand på samme tid.

# 20. Eleven kan redegøre for mulighederne ved at anvende anonyme metoder og Lambda metoder.

**Eksempel på anonymt metode:**

```csharp
// Definerer et anonymt metode
EventHandler handler = delegate(object sender, EventArgs e)
{
    Console.WriteLine("Anonym metode blev kaldt.");
};

// Tilføjelse af anonymt metode til event handler
button.Click += handler;
```

```csharp
// Definerer et lambda-udtryk
Action<string> greet = (name) => Console.WriteLine($"Hello, {name}!");

// Brug af lambda-udtryk
greet("John");
```

Både anonyme metoder og lambda-udtryk giver udviklere mulighed for at skrive mere fleksibel og udtryksfuld kode ved at tillade definerede funktioner på stedet, uden behov for at deklarere separate metoder. De er især nyttige i situationer, hvor funktioner bruges som parametre til metoder eller hvor der kræves en hurtig og midlertidig funktion.