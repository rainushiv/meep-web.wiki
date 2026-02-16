# Meep
Meep is a social media platform I built end to end to explore designing backend systems that remains reliable and efficient as usage grows.

## Problem Statement

I chose a social media platform because of the different backend systems like media upload pipelines for fast reads and real time features for low latency chatting. Having already made a CRUD app I decided to build something with real world constraints to understand decisions and trade offs handled in designing real production systems. The system's focus was to have sustained performance and reliability as the usage grew. 

## High Level Architecture 
<p align="center">
<img width="780" height="400" alt="Screenshot 2026-02-09 at 9 53 47 PM" src="https://github.com/user-attachments/assets/7359337f-6679-417d-925e-1d6bcf0a4a46" />
</p>

>High-level architecture highlighting core application services and externally managed workloads.

**Requests:** Client -> API Server -> Services(e.g Media, Search, etc.)



## Engineering Decisions
### Backend Framework Choice
Meep's backend is built on the Bun framework because of its faster startup time when compared to Node.js and Deno which enabled shorter development iteration cycles. Deno was considered, but due to its smaller package ecosystem it was less practical given the project’s reliance on external libraries, whereas Bun’s strong npm compatibility and faster package installation streamlined dependency integration. Additionally, Bun's native WebSockets, JWT and testing support reduced integration overhead. These advantages came with trade-offs, including more challenging debugging and integration due to the smaller community and less mature documentation compared to Node.js.



### Media Pipeline
Meep's media files were stored in S3, which provided large-scale media asset storage. However, repeated media requests to S3 introduce origin fetch latency and high bandwidth costs. To optimize for low-latency reads, I implemented CloudFront as a CDN in front of S3. CloudFront cached frequently accessed media assets, reducing repeated origin fetches and lowering average retrieval latency from ~200ms to ~20ms after cache warm-up. The integration offloaded media delivery from the core compute, ensuring that the primary performance bottleneck is application logic rather than network-intensive media requests.

### Elasticsearch
Initially, the search layer was implemented using a SQL query. As the dataset grew to approximately 10k records, simple username searches averaged ~175ms. With plans to grow and incorporate user posts for search in the future, using SQL for search was insufficient. Elasticsearch was selected because of its design for scalable, high-performance search workloads acquired through distributed indexing and parallel search. Integrating Elasticsearch reduced search latency by 80%, averaging ~34ms on a 10k dataset, and enabled future expansion to vector search on user posts.


## Trade Offs
When choosing Bun as my framework, I gained faster startup times and quicker package installation, which shortened the early development cycle. Bun's native tool support also reduced integration overhead, keeping package.json lean with fewer third-party packages. However, Bun having an early-stage ecosystem required increased integration effort because of limited community resources. Integrating Elasticsearch meant handling data duplication across both my native database and search index in exchange for improved search latency as the dataset grew. Ensuring consistent state required tight coupling of systems, which limited independent scaling but reduced the chances of diverging state.

## Lessons Learned

### Lessons One
I assumed introducing newer technologies would provide higher performance with low integration friction. However, during development, limited documentation and ecosystem maturity increased integration and troubleshooting efforts. This highlighted the need to evaluate ecosystem maturity alongside performance gains when selecting new technologies. 
### Lessons Two
When adopting specialized systems that improve performance, I expected integration effort without significantly impacting the system's complexity. In practice, maintaining consistent state across systems introduced tighter coupling and coordination overhead. This demonstrated that performance improvements can strain the modularity of the codebase, requiring proper evaluation of long-term operational impact.

### Lesson Three
Early architectural decisions prioritized iteration speed and performance optimization. However, in the long term, these decisions led to constraints that required refactoring or reevaluating resource requirements to support scalability and maintainability. This reinforced that architectural choices create long-term inertia, requiring consideration of growth even in the early development of systems.

# Summary 
This project was designed to build a performant and scalable backend system while having a maintainable architectural structure. Throughout development, the scope went beyond raw performance to include efficiency, maintainability, and long-term complexity impact. Implementing specialized systems and newer technologies required intentional trade-offs between ecosystem maturity, performance optimization, system complexity, and scalability. As the architecture grew, it became clear that performance improvements often redistributed complexity elsewhere and that early design decisions introduce long-term structural inertia. This experience strengthened my ability to understand trade-offs and design systems which accounted for both present requirements and future growth in mind.