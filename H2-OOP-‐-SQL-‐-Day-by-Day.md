# Day 1

* **Vækkede vores hukommelse omkring forskellige OOP begreber/termer vi har lært fra gf2, H1 og P1** 
* **Introduktion til vores 4-ugers projekt - Dating appen og hvad kravene var for den**

Der skal udarbejdes en Dating-applikation, som skal kunne følgende:

1. oprette/slette en account/konto. (krav: brug stored procedure).

2. logge ind og logge ud. (Krav: sql injection må ikke kunne ske).

3. oprette/slette profil: beskrive dig selv: alder, højde, vægt og køn (sletning: bare et felt det sættes til 1).

4. foretage søgninger ved hjælp af fx bokse/radio buttons etc.

5. Se resultat af søgninger.

6. kunne ’like’ en person, skrive til en person, samt se hvem, der har ’liked’ en selv. Bemærk: du kan kun skrive til en person hvis I har ’liked’ hinanden, - altså der skal være et match før du kan skrive til en anden person. Det er helt fint hvis korrespondancen foregår asynkront, dvs. skriv (indsætte række på tabel) læs (læs række på tabel).

7. Der skal være en Event på enten: ved like, ved match eller ved besked.

Krav til opgaven

Det er ikke et krav at I opfylder alle punkter for at få 12. (Men det hjælper J )…

Det er et krav at I arbejder med den objektorienterede tankegang, samt at I så vidt muligt kan tænke nogle af fagets målpinde ind i Jeres løsninger. Kan I ikke finde ideer til implementering af nogle af målpindene må I forberede Jer på, at I vil blive spurgt ind til målpindene alligevel…

Det er et krav, at der er udtænkt og brugt en database til løsning af opgaven.

* **Installering af SQL server og opdatering til den nyeste version af Visual Studio**

* **Valg imellem at læse PDF omkring objektorienteret programmering eller arbejde med følgende Ado.NET:**

```SQL
create database adonet_crud

go

use adonet_crud

go

create table Person

(

PersonId int primary key identity(1,1),

FirstName nvarchar(50) not null,

LastName nvarchar(50) not null

)
```

Create (Insert):
```csharp
using System;

using System.Data.SqlClient;

class Program

{

static void Main()

{

string connectionString = "Your_Connection_String_Here";

using (SqlConnection connection = new SqlConnection(connectionString))

{

connection.Open();

// Create (Insert) operation

string insertQuery = "INSERT INTO Person (FirstName, LastName) VALUES (@FirstName, @LastName)";

using (SqlCommand command = new SqlCommand(insertQuery, connection))

{

command.Parameters.AddWithValue("@FirstName", "John");

command.Parameters.AddWithValue("@LastName", "Doe");

int rowsAffected = command.ExecuteNonQuery();

Console.WriteLine($"{rowsAffected} row(s) inserted.");

}

}

}

}
```

Read (Select):
```csharp
using System;

using System.Data.SqlClient;

class Program

{

static void Main()

{

string connectionString = "Your_Connection_String_Here";

using (SqlConnection connection = new SqlConnection(connectionString))

{

connection.Open();

// Read (Select) operation

string selectQuery = "SELECT * FROM Person";

using (SqlCommand command = new SqlCommand(selectQuery, connection))

{

using (SqlDataReader reader = command.ExecuteReader())

{

while (reader.Read())

{

Console.WriteLine($"ID: {reader["ID"]}, FirstName: {reader["FirstName"]}, LastName: {reader["LastName"]}");

}

}

}

}

}

}
```

Update:
```csharp
using System;

using System.Data.SqlClient;

class Program

{

static void Main()

{

string connectionString = "Your_Connection_String_Here";

using (SqlConnection connection = new SqlConnection(connectionString))

{

connection.Open();

// Update operation

string updateQuery = "UPDATE Person SET FirstName = @NewFirstName WHERE LastName = @LastName";

using (SqlCommand command = new SqlCommand(updateQuery, connection))

{

command.Parameters.AddWithValue("@NewFirstName", "UpdatedJohn");

command.Parameters.AddWithValue("@LastName", "Doe");

int rowsAffected = command.ExecuteNonQuery();

Console.WriteLine($"{rowsAffected} row(s) updated.");

}

}

}

}
```

