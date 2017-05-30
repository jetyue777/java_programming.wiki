# Variables:   
## 8 primitive Java Programming Variables:   
int 32 bits value   
short 16 bits value   
long 64 bits value   
double   
float   
char 16 bits unicode
boolean 
byte 8 bits of data

# String:
non primitive type, actually a class or a type of object (String) uppercase

# Getting User Input:
Scanner input = new Scanner(System.in);

String line = input.nextLine();   
int num = input.nextInt();   

# Array:
int[] values;   (integer array) values is a reference type to the integer array   
values = new int[3];  point this reference at the new integer array created with 3 items with default value 0
int[] numbers = {5, 6, 7};

# Classes and Objects:   
## Public class   
Class name must match file name   
A class is a template or blueprint for creating object   

## classes can contain 1. Data (or state) 2. Subroutines (methods)
    class Person {
        //Instance variables (data or "state")
        String name;
        int age;
    
        //Classes can contain
    
        //1. Data
        //2. Subroutines (methods)
    }
    
    public class Application {
    
        public static void main(String[] args) {
    
            Person person1 =  new Person();
    
            person1.name = "Jet Yue";
            person1.age = 15;
    
            Person person2 = new Person();
            person2.name = "Renee";
            person2.age = 11;
        }
    }

# Methods/Subroutines:   
Methods should always start with lower case letter (except constructor)   

    `class Person {   `
        `// Instance variables (data or "state")`
        `String name;`
        `int age;`
    
        `// Class can contain 1 Data 2 Subroutines (methods)`
        `public void speak() {`
            `System.out.println("My name is: " + this.name + " and my age is: " + this.age);`
            `//this is redundant here, not needed`
        `}`
    
    `}`

# Getters and Return Values:   
void before function name means method does not return anything    
int functionName() { return 3; }   

