# ecommerce-dynamic-rag-agent
An enterprise-grade, event-driven Retrieval-Augmented Generation (RAG) assistant designed for large-scale e-commerce platforms.

📋 Project Overview
An enterprise-grade, event-driven Retrieval-Augmented Generation (RAG) assistant designed for large-scale e-commerce platforms. The system bridges unstructured knowledge bases (product manuals, delivery policies) with real-time structured transactional data (live inventory management systems and customer SQL order history) to deliver sub-second, context-aware, and deterministic responses to complex customer service queries.

Architected natively on Spring Boot 3.4+ and Spring AI, the application addresses core production challenges of LLM integrations: eliminating hallucinations regarding transactional states, maintaining strict memory isolation, optimizing token usage costs, and providing cloud-native operational resilience.


🏗️ Key Architecture & Capabilities
Stateful Multi-Turn Memory: Uses Spring AI’s MessageChatMemoryAdvisor backed by Redis. Decouples session state from the application JVM, enabling seamless context retention (e.g., cross-message pronoun resolution) across horizontally scaled, stateless microservices.

Deterministic Function Calling: Eliminates LLM hallucinations for live transactional data. Registers core Spring Service beans dynamically as AI tools. The LLM detects transactional intent (e.g., "Where is my order?") and routes control back to the JVM to fetch authoritative data via REST/JDBC.

Two-Stage Hybrid Search & Reranking: Reduces LLM token consumption by 40%. Executes metadata-filtered hybrid searches (tenant_id, sku) via PGVector to extract the top 15 chunks, then processes them through a local Java-integrated Cross-Encoder model to feed only the top 3 reranked snippets to the prompt context.

Resilient Orchestration: Safeguards LLM execution loops by wrapping the ChatClient pipeline in Resilience4j circuit breakers, configuring exponential backoff retries, and rate limiters to handle API degradations gracefully.

Production Observability: Integrated with Micrometer, Prometheus, and Grafana to track business-critical AI metrics: prompt/completion token distribution (FinOps cost tracking), vector search latencies, and end-to-end Round-Trip Time (RTT).

🛠️ Tech Stack & Infrastructure
Core Framework: Spring Boot 3.4+ & Spring Data JPA
AI Orchestration: Spring AI (ChatClient Fluent API, Advisors, Tool Integration)
Vector Engine: PostgreSQL + pgvector (Unified transactional & embedding storage)
Session Store: Redis (Distributed episodic conversational memory)
Resilience & Metrics: Resilience4j, Micrometer, Prometheus, Grafana
Local Development: Docker Compose & Ollama (deepseek-r1:8b / llama3.1)


