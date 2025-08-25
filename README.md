# Software-Design-Project-The-Gaming-Room
  The Gaming Room is a client that wanted to expand their existing Android game, Draw It or Lose It, into a web-based, cross-platform environment. Their main requirements included support for multiple devices, scalability for large user bases, unique identifiers for teams and players, and secure communication across distributed systems. The solution needed to ensure only one authoritative instance of game objects in memory, while still supporting flexible team-based gameplay.

  I did particularly well in analyzing and recommending an appropriate operating platform and architecture. My explanations of why Linux, relational databases, and a client-server model fit The Gaming Room’s needs were clear and tied directly to their goals of scalability, performance, and cross-platform play.

  Working through the design document was helpful because it gave me a structured way to think about the entire system before writing code. By documenting the operating platform, memory management, and security considerations, I was able to anticipate challenges and think about solutions ahead of time.

  If I could revise one section, I would expand further on distributed systems and fault tolerance. While I addressed APIs, WebSockets, and CDNs, I could improve the design by discussing redundancy, clustering, and disaster recovery strategies in more depth.

  I interpreted user needs by focusing on scalability, usability, and security. For example, implementing role-based access control and data encryption ensures user trust, while recommending Linux containers with cloud support addressed their need for scalable multiplayer access. Considering user needs is essential because the success of software depends on its ability to provide users with a reliable and secure experience.

  I approached the design by first analyzing requirements, then mapping them to system-level choices such as architecture, memory, and storage solutions. I also compared alternatives (Linux vs. Windows, relational vs. NoSQL databases) before making recommendations. In the future, I would continue using structured design documentation and also integrate iterative feedback cycles to refine architecture early. Techniques such as modular design and system modeling would help ensure scalability and adaptability for future projects. 
