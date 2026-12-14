# C4 Model – Practical Guidelines

This guide explains how to _use_ the C4 model to describe and communicate software architectures in a clear, consistent way.  
It’s based on Simon Brown’s C4 model for visualising software architecture. :contentReference[oaicite:0]{index=0}

---

## 1. What is the C4 Model?

The C4 model is a way to visualise software architecture using a small set of consistent abstraction levels and diagram types:

- **Abstractions:**
    - Person
    - Software System
    - Container (application / database / service)
    - Component
    - Code-level elements (optional) :contentReference[oaicite:1]{index=1}

- **Core diagrams (the “4” in C4):**
    1. **System Context**
    2. **Container**
    3. **Component**
    4. **Code (optional)** :contentReference[oaicite:2]{index=2}

- **Supporting diagrams (optional but useful):**
    - System landscape
    - Dynamic (how things collaborate over time)
    - Deployment (how software maps to infrastructure) :contentReference[oaicite:3]{index=3}

C4 is **notation independent** (you can use boxes-and-arrows, UML, PlantUML, Structurizr DSL, diagrams.net, etc.). :contentReference[oaicite:4]{index=4}

---

## 2. When to Use C4

Use C4 when you need to:

- Onboard new developers quickly.
- Explain architecture to non-technical stakeholders at the right level of detail.
- Align a team around a shared mental model of the system.
- Keep diagrams synchronized with code and system reality, not just “big design docs” that rot.

In practice, many teams find that **System Context** + **Container** diagrams already provide a lot of value, and **Component** / **Code** diagrams are created only where needed. :contentReference[oaicite:5]{index=5}

---

## 3. C4 Vocabulary & Abstractions

Use the C4 abstractions consistently:

### 3.1 Person

- A human user or role that interacts with your system.
- Examples: “Customer”, “Support Agent”, “Batch Operator”.

### 3.2 Software System

- A **system-level box** representing something that delivers value to a Person.
- Includes the system you’re designing plus important external systems (payment provider, CRM, identity provider, etc.). :contentReference[oaicite:6]{index=6}

### 3.3 Container

- A deployable or runnable **application or data store** inside a system.
- Examples:
    - Web app
    - Mobile app
    - API service
    - Background worker
    - Database
    - Message broker, etc.

### 3.4 Component

- A logical grouping of functionality within a container (not a class, but a “thing that can be implemented by code”).
- Usually maps to modules, packages, or cohesive groups of classes.

### 3.5 Code

- Classes, interfaces, functions, etc.
- Only diagram this level when necessary (e.g., security-critical parts, complex algorithms).

---

## 4. The Four Core Diagram Types

### 4.1 System Context Diagram (Level 1)

**Purpose**

Give a high-level picture of:

- The system in scope.
- The people who use it.
- The other systems it integrates with.
- High-level responsibilities and flows. :contentReference[oaicite:7]{index=7}

**What to show**

- One big box for your **System**.
- Boxes for **Persons** (users, roles).
- Boxes for **external systems**.
- Arrows for interactions (e.g. “Uses”, “Sends order to”, “Fetches user details from”).

**What to _avoid_**

- Internal details such as microservices, databases, queues.
- Technology details (ports, protocols) – keep it conceptual.

**Checklist**

- Can a new stakeholder understand what the system does in 1–2 minutes?
- Are all relationships labeled with meaningful verbs?
- Is it clear what is _inside_ vs _outside_ your system boundary?

---

### 4.2 Container Diagram (Level 2)

**Purpose**

Zoom into your system and show the **major building blocks** (containers) and how they communicate. :contentReference[oaicite:8]{index=8}

**What to show**

- All **containers**: API services, web apps, mobile apps, databases, caches, queues, etc.
- Responsibilities of each container (a short sentence inside the box).
- Key technologies (e.g. “Spring Boot REST API”, “React SPA”, “PostgreSQL database”).
- Relationships between containers and external systems:
    - Communication patterns (REST, AMQP, gRPC, events, etc.).
    - Direction of data flow.

**What to avoid**

- Over-detailing internals of containers (save that for component diagrams).
- Very low-level infrastructure (nodes, pods, IPs) – that’s for deployment diagrams.

**Checklist**

- Can a developer answer “where does this code run?” and “where is data stored?”.
- Is every arrow labeled with protocol / data format where relevant?
- Are containers named by responsibility, not implementation detail (e.g. “Orders API” > “ServiceA”)?

---

### 4.3 Component Diagram (Level 3)

**Purpose**

Show how a **single container** is internally structured in terms of components and how they collaborate. :contentReference[oaicite:9]{index=9}

**What to show**

- Components within a container, each with:
    - Name
    - Responsibility (short sentence)
    - Optional technology/framework if useful
- Relationships between components and:
    - Other components in the same container
    - Other containers / external systems

**Granularity guidelines**

- Components should be “big enough to talk about”, but not so small that the diagram becomes a class diagram.
- Group by functionality (e.g. “Order Management”, “Billing Integration”, “Authentication”).

**Checklist**

- Could someone guessing from the diagram sketch a rough package/module structure?
- Is there a clear separation of concerns?
- Does the diagram help explain important scenarios (e.g., “how do we handle payments?”)?

---

### 4.4 Code Diagram (Level 4)

**Purpose**

