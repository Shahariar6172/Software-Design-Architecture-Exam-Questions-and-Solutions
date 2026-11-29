# Software Design & Architecture: Exam Questions and Solutions
# Questions Collect from IT-24015
**Live demo:** https://shahariar6172.github.io/UML-Modeling-Visualizer/

---

## Q1. Software design [4 marks, CO1, C1]

**Q: Define software design. Name the two basic steps of the design process and state the outcome of the process, with the reason for recording decision rationale.**

**Definition:** Software design is the process of defining a system's structure, components, interfaces and data so that it satisfies the requirements.

**Two basic steps:**
1. **Decomposition:** identify the components (modules or classes) and how they relate.
2. **Evaluation and refinement:** check the design against requirements and quality goals, then improve it.

**Outcome:** a design model or document describing the architecture and detailed design.

**Why record decision rationale:** it explains why each decision was made and which alternatives were rejected. This helps future maintenance, reviews and changes.

---

## Q2. Coupling and cohesion [6 marks, CO1, C2]

**Q: Explain coupling and cohesion. Why is a good design called "low coupling, high cohesion"? Give a short example of a good and a bad split of a component.**

- **Coupling:** how strongly one module depends on other modules.
- **Cohesion:** how closely the elements inside one module belong together and serve one purpose.

**Why "low coupling, high cohesion":** changes stay local, modules are easier to understand, test and reuse, and a change in one module does not break others.

**Good split:** `InvoiceCalculator` computes tax and totals. `InvoicePrinter` only prints. Each has one job (high cohesion) and they interact through a small interface (low coupling).

**Bad split:** one class calculates totals, prints invoices, saves to the database and directly edits other classes' fields. It has many unrelated jobs (low cohesion) and depends on many classes (high coupling).

---

## Q3. CK metrics [5 marks, CO2, C1]

**Q: Define the CK metrics CBO, WMC, RFC, DIT and NOC with their formulas.**

- **CBO (Coupling Between Objects):** the number of other classes a class is coupled to, either by using them or being used by them.
  CBO(C) = |{classes coupled to C}|
- **WMC (Weighted Methods per Class):** the sum of the complexities of the class's methods.
  WMC = Σ cᵢ (cᵢ = complexity of method i; if every cᵢ = 1, WMC is the number of methods)
- **RFC (Response For a Class):** the set of methods that can be executed in response to a message to an object of the class.
  RFC = |RS| = |M ∪ R|, where M = methods of the class and R = methods called by M
- **DIT (Depth of Inheritance Tree):** the length of the longest path from the class up to the root of the hierarchy.
- **NOC (Number of Children):** the number of immediate subclasses of the class.

---

## Q4. LCOM, LCOM2 and LCOM3 [5 marks, CO2, C1]

**Q: Define LCOM (using the sets P and Q), LCOM2 and LCOM3 with their formulas. State which values are best and worst.**

Let **P** = set of method pairs that share no instance variables, and **Q** = set of method pairs that share at least one instance variable.

- **LCOM (Chidamber & Kemerer):**
  LCOM = |P| − |Q| if |P| > |Q|, otherwise 0
- **LCOM2:**
  LCOM2 = 1 − (Σ μ(Aⱼ)) / (m · a)
  where m = number of methods, a = number of attributes, and μ(Aⱼ) = number of methods that access attribute Aⱼ.
- **LCOM3:**
  LCOM3 = (m − (Σ μ(Aⱼ)) / a) / (m − 1)

**Best value:** 0 for all three (high cohesion).
**Worst value:** higher is worse. For CK LCOM the value is unbounded. LCOM2 and LCOM3 range from 0 to 1, where 1 is worst.

---

## Q5. Software architecture and styles [5 marks, CO3, C2]

**Q: Define software architecture. Explain any three architectural styles (layered, event-based, MVC, blackboard, pipes and filters) with one example each.**

**Definition:** Software architecture is the fundamental structure of a system. It consists of its components, their relationships, and the principles that guide its design and evolution.

**1. Layered:** components are arranged in layers, and each layer uses only the layer directly below it.
- *Example:* a web application with presentation, business-logic and data-access layers.

**2. Event-based (publish-subscribe):** components announce events, and other components that subscribed to them react.
- *Example:* a GUI where a button click event triggers a handler function.

**3. Pipes and filters:** each filter transforms its input data and passes the result through a pipe to the next filter.
- *Example:* the Unix pipeline `cat log.txt | grep error | sort | uniq`.

---

## Q6. Design patterns [5 marks, CO4, C1]

**Q: What is a design pattern? Name the three GoF categories and list at least three patterns under each.**

**Definition:** A design pattern is a reusable, named solution to a recurring design problem in a particular context.

**GoF categories:**

| Category | Purpose | Patterns |
|---|---|---|
| **Creational** | How objects are created | Factory Method, Abstract Factory, Builder, Singleton, Prototype |
| **Structural** | How classes and objects are composed | Adapter, Bridge, Composite, Decorator, Facade, Proxy |
| **Behavioral** | How objects communicate and share responsibility | Strategy, Observer, Command, Iterator, State, Template Method |

---

## Q7. Strategy pattern [5 marks, CO4, C2]

**Q: Explain the Strategy pattern: its intent, structure (Strategy, ConcreteStrategy, Context), benefits and liabilities.**

**Intent:** define a family of interchangeable algorithms, encapsulate each one, and let the client vary the algorithm independently of the code that uses it.

**Structure:**
- **Strategy:** an interface that declares the algorithm method.
- **ConcreteStrategy:** a class that implements the algorithm (for example, `CreditCardPayment` or `PayPalPayment`).
- **Context:** holds a reference to a Strategy and delegates the work to it. The client configures it with a ConcreteStrategy.

**Benefits:**
- removes long conditional statements (`if`/`switch` on the algorithm type)
- the algorithm can be switched at runtime
- new algorithms can be added without changing the Context (open/closed principle)

**Liabilities:**
- clients must know the strategies in order to choose one
- there is communication overhead between Context and Strategy
- the number of classes increases

---

## Q8. MVC and controllers [5 marks, CO5, C2]

**Q: Explain the roles of Model, View and Controller in MVC. Differentiate Page Controller from Front Controller and say when each works best.**

**MVC roles:**
- **Model:** holds the data and business logic, and notifies the views when the data changes.
- **View:** displays the model's data to the user. It contains no business logic.
- **Controller:** receives user input, updates the model, and selects the view to show.

**Page Controller:** each page or request type has its own controller.
- **Works best:** simple websites with a small number of pages, where each page's logic is separate.

**Front Controller:** a single entry point handles all requests and dispatches each one to the appropriate handler. Common logic such as routing, security and logging is centralized.
- **Works best:** large applications with many pages, where consistent behavior and central control matter.

| | Page Controller | Front Controller |
|---|---|---|
| Entry point | one controller per page | one controller for all requests |
| Shared logic | repeated in each controller | centralized |
| Best for | small, simple sites | large, complex applications |

## Author
 
**Al-Shahariar** 

ID: IT-24057

Department of ICT, Mawlana Bhashani Science and Technology University (MBSTU)
