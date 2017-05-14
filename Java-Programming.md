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
            `//this is redundant here`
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



