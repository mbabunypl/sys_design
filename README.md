
## Requirements
- Discuss the requirements of the project, check if anything is needed that is important and that needs to be communicated.
- If it is communicated , then it is good and you are able to show what is going on
- You should Spiecify what tools are being used as well.

## High Level Design
- Provide a high level design so a product manager can read it
	- We want to balance being too technical or too hand wavy in our explanation
	- We want both the senior engineer and the product manager be comfortable with what we say
	- 
## Avoid Overcomplicating
- There are a bunch of ideas that can overcomplicate it, like the deep technical stuff in the app, it can be a time waster and it will bore the reader.
## Case studies







## Requirements
- Clearly outline the **functional** and **non-functional** requirements.
- Confirm all requirements with stakeholders; anything unclear must be clarified early.
- Document any **assumptions** made and ensure they’re validated.
- Specify **tools, frameworks, and platforms** to be used.
- Capture **dependencies** (internal or external) and their potential risks.

## High Level Design
- Present a system overview understandable by both **technical** and **non-technical** audiences.
- Show the **main components** and **how they interact**.
- Use **visual aids**:
    - **Block diagrams** for architecture overview.
    - **Data flow diagrams** (DFD) when focusing on how information moves through the system.
    - **Sequence diagrams** when emphasizing event order or process steps.
    - **Component diagrams** when detailing how software modules fit together.
- Maintain the right level of abstraction: avoid excessive code details, but be specific enough to enable informed discussion.

```mermaid
flowchart LR
    User --> UI
    UI --> API
    API --> Service
    Service --> Database
    Database --> Service
    Service --> API
    API --> UI
````

## **Avoid Overcomplicating**

- Focus on **clarity over complexity** — include only the details necessary for decision-making.
- Avoid deep-dives into low-level technical optimizations unless they are **critical to design trade-offs**.
- Keep explanations scoped to **project goals** and **audience needs**.
    

  

## **Case Studies**

- Use short, relevant case studies to:
    - Show **precedent** and **lessons learned** from similar projects.
    - Highlight **what worked** and **what didn’t**.
    - Support design choices with evidence rather than speculation.



## Diagrams

### Data Flow
- **Purpose:** Shows how data moves through a system.
- **Best for:** Understanding what data is processed, where it flows, and who interacts with it.
- **When to use:**
	- Explaining data sources, transformations, and destinations.
	- Mapping APIs, ETL pipelines, or user input processing.

### Sequence Diagram
- **Purpose:** Visualizes the order of operations and interactions between components over time.
- **Best for:** Showing the flow of control in a specific use case.
- **When to use:**
	- Explaining login processes, payment flows, or transaction handling.
	- Debugging or optimizing latency in multi-service calls.

### Component Diagram
- **Purpose:** Shows the high-level structure of the system and how components/modules connect.
- **Best for:** Providing a static overview of the architecture.
- **When to use:**
	- Explaining how services, APIs, and storage layers fit together.
	- Planning modularity and code boundaries.

### Block Diagram
- **Purpose:** Broad, simplified view of system architecture.
- **Best for:** Communicating with non-technical stakeholders.
- **When to use:**
	- Early project discussions to define scope.
	- Executive or product presentations.

### Deployment Diagram
- **Purpose:** Shows where components live physically or virtually (servers, containers, cloud services).
- **Best for:** Planning infrastructure and hosting strategy.
- **When to use:**
	- Explaining cloud architecture or on-premises setups.
	- Mapping scaling or redundancy strategies.




``
## Diagram Example

### Data Flow Diagram
```mermaid
flowchart LR
    User[User] -->|Inputs Data| UI[User Interface]
    UI -->|Sends Request| API[API Layer]
    API -->|Processes| Service[Business Logic Service]
    Service -->|Reads/Writes| DB[(Database)]
    DB --> Service
    Service -->|Response| API
    API --> UI
    UI -->|Displays Data| User
```

### **Sequence Diagram**

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant API
    participant Service
    participant DB

    User->>UI: Submit form
    UI->>API: POST /data
    API->>Service: Validate & process
    Service->>DB: Save data
    DB-->>Service: Success
    Service-->>API: Response OK
    API-->>UI: Render confirmation
    UI-->>User: Show success message
```

### **Component Diagram**

```mermaid
graph TD
    UI[Frontend UI] --> API[API Gateway]
    API --> Auth[Authentication Service]
    API --> Order[Order Service]
    API --> Payment[Payment Service]
    Order --> DB1[(Order Database)]
    Payment --> DB2[(Payment Database)]
```

### **Block Diagram**

```mermaid
graph TD
    A[Client Application] --> B[Load Balancer]
    B --> C[Web Server Cluster]
    C --> D[Application Server Cluster]
    D --> E[Database Cluster]
```

### **Deployment Diagram**

```mermaid
graph TD
    subgraph AWS Cloud
        LB[Load Balancer]
        EC2[App Server - EC2 Instance]
        RDS[Database - Amazon RDS]
    end
    User[User Browser] --> LB
    LB --> EC2
    EC2 --> RDS
```

