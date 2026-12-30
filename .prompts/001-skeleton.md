**project overview:**
- this is a demo project of real-time observability and distributed tracing platform
- it visualizes request paths on a live map, node load, and statistics
- an ai assistant answers questions about any request and explains its path and events
- a separate test bench emulates a real product, and a load generator feeds it traffic


**components:**
- *admin* - `./admin` - `nextjs` - standalone operator console
- *bench* - `./bench` - *not yet defined* - distributed request processing system that simulates a real product: services, databases, load balancers, queues, API, external integrations
- *generator* - `./generator` - `go` - parametrized load/traffic generator
- *monitor* - `./monitor`: 
  - *ui* - `./ui` - `vue` / `lighttpd` (prod only) - real-time tracing visualization
  - *assistant* - `./assistant` - `python 3.14` / `uv` - ai assistant over requests: explain path, events, failure causes


**infrastructure:**
- *compose* - `./infra` - infrastructure of a project:
  - *prod* - `./compose.yaml` - full system: all components and infrastructure
  - *dev* - `./compose.dev.yaml` - infrastructure for dev mode
  - *services*:
    - *db* - `SurrealDB 4` - all in one database: docs, graphs, vectors, time series
    - *vector* - `Datadog Vector` - for collecting logs and metrics
    - *logs* - `Victoria Logs` - for storing logs
    - *metrics* - `Victoria Metrics` - for storing metrics
    - *broker* - `NATS/JetStream` - for async communications and queues
  - *networks* - *not define yet*
- *configs* - `./infra/configs` - config files
- *docker* - `./infra/docker` - docker files


**persistence:**
- binding over volumes
- `./data/{service}` - for compose-services persistent data
- `./logs/{service}.jsonl` - for vector to collect logs in dev mode


**vector:**
- *dev mode*: collects logs from docker compose and `./logs/*`
- *prod mode*: collects logs only from docker compose
- normalizes logs to have `timestamp`, `service` (service name in dev mode, container name in prod), `level`, `message` fields and spreads the rest
- sinks to Victoria using `elasticsearch`
- `./infra/configs/vector.yaml` - prod mode config
- `./infra/configs/vector.dev.yaml` - dev mode config


**transport:**
- *ConnectRPC* - `./contracts/proto/buf.yaml` / `./contracts/proto/{service}/*` / `./contracts/buf.{service}.gen.yaml` - for service-to-service calls
- *REST* - for regular request/response traffic
- *SSE* - for browser-side event streams, such as the admin ping feed


**todo:**
- map the project structure to ./docs/map.md
- write README.md: header, project overview
- create skeleton for docs
- create compose files w/ infrastructure services
- create vector's config
