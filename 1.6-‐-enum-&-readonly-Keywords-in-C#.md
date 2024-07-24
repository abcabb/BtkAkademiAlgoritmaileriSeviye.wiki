# enum

![image](https://github.com/user-attachments/assets/d2b8c6ff-6edb-4b78-b0bf-d95f5eeb64d4)

```
public enum DaysOfWeek
{
    Sunday,
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday
}
```

![image](https://github.com/user-attachments/assets/cd00d0f7-df84-4e22-b7d7-c62de6e6b823)

```
public class Program
{
    public static void Main()
    {
        DaysOfWeek today = DaysOfWeek.Wednesday;
        Console.WriteLine($"Today is {today}.");

        // Using an enumeration in a switch statement
        switch (today)
        {
            case DaysOfWeek.Sunday:
                Console.WriteLine("Relax, it's Sunday!");
                break;
            case DaysOfWeek.Monday:
                Console.WriteLine("Back to work!");
                break;
            case DaysOfWeek.Wednesday:
                Console.WriteLine("Midweek!");
                break;
            default:
                Console.WriteLine("Just another day.");
                break;
        }
    }
}
```

![image](https://github.com/user-attachments/assets/a87d1f73-e676-4c22-8e0a-d9373b177cf8)

```
public enum HttpStatusCode
{
    OK = 200,
    Created = 201,
    Accepted = 202,
    NoContent = 204,
    BadRequest = 400,
    Unauthorized = 401,
    Forbidden = 403,
    NotFound = 404
}
```

# readonly

![image](https://github.com/user-attachments/assets/09f39095-d1c7-47ef-9815-c8518e68851b)

```
public class Example
{
    // Assigning a value at the time of declaration
    public readonly int X = 10;

    // Assigning a value in the constructor
    public readonly int Y;

    // Constructor
    public Example(int y)
    {
        Y = y;
    }

    // Method to display the values
    public void DisplayValues()
    {
        Console.WriteLine($"X: {X}, Y: {Y}");
    }
}

public class Program
{
    public static void Main()
    {
        // Creating an instance of Example with Y value 20
        Example example = new Example(20);
        example.DisplayValues();

        // This will cause a compile-time error because readonly fields cannot be modified
        // example.X = 30;
        // example.Y = 40;
    }
}
```

![image](https://github.com/user-attachments/assets/fa4fe29d-0502-4bf3-ada6-943a9fdd263b)

```
public class Example
{
    public readonly string Name;

    public Example(string name)
    {
        Name = name;
    }
}

public class Program
{
    public static void Main()
    {
        Example example = new Example("John");
        Console.WriteLine(example.Name);

        // This will cause a compile-time error because the reference is readonly
        // example.Name = "Doe";
    }
}
```

![image](https://github.com/user-attachments/assets/0bd46c92-7f08-43e2-a566-8fea63148c93)

```
public class Example
{
    public readonly List<int> Numbers;

    public Example()
    {
        Numbers = new List<int> { 1, 2, 3 };
    }

    public void ModifyNumbers()
    {
        // You can modify the contents of the list
        Numbers.Add(4);
    }
}

public class Program
{
    public static void Main()
    {
        Example example = new Example();
        example.ModifyNumbers();

        foreach (var number in example.Numbers)
        {
            Console.WriteLine(number);
        }

        // This will cause a compile-time error because the reference is readonly
        // example.Numbers = new List<int>();
    }
}
```

![image](https://github.com/user-attachments/assets/fde665d9-c3fd-4ebe-9e24-5c21f0ab51d7)
