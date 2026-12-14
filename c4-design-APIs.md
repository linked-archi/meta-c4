# Design API Interfaces in C4

C4 doesn’t have a separate “interface” element like ArchiMate’s *ApplicationInterface* – you have to make that
distinction by **how you name boxes and how you draw relationships**. You can still get a very similar separation, but
it’s a *modeling convention*, not built into the meta‑model.


---

## 1. Conceptually: API vs application

Independent of notation:

* **Application** = the thing that runs and owns behavior and data
  – in ArchiMate: *ApplicationComponent* ([ArchiMate Resources for FREE][1])
* **API** = the contract / point of access by which other software can use that behavior
  – in ArchiMate: *ApplicationInterface* (“point of access where an application service is made
  available…”) ([ArchiMate Resources for FREE][1])

In modern terms, an API is literally a *software interface*; the system “implements or exposes an API”. ([Wikipedia][2])

---

## 2. What C4 gives you (and what it doesn’t)

C4’s core abstractions are: **Software System → Container → Component → Code**. ([C4 model][3])

* **Container** ≈ deployable application / service / database.
* **Component** ≈ logical module inside a container. ([C4 model][4])

There is *no explicit “Interface” element* in C4.
Instead, C4 expects you to:

* Put **applications/services** as *containers* (“Orders Service”, “Payments Service”…).
* Put **API details** on:

    * the **relationship labels** (“REST/JSON over HTTPS /orders”), and/or
    * components inside a container (“Orders REST API” component). ([C4 model][3])

So the “ArchiMate‑style separation” has to be created by convention.

---

## 3. Three ways to distinguish “API as interface” from “application” in C4

### Pattern A – *Simplest*: API as the *relationship*, app as the container

Use this when you don’t need ArchiMate‑level precision.

* Container: `Orders Service`
* Container: `Mobile App`
* Relationship: `Mobile App → Orders Service`
  Label: “Calls **Orders REST API** (HTTPS/JSON)”

Here:

* **Orders Service** (container) ≈ *ApplicationComponent*.
* The **API** is represented by the **relationship label** (protocol, URI, version, etc.), conceptually ≈
  *ApplicationInterface*. ([FreeCodeCamp][5])

This matches how most C4 examples show APIs in context & container diagrams.

Use this when:

* It’s mainly for devs.
* You don’t need to model interfaces as reusable, first‑class elements.

---

### Pattern B – *Closer to ArchiMate*: API as a **component**, app as the container

This is where you’re starting to mirror `ApplicationComponent` + `ApplicationInterface`.

1. At **Container level**:

    * `Orders Service` (container)

2. At **Component level** inside that container:

    * `Orders REST API` – *component* (tag it «API interface» if you like)
    * `Order Domain Logic` – component
    * `Order Repository` – component

   The C4 docs explicitly allow components to represent things like “REST API layer” plus domain
   components. ([C4 model][4])

**Mapping:**

* `Orders Service` container ≈ ArchiMate *ApplicationComponent*. ([archimate-models.github.io][6])
* `Orders REST API` component ≈ ArchiMate *ApplicationInterface* (“point of access”) – it’s the exposed surface, not the
  whole app. ([ArchiMate Resources for FREE][1])

When to use:

* You care about the **internal structure** of the app.
* You want to show “this is the public surface; this is the internal logic”.
* You still want to keep diagrams relatively simple at the container level.

---

### Pattern C – *Enterprise / governance heavy*: API as its **own container**

This is the C4 way to make an interface “really first‑class”, especially for public or partner APIs. It lines up well
with how ArchiMate models APIs and services in the application layer. ([Hosiaisluoma][7])

Example:

* `Orders Public API` – **container** (tag «API»)
* `Orders Service` – **container** (implementation / domain)
* `Orders DB` – **container** (data store)

Relationships:

* `Mobile App → Orders Public API` (“Calls v2 REST API”)
* `Partner System → Orders Public API`
* `Orders Public API → Orders Service`
* `Orders Service ↔ Orders DB`

Here:

* `Orders Service` container ≈ *ApplicationComponent*.
* `Orders Public API` container is *mostly* the interface: the versioned, governed contract surface. Conceptually it
  captures what you’d model as an *ApplicationInterface* plus some adapter/edge logic. ([Diagrams AI][8])

Use this when:

* The API has its own **lifecycle** and **versioning** (v1, v2, legacy).
* It has distinct **security**, **rate limits**, **SLAs**, or **ownership**.
* You actively do API design/governance and want to see contracts clearly separated from implementations.

---

## 4. Rules of thumb

Here’s a practical decision guide:

1. **Is the API mostly internal and simple?**
   → Use **Pattern A**: containers + labeled relationships only.

2. **Do you want to show the “edge layer” inside the app?** (REST controllers, GraphQL resolvers, gRPC endpoints…)
   → Use **Pattern B**: API as a component inside the container.

3. **Is this a big, externally‑consumed, versioned, governed API?**
   → Use **Pattern C**: API as its own container with a stereotype/tag like «API».

And for mapping with ArchiMate:

| Concept                    | ArchiMate            | C4 – minimal (A)                         | C4 – explicit (B / C)                                 |
|----------------------------|----------------------|------------------------------------------|-------------------------------------------------------|
| Application implementation | ApplicationComponent | Container (“Orders Service”)             | Container (“Orders Service”)                          |
| API / interface (contract) | ApplicationInterface | Relationship label (“REST API /orders…”) | Component “Orders REST API” or container “Orders API” |

(Behind the scenes, your ArchiMate model stays the semantic “truth”; C4 is just a zoomed‑in view for developers that you
align with via names and tags.) ([archimatetool.com][9])

---


[1]: https://archimate.visual-paradigm.com/application-layer-in-archimate-part-2-notation-and-concepts/?utm_source=chatgpt.com "Application Layer in ArchiMate Part 2 – Notation and Concepts"

[2]: https://en.wikipedia.org/wiki/API?utm_source=chatgpt.com "API"

[3]: https://c4model.com/?utm_source=chatgpt.com "Home | C4 model"

[4]: https://c4model.com/diagrams/component?utm_source=chatgpt.com "Component diagram | C4 model"

[5]: https://www.freecodecamp.org/news/how-to-create-software-architecture-diagrams-using-the-c4-model/?utm_source=chatgpt.com "How to Create Software Architecture Diagrams Using the C4 Model"

[6]: https://archimate-models.github.io/archisurance/hints/application_component.html?utm_source=chatgpt.com "Application Component - archimate-models.github.io"

[7]: https://www.hosiaisluoma.fi/blog/application-architecture/?utm_source=chatgpt.com "Application Architecture Modeling With ArchiMate"

[8]: https://www.diagrams-ai.com/blog/using-c4-model-for-api-documentation/?utm_source=chatgpt.com "C4 Model for API Documentation: How It Works - diagrams-ai.com"

[9]: https://www.archimatetool.com/blog/2020/04/18/c4-model-architecture-viewpoint-and-archi-4-7/?utm_source=chatgpt.com "C4 Model, Architecture Viewpoint and Archi 4.7 – Archi"
