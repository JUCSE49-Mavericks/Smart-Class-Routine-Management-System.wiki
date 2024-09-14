---
## `Author`
Akila Nipo

---

## `JSDoc Documentation`

![check](images/JSDoc/JSDoc_logo2.png)

---
## `Introduction`
JSDoc is a documentation generator for JavaScript code.It provides a structured way to document code and generate API documentation. It helps developers understand how to use and integrate various parts of the codebase through descriptive comments and examples. JSDoc can be used for documenting functions, parameters, return values, components, and custom types, improving code readability and maintainability.

---

## `Basic Syntax`
JSDoc comments are written above functions, methods, classes, or any other code blocks you want to document. They start with ` /** ` and end with ` */ `.

---
- **`Documenting a Function`**

     JSDoc allows you to document functions, including their parameters, return types, and a description of what the function does. Here's an example:

     ![check](images/JSDoc/sum.png)

- **`React Hooks`**

     We can document our hooks so that other developers can get more information regarding the returns in our hooks.
     
     ![check](images/JSDoc/nodejs.png)

- **`Fetch Data from an API`**

     The example shows how to use the fetchData function to fetch data from an `API` and handle both successful responses and errors.

     ![check](images/JSDoc/reactHook.png)

---

## Tags and Types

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

     ![check](images/JSDoc/global_installation.png)

- **`Local Installation`**

     To install JSDoc locally within  project, use this command. This ensures it's only available in the project where it's installed.

     ![check](images/JSDoc/local_installation.png)

---

## `Usage`

Once installed, you can generate documentation by running JSDocs on your source files. 

  <p>For more: <a href="https://youtu.be/Nqv6UkTROak?si=JFzXwwpsNYIk7u4j" target="_target">Click</a>.</p>

- **`For Single File`**

     ![check](images/JSDoc/single_file_generation.png)

- **`For All Files in a Directory`**

     ![check](images/JSDoc/all_files_generation.png)

_The generated documentation will be placed in an `out` folder by default. Open index.html inside this folder to view the documentation in your web browser._

---

## `Advantages & Disadvantages`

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
