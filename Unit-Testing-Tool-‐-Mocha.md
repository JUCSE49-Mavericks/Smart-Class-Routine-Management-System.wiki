# `Mocha: A JavaScript Test Framework`

<p align="center">
  <img src="images/Unit Testing Tool/mocha-logo.png" alt="check">
</p>

## `Author`: <a href="Akila-Page" style="text-decoration: none;">Akila Nipo</a>

## `Overview`
Mocha is a widely-used JavaScript test framework that runs on Node.js and in the browser. It allows developers to write and execute tests for their applications efficiently, offering a flexible and extensible environment that supports various testing styles and methodologies.

---

## `Key Features of Mocha`

- [**Organized Test Structure**](https://mochajs.org/#wallabyjs) 

- [**Asynchronous Testing**](https://mochajs.org/#delayed-root-suite)

- [**Customizable Assertions**](https://mochajs.org/#assertions) 

- [**Browser Compatibility**](https://mochajs.org/#running-mocha-in-the-browser)

- [**Reporting Options**](https://mochajs.org/#test-duration)  

- [**Lifecycle Hooks**](https://mochajs.org/#hooks)

 ➡️ [**For more, explore Mocha's features here**](https://mochajs.org/#features)

---

## 📋 `Setting Up Mocha  : A Quick Guide`

### 1️⃣ Prerequisites
- **Ensure Node.js is installed** 
---

## 2️⃣ Install Mocha

- ### **`Local installation`**
  ```bash
  npm install mocha

- ### **`Global installation`**
  ```bash
  npm install -g mocha

- ### **`Install as a development dependency`**
  ```bash
   npm install --save-dev mocha
  ```
---

## 3️⃣ Add a Test Script in `package.json`

Open your **`package.json`** file and add the following under **`"scripts"`**:

```json
"scripts": {
  "test": "mocha"
}

```
---

## 4️⃣ Create a Test Directory and Files

I've created a folder named `test/` in the root of my project.

Inside the **`test/`** folder, I have created a test file (e.g., **`syllabusFilter.test.js`**).

---

## 5️⃣ Write a Test for Sample Test Case 
In this step,I've written test cases for the **`fetchCourseData`** function from my **`syllabusFilterController.js`**. Here’s how you to set it up:

🔹 **5.i) `fetchCourseData` method:**
<p align="center">
  <img src="images/Unit Testing Tool/fetchcoursedatafunction.jpg" alt="check" style="width: 40px; height: 40px;">
</p>

🔹  **5.ii) Import necessary libraries in `test/syllabusFilterController.js`**
<p align="center">
  <img src="images/Unit Testing Tool/libraryimports.jpg.png" alt="check" style="width: 40px; height: 40px;">
</p>

🔹  **5.iii) should return an error if department not found:** This test ensures that the **`fetchCourseData`** function correctly returns an error with the message 'Department not found' when an invalid department name is provided.

🔹  **5.iv) should return an error if session not found:** This test verifies that the **`fetchCourseData`** function returns the appropriate error message 'Session not found' when a valid department is given but an invalid session is requested.

🔹  **5.v) should return an error if the exam year does not exist:** This test checks that the **`fetchCourseData`** function responds with the error message 'Exam year not found' when valid department and session parameters are supplied, but the specified exam year does not exist.
<p style="display: flex; justify-content: space-around;">
  <img src="images/Unit Testing Tool/test1.jpg" alt="Image 1" style="width: 100px; height: 100px;">
  <img src="images/Unit Testing Tool/test2.jpg" alt="Image 2" style="width: 100px; height: 100px;">
  <img src="images/Unit Testing Tool/test3.jpg" alt="Image 3" style="width: 100px; height: 100px;">
</p>


---


## 6️⃣ **Run Tests**  
Execute the following command to run your tests:

```bash
npx mocha .\syllabusFilter.test.js
```
<p align="center">
  <img src="images/Unit Testing Tool/runtests.jpg" alt="check" style="width: 40px; height: 40px;">
</p>

---

## 7️⃣ **Test Output**

<p align="center">
  <img src="images//Unit Testing Tool/testoutputs.jpg" alt="check" style="width: 40px; height: 40px;">
</p>

---

## **`Assertions`**

[**Click Here**](https://mochajs.org/#assertions) 

---

## `Mocha Vs Other Unit Testing Tools`

### 📌Mocha vs. Jest

| Feature                          | Mocha                                                   | Jest                                                  |
|----------------------------------|---------------------------------------------------------|-------------------------------------------------------|
| **Flexibility**               | Allows customization with different assertion and mocking libraries (like Chai and Sinon). | Built-in features, which can be limiting.             |
| **Asynchronous Testing**      | Handles async testing well with callbacks, promises, or async/await. | Supports async testing but can be more complex.       |
| **Community & Ecosystem**     | Has a large community with many plugins.                | Popular in the React community and offers good documentation. |
| **Test Reporting**            | Provides various reporters for customizing output.      | Has built-in reporting but is less customizable.      |

---

### 📌Mocha vs. Cypress

| Feature                          | Mocha                                                   | Cypress                                                |
|----------------------------------|---------------------------------------------------------|-------------------------------------------------------|
| **Focus**                     | Primarily for unit and integration testing.            | Focused on end-to-end testing for web applications.    |
| **Browser Testing**           | Can run tests in both Node.js and browsers.            | Runs tests in the browser and simulates user interactions. |

---

### 📌Mocha vs. Jasmine

| Feature                          | Mocha                                                   | Jasmine                                               |
|----------------------------------|---------------------------------------------------------|-------------------------------------------------------|
| **Flexibility**               | More flexible, allowing different assertion libraries.  | More opinionated with built-in assertions.            |
| **Setup**                     | Simpler to set up.                                     | Can be more complex due to its built-in features.     |

---

## `References`:[Mocha](https://mochajs.org/)