Optionally zoom even further into specific components to show **code-level structure** (classes, interfaces, etc.). :contentReference[oaicite:10]{index=10}

Typically used for:

- Security-sensitive areas.
- Complex algorithms or frameworks.
- Teaching a new team how a critical component is structured.

You can use UML class diagrams, simple box-and-line diagrams, or whatever notation your team prefers.

**Checklist**

- Is this extra level of detail actually useful to maintain?
- Does it help clarify something that the component diagram cannot?

---

## 5. Notation & Style Guidelines

C4 is notation-independent, but consistent styling makes diagrams easier to read. :contentReference[oaicite:11]{index=11}

### 5.1 Shapes & Borders

- Use **different shapes** or border styles for:
    - Persons
    - Software systems
    - Containers
    - Components
- Keep it simple: don’t overload the diagram with many different shapes/colors.

### 5.2 Colors

- Use colors to improve readability, not to carry critical meaning.
- Ensure diagrams still make sense in grayscale (for print / accessibility). :contentReference[oaicite:12]{index=12}

### 5.3 Labels & Text

- Use **clear, descriptive names**:
    - Prefer “Orders API” over “Svc1”.
    - Prefer “Customer” over “User123”.
- Always label relationships with **verbs**:
    - “Places orders via”
    - “Reads from”
    - “Publishes events to”
- Optional but helpful: add short responsibilities inside each box:
    - “Handles checkout and payment processing”.

### 5.4 Arrows & Direction

- Arrow direction should indicate **who calls whom** or **data flow**.
- Try to keep diagrams mostly left-to-right or top-to-bottom to avoid visual spaghetti.

---

## 6. Step-by-Step: How to Create C4 Diagrams

### Step 1 – Define goals & audience

- Who is this for? (Developers, architects, managers, external partners?)
- What decisions or conversations should the diagrams support?

### Step 2 – Draw the System Context

- Identify:
    - People (users, operators, supporting roles).
    - Systems your system interacts with.
- Draw:
    - One box for your system.
    - People and external systems around it.
    - Labeled interactions.

### Step 3 – Draw the Container Diagram(s)

- Make a list of all applications, services, databases, queues, etc.
- For each:
    - Give it a clear name and responsibility.
    - Note the main technology/runtime if helpful.
- Draw:
    - All containers and how they connect to each other, to users, and to external systems.

### Step 4 – Break out Component Diagrams where needed

- Choose important or complex containers.
- Identify key components:
    - Domain components
    - Adapters
    - External integration points
- Draw how they collaborate and what each is responsible for.

### Step 5 – Add Code Diagrams only where valuable

- For tricky or critical parts (e.g. auth, payment, concurrency-heavy modules).
- Use class or package diagrams to clarify structure.

### Step 6 – Review & iterate

- Walk through key use cases using the diagrams:
    - “Show me what happens when a user places an order.”
- Remove anything that doesn’t help answer real questions.
- Keep diagrams small and focused; split across multiple diagrams if needed.

---

## 7. Keeping C4 Diagrams Healthy

### 7.1 Versioning & Location

- Store diagrams **with the code** (same repo or a closely related repo).
- Treat diagrams as **versioned artifacts** – update with significant architecture changes.

### 7.2 “Good Enough” Detail

- Don’t aim for perfect completeness; aim for **useful and current**.
- Prioritize:
    - System Context: always up to date.
    - Container: up to date for main system(s).
    - Component/Code: only for high-value areas.

### 7.3 Governance

- Decide as a team:
    - Which diagrams are mandatory?
    - Who is responsible for updating them?
    - How often they are reviewed (e.g., at major releases or architecture reviews).

---

## 8. Tooling Options

You can draw C4 diagrams with many tools; the model is intentionally **tool-agnostic**. :contentReference[oaicite:13]{index=13}

Examples:

- **Structurizr / Structurizr DSL** – C4-focused modeling and diagramming environment.
- **PlantUML with C4 libraries** – text-based diagrams in code repositories.
- **IcePanel, diagrams.net, Lucidchart, etc.** – general diagramming tools that can be styled to follow C4.
- **Markdown-based docs** combined with embedded diagrams – good for living architecture docs.

Pick tools that:

- Fit into your existing development workflow.
- Make it easy to keep diagrams in sync with code.
- Allow collaboration and reviewing (PRs, comments, etc.).

---

## 9. Quick C4 Checklist

Use this as a final sanity check:

- [ ] System Context diagram exists and clearly shows users + neighboring systems.
- [ ] Container diagram exists for each major system and is understandable by new team members.
- [ ] Component diagrams exist for the “interesting” containers (not every single one).
- [ ] All relationships are labeled with meaningful verbs.
- [ ] Diagrams use consistent naming, shapes, and colors.
- [ ] Diagrams are stored with code and updated as part of the development process.
- [ ] The level of detail is appropriate for the audience (no accidental deep dives in high-level diagrams).

---

## 10. Summary

The C4 model is about **clear communication at the right level of abstraction**, not fancy graphics. By consistently applying the four diagram levels (Context, Container, Component, Code) and keeping diagrams lightweight and current, teams can share and evolve architecture knowledge effectively. :contentReference[oaicite:14]{index=14}  

## 11. References

https://www.youtube.com/watch?v=FwG3KGa9-WE