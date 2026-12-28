# Silicon Sandwiches

Notes on the **Silicon Sandwiches** case study (kata) from *Fundamentals of Software Architecture* by Mark Richards and Neal Ford.

The book revisits this case study to demonstrate how different software architecture concepts and styles can be applied to the same problem.

## Architecture concepts

### Modular monolith architecture

A modular monolith is built from components that each match a business domain. It has a single database and is deployed as a single unit.

![Silicon Sandwiches modular monolith architecture](images/silicon-sandwiches-modular-monolith.svg)

#### Main parts

- **User interface:** one web-based UI, designed to work well on mobile devices too. A single UI keeps the cost down.
- **Purchase:** contains Order and Payment. It uses Promotion, MakeOrder, and Deliver.
- **MakeOrder:** contains Products. It uses Recipes and ManageInventory.
- **Deliver:** contains Address. It uses Location.
- **Promotion, Recipes, ManageInventory, and Location:** each has a Common part and a Local part. Recipes also uses ManageInventory.
- **Overrides:** holds the local customizations for recipes, inventory, promotion, and location.
- **Database:** one relational database shared by all components.

#### Key observation

This style has no built-in way to handle customization, so it has to be part of the domain design. Here, developers upload customizations through the Override endpoint, and every domain component must refer to it.

If time and resources allow, separate the database tables along the same lines as the components. That makes a later move to a distributed architecture much easier.

### Microkernel architecture

A microkernel architecture separates a small, stable core from plug-in components that provide application-specific capabilities. In the Silicon Sandwiches example, the API layer accepts requests from multiple client channels and routes them into the microkernel.

![Silicon Sandwiches microkernel architecture](images/silicon-sandwiches-microkernel.svg)

#### Main parts

- **Client channels:** iOS app, Android app, JSON integration, and web application.
- **API layer:** separate iOS API, Android API, JSON API, and Web API 1 / 2 / 3 entry points.
- **Microkernel core:** coordinates the plug-in architecture and shared capabilities.
- **Common plug-ins:** Recipes, Inventory, Promotion, and Location capabilities shared across domains.
- **Purchase domain:** contains the Order and Payment capabilities.
- **Delivery domain:** kept separate from Purchase; contains Delivery and Address capabilities.
- **Local plug-ins:** Recipes, Inventory, Promotion, and Location capabilities local to the relevant deployment or domain.
- **Databases:** a core database and separate local databases.

#### Key observation

Purchase and Delivery are separate domains. Delivery-related responsibilities (Delivery and Address) belong in the Delivery domain rather than being grouped under Purchase. The common and local plug-in sets expose corresponding capabilities to the domain components.

