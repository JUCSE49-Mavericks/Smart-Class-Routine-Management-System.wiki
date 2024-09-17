# `Boundary Controller Event Architectural Pattern`


 #### The **Boundary Controller Even (BCE)** pattern is a powerful approach for organizing software architecture, particularly when dealing with event-driven or highly modular systems. This pattern encourages a clean separation of concerns by dividing the system into three main components: **Events**, **Controllers**, and **Boundaries**.
---
# `BCE Explained (Boundary-Control-Entity)`

**Boundary-Control-Entity (BCE)** is a software architecture pattern that organizes systems without distinguishing between frontend and backend. It treats all external systems uniformly.

<p align="center">
  <img src="images/ECB/1.png" alt="check">
</p>


## `Key Components of BCE:`

### Boundary
- Interface between the system and the outside world.
- Handles external communication, configuration, and connections.
- May contain API objects, separating them from domain objects to avoid unintended changes.

### Control
- Contains application logic, algorithms, and queries.
- Anything that doesn't fit neatly into Boundary or Entity resides here.

### Entity
- Holds domain objects (data structures with some behavior).
- Represents the core data and basic functionality of the system.
---
## `Layered Structure`
- **Outer Layer (Boundary)**: Communicates with external systems.
- **Middle Layer (Control)**: Processes logic and interactions.
- **Inner Layer (Entity)**: Contains core data structures.
---
## `BCE vs Three-Tier Architecture:`

- **Three-Tier Architecture**: Divided into Presentation, Domain, and Data layers (e.g., frontend, application, database).
- **BCE**:
  - **Entity** = Domain objects from the Data layer.
  - **Boundary** = Combines Presentation and Data access (without domain objects).
  - **Control** = Application logic.

---
## `When to Use the ECB Pattern`

<p align="center">
  <img src="images/ECB/2.png" alt="check">
</p>


`BCE is ideal for:`
- **Event-driven systems** (e.g., message queues or user actions).
- **Microservices architectures** with clear separation between logic and external systems.
- **Highly decoupled systems** needing flexible business logic.
---
## `How the BCE Pattern Works`

### `Scenario: A Task Management System`
Consider a task management system where users can create, edit, and delete tasks. Each of these actions represents an event in the system.

- **Event**: A user creates a new task. This is registered as a `CreateTaskEvent`.
- **Controller**: The `TaskController` receives the `CreateTaskEvent` and contains the business logic to handle task creation (e.g., validating input, checking for conflicts, permissions).
- **Boundary**: The controller interacts with a `TaskRepository` interface (the boundary) to store the task in the database, abstracting the persistence details.
---
`Here’s a high-level representation:`
<p align="center">
  <img src="images/ECB/4.png" alt="check">
</p>

In this scenario:
- The **event** is triggered when a user creates a task.
- The **controller** handles the logic.
- The **boundary** abstracts the connection to the database.
---
## `Benefits of the BCE Pattern`

- **Separation of Concerns**: BCE separates events, controllers, and boundaries, making the code easier to maintain and test.
- **Loose Coupling**: Decouples controllers from external services, enabling easier updates or swaps of components like databases or APIs.
- **Testability**: ECB simplifies unit testing by isolating controllers and boundaries.
- **Scalability**: Supports independent scaling of components, allowing controllers and boundaries to evolve separately.
- **Modularity**: Components can be developed and deployed independently, improving modularity in large systems.

---

## `BCE vs MVC:`

- **Model (MVC)** ~ **Entity (BCE)**: Handles data and business logic.
- **View (MVC)** ~ **Boundary (BCE)**: Manages user interfaces and external interactions.
- **Controller (MVC)** ~ **Control (BCE)**: Processes logic and manages input/output interactions.
---
## `Key Differences:`
| Pattern | Description                                                                                  |
|---------|----------------------------------------------------------------------------------------------|
| MVC     | Common in web development, emphasizing separation of user interface from data logic.          |
| BCE     | Broader, focusing on system-actor interactions and can be applied to systems without a UI.    |

---
## Conclusion

#### The BCE pattern offers a scalable, maintainable architecture, especially for event-driven and modular systems. It ensures a cleaner codebase and better adaptability, making it ideal for projects with complex workflows or event handling needs.
---
## `References`:[Boundary-Control-Entity-Architecture-The-Pattern-to-Structure-Your-Classes](https://vaclavkosar.com/software/Boundary-Control-Entity-Architecture-The-Pattern-to-Structure-Your-Classes)