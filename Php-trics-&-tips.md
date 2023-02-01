1. Interface can indeed inherit from another interface. They can be extended like classes using the extends operator. Interface can include constants. But only extending classes can override constants from the parent class. That is not allowed in interfaces.

2. Function names are not reserved words in PHP, so strtolower can be used as a class name. In PHP, functions and classes are handled differently, so you can have in the same namespace functions and classes with the same name

3. If one of the methods is declared as abstract, the class must be abstract too, so write directly abstract class Foo { abstract method() {} } 

4. In PHP, namespaces affect classes, interfaces, functions, constants and traits. Variables are not affected by namespaces.

5. echo print('hello'); // hello1
echo printf('hello'); //hello5

6. While not very common, the namespace operator can be used to explicitlyrequest an element from the current namespace (or subnamespace).

Object Oriented Programming
– Reserved words cannot be used as class names.
– Final classes cannot be extended, while final methods cannot be overriden.
• Namespaces
– Namespaces affect classes, interfaces, functions, constants and traits. Variables are not
affected by namespaces.
– Multiple namespaces can be defined in the same file.
– The __NAMESPACE__ magic constant contains the current namespace name. When used
in global code, its empty.
– The namespace operator can be used to explicitly request an element from the current
namespace or subnamespace.
 
1. PHP
– When functions and constants don’t exist in the current namespace, PHP fallbacks to the global namespace
• Interfaces
– Interfaces support multiple inheritance.
– Interfaces cannot define protected or private methods. They are always public
methods.
– The class implementing the interface must use the exact same method signatures for all
methods. A fatal error is generated otherwise. • Anonymous functions and closures
– Anonymous functions stored in variables are converted into Closure instances. • Abstract classes
– Abstract classes cannot be instantiated.
– Unlikenormalclasses,abstractclassescancontainabstractmethodsandtheydon’thave
to implement all methods from imported interfaces. • PHP features
– PHP 5.3 introduced namespaces, closures, nowdoc syntax and late static binding.
– PHP 5.4 introduced traits, short array syntax and the built-in webserver, among others.
– PHP5.5introducedgenerators,thefinallykeyword,anewpasswordhashingAPIand
class name resolution via ::class.
– PHP5.6introducedthe...operatorforvariadicfunctions,useconstandusefunction,
the phpdbg debugger and expression in constants. • Other
– Current PHP version can be retrieved with the phpinfo() or phpversion() built-in functions, PHP_VERSION constants or with php -v from CLI.