# **MODEL VIEW CONTROLLER ARCHITECTURAL DESIGN PATTERN**

   The Model-View-Controller (MVC) is a design pattern used in software engineering to separate the concerns of an application into three interconnected components: the Model, the View, and the Controller. This separation allows for the modularization of code, making it easier to manage, test, and scale. MVC is widely used in web development frameworks like ASP.NET, Django, Ruby on Rails, and others.
The concept of MVCs was first introduced by **Trygve Reenskaug**, who proposed it as a way to develop desktop application GUIs.

## VISUAL REPRESENTATION

![MVC Architectural Design Pattern](images/MVC/MVC.PNG)

## KEY COMPONENTS OF MVC

**Model:** 
   * The backend that contains all the data logic. 
   * It directly manages the data, logic, and rules of the application.
   *  The Model receives inputs from the Controller and updates itself and the View accordingly.

**View:** 
   * The frontend or graphical user interface (GUI). 
   * It displays the data to the user and sends user commands to the Controller. 
   * The View only represents the Model's output to the user.

**Controller:** 
   * The brains of the application that controls how data is displayed. 
   * The Controller acts as an intermediary between the Model and the View. 
   * It listens to the user input from the View, processes it (including invoking changes in the Model), and updates the View.

## LAYERED STRUCTURE OF MVC
  
The MVC pattern follows a layered structure, with each layer having distinct responsibilities:

**Presentation Layer (View):** Manages the visual representation and user interaction.

**Business Logic Layer (Controller):** Processes user inputs, applies business rules, and manages the flow of data.

**Data Layer (Model):** Manages data, including database interactions and state.

![Layered architecture of MVC](images/MVC/layer.PNG)