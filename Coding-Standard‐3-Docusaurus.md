# Coding Standard-3 Docusaurus

### Author: `Ummay Sumaiya Jahan`


### **Overview**
Docusaurus is a powerful tool to generate documentation websites, especially useful for
projects with static content like coding standards. This guide covers the best practices for
setting up and managing a consistent coding standard using Docusaurus.



### **Getting Started with Docusaurus**
Docusaurus helps to build static websites quickly and efficiently by following these steps:

1. Installation and Setup

To install Docusaurus, run:
<p align="center">
  <img src="images/coding_standard_docusaurus/1.png" alt="image 1">
</p>
This will create the default Docusaurus site structure.

## Adding Documentation

To add documentation about coding standards, create Markdown files in the `docs/` directory.

Each coding standard should have its own section:
- Naming Conventions
- Code Formatting
- Best Practices
- Error Handling

For example, to add a section on naming conventions, create a file `naming-conventions.md`:
<p align="center">
  <img src="images/coding_standard_docusaurus/2.png" alt="image 2">
</p>

# Tagging with Docusaurus

Docusaurus Markdown supports tags for better documentation organization. These tags are useful for indicating the types of documentation sections and making them easier to find.

## Common Tags in Docusaurus

- **@component**: Indicates a React component.
- **@param**: Describes the input to a function.
- **@returns**: Describes the return type of a function.

### Example
<p align="center">
  <img src="images/coding_standard_docusaurus/3.png" alt="image 3">
</p>

# Versioning Documentation

Docusaurus supports versioning, which is crucial for coding standards that may evolve. To enable versioning, add:
<p align="center">
  <img src="images/coding_standard_docusaurus/4.png" alt="image 4">
</p>
<p align="center">This will create a versioned copy of any documentation.</p>

#Generating Documentation
After writing the documentation, run:
<p align="center">
  <img src="images/coding_standard_docusaurus/5.png" alt="image 5">
</p>
This command generates a static HTML site of documentation in the build/ directory.


To deploy it, for example, on GitHub Pages:
<p align="center">
  <img src="images/coding_standard_docusaurus/6.png" alt="image 6">
</p>