Delete:
```csharp
using System;

using System.Data.SqlClient;

class Program

{

static void Main()

{

string connectionString = "Your_Connection_String_Here";

using (SqlConnection connection = new SqlConnection(connectionString))

{

connection.Open();

// Delete operation

string deleteQuery = "DELETE FROM Person WHERE LastName = @LastName";

using (SqlCommand command = new SqlCommand(deleteQuery, connection))

{

command.Parameters.AddWithValue("@LastName", "Doe");

int rowsAffected = command.ExecuteNonQuery();

Console.WriteLine($"{rowsAffected} row(s) deleted.");

}

}

}

}
```

# Day 2

* **opfølgelse på Objekt orinteret programmerings dokumentet og Ado.NET**
* **Lærer om Stored Procedures og hvad er 5 fordele ved Stored Procedures**
* **Lave Stored Procedures i Ado.NET:**

Stored Procedure for Insert:
```SQL
CREATE PROCEDURE InsertPerson
    @FirstName NVARCHAR(50),
    @LastName NVARCHAR(50)
AS
BEGIN
    INSERT INTO Person (FirstName, LastName)
    VALUES (@FirstName, @LastName);
END
```

Stored Procedure for Select (Read):
```SQL
CREATE PROCEDURE SelectAllPersons
AS
BEGIN
    SELECT * FROM Person;
END
```

Stored Procedure for Update:
```SQL
CREATE PROCEDURE UpdatePerson
    @NewFirstName NVARCHAR(50),
    @LastName NVARCHAR(50)
AS
BEGIN
    UPDATE Person
    SET FirstName = @NewFirstName
    WHERE LastName = @LastName;
END
```

Stored Procedure for Delete:
```SQL
CREATE PROCEDURE DeletePerson
    @LastName NVARCHAR(50)
AS
BEGIN
    DELETE FROM Person
    WHERE LastName = @LastName;
END
``` 

Her kalder man Stored Procedures i koden:

