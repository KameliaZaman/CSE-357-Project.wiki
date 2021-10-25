# Coding Standards(php):
## Naming Conventions:

### Variable Name: 
Variable names should be in camelCase. 

**Example:**

$myWordFile\
$pictureEdit\
$isTeacher

### Constants Name: 
Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Example:**

MAX_VALUE\
TOTAL_TEACHER

### Comments: 
PHP comments can be used to describe any line of code so that other developer can understand the code easily. It can also be used to hide any code.

Single line comments must be written as- //Single Line comment

Multiple line comments must be written as- 

/* Multiple

Line

Comment */

### Method Name: 
Method name should be camelCase. 

**Example:**

function functionName(){  
....//code to be executed  
}  

### Method Layout: 
Method brackets should be started in the method declaration line. 

**Example:**

function functionName(){  
....//code to be executed  
} 

### Parameter name:
Parameter names should be camelCase.

**Example:**
function add($firstVariable, $secondVariable) {  
....$sum = $firstVariable + $secondVariable;    
}   

### Class name:
Class name should be in camelCase. 

**Example:**

class myClass{  
....// Class properties and methods go here  
}

### Class layout:
Class brackets should be started in the class declaration line. 

**Example:**

class myClass{  
....// Class properties and methods go here  
}

### Interface name:
Interface name should be in camelCase. 

**Example:**

class demoClass implements baseClass{  
....public function dis1(){  
........echo "method 1...";  
....}  
....public function dis2() {  
........echo "method2...";  
....}  
}  

### Exception name:
Exception Name should  be in camelCase

**Example:**

function checkDivisor($dividend, $divisor){  
....// Throw exception if divisor is zero  
....try {  
........if ($divisor == 0) {  
............throw new divideByZeroException;  
........}   
........else if ($divisor < 0) {  
............throw new divideByNegativeNoException;   
........}   
........else {  
............$result = $dividend / $divisor;  
............echo "Result of division = $result </br>";  
........}  
....}  
....catch (divideByZeroException $dze) {  
........echo "Divide by Zero Exception! </br>";  
....}  
....catch (divideByNegativeNoException $dnne) {  
........echo "Divide by Negative Number Exception </br>";  
....}  
....catch (Exception $ex) {  
........echo "Unknown Exception";  
....}  
}  

### Indentation:
Use 4 spaces per indentation level. 

**Example:**

class attendance{ \
....echo “Hi”; \
}

### Variable Ordering:
Variables of classes should be like private, protected, public. 

### Method Ordering:
Methods of classes should be like constructor, private, protected, public, destructor.