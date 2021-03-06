# Coding Standards(Java):
## Naming Conventions:

### Variable Name: 
Variable names should be in camelCase. 

**Example:**

myWordFile\
pictureEdit\
isTeacher

### Constants Name: 
Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Example:**

MAX_VALUE\
TOTAL_TEACHER

### Method Name: 
Method name should be lower case. For multiple word variables the should in lower_case_with_underscore or in camelcase. 

**Example:**

static void attendance() { \
    System.out.println("Present"); \
  }

### Parameter name:
Parameter names should be lower case with casting type.

**Example:**
public void sum(int a, int b){
   return a+b;
}


### Package & module names:
Package or module name should be in the Capital Letter.

### Class name:
Class name should be in camelCase. 

**Example:**

public class practiseQuestionUpload { \
  int x = 5; \
}

### Interface name:
Interface name should be in camelCase. 

**Example:**

public class practiseQuestionUpload { \
  int x = 5; \
}

### Exception name:
Exception Name should  be in PascalCasing 

**Example:**

IntegerNotFound \
VariableNotFound

### Indentation:
Use 4 spaces per indentation level. 

**Example:**

class attendance{ \
....public static void main(String[] args){ \
........System.out.println(“Hi”); \
....} \
}