![image](https://github.com/Darhaq/H2/assets/116630093/91ed650f-cd7a-4050-a64e-8eacb4d954a5)

* **Brug af Stored Procedure over Triggers**
* **Video der forklarer delegates, Events og LAMBDA. (Events og LAMBDA spørger han ikke indtil så det valgfrit om vi vil lære om dem i dette forløb)**


# Day 3

* **Brush-up på det fundamentale: Objects, properties, constructors, static, incrementer operator, for structure etc.**

* **Brush-up på: Methods Overloading/Overriding.**

* **Opgave: BananasApplesOranges:**

Program.cs:

```csharp
namespace ConsoleLilleTest
{
    public class Program
    {
        static void Main(string[] args)
        {
            // Creating an Array of type IFruit with 9 slots
            IFruit[] Fruits = new IFruit[9];

            int counter = 0;
            double summation = 0;

            Console.WriteLine("Creating 3 Oranges...");
            Fruits[counter++] = new Orange("Orange 1",  10);
            Fruits[counter++] = new Orange("Orange 2", 20);
            Fruits[counter++] = new Orange("Orange 3", 30);

            Console.WriteLine("Creating 3 Apples...");
            Fruits[counter++] = new Apple("Apple 1", 1);
            Fruits[counter++] = new Apple("Apple 2", 9);
            Fruits[counter++] = new Apple("Apple 3", 10);

            Console.WriteLine("Creating 3 Bananas...");
            Fruits[counter++] = new Banana("Banana 1", 6);
            Fruits[counter++] = new Banana("Banana 2", 4);
            Fruits[counter++] = new Banana("Banana 3", 10);
            Console.WriteLine();

            for (int i = 0; i < Fruits.Length; i++)
            {
                Console.WriteLine($"Hi, my name is {Fruits[i].Name}. My price is {Fruits[i].Price}");
                summation += Fruits[i].Price;
            }

            Console.WriteLine();
            Console.WriteLine($"Overall sum is {summation}");
            Console.ReadLine();
        }
    }
}
```

Apple.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleLilleTest
{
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
}
```

Banana.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleLilleTest
{
    public class Banana : IFruit
    {
        public Banana(String n, double p)
        {
            Name = n;
            Price = p;
        }
        public string Name { get; set; }
        public double Price { get; set; }

        public void SpeakName()
        {
            Console.WriteLine($"My name is: { Name }");
        }
    }
}
```

Orange.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection.Metadata;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleLilleTest
{
    public class Orange : IFruit
    {
        public Orange(String n, double p)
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
}
```

IFruit.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleLilleTest
{
    internal interface IFruit
    {
        string Name { get; set; }
        double Price { get; set; }
        void SpeakName();

    }
}
```

# Day 4

* **Afsluttende databaseteori: Indekser, Sql Injection, Views, Performance og Constraints**
* **ER-diagram**
* **Færdiggørelse af datingdatabasen: db-diagram, indsæt data i tabeller. Test database via CRUD Stored Procedures:**
```SQL
USE master;
IF DB_ID('DatingApp') IS NOT NULL
                    BEGIN
                    ALTER DATABASE DatingApp SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
                    DROP DATABASE DatingApp;
                    END

--Opretter databasen
CREATE DATABASE DatingApp;
go
use DatingApp;
go

--opretter de forskellige tabeller
CREATE TABLE City 
(
    CityID INT PRIMARY KEY,
    CityName NVARCHAR(100) NOT NULL
);

CREATE TABLE Language (
    LanguageID INT PRIMARY KEY,
    LanguageName NVARCHAR(50) NOT NULL
);


CREATE TABLE Interests (
    InterestID INT PRIMARY KEY,
    InterestName NVARCHAR(50) NOT NULL
);


CREATE TABLE Gender (
    GenderID INT PRIMARY KEY,
    GenderName NVARCHAR(10) NOT NULL
);


CREATE TABLE Orientation (
    OrientationID INT PRIMARY KEY,
    OrientationName NVARCHAR(20) NOT NULL
);


CREATE TABLE Person (
    PersonID INT PRIMARY KEY,
    FirstName NVARCHAR(50) NOT NULL,
    LastName NVARCHAR(50) NOT NULL,
    Birthdate DATE,    CityID INT FOREIGN KEY REFERENCES City(CityID),
    GenderID INT FOREIGN KEY REFERENCES Gender(GenderID),
    OrientationID INT FOREIGN KEY REFERENCES Orientation(OrientationID)
);

CREATE TABLE PersonLanguages (
    PersonLanguages INT PRIMARY KEY IDENTITY(1,1),
    PersonID INT NOT NULL,
    LanguageID INT NOT NULL,
    CONSTRAINT UC_PersonLanguages_PersonID_LanguageID UNIQUE(PersonID, LanguageID),
    FOREIGN KEY (PersonID) REFERENCES Person(PersonID),
    FOREIGN KEY (LanguageID) REFERENCES Language(LanguageID)
);

CREATE TABLE PersonInterests (
    PersonInterestsID INT PRIMARY KEY IDENTITY(1,1),
    PersonID INT NOT NULL,
    InterestID INT NOT NULL,
    CONSTRAINT UC_PersonID_InterestsID UNIQUE (PersonID, InterestID),
    FOREIGN KEY (PersonID) REFERENCES Person(PersonID),
    FOREIGN KEY (InterestID) REFERENCES Interests(InterestID)
);

ALTER TABLE PersonLanguages
ADD CONSTRAINT UQ_PersonLanguages_LanguageID UNIQUE (LanguageID, PersonID);
```
* **Video om indekser og deres ydeevne**

# Day 5

* **Se video omkring Enumerables - Grundlaget for LINQ**
* **Man kunne begynde på Blazor hvis man havde lyst, ellers var det bare at arbejde videre med databasen hvis man ikke havde det på plads**
* **11 videoer omkring Blazor**

# Day 6

* **Sikre at alle har en database oppe at kører og lave nogle stored procedures der kan udføre lidt CRUD på databasen. (nåede jeg ikke)**
* **Dag 4 blev gentaget kort** 

# Dag 7

* **Løs snak om hele forløbet og dating appen**
* **Derefter undervisning i Delegates, Anonyme metoder og Lambdas:**
**Delegate example:**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleAppDelegateLambdaEvents
{
    internal class DelegateExampleOne
    {
        delegate void MyDelegate(string s);
        public static void Run()
        {
            MyDelegate mydel = TestFunction;  // This way of adding a method to a delegate actually calls "new Mydelegate(TestFunction)" behind the scenes.
            // So, we call/execute the mydel Delegate, but actually we are running the method(s) that the delegate points to.
            mydel("Hej klasse!");

            // Does not work!!!
            //mydel += TestFunction2;
        }

        // This method satisfies the requirements of the delegate
        public static void TestFunction(string text) 
        {
            Console.WriteLine(text);
        }

        // This method does not qualify to be used be the delegate since it has a return type of int. The Delegate has a return type of void.
        public static int TestFunction2(string text)
        {
            Console.WriteLine(text);
            return 9;
        }
    }
}
```

**Anonyme metoder:**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleAppDelegateLambdaEvents
{
    internal class AnonymousMethods_NoNameFunctions_ExampleOne
    {
        delegate void CountIt();
        public static void Run()
        {
            // Using a Named Method
            CountIt testDel = TestFunction;
            // Using an Anonymous Method. You have to use the keyword DELEGATE.
            testDel += delegate
            {
                for (int i = 0; i < 5; i++)
                {
                    Console.WriteLine(i);
                }
            };
            // Call the delegate.
            testDel();
        }


        static void TestFunction()
        {
            for (int i = 0; i < 5; i++)
            {
                Console.WriteLine(i);
            }
        }
    }
}
```

**Lambdas:**

LambdaExpression.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleAppDelegateLambdaEvents
{
    internal class LambdaExpression
    {
        // It's really called an Expression Lambda :) - ie. it has no body {}

        delegate int CountItDude(int x);
        public static void Run()
        {
            // Different ways to define this Lambda Anonymous Method

            CountItDude myDel = (x) => x + 5; //This one will look at the Delegate and see that it requires an int for its parameter list. It will also see the return type - and return it.
            myDel += x => x + 5;                // Same as above just without the parenthesis.
            myDel += (int x) => x + 5;          // Same here, just fully described with the type of the parameter
            myDel += (int x) =>                 // This one we just turned into a Statement Lambda -> the next topic. And so it can no longer infer that it should return a value. So we do it ...
            {
                return x + 5;
            };

            // It will run all 4 lambdas, but only return the return-value of the last Lambda hooked up inside the Delegate.
            int result = myDel(10);

            // Result should be 15
            Console.WriteLine(result);
        }

        // This it how a Named Method implementation would look like.
        public static int CounterDudeFunction(int x)
        {
            return x + 5;
        }
    }
}
```

LambdaStatement.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleAppDelegateLambdaEvents
{
    internal class LambdaStatement
    {
        // It's really called a Statement Lambda :) - ie. it has a body {} because it can hold more than one statement.

        delegate int CountItDude(int x);
        delegate void DontCount();
        public static void Run()
        {
            DontCount otherDel = () =>
            {
                Console.WriteLine("Hi - i am using the DontCount delegate");
            };

            otherDel();

            CountItDude myDel = (int x) =>                 // It cannot infer that it should return a value. You can remove the "int" type. It can infer the type via the Delegate.
            {
                return x + 5;                               // We have to put in the return keyword if the Delegate requires it.
            };

            int result = myDel(10);

            // Result should be 15
            Console.WriteLine(result);
        }

        // This is what it would look like if you would go an implement the CountIdDude Delegate as a Named Method.
        public static int Lookalike(int x)
        {
            return (x + 5);
        }
    }
}
```

# Day 8

* **Events, interface- igen, method overriding**

**Interfaces:**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

// INTERFACES AND ABSTRACT CLASSES: https://www.youtube.com/watch?v=IQpss9YAc4g
// Af og til har du brug for at gruppere dine objekter baseret på HVAD DE KAN
// og IKKE PÅ HVEM DE NEDARVER FRA! ... INTERFACES lader dig arbejde med
// alle slags objekter, SOM KAN UDFØRE ARBEJDET - DVS. OBJEKTER SOM HAR IMPLEMENTERET den
// ønskede funktionalitet (et bestemt Interface!!). Med andre ord kan man via Interfaces
// gruppere objekter, som har vidt forskellige arvehierarkier - efter noget de kan...
//En klasse, der "nedarver" fra et
// Interface, indgår en kontrakt, der kræver, at klassen implementerer alt fra det pågældende Interface...
// INTERFACES bruges til at bygge 'loosely-coupled applications'.

namespace Interfaces_Sword_And_Axe
{
    class Program
    {
        // Interfaces bruger ikke access mofifyers, som fx; public, private osv.

        interface IITem
        {
            // Interfaces tillader ikke fields. Fields skal erstattes af Properties...
            string name { get; set; }
            int goldValue { get; set; }
            // Metoder; der angives kun metodernes signatur...
            void Equip();
            void Sell();
        }

        interface IDamagable
        {
            int durability { get; set; }
            void TakeDamage(int _amount);
        }

        // Bemærk: kun sværdet implementerer dette Interface...
        interface IPartofQuest
        {
            void TurnIn(); // kun en enkelt metode i dette interface
        }

        // Implementer et Interface (ligesom almindelig klassenedarvning)...
        // Interfaces giver mulighed for en form for multiple nedarvning, hvilket ikke
        // er muligt med klassenedarvning.- Der kan kun nedarves fra en base class.

        class Sword : IITem, IDamagable, IPartofQuest
        {
            public string name { get; set; }
            public int goldValue { get; set; }
            public int durability { get; set; }
            public void Equip()
            {
                Console.WriteLine(name + " equipped");
            }

            public void Sell()
            {
                Console.WriteLine(name + " sold for " + goldValue + " imaginary dollars");
            }

            public void TakeDamage(int _dmg)
            {
                durability -= _dmg;
                Console.WriteLine(name + " damaged by " + _dmg + ". It now has a durability of " + durability);
            }

            public void TurnIn()
            {
                Console.WriteLine(name + " turned in.");
            }

            // Vi laver lige en Constructor
            public Sword(string _name)

            {
                name = _name;
                goldValue = 100; // vi sætter også en startværdi her - til 100 imaginære USD
                durability = 30; // og her til 30.
            }

        }

        // jeg kopierede lige sværdet for hurtigt at lave en økse (axe). Ændrede så et par småting

        class Axe : IITem, IDamagable
        {
            public string name { get; set; }
            public int goldValue { get; set; }
            public int durability { get; set; }
            public void Equip()
            {
                Console.WriteLine(name + " equipped");
            }
            public void Sell()
            {
                Console.WriteLine(name + " sold for " + goldValue + " imaginary dollars");
            }

            public void TakeDamage(int _dmg)
            {
                durability -= _dmg;
                Console.WriteLine(name + " damaged by " + _dmg + ". It now has a durability of " + durability);
            }
            // Vi laver lige en Constructor
            public Axe(string _name)
            {
                name = _name;
                goldValue = 70; // vi sætter også en startværdi her - til 70 imaginære USD
                durability = 50; // og her til 50.
            }
        }

        static void Main(string[] args)

        {
            // Instantier et objekt af typen Sword
            Sword sword = new Sword("Sword of Destiny");
            sword.Equip();
            sword.TakeDamage(20);
            sword.Sell();
            Console.WriteLine(); // bare lige for at opdele udskrift med en linie
            // Nyt objekt
            Axe axe = new Axe("Fury Axe");
            axe.Equip();
            axe.TakeDamage(10);
            axe.Sell();
            Console.WriteLine(); // Mer mellemrum

            // Create an inventory
            IITem[] inventory = new IITem[2]; // Array af IItems. Størrelse på 2
            inventory[0] = sword;
            inventory[1] = axe;
            // Loop igennem og turnIn alle quest items
            for (int i = 0; i < inventory.Length; i++)
            {
                // kun hvis ITem er objekt, der implementerer IPartOFQuest Interfacet, vil det blive overført til variablen.
                // Implementer ITem ikke IParsOfQuest Interfacet, sker der intet...
                IPartofQuest questItem = inventory[i] as IPartofQuest; // Forsøger at ´konvertere et IITem objekt til
                // IPartofQuest object

                if (questItem != null)
                {
                    questItem.TurnIn();
                }

            }

            Console.ReadKey();

        }

    }
}
```

**Events:**

Program.cs:

```csharp
namespace consoleEventsByMosh
{
    class Program
    {
        // Events and Delegates in C#
        // Link to video: https://www.youtube.com/watch?v=jQgwEsJISy0&t=434s
        // At video time apprx: 23/32.03 this example is improved... You can take a look in the video if you want!

        static void Main(string[] args)
        {

            var video = new Video() { Title = "Video 1" };
            var videoEncoder = new VideoEncoder();  // publisher
            var mailService = new MailService();    // Subscriber
            var messageService = new MessageService();  // one one subscriber

            // Notice when subscribing we are not making a call to OnVideoEncoded there fore we do not use any parenthesis here...
            videoEncoder.VideoEncoded += mailService.OnVideoEncoded;  // Subscribe by giving the name of the method handler in the subscriber
                                                                      // to the event in the publisher
            videoEncoder.VideoEncoded += messageService.OnVideoEncoded;


            videoEncoder.Encode(video); // Make sure that the event is eventually fired (by doing an encoding of a video :) )

            Console.ReadLine();
        }
    }

}
```

MailService.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace consoleEventsByMosh
{
    internal class MailService
    {
        // Create an event handler method that conforms to the delegate signature.
        // (with events the signature is both the number and types of the arguments.... 
        // AND the return type (which (the return type) is not part of the signature when talking about Method Overloading

        public void OnVideoEncoded(object source, EventArgs e)
        {
            // We just simulate a mail being sent by using the console.writeline method
            Console.WriteLine("MailService: Sending an email...");
        }

    }
}
```

MessageService.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace consoleEventsByMosh
{
    internal class MessageService
    {
        public void OnVideoEncoded(object source, EventArgs args)
        {
            // Simulation a message being sent
            Console.WriteLine("MessageService: Sending a text message...");
        }

    }
}
```

Video.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace consoleEventsByMosh
{
    internal class Video
    {
        public string Title { get; set; }
    }
}
```

VideoEncoder.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace consoleEventsByMosh
{
    internal class VideoEncoder
    {
        // In order for this class to fire an Event when the video is encoded, we need
        // to follow 3 steps:
        // 1- Define a delegate, ie. the contract between the Publisher and the Subscriber (between the sender and the receiver)
        // 2- Define an event based ont that delegate
        // 3- Raise (or publish) the event. We need at method that is responsible for this Raising...

        // Ad 1)
        public delegate void VideoEncodedEventHandler(object source, EventArgs args);
        // Ad 2)
        public event VideoEncodedEventHandler VideoEncoded;


        public void Encode(Video video)
        {
            Console.WriteLine("Encoding Video...");
            Thread.Sleep(3000);
            // Ad 3,5 :) Call the method and notify the subscribers
            OnVideoEncoded();
        }

        // Ad 3)
        // In .Net there is a convention that the Event Publisher Method should be protected and virtual and void
        // THe name should start with 'On' and the rest of the name should refer to the Event name...
        protected virtual void OnVideoEncoded()
        {
            // First we check if there are any subscribers, then we call Events subscribers... if any
            // the EventArgs.Empty here just signals that we do not want to send any additional data other ther the source ('this')
            if (VideoEncoded != null)
                VideoEncoded(this, EventArgs.Empty);
        }

    }
}
```

**Method Overriding:**

Program.cs:

```csharp
using Overriding2;
using System;

namespace consOverride
{
    class Program
    {
        static void Main(string[] args)
        {

            // Testing the Member Overriding:
            // ******************************

            // Example 1
            // SubClass obj1 = new SubClass();
            // obj1.doSomething();                 // result will be message from both parent and sub class....

            // Example 2
            // Surprisingly enough the method of the sub class will be called!
            // Why? the C# Compiler will look for and use the "lowest decending" edition of the method...
            // BaseClass obj1 = new SubClass();
            // obj1.doSomething();

            // Example 3 - Using the BaseCLass only!
            // BaseClass obj1 = new BaseClass();
            // obj1.doSomething();


            Console.ReadLine();
        }

        // Member Overriding - Overriding Methods:
        // ***************************************
        // VIRTUAL: tells the compiler that this method can be overridden by derived classes...
        // fx.: public virtual int myFunction() { ... }     is declared in the Base Class (parent class)
        //
        // OVERRIDE: tells the compiler that this method is overriding the same named method in the Base Class...
        // fx.: public override int myFunction() { ... }    is declared in the derived class (sub class)
        //
        // BASE: in the subclass, calls the base class' method ( in the Parent Class ).
        // fx.: base.myFunction()
        // Examples are written in Class files of their own...(Look in your Solution Explorer Window for those...)

    }
}
```

BaseClass.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Overriding2
{
    public class BaseClass
    {
        public virtual void doSomething()
        {
            Console.WriteLine("This is the base class saying hi!");
        }
    }
}
```

SubClass.cs:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Overriding2
{
    public class SubClass : BaseClass
    {
        public override void doSomething()
        {
            base.doSomething();
            Console.WriteLine("This is the SubCLass saying hi!");
        }
    }
}
```

* **Frivillig Hotelopgave**

# Day 9

* **UML klassediagram**
* **UML Use Case diagram**
* **Domænemodel**

# Day 10

* **Sikre at alle har en Dating Database, som kan tages i brug når vi starter med Blazor.**
* **Når vi mødes igen skal vi bruge Blazor på .Net8. .Net8 har stor indvirkning på Blazor Server og Blazor WebAssembly**