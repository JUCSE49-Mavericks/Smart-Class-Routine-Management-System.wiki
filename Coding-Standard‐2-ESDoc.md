# Coding Standard-2 ESDoc

### Author: `Tajrimin Mitu`
---

## **Overview**

This document serves as a comprehensive guide for documenting JavaScript projects using **ESDoc**. It covers the basic and advanced usage of ESDoc, from setting up documentation to customizing templates and using plugins effectively. By following this standard, developers will be able to generate clear, consistent, and user-friendly documentation for their codebase, helping to improve project maintainability and understanding.

---

### **1. Getting Started with ESDoc**

#### **1.1 Installation**
To start using ESDoc, it needs to be installed via npm in your project:
```bash
npm install esdoc --save-dev
```

Alternatively, install it globally if it will be used across multiple projects:
```bash
npm install -g esdoc
```

#### **1.2 Running ESDoc**
Once installed, generate the documentation by running:
```bash
npx esdoc -c esdoc.json
```

#### **1.3 Directory Setup**
- **Source Directory**: The source folder should include all your code files (`.js` or `.ts`). By default, the `src` folder is expected to be the primary source for documentation.
- **Output Directory**: The generated documentation files will be saved in the `docs` directory by default unless another path is configured.

---

### **2. Adding Documentation Comments**

#### **2.1 Basic Comment Structure**
ESDoc follows the JSDoc-style format for comments. Each major code entity (class, method, function, property) must have its own comment block. A comment block should follow this format:

```js
/**
 * [Short Description of Functionality]
 *
 * [Detailed Description]
 *
 * @param {DataType} paramName - Description of parameter.
 * @returns {ReturnType} - Description of what is returned.
 */
function example(param1, param2) {
  // implementation
}
```

#### **2.2 Class Documentation**
Every class should have a block comment that includes a description of its role in the project:

```js
/**
 * Class representing a User.
 * @class
 */
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  /**
   * Get the user's name.
   * @returns {string} The name of the user.
   */
  getName() {
    return this.name;
  }
}
```

#### **2.3 Module Documentation**
Modules should also have documentation that specifies the purpose of the file:
```js
/**
 * @module app/services/userService
 */
```

---

### **3. Generating Documentation**

#### **3.1 Basic Command**
To generate the documentation using a configuration file (`esdoc.json`), run:
```bash
npx esdoc -c esdoc.json
```
This will output the documentation in the folder specified in the config file.

#### **3.2 Viewing the Generated Documentation**
- After running ESDoc, the generated documentation is available in the `docs` directory. Open the `index.html` file in a browser to view the documentation.

#### **3.3 Command-Line Arguments**
- **Basic Usage**:  
  ```bash
  esdoc -c esdoc.json
  ```

- **Command-Line Options**:
  - `-c` or `--config`: Specify the path to the configuration file.
  - `--debug`: Enable debug mode for additional logging.
  - `-v` or `--version`: Output the version of ESDoc.

Example:
```bash
npx esdoc --config esdoc.config.json --debug
```

---

### **4. Customizing Templates**

#### **4.1 Default Template Customization**
ESDoc comes with a default template, but it can be customized using the configuration file (`esdoc.json`). Some useful options include:

- **Show Longnames in Navigation Column**:
  ```json
  {
    "nav": true
  }
  ```

- **Show Current Date in Footer**:
  ```json
  {
    "footer": {
      "showDate": true
    }
  }
  ```

#### **4.2 Overriding the Default Template Layout**
To override the layout, create a new template file and modify the configuration to use it:
```json
{
  "template": {
    "layout": "./custom_layout.hbs"
  }
}
```

#### **4.3 Copying Static Files to Output Directory**
If you need to include static assets (e.g., CSS, images) in the documentation:
```json
{
  "template": {
    "static": "./static/"
  }
}
```

---

### **5. Namepaths in ESDoc**

#### **5.1 Basic Namepath Usage**
Namepaths refer to the qualified name of an entity (like functions, objects, or classes). For example, you can document nested objects or classes within a namespace:
```js
/**
 * @namespace myApp.utils
 */
var utils = {
  /**
   * Generate a random string.
   * @function
   */
  randomString: function() {
    return Math.random().toString(36).substring(7);
  }
};
```

#### **5.2 Chaining Namepaths**
Chaining allows referring to multiple nested objects or methods:
```js
/**
 * @namespace myApp.utils.date
 * @function myApp.utils.date.format
 */
function formatDate(date) {
  // Implementation
}
```