### Getters   
Methods that returns private data of a class instance.   
int getAge() { return name; //or return this.name;}

# Method Parameters:   
Pass data to the methods:   
    `public void speak(String text) {`
        `System.out.println(text);`
    `}   `

# Setters and "this":   
Settter methods to set internal class instance data (usually private data)    
### Encapsulate the data - Encapsulation:   

    public void setName(String name) {//local variable here (name) masks the instance variable, so use "this"
        this.name = name;
    }   
Within an instance method or a constructor, this is a reference to the current object — the object whose method or constructor is being called. You can refer to any member of the current object from within an instance method or a constructor by using this.    
### "this" is mainly used in setters when ambiguity happens    
(local scope variable with the same name as class instance variable)   

# Constructors:   
### Special method that gets run every time you create a instance of the class.   
        Person person1 = new Person(); //runs Person constructor

### Constructors does not have return type, and name need to match the name of the class. First letter capital   
  
    class Person {
        public Person() {
            System.out.println("inside Person constructor");
        }

### Constructor is used for initialization of instance variables, and you can have multiple constructors in ONE class   
Java automatically select the right constructor depending on the parameters passed in.   
Able to call one constructor within another.   

    class Person {
        public Person() {
            this("bob"); //Calling constructor within a constructor need to be at the first line
            System.out.println("inside Person constructor");
        }

        public Person(String name) {
            this(28);
            this.name = name;
        }

        public Person(int age) {
            this.age = age;
        }   


# Static and Final key word   
Most class instance member variables are declared as private or protected.   
### Static member variables belong to the class and there's only one copy;   
does not belong to each instance of the class.    
    class Person {
    
        // Instance variables (data or "state")
        private String name;  //instance variable 
        private int age;
    
        public static String description;  //class variable   
can use static variable to set id for each instance object   

### Static methods belongs to the class itself, only one copy. Can not access instance data   
### Instance methods can access static data/variables    
### One common use of Static methods is         System.out.println(Math.PI);   
Constant variables have upper case letters   
### Final is Java's constant   
    public static final double PI = 3.14159265358979323846;    


# String Builder, String Buffer, String Formatting:   
### StringBuilder (not thread safe) is a more memory efficient way of appending text than "+"   
### StringBuff is the thread safe version of StringBuilder   
if create multithread version, then use StringBuffer.   

# toString Method:    
### all object has the "Object" class as the ultimate parent   
class instance object inherit "Object" class methods, and "toString" is one of them.   

# Inheritance:   
### Child class inherits from Parent class by using "extends" keywords   
    public class Car extends Robot {
        public void wipeWindShield() {
            System.out.println("Wiping windshields.");
        }
    }
child class instance can use parent class methods   
child class instance can override parent class methods   
Don't override variables   

# Packages:   
###Packages performs two functions:   
1. Organize your code 2. Detect duplicate class names inside same package   
###Package name is lower case:   
Package statement should always be the first part of the file.   

    package ocean;
    
    
    public class Fish {
    }   

To use packaged class inside another class, need to import:   
`import ocean.Fish;`   

Packages are hierarchical in Java, so we can have packages inside packages.   
Subpackages are separated by dots.   

###There is a convention in Java to create world wide UNIQUE package names (no conflict when people use your package)   
eg. com.td.dcts.eso.td-eso-wealth-experience   


# Interface:   
Start with upper case letter.   
### Interface can not have any code body. Only contains function declaration, not function definition.  
Interface need to be implemented by class to use the methods inside, and a class can implement any number of interfaces.   
 Class can extend ONE parent class, but can implement as many.   

     public interface Info {
        public void showInfo();
    
    }
    public class Machine implements Info{
        private int id = 7;
    
        public void start() {
            System.out.println("Machine started!");
        }
    
        @Override
        public void showInfo() {
            System.out.println("Machine id is: " + id);
        }
    }

------------------------------------------------------------------------------
        Info info1 = new Machine();
        info1.showInfo();

        Info info2 = new Person();
        info2.showInfo();

#Public, Private, Protected function:   
Access level modifiers/Access specifiers:  
### public means you can access the variable/method anywhere.   

    public class Plant {
        
        //bad practice
        public String name;
    
        public Plant() {
            name = "Freddy";
        }
    }
bad practice above. We usually want to hide/encapsulate instance variable from the world. And only allow people access it through methods.    

### private   
only accessible within the class itself.   

### protected   
only accessible within the class itself, child extended classes AND anywhere in the same package.   

### no access specifier   
`int height; //inside class`   
package level visibility    


# Polymorphism:   
object oriented concept (many shapes)   
if you have a child class instance of a parent class, you can always use the child class anywhere as you would use the parent class   
    
    public class App {
        public static void main(String[] args) {
    
            Plant plant1 = new Plant();  //parent class
            Tree tree = new Tree();  //child class
    
            Plant plant2 = plant1;
            Plant plant3 = tree;
            plant3.grow(); //runs grow() method in tree class (grow need to be in both class)
        }
    
    
    }   


# Encapsulation and the API Docs:   
encapsulate private instance variable inside class and expose public API for other class to use outside this class.   
Set or Get to private instance variable outside the class, then need to use getters and setters.   

### General Rule Is:   
1. You want to make everything(data and methods) you can private in a class, if you can't make it private,   
2. If need to be accessible inside a child class, then make it protected.   
3. Finally, if you want your end user to be able to use, make it public, but not to make data public except constant (static)   
The idea is to avoid creating cross linkage between class (tightly coupled). only with a few methods that are public that don't change very often   
Hide away the implementation details of your class.   
API document usually only shows public methods because end use can not use private methods of a class.   


# Casting Numerical Values:   
        double d = 3.33;
        int i = (int)d;
        System.out.println(i);  //outputs 3    

# Upcasting and Downcasting:    
  
public static void main(String[] args) {

        Machine machine1 = new Machine();  //parent class, has snap method

        Camera camera1 = new Camera();  //child class, has start and snap method

        machine1.start();
        camera1.start();
        camera1.snap();

        //Upcasting
        Machine machine2 = camera1;
        machine2.start();  //works
        //error: machine2.snap();

        //Downcasting
        Machine machine3 = new Camera();
        Camera camera2 = (Camera)machine3;
        camera2.start();
        camera2.snap();

        // Doesn't work --- runtime error
        //Exception in thread "main" java.lang.ClassCastException: Machine cannot be cast to Camera
        Machine machine4 = new Machine();
        Camera camera3 = (Camera)machine4;
        camera3.start();
        camera3.snap();
    }
### Upcasting is safe, guaranteed by polymorphism    

# Generics:   
### A generic class is a class that can work with different objects, and you specify what type of object it can work with when you create object from the class.    
`public class ArrayList<E> extends AbstractList<E>`
        `implements List<E>, RandomAccess, Cloneable, java.io.Serializable`    


    public static void main(String[] args) {

        ////////////////Before Java 5 ////////////////////
        ArrayList list = new ArrayList();
        list.add("apple");
        list.add("banana");
        list.add("orange");

        String fruit = (String) list.get(2);
        System.out.println(fruit);

        //Generics is introduced (modern style)
        ArrayList<String> strings= new ArrayList<>();

        strings.add("cat");
        strings.add("dog");
        strings.add("bill");

        String animal = strings.get(1);
        System.out.println(animal);

        //////////////There can be more than one type argument////////////
        HashMap<Integer, String> map = new HashMap<>();

    }   

# Generics and Wildcards:   

### ? is the wildcard   
ArrayList<?> means ArrayList of unknown type   
    import java.util.ArrayList;
    
    class Machine {
    
        @Override
        public String toString() {
            return "I am a machine";
        }
    
        public void start() {
            System.out.println("Machine starting.");
        }
    
    }
    
    class Camera extends Machine {
        @Override
        public String toString() {
            return "I am a camera";
        }
    
        public void snap() {
            System.out.println("snap!");
        }
    }
    
    public class App {
    
        public static void main(String[] args) {
    
            ArrayList<Machine> list1 = new ArrayList<Machine>();
    
            list1.add(new Machine());
            list1.add(new Machine());
    
            ArrayList<Camera> list2 = new ArrayList<Camera>();
    
            list2.add(new Camera());
            list2.add(new Camera());
    
            showList(list2);
            showList2(list1);
            showList3(list1);
        }
    
        //ArrayList of child class is not a subclass of the ArrayList of parent class
        //ArrayList of camera is not a subclass of ArrayList of Machine
        //extends Machine is the upper bound
        public static void showList(ArrayList<? extends Machine> list) {
            for (Machine value : list) {
                System.out.println(value);
                value.start();
            }
    
        }
    
        public static void showList2(ArrayList<? super Camera> list) {
            for (Object value : list) {
                System.out.println(value);
            }
        }
    
        public static void showList3(ArrayList<?> list) {
            for (Object value : list) {
                System.out.println(value);
            }
        }
    
    
    }

# Anonymous Classes:    
    class Machine {
        public void start() {
            System.out.println("Starting machine ...");
        }
    }
    
    interface Plant {
        public void grow();
    }
    
    public class App {
    
        public static void main(String[] args) {
    
            // This is equivalent to creating a class that "extends"
            // Machine and overrides the start method.
            Machine machine1 = new Machine() {
                @Override
                public void start() {
                    System.out.println("Camera snapping ....");
                }
                //if override a method in class, then the class is no longer that class
            };
    
            machine1.start();
            System.out.println(machine1.getClass());  //machine1 class is not machine anymore
            //class App$1, a child class of machine that does not have a name
    
            // This is equivalent to creating a class that "implements"
            // the Plant interface
            Plant plant1 = new Plant() {
                @Override
                public void grow() {
                    System.out.println("Plant growing");
    
                }
            };
    
            plant1.grow();
            System.out.println(plant1.getClass());
            //class App$2 
        }
    }     

# Reading Files using Scanner:   
    import java.io.File;
    import java.io.FileNotFoundException;
    import java.util.Scanner;
    
    
    public class App {
    
        public static void main(String[] args) throws FileNotFoundException {
            //String fileName = "C:/Users/John/Desktop/example.txt";
            String fileName = "/Users/jetyue/Desktop/JEttesting.txt";
    
            File textFile = new File(fileName);
    
            Scanner in = new Scanner(textFile);
    
            int count = 1;
    
            while (in.hasNextLine()) {
                String line = in.nextLine();
                if(line!= null && !line.isEmpty()) {
                    System.out.println(count + ": " + line);
                }
                count++;
            }
    
            in.close();
        }
    
    }


# Handling Exceptions:   

### Part of the error handling mechanism:   
### First way of handling error:   
 
    public class App {
     
        public static void main(String[] args) throws FileNotFoundException {
             
            File file = new File("test.txt");
             
            FileReader fr = new FileReader(file);
        }
     
    }
### Second way of handling error:    
 
    public class App {
     
        public static void main(String[] args) {
            File file = new File("test.txt");
     
            try {
                FileReader fr = new FileReader(file);
                 
                // This will not be executed if an exception is thrown.
                System.out.println("Continuing ....");
            } catch (FileNotFoundException e) {
                System.out.println("File not found: " + file.toString());
            }
     
            System.out.println("Finished.");
        }
     
    }

### Should avoid application to produce stack trace:   

# Multiple Exceptions:   

 
    public class Test {
        public void run() throws IOException, ParseException {
             
             
            //throw new IOException();
             
            throw new ParseException("Error in command list.", 2);
             
             
        }
         
        public void input() throws IOException, FileNotFoundException {
             
        }
    }



    import java.io.FileNotFoundException;
    import java.io.IOException;
    import java.text.ParseException;
     
    public class App {
     
        public static void main(String[] args)  {
            Test test = new Test();
             
            // Multiple catch blocks
            try {
                test.run();
            } catch (IOException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            } catch (ParseException e) {
                System.out.println("Couldn't parse command file.");
            }
             
            // Try multi-catch (Java 7+ only) single catch block list two exceptions
            try {
                test.run();
            } catch (IOException | ParseException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
     
            // Using polymorphism to catch the parent of all exceptions
            try {
                test.run();
            } catch (Exception e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            } 
             
            // Important to catch exceptions in the right order!
            // IOException cannot come first, because it's the parent
            // of FileNotFoundException, so would catch both exceptions
            // in this case.
            try {
                test.input();
            } catch (FileNotFoundException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            } catch (IOException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
    
    
        }
     
    }

# Runtime vs. Checked Exceptions:   
### 2 kinds of exceptions: (2 basic kinds)   
1. Checked Exceptions are the kind that you are forced to handle   
2. There are exceptions that you are not forced to handle, and these are called unchecked exception or run time exception. (example is division by 0)   code compiles, but still through exception in run time. (other examples are null pointer exception, array out of bound exception)   
    public static void main(String[] args) {
         
        // Null pointer exception ....
        String text = null;
         
        System.out.println(text.length());
         
        // Arithmetic exception ... (divide by zero)
        int value = 7/0;
        
        // You can actually handle RuntimeExceptions if you want to;
        // for example, here we handle an ArrayIndexOutOfBoundsException
        String[] texts = { "one", "two", "three" };
 
        try {
            System.out.println(texts[3]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("find exception");
            System.out.println(e.toString());
        }
    }   

###Less common to catch run time exceptions, because you are not forced to and they are the exceptions for fundamental flaws in your program.    

# Abstract Classes:   
### Are something you can use when you start to create class hierarchy, but you can not do anything with the BaseClass, you can only extend BaseClass and use the inherited class. (BaseClass should contain something in common for all the inherited classes)    

    public abstract class Machine {
        private int id;
    
        public int getId() {
            return id;
        }
    
        public void setId(int id) {
            this.id = id;
        }
    
        public abstract void start();
    
        public abstract void doStuff();
    
        public abstract void shutdown();
    
        public void run() {
            start();
            doStuff();
            shutdown();
        }
    }   

    public class Camera extends Machine {
    
        @Override
        public void start() {
            System.out.println("Starting camera.");
        }
    
        @Override
        public void doStuff() {
            System.out.println("Taking a photo");
    
        }
    
        @Override
        public void shutdown() {
            System.out.println("Shutting down the camera.");
    
        }
    
    }    

### Abstract class can have abstract methods: (force all child class to have abstract methods and implement them. But abstract class can not implement abstract methods - abstract method can not have a body. Similar to method declaration in an Interface)    

A class can implement many interfaced, but can only extend only one parent class   

# Reading Files With File Reader:   
Old way of reading files: (new way is file scanner)   

#Try-With-Resources: (Java 7)   

    public static void main(String[] args) {
         
        try(Temp temp = new Temp()) {

        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
         
         
    }    

The finally block always executes when the try block exits. This ensures that the finally block is executed even if an unexpected exception occurs. But finally is useful for more than just exception handling — it allows the programmer to avoid having cleanup code accidentally bypassed by a return, continue, or break. Putting cleanup code in a finally block is always a good practice, even when no exceptions are anticipated.   

# Creating and Writing Text Files:   
### Use BufferedWriter and FileWriter:   
    public static void main(String[] args) {
        File file = new File("test.txt");
          
        try (BufferedWriter br = new BufferedWriter(new FileWriter(file))) {
           br.write("This is line one");
           br.newLine();
           br.write("This is line two");
           br.newLine();
           br.write("Last line.");
        } catch (IOException e) {
            System.out.println("Unable to read file " + file.toString());
        }
  
 
    }   

# The equals() Method:   
### Compare two class instance objects. 
### "==" compares two reference to objects are pointing to the same object.   
.equals() is method inherited from the Java Object Class, need to override this method to compare.     

### Don't compare non-primitive numbers with "==", use .equals() instead !!!   
 
    class Person {
        private int id;
        private String name;
    
        public Person(int id, String name) {
            this.id = id;
            this.name = name;
        }
    
        @Override
        public String toString() {
            return "Person [id=" + id + ", name=" + name + "]";
        }
    
        @Override
        public int hashCode() {
            final int prime = 31;
            int result = 1;
            result = prime * result + id;
            result = prime * result + ((name == null) ? 0 : name.hashCode());
            return result;
        }
    
        @Override
        public boolean equals(Object obj) {
            if (this == obj)
                return true;
            if (obj == null)
                return false;
            if (getClass() != obj.getClass())
                return false;
            Person other = (Person) obj;
            if (id != other.id)
                return false;
            if (name == null) {
                if (other.name != null)
                    return false;
            } else if (!name.equals(other.name))
                return false;
            return true;
        }
    
    
    }
    
    public class App {
    
        public static void main(String[] args) {
    
            System.out.println(new Object());
    
            Person person1 = new Person(5, "Bob");
            Person person2 = new Person(5, "Bob");
    
    
            System.out.println(person1.equals(person2));
    
    
            String text1 = "Hello";
            String text2 = "Hellodfadf".substring(0, 5);
    
            System.out.println(text2);
    
            System.out.println(text1.equals(text2));    //true
            System.out.println(text1 == text2);    //false, different objects
    
    
        }
    
    }   


# Inner Classes:   
    public class App {
     
         
        public static void main(String[] args) {
         
            Robot robot = new Robot(7);
            robot.start();
             
            // The syntax below will only work if Brain is
            // declared public. It is quite unusual to do this.
            Robot.Brain brain = robot.new Brain();  //very less common
            brain.think();      //less common
             
            // This is very typical Java syntax, using
            // a static inner class.
            Robot.Battery battery = new Robot.Battery();  //pretty common
            battery.charge();
        }
     
    }   

    public class Robot {
    
        private int id;
    
        // Non-static nested classes have access to the enclosing
        // class's instance data. E.g. implement Iterable
        // http://www.caveofprogramming.com/java/using-iterable-java-collections-framework-video-tutorial-part-11/
        // Use them to group functionality.
        public class Brain {
            public void think() {
                System.out.println("Robot " + id + " is thinking.");
            }
        }
    
        // static inner classes do not have access to instance data.
        // They are really just like "normal" classes, except that they are grouped
        // within an outer class. Use them for grouping classes together.
        public static class Battery {
            public void charge() {
                System.out.println("Battery charging...");
            }
        }
    
        public Robot(int id) {
            this.id = id;
        }
    
        public void start() {
            System.out.println("Starting robot " + id);
    
            // Use Brain. We don't have an instance of brain
            // until we create one. Instances of brain are 
            // always associated with instances of Robot (the
            // enclosing class).
            Brain brain = new Brain();
            brain.think();
    
            final String name = "Robert";
    
            // Sometimes it's useful to create local classes
            // within methods. You can use them only within the method.
            class Temp {
                public void doSomething() {
                    System.out.println("ID is: " + id);
                    System.out.println("My name is " + name);
                }
            }
    
            Temp temp = new Temp();
            temp.doSomething();
        }
    }   


# Enum Types: Basic and Advanced Usage:   
### Declaring Enum is similar to declaring class or interface in Java:   

    public enum Animal {
        CAT("Fergus"), DOG("Fido"), MOUSE("Jerry"), BILL("Noob"); //these are objects of type Animal
    
        private String name;
    
        Animal(String name) {
            this.name = name;
        }
    
        public String getName() {
            return name;
        }
    
        public String toString() {
            return "This animal is called: " + name;
        }
    }      

    public class App {
    
        public static void main(String[] args) {
    
            Animal animal = Animal.DOG;
    
            switch (animal) {
                case CAT:
                    System.out.println("Cat");
                    break;
                case DOG:
                    System.out.println("Dog");
                    break;
                case MOUSE:
                    break;
                case BILL:
                    System.out.println("Noob");
                    break;
                default:
                    break;
    
            }
    
            System.out.println(Animal.DOG);     //toString() works
            System.out.println("Enum name as a string: " + Animal.DOG.name()); //DOG
    
            System.out.println(Animal.DOG.getClass());  //Animal
    
            System.out.println(Animal.DOG instanceof Enum);
    
            System.out.println(Animal.MOUSE.getName());   //Jerry
    
            Animal animal2 = Animal.valueOf("CAT");
    
            System.out.println(animal2);    //Fergus
    
        }
    
    }   

# Recursion:   
    public static void main(String[] args) {
         
        // E.g. 4! = 4*3*2*1 (factorial 4)
         
        System.out.println(factorial(5));
    }
     
    private static int factorial(int value) {
        System.out.println(value);
         
        if(value == 1) {
            return 1;
        }
         
        return factorial(value - 1) * value;
    }    

# Serialization: Saving Objects to Files:   
### Serialize an object means taking an object and transform it into binary data. Deserialize means translate binary data back into an object.   
### Serialization is persisting an object from memory to a sequence of bits, for instance for saving onto the disk. Deserialization is the opposite - reading data from the disk to hydrate/create an object.     
    import java.io.Serializable;
     
    public class Person implements Serializable {
         
        private static final long serialVersionUID = 4801633306273802062L;
         
        private int id;
        private String name;
         
        public Person(int id, String name) {
            this.id = id;
            this.name = name;
        }
     
        @Override
        public String toString() {
            return "Person [id=" + id + ", name=" + name + "]";
        }
    }
     
     
import java.io.FileNotFoundException;
    import java.io.FileOutputStream;
    import java.io.IOException;
    import java.io.ObjectOutputStream;
    
    public class WriteObjects {
     
        public static void main(String[] args) {
            System.out.println("Writing objects...");
     
            Person mike = new Person(543, "Mike");
            Person sue = new Person(123, "Sue");
             
            System.out.println(mike);
            System.out.println(sue);
    
            try(FileOutputStream fs = new FileOutputStream("people.bin")) {
    
                ObjectOutputStream os = new ObjectOutputStream(fs);
    
                os.writeObject(mike);
                os.writeObject(sue);
    
                os.close();
    
            } catch (FileNotFoundException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            } catch (IOException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
         
        }
     
    }   

    import java.io.FileInputStream;
    import java.io.FileNotFoundException;
    import java.io.IOException;
    import java.io.ObjectInputStream;
     
     
     
    public class ReadObjects {
     
         
        public static void main(String[] args) {
            System.out.println("Reading objects...");
     
            try(FileInputStream fi = new FileInputStream("people.bin")) {
                 
                ObjectInputStream os = new ObjectInputStream(fi);
                 
                Person person1 = (Person)os.readObject();
                Person person2 = (Person)os.readObject();
                 
                os.close();
                 
                System.out.println(person1);
                System.out.println(person2);
                 
            } catch (FileNotFoundException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            } catch (IOException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            } catch (ClassNotFoundException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
             
        }
     
    }   

# ArrayList:   
### ArrayList is an array that is expandable:   

    import java.util.ArrayList;
    import java.util.List;
     
    public class App {
     
        public static void main(String[] args) {
            ArrayList<Integer> numbers = new ArrayList<Integer>();  // can not put primitive type
     
            // Adding
            numbers.add(10);
            numbers.add(100);
            numbers.add(40);
     
            // Retrieving
            System.out.println(numbers.get(0));
     
            System.out.println("nIteration #1: ");
            // Indexed for loop iteration
            for (int i = 0; i < numbers.size(); i++) {
                System.out.println(numbers.get(i));
            }
     
            // Removing items (careful!)
            numbers.remove(numbers.size() - 1);
     
            // This is VERY slow
            numbers.remove(0);
     
            System.out.println("nIteration #2: ");
            for (Integer value : numbers) {
                System.out.println(value);
            }
     
            // List interface ...
            List<String> values = new ArrayList<String>();
        }
    }    

# Linked Lists:   
### implements List interfaces   
Can use common List methods to manipulate the linked list (add items, remove items and so on)   
### If you only want to add or remove items at the end of the list, use an ArrayList (most frequent case)      
### if you want to add or remove items anywhere (beginning or mid) of the list, use a LinkedList   
* LinkedLists consists of elements where each element has a reference to the previous and next element
* traverse/index through a linkedList is slower than arrayList

    import java.util.ArrayList;
    import java.util.LinkedList;
    import java.util.List;
     
     
    public class App {
     
     
        public static void main(String[] args) {
            /*
             * ArrayLists manage arrays internally.
             * [0][1][2][3][4][5] ....
             */
            List<Integer> arrayList = new ArrayList<Integer>();
             
            /*
             * LinkedLists consists of elements where each element
             * has a reference to the previous and next element
             * traverse/index through a linkedList is slower than arrayList
             * [0]->[1]->[2] ....
             *    <-   <-
             */
            List<Integer> linkedList = new LinkedList<Integer>();
             
            doTimings("ArrayList", arrayList);
            doTimings("LinkedList" , linkedList);
        }
         
        private static void doTimings(String type, List<Integer> list) {
             
            for(int i=0; i<1E5; i++) {
                list.add(i);
            }
             
            long start = System.currentTimeMillis();
             
    
           /* //Add items at end of list
            for(int i=0; i<1E5; i++) {
                list.add(i);
            }  //short for ArrayList, slower for LinkedList*/
    
             
            // Add items elsewhere in list
            for(int i=0; i<1E5; i++) {
                list.add(0, i);
            }
            //Time taken: 3135 ms for ArrayList
            //Time taken: 6 ms for LinkedList
             
            long end = System.currentTimeMillis();
             
            System.out.println("Time taken: " + (end - start) + " ms for " + type);
        }
         
     
     
    }      

# HashMap:   
### After List, Map is the most useful of the Java collection classes. 
Map is a key value pair lookup table   
can have duplicate value in Map, but not duplicate key.   
put/add, get/retrieve value.   

### HashMap is not sorted, does not main order    
    import java.util.HashMap;
    import java.util.Map;
    
    public class App {
     
     
        public static void main(String[] args) {
     
            HashMap<Integer, String> map = new HashMap<Integer, String>();
             
            map.put(5, "Five");   //add element in map (lookup table)
            map.put(8, "Eight");
            map.put(6, "Six");
            map.put(4, "Four");
            map.put(2, "Two");
             
            String text = map.get(6); //pass key to get value
             
            System.out.println(map);
            //{2=Two, 4=Four, 5=Five, 6=Six, 8=Eight}
    
             
            for(Map.Entry<Integer, String> entry: map.entrySet()) {
                int key = entry.getKey();
                String value = entry.getValue();
                 
                System.out.println(key + ": " + value);
            }
        }
     
    }   

    
# Sorted Maps:   
### Two really good choices to implement ordered Maps:  
LinkedHashMap<key, value>  (key value pair stays in the same order you added into the map)   
TreeMap<key, value>  (key value pair sorted in natural order, eg 0, 1, 2, 3 for integer)   
    import java.util.HashMap;
    import java.util.LinkedHashMap;
    import java.util.Map;
    import java.util.TreeMap;
     
    public class App {
     
        public static void main(String[] args) {
            Map<Integer, String> hashMap = new HashMap<Integer, String>();
            Map<Integer, String> linkedHashMap = new LinkedHashMap<Integer, String>();
            Map<Integer, String> treeMap = new TreeMap<Integer, String>();
             
            testMap(linkedHashMap);
    //        9: fox
    //        4: cat
    //        8: dog
    //        1: giraffe
    //        0: swan
    //        15: bear
    //        6: snake
    
            testMap(treeMap);  //sort in natural order
    //        0: swan
    //        1: giraffe
    //        4: cat
    //        6: snake
    //        8: dog
    //        9: fox
    //        15: bear
        }
         
        public static void testMap(Map<Integer, String> map) {
            map.put(9, "fox");
            map.put(4, "cat");
            map.put(8, "dog");
            map.put(1, "giraffe");
            map.put(0, "swan");
            map.put(15, "bear");
            map.put(6, "snake");
             
            for(Integer key: map.keySet()) {
                String value = map.get(key);
                 
                System.out.println(key + ": " + value);
            }
        }
         
    }   

# Sets:   
### A Set is a collection that only story unique element.    
`Set<String> set1 = new HashSet<String>(); //hashSet does not retain order`
    
### Set is optimized to find a particular item quickly, unlike List.    
    import java.util.HashSet;
    import java.util.Set;
    import java.util.TreeSet;
     
    public class App {
     
        public static void main(String[] args) {
     
            // HashSet does not retain order.
            // Set<String> set1 = new HashSet<String>();
     
            // LinkedHashSet remembers the order you added items in
            // Set<String> set1 = new LinkedHashSet<String>();
     
            // TreeSet sorts in natural order
            Set<String> set1 = new TreeSet<String>();
     
            if (set1.isEmpty()) {
                System.out.println("Set is empty at start");
            }
     
            set1.add("dog");
            set1.add("cat");
            set1.add("mouse");
            set1.add("snake");
            set1.add("bear");
     
            if (set1.isEmpty()) {
                System.out.println("Set is empty after adding (no!)");
            }
     
            // Adding duplicate items does nothing.
            set1.add("mouse");
     
            System.out.println(set1);
     
            // ///////// Iteration ////////////////
     
            for (String element : set1) {
                System.out.println(element);
            }
     
            // ////////// Does set contains a given item? //////////
            if (set1.contains("aardvark")) {
                System.out.println("Contains aardvark");
            }
     
            if (set1.contains("cat")) {
                System.out.println("Contains cat");
            }
     
            /// set2 contains some common elements with set1, and some new
     
            Set<String> set2 = new TreeSet<String>();
     
            set2.add("dog");
            set2.add("cat");
            set2.add("giraffe");
            set2.add("monkey");
            set2.add("ant");
    
            System.out.println(set2); //[ant, cat, dog, giraffe, monkey]
    
    
            ////////////// Intersection ///////////////////
             
            Set<String> intersection = new HashSet<String>(set1);
             
            intersection.retainAll(set2);
             
            System.out.println(intersection); //[cat, dog]
    
    
            ////////////// Difference /////////////////////////
             
            Set<String> difference = new HashSet<String>(set2);
             
            difference.removeAll(set1);
            System.out.println(difference);  //[monkey, ant, giraffe]
    
        }
     
    }    

# Using Custom Objects in Sets and as keys in Maps:   
### if use custom objects in Set or as keys in Map, they can not tell if object is duplicate or not   
Need to override Object's euqals() and hasCode() Methods - can be generated using IDE. hashCode() methods generate same hashCode for same object.   

    import java.util.LinkedHashMap;
    import java.util.Map;
    import java.util.Objects;
    
    class Person {
        private int id;
        private String name;
         
        public Person(int id, String name) {
            this.id = id;
            this.name = name;
        }
         
        public String toString() {
            return "{ID is: " + id + "; name is: " + name + "}";
        }
    
        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            Person person = (Person) o;
            return id == person.id &&
                    Objects.equals(name, person.name);
        }
    
        @Override
        public int hashCode() {
            return Objects.hash(id, name);
        }
    }
     
     
    public class App {
     
        public static void main(String[] args) {
             
            Person p1 = new Person(0, "Bob");
            Person p2 = new Person(1, "Sue");
            Person p3 = new Person(2, "Mike");
            Person p4 = new Person(1, "Sue");
    
             
            Map<Person, Integer> map = new LinkedHashMap<Person, Integer>();
             
            map.put(p1, 1);
            map.put(p2, 2);
            map.put(p3, 3);
            map.put(p4, 1);
             
            for(Person key: map.keySet()) {
                System.out.println(key + ": " + map.get(key));
            }
             
    //        Set<Person> set = new LinkedHashSet<Person>();
    //
    //        set.add(p1);
    //        set.add(p2);
    //        set.add(p3);
    //        set.add(p4);
    //
    //        System.out.println(set);
        }
     
    }   

# Sorting Lists:   

    import java.util.ArrayList;
    import java.util.Collections;
    import java.util.Comparator;
    import java.util.List;
    
    class Person {
        private int id;
        private String name;
    
        public Person(int id, String name) {
            this.id = id;
            this.name = name;
        }
    
        public int getId() {
            return id;
        }
    
        public void setId(int id) {
            this.id = id;
        }
    
        public String getName() {
            return name;
        }
    
        public void setName(String name) {
            this.name = name;
        }
    
        public String toString() {
            return id + ": " + name;
        }
    }
    
    class StringLengthComparator implements Comparator<String> {
    
        @Override
        public int compare(String s1, String s2) {
    
            int len1 = s1.length();
            int len2 = s2.length();
    
            if (len1 > len2) {
                return 1;
            } else if (len1 < len2) {
                return -1;
            }
    
            return 0;
        }
    }
    
    class ReverseAlphabeticalComparator implements Comparator<String> {
    
        @Override
        public int compare(String s1, String s2) {
            return -s1.compareTo(s2);  //compareTo is natural ordering comparison
        }
    }
    
    public class App {
    
    
        public static void main(String[] args) {
    
            ////////////////////// Sorting Strings ////////////////////////////////
            List<String> animals = new ArrayList<String>();
    
            animals.add("tiger");
            animals.add("lion");
            animals.add("cat");
            animals.add("snake");
            animals.add("mongoose");
            animals.add("elephant");
    
            //Collections.sort(animals, new StringLengthComparator());
            Collections.sort(animals, new ReverseAlphabeticalComparator());
    
            for (String animal : animals) {
                System.out.println(animal);
            }
    
            ////////////////////// Sorting Numbers ////////////////////////////////
            List<Integer> numbers = new ArrayList<Integer>();
    
            numbers.add(3);
            numbers.add(36);
            numbers.add(73);
            numbers.add(40);
            numbers.add(1);
    
            Collections.sort(numbers, new Comparator<Integer>() {
                public int compare(Integer num1, Integer num2) {
                    return -num1.compareTo(num2);
                }
            });
    
            for (Integer number : numbers) {
                System.out.println(number);
            }
    
            ////////////////////// Sorting arbitary objects ////////////////////////////////
    
            List<Person> people = new ArrayList<Person>();
    
            people.add(new Person(1, "Joe"));
            people.add(new Person(3, "Bob"));
            people.add(new Person(4, "Clare"));
            people.add(new Person(2, "Sue"));
    
            // Sort in order of ID
            Collections.sort(people, new Comparator<Person>() {
                public int compare(Person p1, Person p2) {
    
                    if (p1.getId() > p2.getId()) {
                        return 1;
                    } else if (p1.getId() < p2.getId()) {
                        return -1;
                    }
    
                    return 0;
                }
            });
    
            for (Person person : people) {
                System.out.println(person);
            }
    
            System.out.println("n");
            // Sort in order of name
            Collections.sort(people, new Comparator<Person>() {
                public int compare(Person p1, Person p2) {
                    return p1.getName().compareTo(p2.getName());
                }
            });
    
            for (Person person : people) {
                System.out.println(person);
            }
    
        }
    
    }    

# Natural Ordering:   
    import java.util.ArrayList;
    import java.util.Collection;
    import java.util.Collections;
    import java.util.List;
    import java.util.SortedSet;
    import java.util.TreeSet;
     
    class Person implements Comparable<Person> {   //must implements Comparable
        //for Collections.sort(list); to work
        //and for TreeSet to sort/work.
        private String name;
         
        public Person(String name) {
            this.name = name;
        }
         
        public String toString() {
            return name;
        }
     
        @Override
        public int hashCode() {   //need this for set - unique value
            final int prime = 31;
            int result = 1;
            result = prime * result + ((name == null) ? 0 : name.hashCode());
            return result;
        }
     
        @Override
        public boolean equals(Object obj) {   //need this for set - unique value
            if (this == obj)
                return true;
            if (obj == null)
                return false;
            if (getClass() != obj.getClass())
                return false;
            final Person other = (Person) obj;
            if (name == null) {
                if (other.name != null)
                    return false;
            } else if (!name.equals(other.name))
                return false;
            return true;
        }
     
        @Override
        public int compareTo(Person person) {
            int len1 = name.length();
            int len2 = person.name.length();
             
            if(len1 > len2) {
                return 1;
            }
            else if(len1 < len2) {
                return -1;
            }
            else {
                return name.compareTo(person.name);
            }
        }
    }
     
    public class App {
     
        public static void main(String[] args) {
            List<Person> list = new ArrayList<Person>();
            SortedSet<Person> set = new TreeSet<Person>(); //person implements Comparable<Person>
            //and also overrides the compareTo() methods to enable natural ordering.
             
            addElements(list);
            addElements(set);
             
            Collections.sort(list);
             
            showElements(list);
            System.out.println();
    
    
            showElements(set);
        }
         
        private static void addElements(Collection<Person> col) {
            col.add(new Person("Joe"));
            col.add(new Person("Sue"));
            col.add(new Person("Juliet"));
            col.add(new Person("Clare"));
            col.add(new Person("Mike"));
        }
         
        private static void showElements(Collection<Person> col) {
            for(Person element: col) {
                System.out.println(element);
            }
        }
     
    }
      
# Queues:   
### Queues are very useful for Java multi threading    
https://www.caveofprogramming.com/categories/java-multithreading/index.html   
    import java.util.NoSuchElementException;
    import java.util.Queue;
    import java.util.concurrent.ArrayBlockingQueue;
    
    public class App {
     
        public static void main(String[] args) {
            //  (head) <- oooooooooooooooooooooooo <- (tail) FIFO (first in, first out)
             
            Queue<Integer> q1 = new ArrayBlockingQueue<Integer>(3);  //need a capacity
             
            // Throws NoSuchElement exception --- no items in queue yet
            // System.out.println("Head of queue is: " + q1.element());
            //q1.element() similar to peek(), but throws exception.
             
            q1.add(10);
            q1.add(20);
            q1.add(30);
             
            System.out.println("Head of queue is: " + q1.element());
             
            try {
                q1.add(40);
            } catch (IllegalStateException e) {
                System.out.println("Tried to add too many items to the queue.");
            }
             
            for(Integer value: q1) {
                System.out.println("Queue value: " + value);
            }
             
            System.out.println("Removed from queue: " + q1.remove());
            System.out.println("Removed from queue: " + q1.remove());
            System.out.println("Removed from queue: " + q1.remove());  //remove similar to poll, but through exception
             
            try {
                System.out.println("Removed from queue: " + q1.remove());
            } catch (NoSuchElementException e) {
                System.out.println("Tried to remove too many items from queue");
            }
             
            ////////////////////////////////////////////////////////////////////
             
            Queue<Integer> q2 = new ArrayBlockingQueue<Integer>(2);
             
            System.out.println("Queue 2 peek: " + q2.peek());
             
            q2.offer(10);
            q2.offer(20);
             
            System.out.println("Queue 2 peek: " + q2.peek());
             
            if(q2.offer(30) == false) {
                System.out.println("Offer failed to add third item.");
            }
             
            for(Integer value: q2) {
                System.out.println("Queue 2 value: " + value);
            }
             
            System.out.println("Queue 2 poll: " + q2.poll());
            System.out.println("Queue 2 poll: " + q2.poll());
            System.out.println("Queue 2 poll: " + q2.poll()); //poll similar to remove but does not through exception
        }
     
    } 

# Using Iterators:   
### Another way to iterate through Collections (no for each loop before Java 5)     
### If need to add/remove elements while iterating the Collections, for each loop won't work, need an iterator.   
    import java.util.Iterator;
    import java.util.LinkedList;
     
    public class App {
     
        public static void main(String[] args) {
     
            LinkedList<String> animals = new LinkedList<String>();
     
            animals.add("fox");
            animals.add("cat");
            animals.add("dog");
            animals.add("rabbit");
             
            // "Old" way of iterating through lists (except that generics
            // didn't exist pre Java 5). This way is still an integral part
            // of Java; it allows you to remove items from the list
            // and also supports the "for each" syntax behind the scenes.
     
            Iterator<String> it = animals.iterator();
     
            while (it.hasNext()) {
                String value = it.next();
                System.out.println(value);
                 
                if(value.equals("cat")) {
                    it.remove();
                }
            }
     
            System.out.println();
             
            /*
             * If you want to add items to a list while iterating through
             * it, get a ListIterator using the .listIterator() method.
             * ListIterator also has a previous() method, allowing you to
             * "rewind" the iterator so that you can add items before
             * the current item.
             */
     
            // / Modern iteration, Java 5 and later; "for each" loop
     
            for (String animal : animals) {
                System.out.println(animal);
                 
                // The following won't work; you need an iterator.
                // Throws ConcurrentModificationException
                // animals.remove(2);
            }
        }
     
    }    

# Deciding Which Collections to use:   
    import java.util.*;
     
     
     
     
    public class App {
     
        public static void main(String[] args) {
             
            /* 
             * Consider:
             * 1. what you need the collection to do
             * 2. are you using the fastest collection for your purposes
             * (think about insertion/deletion, retrieval and traversal
             */
             
            //////////////// LISTS ///////////////////////////////////
             
            // Store lists of objects
            // Duplicates are allowed
            // Objects remain in order
            // Elements are indexed via an integer
            // cf. shopping list
            // Checking for particular item in list is slow
            // Looking an item up by index is fast
            // Iterating through lists is relatively fast
            // Note: you can sort lists if you want to.
             
            // If you only add or remove items at end of list, use ArrayList.
            List<String> list1 = new ArrayList<String>();
             
            // Removing or adding items elsewhere in the list?
            List<String> list2 = new LinkedList<String>();
             
            ////////////////SETS ///////////////////////////////////
             
            // Only store unique values
            // Great for removing duplicates
            // Not indexed, unlike lists
            // Very fast to check if a particular object exists
            // If you want to use your own objects, you must implement hashCode() and equals().
             
            // Order is unimportant and OK if it changes?
            // HashSet is not ordered.
            Set<String> set1 = new HashSet<String>();
             
            // Sorted in natural order? Use TreeSet - must implement Comparable for custom types
            // (1,2,3 ..., a,b,c.... etc)
            Set<String> set2 = new TreeSet<String>();
             
            // Elements remain in order they were added
            Set<String> set3 = new LinkedHashSet<String>();
             
            ////////////////MAPS ///////////////////////////////////
             
            // Key value pairs.
            // Like lookup tables
            // Retrieving a value by key is fast
            // Iterating over map values is very slow
            // Maps not really optimised for iteration
            // If you want to use your own objects as keys, you must implement hashCode() and equals().
             
            // Keys not in any particular order, and order liable to change.
            Map<String, String> map1 = new HashMap<String, String>();
             
            // Keys sorted in natural order - must implement Comparable for custom types
            Map<String, String> map2 = new TreeMap<String, String>();
             
            // Keys remain in order added 
            Map<String, String> map3 = new LinkedHashMap<String, String>();
             
            // There are also the SortedSet and SortedMap interfaces.
        }
     
    }    

# Complex Data Structures:   
    import java.util.HashMap;
    import java.util.LinkedHashSet;
    import java.util.Map;
    import java.util.Set;
     
    public class App {
     
        public static String[] vehicles = { "ambulance", "helicopter", "lifeboat" };
     
        public static String[][] drivers = { 
            { "Fred", "Sue", "Pete" },
                { "Sue", "Richard", "Bob", "Fred" }, 
                { "Pete", "Mary", "Bob" }, };
     
        public static void main(String[] args) {
     
            Map<String, Set<String>> personnel = new HashMap<String, Set<String>>();
     
            for (int i = 0; i < vehicles.length; i++) {
                String vehicle = vehicles[i];
                String[] driversList = drivers[i];
     
                Set<String> driverSet = new LinkedHashSet<String>();
     
                for (String driver : driversList) {
                    driverSet.add(driver);
                }
     
                personnel.put(vehicle, driverSet);
            }
     
            { // Brackets just to scope driversList variable so can use again later
                // Example usage
                Set<String> driversList = personnel.get("helicopter");
     
                for (String driver : driversList) {
                    System.out.println(driver);
                }
            }
     
            // Iterate through whole thing
            for (String vehicle : personnel.keySet()) {
                System.out.print(vehicle);
                System.out.print(": ");
                Set<String> driversList = personnel.get(vehicle);
     
                for (String driver : driversList) {
                    System.out.print(driver);
                    System.out.print(" ");
                }
                 
                System.out.println();
            }
        }
     
    }     





