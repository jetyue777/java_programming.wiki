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




