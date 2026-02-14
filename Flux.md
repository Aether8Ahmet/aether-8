Flux Programming Language Specification
Core Philosophy
Flux uses stream-based syntax where data flows through transformations using the ~> operator. No semicolons, no curly braces, no traditional keywords.
Syntax Elements
1. Variables & Data
Variables are declared with @ and assigned with <<
@counter << 0
@name << "Alice"
@active << truth
@items << [10, 20, 30, 40]
@person << {name: "Bob", age: 25}
Data Types:
numeric - numbers (integer/float)
textual - strings
truth/false - booleans
stream - arrays
pool - objects/maps
void - null/nothing
2. Control Flow - Stream Branching
Conditionals use ?? (check) and :: (then) and || (otherwise):
@x << 10

x > 5 ?? ::
    display ~ "X is greater"
|| ::
    display ~ "X is smaller"
::

// Inline ternary
@result << (x > 5) ?? "big" || "small"
Pattern Matching with match:
@value << 42

value >match> ::
    1..10 :: display ~ "small"
    11..50 :: display ~ "medium"
    51..100 :: display ~ "large"
    _ :: display ~ "unknown"
::
3. Loops - Flow Iteration
Collection iteration with ~> (flow into):
@numbers << [1, 2, 3, 4, 5]

numbers ~> each(@num) ::
    display ~ num * 2
::

// With index
numbers ~> each(@num, @idx) ::
    display ~ "Position {idx}: {num}"
::
Range loops:
1..10 ~> repeat(@i) ::
    display ~ i
::
Conditional loops with while>:
@counter << 0

while> counter < 10 ::
    counter << counter + 1
    display ~ counter
::
4. Functions - Transform Definitions
Functions use => and are called with ~
@add => (a, b) ::
    return> a + b
::

@result << add~(5, 3)

// Arrow style for single expression
@multiply => (a, b) -> a * b

@square => (x) -> x * x

// Multiple parameters
@greet => (name, age) ::
    display ~ "Hello {name}, you are {age}"
::

greet~("Alice", 30)
5. Classes - Structure Blueprints
Classes use blueprint keyword:
blueprint Person ::
    @name
    @age
    
    construct>> (n, a) ::
        self.name << n
        self.age << a
    ::
    
    method introduce>> () ::
        display ~ "I am {self.name}, {self.age} years old"
    ::
    
    method birthday>> () ::
        self.age << self.age + 1
        return> self.age
    ::
::

// Instantiation with `spawn`
@alice << spawn Person~("Alice", 25)
alice.introduce~()
alice.birthday~()
6. Operators
Arithmetic:
+ addition
- subtraction
* multiplication
/ division
% modulo
^ power
Comparison:
> greater
< less
>= greater or equal
<= less or equal
== equal
!= not equal
Logical:
&& and
|| or (context-dependent)
! not
Stream Operators:
~> flow into
<~ flow from
>> inject/pipe
<< assign
~ apply/call
7. Error Handling - Flow Guards
guard ::
    @result << riskyOperation~()
    display ~ result
catch> (@error) ::
    display ~ "Error occurred: {error}"
ensure> ::
    display ~ "Cleanup"
::
8. Async Operations - Deferred Flow
defer @fetchData => () ::
    @data << await> apiCall~()
    return> data
::

@result << await> fetchData~()
9. Built-in Functions
I/O:
display ~ value - print to console
input~() - read user input
read~ "file.txt" - read file
write~ "file.txt" content - write file
Collection Operations:
length~(collection) - get size
push~ collection item - add to end
pop~ collection - remove from end
filter~ collection condition - filter items
map~ collection transform - transform items
reduce~ collection accumulator - reduce to single value
Type Operations:
typeof~(value) - get type
convert~ value type - type conversion
validate~ value condition - validation
10. Advanced Features
Pipeline Chaining:
@result << [1, 2, 3, 4, 5]
    ~> map(@x -> x * 2)
    ~> filter(@x -> x > 5)
    ~> reduce(@acc, @x -> acc + x, 0)

display ~ result  // Output: 20
Destructuring:
@{name, age} << {name: "Bob", age: 30}
@[first, second, ...rest] << [1, 2, 3, 4, 5]
Spread Operator:
@arr1 << [1, 2, 3]
@arr2 << [...arr1, 4, 5, 6]
@obj1 << {a: 1, b: 2}
@obj2 << {...obj1, c: 3}
Complete Example Program
// Define a blueprint for a task manager
blueprint TaskManager ::
    @tasks << []
    
    construct>> () ::
        display ~ "Task Manager initialized"
    ::
    
    method addTask>> (title, priority) ::
        @task << {
            title: title,
            priority: priority,
            completed: false
        }
        push~ self.tasks task
        display ~ "Task added: {title}"
    ::
    
    method listTasks>> () ::
        self.tasks ~> each(@task, @idx) ::
            @status << task.completed ?? "[✓]" || "[ ]"
            display ~ "{idx + 1}. {status} {task.title} (Priority: {task.priority})"
        ::
    ::
    
    method completeTask>> (index) ::
        index < length~(self.tasks) ?? ::
            self.tasks[index].completed << truth
            display ~ "Task completed!"
        || ::
            display ~ "Invalid task index"
        ::
    ::
::

// Main program flow
@manager << spawn TaskManager~()

manager.addTask~("Write documentation", "high")
manager.addTask~("Review code", "medium")
manager.addTask~("Fix bugs", "high")

display ~ "\nAll Tasks:"
manager.listTasks~()

manager.completeTask~(0)

display ~ "\nUpdated Tasks:"
manager.listTasks~()

// Functional example: Calculate factorial
@factorial => (n) ::
    n <= 1 ?? ::
        return> 1
    || ::
        return> n * factorial~(n - 1)
    ::
::

display ~ "\nFactorial of 5: {factorial~(5)}"

// Stream processing example
@numbers << [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

@evenSquares << numbers
    ~> filter(@n -> n % 2 == 0)
    ~> map(@n -> n ^ 2)

display ~ "\nEven squares: {evenSquares}"

// Async example
defer @simulateDelay => (ms) ::
    display ~ "Starting delay..."
    await> sleep~(ms)
    display ~ "Delay finished!"
    return> "Done"
::

// Error handling example
guard ::
    @result << 10 / 0
    display ~ result
catch> (@err) ::
    display ~ "Cannot divide by zero!"
ensure> ::
    display ~ "Calculation attempted"
::
Unique Features Summary
No semicolons - Flow is controlled by :: blocks
Stream-based - ~> operator for data flow
Symbol-heavy - @ for variables, << for assignment, ~ for calls
Contextual || - Acts as "or" in logic, "else" in conditions
Flow terminators - :: marks block boundaries
Unified calling - Functions called with ~()
Blueprint instead of class - Unique OOP terminology
Spawn instead of new - Unique instantiation
Guard/catch/ensure - Unique error handling syntax
defer/await> - Unique async syntax
File Extension
.flux
Comments
// Single line comment

/* 
Multi-line
comment
*/
This language prioritizes visual flow and readability through unique operators while maintaining logical structure.