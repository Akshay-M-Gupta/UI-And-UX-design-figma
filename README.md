# UI/UX Design & System Modelling

![Status](https://img.shields.io/badge/Status-Design%20Portfolio-blue) ![Figma](https://img.shields.io/badge/Tech-Figma-informational) ![UML](https://img.shields.io/badge/Tech-UML-informational) ![Wireframing](https://img.shields.io/badge/Tech-Wireframing-informational)

[Repository](https://github.com/Akshay-M-Gupta/UI-And-UX-design-figma) · [Issues](https://github.com/Akshay-M-Gupta/UI-And-UX-design-figma/issues) · [Developer](https://github.com/Akshay-M-Gupta)
A collection of interface wireframes and software-design diagrams for three application domains: e-commerce, education and healthcare. The repository brings interface planning and system architecture together before implementation.

**Designed by [Akshay](https://github.com/Akshay-M-Gupta)**

## Design portfolio

| Domain | Interface | System diagrams |
| --- | --- | --- |
| E-commerce | [Wireframe](Wireframe%28Domain%29/e-commerce.jpg) | [Activity](UML%2CER%2CDFD%28diagrams%29/E-commerce%28Diagrams%29/Activity%28E-commerce%29.png) · [DFD](UML%2CER%2CDFD%28diagrams%29/E-commerce%28Diagrams%29/DFD%28e-commerce%29.png) · [ER](UML%2CER%2CDFD%28diagrams%29/E-commerce%28Diagrams%29/ER%28E-commerce%29.png) · [Sequence](UML%2CER%2CDFD%28diagrams%29/E-commerce%28Diagrams%29/Sequence%28e-commerce%29.png) · [Use case](UML%2CER%2CDFD%28diagrams%29/E-commerce%28Diagrams%29/Usecase%28E-commerce%29.png) · [Class](UML%2CER%2CDFD%28diagrams%29/E-commerce%28Diagrams%29/classDiagrma%28%29E-commerce.png) |
| Education | [Wireframe](Wireframe%28Domain%29/education.jpg) | [Activity](UML%2CER%2CDFD%28diagrams%29/Education%28Diagrams%29/Activity%28Education%29.png) · [DFD](UML%2CER%2CDFD%28diagrams%29/Education%28Diagrams%29/DFD%28education%29.drawio.png) · [ER](UML%2CER%2CDFD%28diagrams%29/Education%28Diagrams%29/education%28er%29.png) · [Sequence](UML%2CER%2CDFD%28diagrams%29/Education%28Diagrams%29/sequence%28education%29.png) · [Use case](UML%2CER%2CDFD%28diagrams%29/Education%28Diagrams%29/UsecaseFor%28edu%29.png) · [Class](UML%2CER%2CDFD%28diagrams%29/Education%28Diagrams%29/education%28class%29.png) |
| Healthcare | [Wireframe](Wireframe%28Domain%29/Healtcare.jpg) | [Activity](UML%2CER%2CDFD%28diagrams%29/HealthCare%28Diagrams%29/Healthcare%28Activity%29.png) · [DFD](UML%2CER%2CDFD%28diagrams%29/HealthCare%28Diagrams%29/DFD%28Healthcare%29.png) · [ER](UML%2CER%2CDFD%28diagrams%29/HealthCare%28Diagrams%29/healthcare%28er%29.png) · [Sequence](UML%2CER%2CDFD%28diagrams%29/HealthCare%28Diagrams%29/sequence%28healthcare%29.png) · [Use case](UML%2CER%2CDFD%28diagrams%29/HealthCare%28Diagrams%29/healthcare%28usecase%29.png) · [Class](UML%2CER%2CDFD%28diagrams%29/HealthCare%28Diagrams%29/Healthcare%28Class%29.png) |

## Design workflow

The artifacts can be reviewed in this order to understand how the interface and system design fit together.

```mermaid
flowchart TD
    A["Domain and requirements"] --> B["Use case diagram"]
    B --> C["Activity diagram"]
    C --> D["Wireframe"]
    B --> E["Data flow diagram"]
    E --> F["Entity relationship diagram"]
    F --> G["Class diagram"]
    C --> H["Sequence diagram"]
```

- **Use case:** Identify users, their roles and the actions they need to perform.
- **Activity:** Map the process and its decisions.
- **Wireframe:** Plan page structure, navigation and key interactions.
- **DFD:** Trace the movement of information through the system.
- **ER:** Model the data entities and their relationships.
- **Class:** Organize system objects and their relationships.
- **Sequence:** Examine the order of interactions within a scenario.

## Tools and techniques

| Area | Tools / artifacts |
| --- | --- |
| UI/UX | Figma design and wireframing |
| System analysis | UML activity, use-case, class and sequence diagrams |
| Data design | Entity-relationship (ER) and data-flow diagrams (DFD) |
| Deliverables | PNG diagrams and JPG wireframes |

## How to explore

1. Open a domain wireframe from the table above.
2. Follow the related use case and activity diagrams.
3. Review the ER, DFD, class and sequence diagrams to understand the proposed system.

The repository contains exported design assets. It does not contain a runnable application or editable Figma source file.

## Author

Akshay Gupta · [GitHub profile](https://github.com/Akshay-M-Gupta)

## Design use cases

- Software engineering students: compare UML, ER and DFD diagrams across application domains.
- UI/UX designers: review wireframes alongside system requirements.
- Developers: use the exported diagrams as design references, not as executable source.

### Wireframe preview

![E-commerce interface wireframe](Wireframe%28Domain%29/e-commerce.jpg)

## Feedback

[Report a diagram issue or suggest an improvement](https://github.com/Akshay-M-Gupta/UI-And-UX-design-figma/issues). Include the domain, artifact and specific change.
