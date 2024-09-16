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
```bash 
npx create-docusaurus@latest coding-standard 
classic cd coding-standard 
npm start 
```
This will create the default Docusaurus site structure.

## Adding Documentation

To add documentation about coding standards, create Markdown files in the `docs/` directory.

Each coding standard should have its own section:
- Naming Conventions
- Code Formatting
- Best Practices
- Error Handling

For example, to add a section on naming conventions, create a file `naming-conventions.md`:
```markdown
# Naming Conventions

## Variables
- Use `camelCase` for variables.
- Avoid single-letter variable names.

## Functions
- Function names should describe their purpose (e.g., `fetchData`). 
```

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

# Generating Documentation
After writing the documentation, run:
<p align="center">
  <img src="images/coding_standard_docusaurus/5.png" alt="image 5">
</p>
This command generates a static HTML site of documentation in the build/ directory.


To deploy it, for example, on GitHub Pages:
<p align="center">
  <img src="images/coding_standard_docusaurus/6.png" alt="image 6">
</p>


# Customizing Templates

Docusaurus allows custom themes and templates to adjust the look and feel of any documentation.

## To customize templates:

1. Modify the theme object in `docusaurus.config.js`:
<p align="center">
  <img src="images/coding_standard_docusaurus/7.png" alt="image 7">
</p>

2. Create custom layouts by modifying the default theme components.

# Best Practices for Writing Coding Standards

- **Consistency**: Use uniform naming conventions, indentation, and structure across all documentation files.
- **Clarity**: Ensure that each coding standard is clearly explained with examples.
- **Version Control**: Use versioning for different phases of coding standards.

# Deploying the Docusaurus Site

Docusaurus can easily be deployed to hosting services like GitHub Pages, Netlify, or any static site hosting service. For GitHub Pages:
<p align="center">
  <img src="images/coding_standard_docusaurus/8.png" alt="image 8">
</p>

# Installation Process and Tools for Docusaurus 2.x

## Step 1: Install Node.js

- **Node.js** is required to run Docusaurus. We can download and install it from Node.js.
- Confirm installation by running:
<p align="center">
  <img src="images/coding_standard_docusaurus/9.png" alt="image 9">
</p>
<p align="center">
  This will show the version of Node.js and npm (Node package manager) installed on our
machine.
</p>

## Step 2: Install Docusaurus

To create a new Docusaurus site, use the following steps:

1. Open a terminal (if we’re using Linux or macOS) or Command Prompt (if we’re using Windows).
2. Run the following command to create a new Docusaurus project:

<p align="center">
  <img src="images/coding_standard_docusaurus/10.png" alt="image 10">
</p>

- `npx create-docusaurus@latest` installs Docusaurus.
- `my-site` is the name of the project.
- `classic` is the preset template for the Docusaurus site.
- `npm start` starts the development server.


## Step 3: Open the Local Development Server

After running the `npm start` command, open the browser and go to http://localhost:3000. This opens a live Docusaurus development environment.

# Tools Used in Docusaurus Installation Process

## Bash

- **Bash** is a Unix shell and command-line interface used primarily in Linux and macOS systems. It allows users to execute commands and run scripts.
- In the Docusaurus setup, commands like `npx create-docusaurus@latest` and `npm start` are executed in the Bash shell or similar command-line interfaces (CLI).

## JavaScript

- **JavaScript** is a programming language primarily used to create interactive and dynamic web content.
- Docusaurus is built using React.js, a JavaScript library for building user interfaces. Therefore, JavaScript is heavily used in the coding and customization of Docusaurus components.
- For example, a JavaScript function in Docusaurus might look like this:
<p align="center">
  <img src="images/coding_standard_docusaurus/11.png" alt="image 11">
</p>

## Markdown

- **Markdown** is a lightweight markup language used for formatting text. It is used to write the documentation in Docusaurus.
- It converts simple, plain text into formatted HTML elements. For example:
<p align="center">
  <img src="images/coding_standard_docusaurus/12.png" alt="image 12">
</p>

- The above Markdown text will render as:
<p align="center">
  <img src="images/coding_standard_docusaurus/13.png" alt="image 13">
</p>

# Summary of Tools

- **Node.js**: JavaScript runtime environment that Docusaurus is built on.
- **npm**: Node package manager used to install Docusaurus and its dependencies.
- **Bash**: Command-line tool to execute Docusaurus setup commands.
- **JavaScript**: Programming language for building and customizing Docusaurus.
- **Markdown**: Used to write the documentation content in Docusaurus.

## Reference Resource:

1. [https://docusaurus.io/docs](https://docusaurus.io/docs)
2. [https://docusaurus.io/docs/category/getting-started](https://docusaurus.io/docs/category/getting-started)
3. [https://docusaurus.io/blog/tags](https://docusaurus.io/blog/tags)
4. [https://docusaurus.io/docs/versioning](https://docusaurus.io/docs/versioning)
5. [https://docusaurus.io/docs/create-doc](https://docusaurus.io/docs/create-doc)
6. [https://docusaurus.io/docs/next/styling-layout](https://docusaurus.io/docs/next/styling-layout)
7. [https://docusaurus.io/docs/deployment](https://docusaurus.io/docs/deployment)
