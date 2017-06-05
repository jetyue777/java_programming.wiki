# @Test annotation:   

To define that a certain method is a test method, annotate it with the @Test annotation.    

This method executes the code under test. You use an assert method, provided by JUnit or another assert framework, to check an expected result versus the actual result. These method calls are typically called asserts or assert statements.    

### If you are using the Maven build system, you should use the "Test" suffix for test classes. The Maven build system (via its surfire plug-in) automatically includes such classes in its test scope.    

### JUnit assumes that all test methods can be executed in an arbitrary order.   

import org.junit.*           ===
Import statement for using the following annotations.   

@Test
Identifies a method as a test method.   

@Before
Executed before each test. It is used to prepare the test environment (e.g., read input data, initialize the class).   

@After
Executed after each test. It is used to cleanup the test environment (e.g., delete temporary data, restore defaults). It can also save memory by cleaning up expensive memory structures.    

@BeforeClass
Executed once, before the start of all tests. It is used to perform time intensive activities, for example, to connect to a database. Methods marked with this annotation need to be defined as static to work with JUnit.   

@AfterClass
Executed once, after all tests have been finished. It is used to perform clean-up activities, for example, to disconnect from a database. Methods annotated with this annotation need to be defined as static to work with JUnit.    

@Ignore or @Ignore("Why disabled")
Marks that the test should be disabled. This is useful when the underlying code has been changed and the test case has not yet been adapted. Or if the execution time of this test is too long to be included. It is best practice to provide the optional description, why the test is disabled.    

@Test (expected = Exception.class)
Fails if the method does not throw the named exception.    

@Test(timeout=100)
Fails if the method takes longer than 100 milliseconds.   

# Assert statements:   
JUnit provides static methods to test for certain conditions via the Assert class. These assert statements typically start with assert. They allow you to specify the error message, the expected and the actual result. An assertion method compares the actual value returned by a test to the expected value. It throws an AssertionException if the comparison fails.

The following table gives an overview of these methods. Parameters in [] brackets are optional and of type String.   


fail(message)     

Let the method fail. Might be used to check that a certain part of the code is not reached or to have a failing test before the test code is implemented. The message parameter is optional.   

assertTrue([message,] boolean condition)   

Checks that the boolean condition is true.   

assertFalse([message,] boolean condition)    

Checks that the boolean condition is false.    

assertEquals([message,] expected, actual)     

Tests that two values are the same. Note: for arrays the reference is checked not the content of the arrays.    


assertEquals([message,] expected, actual, tolerance)     

Test that float or double values match. The tolerance is the number of decimals which must be the same.     


assertNull([message,] object)     

Checks that the object is null.    

assertNotNull([message,] object)    

Checks that the object is not null.     


assertSame([message,] expected, actual)    

Checks that both variables refer to the same object.    

assertNotSame([message,] expected, actual)    

Checks that both variables refer to different objects.    


# JUnit test suites:   
If you have several test classes, you can combine them into a test suite. Running a test suite executes all test classes in that suite in the specified order. A test suite can also contain other test suites.    

# Disabling tests conditionally:   

The @Ignore annotation allow to statically ignore a test. Alternatively you can use Assume.assumeFalse or Assume.assumeTrue to define a condition for the test. Assume.assumeFalse marks the test as invalid, if its condition evaluates to true. Assume.assumeTrue evaluates the test as invalid if its condition evaluates to false. For example, the following disables a test on Linux:    

Assume.assumeFalse(System.getProperty("os.name").contains("Linux"));    


# Mockito:   
Mockito is a popular mock framework which can be used in conjunction with JUnit. Mockito allows you to create and configure mock objects. Using Mockito simplifies the development of tests for classes with external dependencies significantly.    

Mocking or mock frameworks allows testing the expected interaction with the mock object. You can, for example, validate that only certain methods have been called on the mock object.   

### Creating the mock objects with Mockito:   
1. Using the static mock() method.   
2. Using the @Mock annotation   

### when - thenReturn and when - thenThrow (use with @Mock)   
     
Mocks can return different values depending on arguments passed into a method. The when(…​.).thenReturn(…​.) method chain is used to specify a a return value for a method call with pre-defined parameters.    

### doReturn - when and doThrow - when (use with @Spy)      
The doReturn(…​).when(…​).methodCall call chain works similar to when(…​.).thenReturn(…​.). It is useful for mocking methods which give an exception during a call   



### Wrapping Java objects with Spy   
@Spy or the spy() method can be used to wrap a real object. Every call, unless specified otherwise, is delegated to the object.     


`import static org.mockito.Mockito.*;`

`@Test`
`public void testLinkedListSpyWrong() {`
    `// Lets mock a LinkedList`
    `List<String> list = new LinkedList<>();`
    `List<String> spy = spy(list);`

    `// this does not work`
    `// real method is called so spy.get(0)`
    `// throws IndexOutOfBoundsException (list is still empty)`
    `when(spy.get(0)).thenReturn("foo");`

    `assertEquals("foo", spy.get(0));`
`}`

`@Test`
`public void testLinkedListSpyCorrect() {`
    `// Lets mock a LinkedList`
    `List<String> list = new LinkedList<>();`
    `List<String> spy = spy(list);`

    `// You have to use doReturn() for stubbing`
    `doReturn("foo").when(spy).get(0);`

    `assertEquals("foo", spy.get(0));`
`}`

### Use @Mock when possible   

callRealMethod() was introduced after spy(), but spy() was left there of course, to ensure backward compatibility.  

Otherwise, you're right: all the methods of a spy are real unless stubbed. All the methods of a mock are stubbed unless callRealMethod() is called. In general, I would prefer using callRealMethod(), because it doesn't force me to use the doXxx().when() idiom instead of the traditional when().thenXxx()   

### Mockito Verify (verify the calls on the mock objects)   
Mockito keeps track of all the method calls and their parameters to the mock object. You can use the verify() method on the mock object to verify that the specified conditions are met. For example, you can verify that a method has been called with certain parameters. This kind of testing is sometimes called behavior testing. Behavior testing does not check the result of a method call, but it checks that a method is called with the right parameters.   



