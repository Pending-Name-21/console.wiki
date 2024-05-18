## What is Reflection?
Reflection is an advanced feature of certain programming languages, especially high-level ones, that grants the ability to inspect and modify the structure and behavior of the program itself at runtime. This includes:
* **Metadata Inspection:** Accessing information about classes, methods, fields, and attributes.
* **Object Manipulation:** Changing attribute values, even if they are private or protected.
* **Dynamic Method Invocation:** Calling methods without knowing them at compile time.
* **Access Modifier Modification:** Altering the visibility of classes, methods, and fields. 

Reflection is useful in scenarios where high flexibility and adaptability of the code are required, such as in the development of frameworks, libraries, or tools that operate with components whose specifications are not available during compilation.

Some important considerations about its use are:
* **Complexity:** The use of reflection can increase the complexity of the code, making it more difficult to understand and maintain.
* **Performance:** Reflection can have a negative impact on performance, as runtime introspection and modification operations are usually more costly than static operations.
* **Security:** It should be used with caution, as altering the structure of a program at runtime can introduce security risks if not handled properly.

## Languages that Support Reflection
As mentioned earlier, **Reflection** can be applied in various programming languages, but not all support it in the same way. High-level languages such as **Java** (which offers a rich set of APIs in the java.lang.reflect package and the Class class), **C#** (through the System.Reflection namespace, C# provides capabilities similar to Java), **Python, PHP, and Ruby** have built-in reflection capabilities, which is an advantage.
 
However, low-level languages like **C** do not have an integrated reflection system due to their static compilation and closeness to hardware. Nonetheless, it is possible to implement limited reflection functionalities through metaprogramming techniques or with the use of external tools that generate additional metadata that can be utilized at runtime.

## Basic usage example in Java
Java reflection, allows us to inspect and/or modify runtime attributes of classes, interfaces, fields and methods. This particularly comes in handy when we don't know their names at compile time.

Additionally, we can instantiate new objects, invoke methods and get or set field values using reflection.

To use Java reflection, we don’t need to include any special jars, any special configuration or Maven dependencies. The JDK ships with a group of classes that are bundled in the `java.lang.reflect package` specifically for this purpose.

So, all we need to do is to make the following import into our code:

`import java.lang.reflect.*;`

And we are good to go.

To get access to the class, method and field information of an instance, we call the getClass method, which returns the runtime class representation of the object. The returned class object provides methods for accessing information about a class.

## Simple code example

```
public class HelloWorld {
	private String message;

	public HelloWorld(String message) {
		this.message = message;
	}

	public void printMessage() {
		System.out.println(message);
	}
}
```

```
public class ReflectionExample {
    public static void main(String[] args) {
        try {
            // Create an instance of HelloWorld class using reflection
            Class<?> cls = Class.forName("HelloWorld");
            Constructor<?> constructor = cls.getConstructor(String.class);
            Object instance = constructor.newInstance("¡Hola Mundo!");

            // Invoke 'printMessage' method using reflection
            Method method = cls.getDeclaredMethod("printMessage");
            method.invoke(instance);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
