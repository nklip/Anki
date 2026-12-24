# Computer Science
<sub>[Back to Anki Flashcards](../README.md)</sub>

Anki-ready cards on general computer-science and interview-preparation topics, each with its own teaching diagrams.

Every card lives in its own folder as `Readme.md`, with its diagrams in a sibling `images/` directory.

## Content
 * [ACID vs BASE](./ACID%20vs%20BASE/Readme.md) — ACID's four transaction promises in JDBC and Spring, synchronous versus asynchronous replication, BASE in Amazon's shopping cart and DynamoDB reads, the CAP theorem's partition trade-off, and choosing guarantees per operation.
 * [AES](./AES/Readme.md) - how the same secret key encrypts and decrypts a 16-byte block, and what the number in AES-256 means
 * [Bitwise operations](./Bitwise%20operations/Readme.md) - binary place values, XOR and AND, masks, flags, and beginner-friendly Java examples
 * [Caching strategies](./Caching%20strategies/Readme.md) - who fills a cache after a miss and when writes reach the database: Cache Aside, Read Through, Write Through, Write Back, and Write Around, each with a sequence diagram and production examples (Facebook memcache, Spring, CloudFront, DAX, Linux page cache, Kafka)
 * [Chaos engineering](./Chaos%20engineering/Readme.md) - how to test whether slow reviews delay a product page, limit the impact of the experiment, and check that a fix works
 * [Cross-Site Request Forgery](./Cross-Site%20Request%20Forgery/Readme.md) - how a browser sends an attacker's action with the victim's session cookie, attack sequence diagrams, and CSRF defenses
 * [DAS](./DAS/Readme.md) - direct-attached storage: a disk that belongs to one server, how a database write becomes a block write over a local link, and why nothing else can reach the disk
 * [Data Encryption Standard (DES)](./Data%20Encryption%20Standard/Readme.md) - how one secret key encrypts and decrypts an eight-byte block, and why DES was retired
 * [Data structures. Bloom filter](./Data%20structures.%20Bloom%20filter/Readme.md) - bit arrays and hashing, false positives without false negatives, and avoiding unnecessary database reads
 * [Data structures. Log-structured merge-tree](./Data%20structures.%20Log-structured%20merge-tree/Readme.md) - memory and disk components, streaming merges, durability, tombstones, read paths, and compaction tradeoffs
 * [Data structures. Merkle tree](./Data%20structures.%20Merkle%20tree/Readme.md) - how a root hash summarizes a data set, isolates the one block two replicas disagree on, and proves a single block with an audit path
 * [Data structures. Ring buffer](./Data%20structures.%20Ring%20buffer/Readme.md) - fixed-array slot reuse, wraparound, queue operations, and full/empty handling
 * [Data structures. Trie](./Data%20structures.%20Trie/Readme.md) - what a trie is, word endings and prefix lookup, time and space complexity, and practical uses
 * [Design Patterns](./Design%20Patterns/Readme.md) - concise explanations of nine patterns and terms, including Decorator versus Wrapper
 * [Docker](./Docker/Readme.md) - how Docker runs two containers from one image and keeps their file changes separate
 * [Docker. Best practices](./Docker.%20Best%20practices/Readme.md) - choosing base images, separating build and runtime stages, reusing cached work, and testing rebuilt images
 * [Encoded vs Encrypted](./Encoded%20vs%20Encrypted/Readme.md) - Base64 versus confidentiality, symmetric and asymmetric encryption, and what digital signatures verify
 * [Functional programming](./Functional%20programming/Readme.md) - core functional ideas and three Java examples that calculate the same checkout total in functional, imperative, and object-oriented styles
 * [Fundamental Principles of OOP](./Fundamental%20Principles%20of%20OOP/Readme.md) - encapsulation, abstraction, inheritance, and Java's forms of polymorphism: runtime dispatch, overloading, generics, and implicit conversions, with examples and teaching diagrams
 * [gRPC](./gRPC/Readme.md) - trace a payment call, compare gRPC with a JSON web API, and see where HTTPS and HTTP versions fit
 * [Hypervisor](./Hypervisor/Readme.md) - how one physical server runs several virtual machines with their own guest OS, what a VM exit is, Type 1 (bare metal) versus Type 2 (hosted), EC2's KVM-based Nitro hypervisor, and how a VM differs from a container
 * [Intrusion detection (IDS) and intrusion prevention (IPS) on AWS](./Intrusion%20detection%20and%20prevention/Readme.md) - follow one suspicious connection through AWS Network Firewall and see how Amazon GuardDuty reports threats
 * [Inversion of Control](./Inversion%20of%20Control/Readme.md) - article covering dependency injection, event callbacks, Template Method, lifecycle hooks, and test runners, with an example and sequence diagram for each
 * [Memory mapping with mmap](./Memory%20mapping%20with%20mmap/Readme.md) - how two processes share one copy of a file’s bytes, who sees a change, how the System Design stock exchange passes orders and trades through a mapped log, and what survives a crash or a reboot
 * [Mutex](./Mutex/Readme.md) - how two threads lose an update to a shared balance, how lock, work, and unlock let one thread in at a time, a Java ReentrantLock example, and the traps of missing locks, non-owner unlocks, and deadlock
 * [Multiversion concurrency control](./Multiversion%20concurrency%20control/Readme.md) - how one row becomes a chain of versions, how a snapshot picks the version a reader sees, where engines keep the old ones, and why write skew survives
 * [NAS](./NAS/Readme.md) - network-attached storage: one box that shares files by name over NFS or SMB, its own file system, Amazon EFS, and why shared files still need coordinated writers
 * [NLP](./NLP/Readme.md) - how computers interpret a restaurant review and where large language models fit into NLP today
 * [Non-functional requirements and how to test them](./Non-functional%20requirements%20and%20how%20to%20test%20them/Readme.md) - functional versus quality requirements, measurable targets, testing methods, and production examples
 * [OWASP](./OWASP/Readme.md) - the OWASP Top 10 for web applications (2025 edition, current in 2026), with online bookshop examples and a comparison of authentication and authorization
 * [p50 vs p95](./p50%20vs%20p95/Readme.md) - typical and slow-tail request latency, percentile cutoffs, and automatic measurement with k6 and Prometheus
 * [Preemptive multitasking](./Preemptive%20multitasking/Readme.md) - how a timer interrupt and time slices let the OS pause any thread, what a context switch saves, why cooperative multitasking froze 16-bit Windows, and how Java virtual threads and Go goroutines differ
 * [Primary Key vs Candidate Key](./Primary%20Key%20vs%20Candidate%20Key/Readme.md) - unique and minimal column sets, superkeys and alternate keys, and how PostgreSQL declares each key
 * [Protocols. DNS](./Protocols.%20DNS/Readme.md) - how a recursive resolver walks root, TLD, and authoritative name servers to turn a name into an IP address, common record types, and why TTL caching delays changes
 * [Protocols. FTP](./Protocols.%20FTP/Readme.md) - separate control and data connections, active/passive modes, and encryption
 * [Protocols. HTTP](./Protocols.%20HTTP/Readme.md) - requests, responses, status codes, statelessness, HTTPS, and protocol versions
 * [Protocols. HTTPS](./Protocols.%20HTTPS/Readme.md) - TLS handshakes, public/private and traffic keys, encrypted HTTP, and visible metadata
 * [Protocols. NFS](./Protocols.%20NFS/Readme.md) - shared directories mounted as local paths, practical uses, and network and concurrency limits
 * [Protocols. POP3 vs IMAP](./Protocols.%20POP3%20vs%20IMAP/Readme.md) - downloaded mail copies versus a shared mailbox synchronized across devices
 * [Protocols. SFTP](./Protocols.%20SFTP/Readme.md) - secure file operations over SSH, one protected connection, and differences from FTP and FTPS
 * [Protocols. SMTP](./Protocols.%20SMTP/Readme.md) - how email is submitted, relayed, and accepted for delivery
 * [Protocols. SOAP](./Protocols.%20SOAP/Readme.md) - XML envelopes, headers, bodies, faults, and the roles of WSDL and HTTP
 * [Protocols. SSE](./Protocols.%20SSE/Readme.md) - how EventSource works and how Wikimedia, Firebase, Claude and Mastodon use SSE for change feeds, live state, generated replies and timelines
 * [Protocols. SSH](./Protocols.%20SSH/Readme.md) - server verification, user authentication, and encrypted remote commands
 * [Protocols. WebSocket](./Protocols.%20WebSocket/Readme.md) - the upgrade handshake, frames and masking, what proxies and load balancers do to a long-lived connection, and the five patterns built on top
 * [RBAC vs ABAC vs ReBAC](./RBAC%20vs%20ABAC%20vs%20ReBAC/Readme.md) - three ways to authorize a request, by roles, attributes, or relationships, with Spring, AWS IAM, and Google Zanzibar examples
 * [Recovery point objective](./Recovery%20point%20objective/Readme.md) - how to check a five-minute data loss limit and distinguish it from downtime
 * [Recovery time objective](./Recovery%20time%20objective/Readme.md) - how to check a 15-minute downtime target and why the time before the alert counts
 * [Redirection in Linux](./Redirection%20in%20Linux/Readme.md) - standard input, output, and error, with shell examples for reading, saving, and appending text
 * [REST naming convention](./REST%20naming%20convention/Readme.md) - how to name resources, collections, and actions in an HTTP API
 * [Same-origin policy](./Same-origin%20policy/Readme.md) - how browsers compare scheme, host, and port, and why a script can send a request without being able to read the reply
 * [SAN](./SAN/Readme.md) - storage area network: a separate Fibre Channel or iSCSI network that carries disk blocks to LUNs, each server formatting its own, Amazon EBS, and why one LUN is not a shared folder
 * [Single Page Application](./Single%20Page%20Application/Readme.md) - one page loaded once, JSON fetched on each click, History API routing, the index.html fallback for refreshes, and the SEO trade-off
 * [SOLID](./SOLID/Readme.md) - the five design principles, the problem each one solves, and how to spot a violation
 * [STAR](./STAR/Readme.md) - the situation, task, action, and result structure for behavioural interview answers
 * [Star Schema](./Star%20Schema/Readme.md) - fact and dimension tables, row grain, analytical queries, and the snowflake alternative
 * [Time Complexity](./Time%20Complexity/Readme.md) - how growth rates compare and what each one costs at scale
 * [Transaction isolation levels](./Transaction%20isolation%20levels/Readme.md) - lost updates, dirty and non-repeatable reads, phantoms, the four SQL isolation levels, and Oracle read-only transactions
 * [Types of traffic distribution](./Types%20of%20traffic%20distribution/Readme.md) - how an online shop handles requests through forward and reverse proxies, weighted load balancing, and an API gateway that combines replies from microservices
 * [URI vs URL](./URI%20vs%20URL/Readme.md) - identification versus location, the URL subset, and concrete URL and URN examples
 * [Usability](./Usability/Readme.md) - how easy a product is to use, measured by Nielsen's five components: Learnability, Efficiency, Memorability, Errors, and Satisfaction, shown on a banking app's Send money screen, with trade-offs and usability testing
 * [Write combining](./Write%20combining/Readme.md) - how the CPU merges small writes to one 64-byte cache line into a single burst, why too many write streams lose the benefit, and a Java split-loop example
