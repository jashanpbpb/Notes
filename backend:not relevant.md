> [!NOTE] 
> Quiz platform: (Quiz Master)[https://quiz-master-with-users.onrender.com]

# CHO:
| lectures | topic                                         |
|----------|-----------------------------------------------|
| 1-4      | js revision                                   |
| 5-8      | asysnc js                                     |
| 9-11     | dom                                           |
| 12-14    | intro to backend                              |
| 15-18    | npm and modules custom modules                |
| 19-21    | file system modules (r/w)                     |
| 22-24    | understanding http/https                      |
| 25-28    | handling static pages with file stream        |
| 29-32    | intro to express request lifecycle in express |
| 33-35    | intro to middleware                           |
| 36-38    | intro to multer disk storage                  |


# technologies to learn:
- languages: Javascript
- language frameworks: Nodejs
- package managers: NPM 

# request response cycle
- Front-end <---> web (amazon.com) <----> server <----> database
- what is inside the request:

  request: POST https://amazon.com/orders
  ```json
    {
      "order": [
        {
          "id": "1234512341234",
          "name": "adidas shoes",
          "quantity": 1
        }
      ]
    }
  ```
- In the backend: (api)
  - app.post("/orders", (request, response) => {
    const order = createOrder(requrest);
    database.save(order);
    response.send("order confirmed");
    response.send("order confirmed");
  })
- url path (rest: representational state transfer)

- Iaas (Infrastructure as a Service): Renting cloud computing service
- PaaS (Platform as a Service)
- SaaS (Software as service): offloading micro-service to another company

IaaS Infrastructure:
- company: AWS, google cloud etc
- VMs are used to run multiple servers on one physical machine 
- load balancer is used to split the load if one vm is unable to handle service.
- Micro-services: 
  - saves orders 
  - charges credit 
  - sending emails

# Java-script
- ECMA script
- variable types: var, let
- var: is older, is function scope. 
- let: is new way declaring variable starting with EC6, is block scope.
- naming conventions: any letter, underscore, dollar sign, NOT numbers
- JS is dynamically typed. (can store any data type in any var)
- JS Data types:
 - primitive datatypes:
    - String
    - Number
    - Boolean 
    - Undefined
    - Null
    - Big Int  (prefix 'n' in Number)
    - Symbol

  - non primitive:
    - Array 
    - Object
    - Function / class
    - Map 
    - Set

# String
- Defining string
  - using single quotes ('): `let name = 'hello my name is ${name}'`;

  - using double quotes ("): `let type = "double quotes"`;

  - back tick (template literal ): 
  ```Javascript
  let greet = `hello my name is ${name}";
  ```

- functions:
  - `string.length();` -> int
  - `string.substr(int From, int Length);` -> char[]
  - `string.replace(char[] string, char* replaceString);` -> char[] (new string)
  - `string.indexOf(char[] string)` -> int () (index of input string first char)
  - `string[index]` -> char
  - `new String()` and `String()` -> value (without new keyword) used rarely

# Number:
  - Int accurate upto 15 characters
  - Float accurate upto 17 characters

# Symbol
- function to create symbol: `Symbol("string")`;
- used to restrict usage of 'string' in program (like a keyword)

# Arrays:
- can hold mixed data
- mixed data: `arr = [1, 'two', 'three', 4, 5, true]`
- define Array: `let arr = [1,2,3,4,5];`
- Array constructor: `let arr2 = new Array('HTML', 'CSS', 'JS')`
- methods:
  - `arr.length`               => int length
  - `arr[index]`               => element
  - `arr.push(int element)`    => int length (of new array); adds element to the end of the list
  - `arr.unshift(int element)` => int length (of new array); adds element to the start of the list
  - `arr.pop()`                => int element; removes last element
  - `arr.shift()`              => int element; removes first element
  - `arr.length = int`         => int length of array; if less than before, slices till length; else, adds null elements
  - `arr.concat(arr2)`         => arr new; concatenates arr2 to arr

# Strings:
- methods:
  - str.length                                              => int length 
  - str.substr(int starting, int length)                    => new string
  - str.toUpperCase()                                       => new string
  - str.toLowerCase()                                       => new string
  - str.replace(char[] fromString, char[] toString)         => new string (replace first Occurance only)
  - str.replaceAll(char[] fromString, char[] toString)      => new string (replace all Occurance)
  - str.trim()                                              => trim white spaces (from both directions) 
