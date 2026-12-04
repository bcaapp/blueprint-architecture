# BLUEPRINT Architecture — ArchiMate 3.2 Explorer

An interactive, browser-based walkthrough of the BLUEPRINT platform architecture. The site uses the supplied `BLUEPRINT ArchiMate explorer` HTML as its homepage and adds this guide as a learning companion to the diagram.

**Website:** [https://bcaapp.github.io/blueprint-architecture/](https://bcaapp.github.io/blueprint-architecture/)  
**Project background:** [BLUEPRINT project](https://blueprintproject.eu/about/the-project/)

## Explore the model

The homepage redraws the BLUEPRINT rev2 architecture as an interactive ArchiMate view. Select an element, group, or relationship to inspect its notation and described role. Search by name, filter by layer, zoom the diagram, or use the guided tour. Further down the page are a framework overview, the element-type catalogue, relationship explanations, and suggestions for refining the model.

The diagram presents a specific model, not the whole ArchiMate language. Its six colored frames are ArchiMate **Grouping** elements used to organize this project view; they are not ArchiMate layers. The page's descriptions of roles in BLUEPRINT are explanatory text from the supplied HTML and should be checked with project partners before being treated as authoritative requirements.

## Enterprise architecture in brief

Enterprise architecture (EA) describes how an organization’s goals, people, processes, information, applications, and technology fit together. A shared architecture model helps stakeholders discuss change, see dependencies, compare options, and trace a proposed outcome through the capabilities and systems needed to deliver it.

ArchiMate is an open, vendor-independent modeling language from The Open Group. It gives architects a shared vocabulary, element notation, and relationship semantics for communicating those structures and dependencies. It complements (rather than replaces) strategy, requirements, process, data, and solution-design methods.

## Reading an ArchiMate model

| Concept | How to read it |
| --- | --- |
| **Element** | A thing the architecture describes: for example, an actor, process, service, application component, data object, device, goal, or requirement. The element type carries more meaning than its color. |
| **Active structure** | A structural entity that can perform or participate in behavior, such as a business actor, application component, or device. |
| **Behavior** | Something performed or made available, such as a process, function, interaction, or service. |
| **Passive structure** | Something behavior accesses or changes, such as a data object or physical material. |
| **Relationship** | A typed connection that explains how elements relate. Choose a specific relationship when the model supports it; use Association only when a more precise meaning is not intended. |
| **Viewpoint and view** | A viewpoint sets conventions for addressing a stakeholder concern; a view is the resulting representation of the architecture for that concern. Different audiences can use different views of the same architecture. |

### Layers and extensions

The ArchiMate Core Framework organizes architecture across **Business**, **Application**, and **Technology** layers, with active-structure, behavior, and passive-structure concepts within each. Physical concepts (such as facilities, equipment, and distribution networks) extend the technology perspective. Other language elements help express rationale, direction, and change:

- **Motivation** describes why change matters: stakeholders, drivers, goals, outcomes, principles, requirements, and constraints.
- **Strategy** describes the capabilities, resources, value streams, and courses of action used to pursue an objective.
- **Implementation and Migration** describes how change is organized over time, including work packages, deliverables, plateaus, and gaps.
- **Physical** represents physical equipment, facilities, and networks in the built environment.

The explorer uses layer colors to make the diagram easier to scan. Color is a visual aid here; interpret an element from its ArchiMate type and relationships, not color alone.

### Relationships

ArchiMate 3.2 defines structural, dependency, dynamic, and other relationships. The 11 relationship types are:

| Relationship | Plain-language cue |
| --- | --- |
| **Composition** | A strong whole–part relationship. |
| **Aggregation** | A whole groups parts that can exist independently. |
| **Assignment** | An active structure is responsible for behavior. |
| **Realization** | A more concrete element implements or fulfills a more abstract one. |
| **Serving** | One element offers functionality to another. |
| **Access** | Behavior reads, writes, or otherwise uses passive structure. |
| **Influence** | One motivational element affects another. |
| **Association** | A general relationship where a more specific meaning is not intended. |
| **Triggering** | One behavior starts or leads to another. |
| **Flow** | Something is transferred between behaviors. |
| **Specialization** | One element is a more specific kind of another. |

The BLUEPRINT rev2 view uses Association and Aggregation. The page's “Suggestions for rev3” section identifies places where a more explicit relationship could make the model easier to interpret; those are review prompts, not approved changes.

## BLUEPRINT model walkthrough

The diagram can be read from the physical pilot context toward the users:

1. **Assets:** buildings, neighborhoods, districts, facilities, networks, transport, and sensors.
2. **Data:** building models, sensor readings, GIS, policy, survey, and external data.
3. **Data management:** services for collection, storage, security, and management.
4. **Operations:** analytics, simulation, modeling, engagement, feedback, and legal/policy assessment.
5. **Presentation:** a user-specific dashboard, interaction modes, and KPI goals.
6. **Pilot operators:** actors and stakeholders, including data owners, authorities, residents, and practitioners.

At the center, the model represents the BLUEPRINT platform as a Product. The walkthrough is an interpretation of the supplied rev2 model; confirm project-specific roles and intended relationships with the model owners.

## Run and publish

The site is a static HTML file with inline CSS and JavaScript; no build step or runtime server is required. Open `index.html` locally to explore it. The GitHub Actions workflow deploys the repository root to GitHub Pages when changes are pushed to `main`.

## References and attribution

- [The Open Group — ArchiMate 3.2 Specification (C226)](https://www.opengroup.org/library/c226) — normative specification and official download/access information.
- [The Open Group ArchiMate Forum](https://www.opengroup.org/archimate-forum) — language and standards overview.
- [BLUEPRINT project](https://blueprintproject.eu/about/the-project/) — project background.

This repository is an educational companion, not a substitute for the licensed specification and not an endorsement by The Open Group. ArchiMate® is a registered trademark of The Open Group. Definitions in the explorer and this guide are paraphrased; consult the official specification for normative meanings and notation rules.