#### **5.3 Special Cases for Objects with Special Characters**
Objects that use special characters (e.g., `$`, `_`) should be documented carefully:
```js
/**
 * @typedef {Object} $mySpecialObject
 */
```

---

### **6. Command-Line Options for ESDoc**

#### **6.1 Basic Usage**
To run ESDoc:
```bash
esdoc -c esdoc.json
```

#### **6.2 Available Options**
- `--config`: Path to a custom configuration file.
- `--debug`: Enable debug mode to display more detailed logs.
- `--version`: Output the current version of ESDoc installed.

Example with custom configuration:
```bash
npx esdoc -c custom_esdoc.json --debug
```

---

### **7. Configuring ESDoc**

#### **7.1 Configuration File Setup**
The `esdoc.json` file contains configuration options that control how documentation is generated. A typical configuration includes the following:
```json
{
  "source": "./src",
  "destination": "./docs",
  "includes": ["\\.js$"],
  "excludes": ["node_modules"],
  "plugins": [
    {"name": "esdoc-standard-plugin"}
  ]
}
```

- **source**: The directory containing the source code to be documented.
- **destination**: Where the generated documentation will be saved.
- **includes**: Patterns for files to include.
- **excludes**: Patterns for files to exclude.

#### **7.2 Recursion Depth**
By default, ESDoc will search through the entire project directory. To limit the recursion depth:
```json
{
  "depth": 2
}
```

#### **7.3 Specifying Input Files**
Limit the source files to specific patterns using regex:
```json
{
  "includes": ["\\.js$"],
  "excludes": ["node_modules", "test"]
}
```

---

### **8. Configuring Plugins**

ESDoc allows the use of several plugins to enhance the functionality. Some commonly used plugins include:

#### **8.1 ESDoc Standard Plugin**
This plugin provides core documentation features such as rendering classes, functions, and comments:
```json
{
  "plugins": [
    {"name": "esdoc-standard-plugin"}
  ]
}
```

#### **8.2 ECMAScript Proposal Plugin**
To enable documentation for ECMAScript proposals (e.g., decorators, optional chaining):
```json
{
  "plugins": [
    {"name": "esdoc-ecmascript-proposal-plugin", "option": {"all": true}}
  ]
}
```

#### **8.3 Other Useful Plugins**
- **Accessor Plugin**: To document getter/setter methods.
- **TypeScript Plugin**: If your project uses TypeScript.

---

### **9. Configuring Tags**

Use block and inline tags to add clarity to your documentation.

#### **9.1 Block Tags**
Common block tags include:
- `@param`: Define a parameter for a function.
- `@return`: Specify what the function returns.
- `@class`: Document a class.

Example:
```js
/**
 * @class
 * @param {string} name - Name of the user.
 */
class User {}
```

#### **9.2 Inline Tags**
Inline tags can be used within a comment block. For example:
```js
/**
 * Returns the sum of two numbers. Use {@link add} to see the full implementation.
 */
function sum(a, b) {}
```

---

### **10. Markdown Plugin**

ESDoc supports Markdown via the Markdown plugin. To enable Markdown in your documentation:
```json
{
  "plugins": [
    {"name": "esdoc-standard-plugin"},
    {"name": "esdoc-plugin-markdown"}
  ]
}
```

#### **10.1 Using Markdown in Documentation**
- You can format documentation comments using Markdown:
  ```js
  /**
   * # User
   * - **name**: The name of the user.
   * - **email**: The user's email.
   */
  class User {}
  ```

#### **10.2 Converting Markdown in Additional Tags**
Use Markdown for

 other tags by enabling conversion:
```json
{
  "markdown": {
    "additionalTags": ["description"]
  }
}
```

---

### **11. Including README and Package Files**

You can include the project's README and `package.json` in the generated documentation:
```json
{
  "package": "./package.json",
  "readme": "./README.md"
}
```

#### **11.1 Methods to Include Files**
- **README**: Included as the landing page.
- **Package File**: Generates detailed information about the package dependencies.

---

### **12. License Information**

Include your project’s license details in the generated documentation by specifying the path to the license file:
```json
{
  "license": "./LICENSE"
}
```

---

### **13. Reference Section for ESDoc**

For detailed references and more examples on ESDoc usage, visit the following resources:
- [ESDoc Official Documentation](https://esdoc.org/)
- [ESDoc GitHub Repository](https://github.com/esdoc/esdoc)
- [Markdown Plugin](https://www.npmjs.com/package/esdoc-plugin-markdown)

---