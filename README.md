# CS-Portfolio
# Portfolio Project: The Gaming Room

## Project Overview
* **Client:** The Gaming Room
* **Project Type:** Software Design Document (SDD) for a multiplatform game application architecture.
* **System Goals:** Expand the client's existing game loop, "Android Rescue," from a single-platform mobile game into a scalable, distributed web-ready application. The architecture supports local memory storage alongside distributed models to ensure consistent performance across diverse platforms.

---

## Technical Reflection

### 1. Client and Software Requirements Summary
The Gaming Room requested an architectural redesign of their core gaming software framework. The primary business requirement was to transform a localized application model into a robust framework capable of deploying games seamlessly across multiple platforms (mobile, web, and desktop consoles). 

The technical requirements prioritized core game loops, shared platform abstraction, cross-platform stability, data consistency, concurrent connections, and localized memory usage optimizations to manage multiple active game sessions.

### 2. Documentation Strengths
The strongest element of this documentation was the structural organization and clarity of the architectural design diagrams and component breakdowns. By clearly dividing the presentation layer, business logic layer, and data persistence models, the documentation provides a clean blueprint that engineers can easily reference. The functional descriptions effectively bridged the gap between high-level client business objectives and low-level code implementation details.

### 3. Practical Value of Design Documents
Working through a comprehensive design document prior to diving into development saved significant debugging time. It forced a deep look at architectural bottlenecks, state synchronization across clients, and memory constraints early in the life cycle. Having the components mapped out made the actual coding process structured and predictable, as I already had concrete specifications for interface boundaries and data structures.

### 4. Areas for Revision and Improvement
If I could choose one area to revise, I would expand the automated testing and edge-case security sections. The initial design framework focused heavily on standard application flows and happy-path operations. Adding detailed security validation models, specific threat mitigations for data in transit, and thorough input-sanitization flowcharts would make this software design document production-ready.

### 5. Interpreting and Implementing User Needs
User needs were prioritized by focusing heavily on seamless platform access, low latency during active game sessions, and intuitive UI transitions. Balancing these needs required mapping user expectations directly onto specific design patterns, such as implementing localized data structures to ensure responsiveness. 

Accounting for the end-user’s experience during structural design is critical; software that functions correctly under the hood but fails to deliver a responsive experience will struggle to retain users.

### 6. Software Design Approach and Future Strategies
My overall approach relied on separating concerns and enforcing high modularity throughout the application. Breaking down massive problems into isolated components makes large applications simpler to reason about. 

In future projects, I will continue using industry-standard UML class structuring and sequence charting during the initial planning phase. I also intend to integrate rapid proof-of-concept prototyping alongside the formal document to test complex architectural constraints early on.


CS 250: Software Development Lifecycle


How do I interpret user needs and implement them into a program? How does creating "user stories" help with this?

Interpreting user needs starts with listening closely to what travelers or clients are actually trying to accomplish rather than jumping straight into technical features. On the SNHU Travel project, turning stakeholder feedback into user stories using the "As a [user], I want [goal], so that [benefit]" structure kept the focus on real user value. Writing clear acceptance criteria alongside each story gave me concrete pass and fail checkpoints, which made it much easier to map out test cases and build clean, targeted code that matched what users needed.

How do I approach developing programs? What Agile processes do I hope to incorporate into my future development work?

I approach program development iteratively—breaking larger goals into small, testable pieces, keeping screen layouts separate from underlying logic, and testing small changes one step at a time instead of trying to build everything at once. In my future development work, I plan to incorporate prioritized Product Backlogs, short sprint cycles, and early quality assurance testing. Keeping an adaptable backlog and running regular reviews makes it much easier to adjust when requirements change mid-project without throwing away working code.

What does it mean to be a good team member in software development?

Being a good team member in software development means communicating clearly, staying transparent about progress or roadblocks, and respecting what each role brings to the project. Whether asking targeted clarifying questions early so no one wastes time guessing requirements, keeping daily stand-ups focused, or documenting code updates clearly for the next person, strong collaboration helps the entire team catch issues early and deliver better software together.
