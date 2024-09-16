---
## `Author`: [Akila Nipo](Akila_Page)

---

## `JSDoc Documentation`

<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="check">
</p>

---
## `Introduction`
JSDoc is a documentation generator for JavaScript code.It provides a structured way to document code and generate API documentation. It helps developers understand how to use and integrate various parts of the codebase through descriptive comments and examples. JSDoc can be used for documenting functions, parameters, return values, components, and custom types, improving code readability and maintainability.

---

## `Basic Syntax`
JSDoc comments are written above functions, methods, classes, or any other code blocks you want to document. They start with ` /** ` and end with ` */ `.

---
- **`Documenting a Function`**

     JSDoc allows you to document functions, including their parameters, return types, and a description of what the function does. Here's an example:

     
   <p align="center">
      <img src="images/JSDoc/sum.png" alt="check">
   </p>

- **`React Hooks`**

     We can document our hooks so that other developers can get more information regarding the returns in our hooks.
     
    
   <p align="center">
      <img src="images/JSDoc/reactHook.png" alt="check">
   </p>

- **`Fetch Data from an API`**

     The example shows how to use the fetchData function to fetch data from an `API` and handle both successful responses and errors.
   <p align="center">
      <img src="images/JSDoc/nodejs.png" alt="check">
   </p>
  


---

## `Tags and Types`

| **Tag**        | **Description**                                                                                                   |
|----------------|-------------------------------------------------------------------------------------------------------------------|
| **`@param`**   | Describes a function parameter, including its name and data type, and provides a brief description.                |
| **`@returns`** | Describes the return value of a function, including its data type and a brief description of what it returns.       |
| **`@example`** | Provides a code example demonstrating how to use the function or feature being documented.                        |
| **`@deprecated`** | Indicates that a function or feature is deprecated, typically including information about what to use instead. |
| **`@typedef`** | Defines a custom type or object schema, documenting its properties and their types.                              |

---

## `Installation`

To install JSDoc, one can choose between global and local installation:

- **`Global Installation`**

     To install JSDoc globally on local machine, use the following command. This allows you to run JSDoc from any directory.

     
   <p align="center">
      <img src="images/JSDoc/global_installation.png" alt="check">
   </p>


- **`Local Installation`**

     To install JSDoc locally within  project, use this command. This ensures it's only available in the project where it's installed.
   <p align="center">
          <img src="images/JSDoc/local_installation - Copy.png" alt="local">
   </p>

---

## `Usage`

Once installed, you can generate documentation by running JSDocs on your source files. 

  <p>For more: <a href="https://youtu.be/Nqv6UkTROak?si=JFzXwwpsNYIk7u4j" target="_target">Click</a>.</p>

- **`For Single File`**

    
   <p align="center">
      <img src="images/JSDoc/single_file_generation.png" alt="check">
   </p>

- **`For All Files in a Directory`**

 
  <p align="center">
      <img src="images/JSDoc/all_files_generation.png" alt="check">
   </p>

_The generated documentation will be placed in an `out` folder by default. Open index.html inside this folder to view the documentation in your web browser._

---

### `Advantages & Disadvantages`

**`Advantages`**

- **Improved Code Readability**: JSDocs enhances code understanding through inline documentation, including descriptions, parameter details, and return values.

- **Automatic Documentation Generation**: Converts JSDoc comments into structured HTML documentation automatically.

- **Integration with TypeScript**: Facilitates conversion from JavaScript to TypeScript by documenting custom types and interfaces.

- **Code Examples**: Allows inclusion of code snippets to demonstrate usage, which speeds up the learning curve for other developers.

- **Deprecated Code Handling**: Flags deprecated code, guiding developers to newer alternatives.



**`Disadvantages`**

- **Documentation Maintenance**: Requires ongoing updates to comments to ensure they remain accurate as code evolves.

- **Overhead for Small Projects**: For small projects, the overhead of adding JSDoc comments might be unnecessary.

- **Local Installation Complexity**: Running JSDocs locally requires specific commands or script setups, which can be cumbersome compared to global installation.

In summary, JSDocs is a powerful tool for generating comprehensive API documentation and improving code clarity, with some trade-offs related to maintenance and setup complexity.

---

### `Comparative Analysis: JSDoc vs. ESDoc vs. Docusaurus`

#### **Purpose**

- **JSDoc**: Generates API documentation from code comments.
- **ESDoc**: Focuses on modern JavaScript documentation with strong ES6+ support.
- **Docusaurus**: Creates content-rich documentation websites (guides, manuals).

#### **Ease of Setup**

- **JSDoc**: Easy to install and configure.
- **ESDoc**: Moderate setup with additional configuration for advanced features.
- **Docusaurus**: Moderate to complex, involves setting up a static site generator and configuring a documentation site.

#### **Documentation Type**

- **JSDoc**: Technical/API documentation from code comments.
- **ESDoc**: Detailed API documentation with support for modern JavaScript features.
- **Docusaurus**: Manual and content-driven documentation, not based on code comments.

#### **Support for Modern JavaScript Features**

- **JSDoc**: Basic support, extendable with plugins.
- **ESDoc**: Strong support for ES6+ features like async/await and decorators.
- **Docusaurus**: Not applicable, focuses on content rather than code features.

#### **Community and Ecosystem**

- **JSDoc**: Large community, extensive resources, and plugins.
- **ESDoc**: Smaller community, less active development.
- **Docusaurus**: Growing community, strong support within the React ecosystem.

#### **Customization and Extensibility**

- **JSDoc**: Customizable with templates and plugins.
- **ESDoc**: Less customizable, more out-of-the-box functionality.
- **Docusaurus**: Highly customizable with React components.

#### **Maintenance and Updates**

- **JSDoc**: Regular updates and active maintenance.
- **ESDoc**: Less frequent updates, slower development.
- **Docusaurus**: Regular updates and maintenance, especially in the React ecosystem.

---
#### `References`:[Click Here](https://medium.com/@martink_rsa/js-docs-a-quickstart-guide-da6ce5df4a73)