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
Delegate example:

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

Anonyme metoder:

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

Lambdas:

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

LambdaStatement:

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

