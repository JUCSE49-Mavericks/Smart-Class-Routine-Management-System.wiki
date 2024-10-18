---

# **Jest Unit Testing Tool Documentation**

## 📖 Overview  
Jest is a comprehensive testing framework for JavaScript applications. Known for its simplicity, speed, and flexibility, Jest offers built-in tools for assertions, mocks, and code coverage. It works seamlessly with libraries such as Node.js and React.

---

## **Key Features**  
- **Simple Setup:** No extra configuration needed.  
- **Mocking Utilities:** Create mocks for functions and modules.  
- **Snapshot Testing:** Capture UI output and detect unintended changes.  
- **Asynchronous Support:** Handle promises and async functions effortlessly.  
- **Performance:** Runs tests in parallel for faster results.  

---

## **Installation and Setup**  
1. Install Jest via npm:
   ```bash
   npm install --save-dev jest
   ```
2. Add the following script to your `package.json`:
   ```json
   "scripts": {
     "test": "jest"
   }
   ```
3. Run your tests using:
   ```bash
   npm test
   ```

---

## **Writing Tests with Jest**  
Create two files:  

**`sum.js`**  
```javascript
function sum(a, b) {
  return a + b;
}
module.exports = sum;
```

**`sum.test.js`**  
```javascript
const sum = require('./sum');

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```

When you run `npm test`, Jest will automatically detect and execute all test files.

---

## **Matchers in Jest**  
Jest provides various matchers for different types of assertions.  

### Basic Matchers  
```javascript
test('two plus two is four', () => {
  expect(2 + 2).toBe(4); // Strict equality
});
```

### Matchers for Objects  
```javascript
test('object comparison', () => {
  const obj = { a: 1, b: 2 };
  expect(obj).toEqual({ a: 1, b: 2 }); // Deep equality
});
```

### Handling Exceptions  
```javascript
function throwError() {
  throw new Error('Something went wrong');
}

test('throws error', () => {
  expect(() => throwError()).toThrow('Something went wrong');
});
```

---

## **Testing Asynchronous Code**  
Jest makes it simple to test async functions using **Promises** and **async/await**.  

### Using Promises  
```javascript
test('resolves with data', () => {
  return expect(Promise.resolve('data')).resolves.toBe('data');
});
```

### Using `async/await`  
```javascript
async function fetchData() {
  return 'fetched data';
}

test('async function returns data', async () => {
  const data = await fetchData();
  expect(data).toBe('fetched data');
});
```

---

## **Setup and Teardown**  
Use **`beforeEach()`**, **`afterEach()`**, **`beforeAll()`**, and **`afterAll()`** for managing setup and cleanup tasks.

```javascript
beforeEach(() => {
  console.log('Runs before each test');
});

afterEach(() => {
  console.log('Runs after each test');
});

test('example test', () => {
  expect(true).toBe(true);
});
```

---

## **Mock Functions**  
Mock functions allow you to monitor function calls and control return values.

### Basic Mock Example  
```javascript
const mockFn = jest.fn().mockReturnValue('default');

console.log(mockFn()); // 'default'
mockFn.mockReturnValueOnce('first call');
console.log(mockFn()); // 'first call'
console.log(mockFn()); // 'default'
```

### Mocking Modules  
```javascript
jest.mock('./user');
const user = require('./user');

user.getName.mockReturnValue('John Doe');

test('mocked function call', () => {
  expect(user.getName()).toBe('John Doe');
});
```

---

## **Jest Platform Tools**  
| **Feature**         | **Description**                                    |
|---------------------|----------------------------------------------------|
| **JSDOM**           | Simulates a browser-like environment for front-end testing. |
| **Snapshot Testing**| Captures component states to detect unexpected changes. |
| **Watch Mode**      | Automatically re-runs tests on file changes.        |
| **Coverage Reports**| Displays code coverage for better test insights.    |

---

## **Running Tests**  

### Run all tests:  
```bash
npm test
```

### Run tests in watch mode:  
```bash
npx jest --watch
```

### Generate code coverage report:  
```bash
npx jest --coverage
```

---

## **Conclusion**  
This documentation provides a practical guide to using Jest for unit testing JavaScript applications. With its robust matchers, mocking capabilities, and support for asynchronous testing, Jest ensures your code remains reliable and maintainable over time.

For further details, visit the [Jest Official Documentation](https://jestjs.io/).

---