
---

# **Coding Conventions and Guidelines for JavaScript**

---


## **1. Naming Conventions**

### **1.1 General:**
- **Avoid overly general or wordy names.**
  - **Bad Practice:**  
    ```js
    var data_structure, my_list, info_map;
    ```
  - **Good Practice:**  
    ```js
    var userProfile, menuOptions, wordDefinitions;
    ```

- **When using camelCase, capitalize all letters of an abbreviation (e.g., HTTPServer).**

### **1.2 Variables:**
- **Use `camelCase` for variable and function names.**  
  - **Example:**  
    ```js
    let examRoll, studentId;
    let isSubmitted = false;
    ```

### **1.3 Constants:**
- **Use `UPPERCASE_WITH_UNDERSCORES` for constants.**  
  - **Example:**  
    ```js
    const MAX_USERS = 100;
    const API_URL = "https://example.com/api";
    ```

### **1.4 Classes:**
- **Follow PascalCase for class names.**  
  - **Example:**  
    ```js
    class UserProfile {
      constructor(name, age) {
        this.name = name;
        this.age = age;
      }
    }
    ```

- **Class properties and methods should use camelCase.**

### **1.5 Functions:**
- **Use `camelCase` for function names.**  
  - **Example:**  
    ```js
    function calculateTotalPrice() {
      // Logic here
    }
    ```

### **1.6 Booleans:**
- **Prefix boolean variables or methods with `is`.**  
  - **Example:**  
    ```js
    let isLoggedIn = false;
    function isUserActive(userId) {
      // Logic here
    }
    ```

---

## **2. Code Layout**

### **2.1 Indentation:**
- **Use 4 spaces for indentation.**
  - **Example:**
    ```js
    function calculateTotalPrice(price, taxRate) {
        let tax = price * taxRate;
        let total = price + tax;
        return total;
    }

    if (total > 100) {
        console.log('High price');
    } else {
        console.log('Reasonable price');
    }
    ```

### **2.2 Maximum Line Length:**
- **Limit lines to 80 characters.**  
  - **Example:**
    ```js
    const totalIncome = baseIncome
        + investmentIncome
        - expenses;
    ```

### **2.3 Blank Lines:**
- **Use blank lines to separate sections of code for clarity.**
  - **Example:**
    ```js
    // Function 1
    function fetchData() {
      // logic
    }

    // Function 2
    function processData() {
      // logic
    }
    ```

### **2.4 Whitespace in Expressions and Statements:**
- **Avoid extraneous whitespace.**
  - **Correct:**
    ```js
    const result = (x + y) * z;
    ```
  - **Wrong:**
    ```js
    const result = ( x + y ) * z ;
    ```

### **2.5 Use of Semicolons:**
- **Always use semicolons** to avoid potential pitfalls due to automatic semicolon insertion (ASI).
  - **Example:**
    ```js
    let totalPrice = 100;
    let taxRate = 0.05;

    function calculateTax(price, taxRate) {
        return price * taxRate;
    }
    ```

---

## **3. Comments and Documentation**

### **3.1 Comments:**
- **Use comments to explain complex logic.**
  - **Single-line comments:**  
    ```js
    // Increment the count by 1
    count += 1;
    ```

- **Multi-line comments:**  
    ```js
    /*
     * This is a longer comment that explains
     * multiple steps in the code.
     */
    ```

### **3.2 Documentation Strings:**
- **Write JSDoc-style documentation for public functions and classes.**
  - **Example:**
    ```js
    /**
     * Calculates the sum of two numbers.
     * @param {number} a - The first number.
     * @param {number} b - The second number.
     * @returns {number} The sum of `a` and `b`.
     */
    function calculateSum(a, b) {
      return a + b;
    }
    ```

---

## **4. Declarations and Assignments**

### **4.1 Variable Declarations:**
- **Use `const` for constants** and **`let` for mutable variables**. Avoid using `var`.
  - **Example:**
    ```js
    const taxRate = 0.05; // Constant value
    let totalPrice = 100; // Mutable value
    ```

### **4.2 Function Declarations:**
- **Use function declarations** where hoisting is required, and **arrow functions** for shorter syntax and `this` binding in callbacks.
  - **Example:**
    ```js
    // Function declaration
    function greet(name) {
        return `Hello, ${name}`;
    }

    // Arrow function
    const add = (a, b) => a + b;
    ```

---

## **5. Object and Array Manipulation**

### **5.1 Destructuring:**
- **Use destructuring** for more readable code when working with objects and arrays.
  - **Example:**
    ```js
    const user = { name: 'Alice', age: 25 };
    const { name, age } = user;

    const numbers = [1, 2, 3];
    const [first, second, third] = numbers;
    ```

### **5.2 Spread Operator:**
- **Use the spread operator** for copying and merging arrays/objects.
  - **Example:**
    ```js
    const userWithAddress = { ...user, address: '123 Main St' };
    const numbersCopy = [...numbers];
    ```

---

## **6. Member Access and Modifiers**

### **6.1 Public Members:**
- Public properties and methods use standard naming conventions.
  - **Example:**
    ```js
    class User {
        constructor(name, age) {
            this.name = name; // public
            this.age = age;   // public
        }

        displayInfo() {
            console.log(`Name: ${this.name}, Age: ${this.age}`);
        }
    }
    ```

### **6.2 Protected Members (Convention):**
- **Prefix with `_` to indicate "protected" members.**
  - **Example:**
    ```js
    class Car {
        constructor(brand) {
            this._brand = brand; // "protected" (by convention)
        }
    }
    ```

### **6.3 Private Members:**
- **Use `#` to declare private members.**
  - **Example:**
    ```js
    class BankAccount {
        #balance = 0; // private

        deposit(amount) {
            this.#balance += amount;
        }
    }
    ```

---

## **7. Error Handling**

### **7.1 try/catch:**
- **Use try/catch for error handling.**
  - **Example:**
    ```js
    try {
        let result = riskyOperation();
    } catch (error) {
        console.error('Operation failed', error);
    }
    ```

### **7.2 Promises:**
- **Handle promises using `.then()`/`.catch()` or `async/await`.**
  - **Example:**
    ```js
    async function fetchData() {
        try {
            let response = await fetch('/api/data');
            let data = await response.json();
            console.log(data);
        } catch (error) {
            console.error('Fetching failed', error);
        }
    }
    ```

---

## **8. Class Member Order**

### **Member Order:**
1. Static properties
2. Static methods
3. Instance properties
4. Constructor
5. Public instance methods
6. Private/Protected methods

### **Example:**
```js
class User {
    // 1. Static properties
    static MIN_AGE = 18;

    // 2. Static methods
    static isValidAge(age) {
        return age >= User.MIN_AGE;
    }

    // 3. Instance properties
    _balance; // protected (convention)
    #password; // private

    // 4. Constructor
    constructor(name, age, password) {
        this.name = name;
        this.age = age;
        this.#password = password;
        this._balance = 0;
    }

    // 5. Public methods
    deposit(amount) {
        this._balance += amount;
    }

    // 6. Private/Protected methods
    #resetPassword(newPassword) {
        this.#password = newPassword;
    }
}
```

---

## **9. References**

- **[Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)**
- **[Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)**
- **[MDN JavaScript Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)**
- **[ECMAScript 2022 (ES13)](https://tc39.es/ecma262/)**

---
