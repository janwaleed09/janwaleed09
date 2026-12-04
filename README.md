# Jan Mohr

```java
record Developer(String role, List<String> stack, List<String> focus, String learning) {}

var jan = new Developer(
    "Fullstack developer, insurance software",
    List.of("PHP/Symfony", "React/TypeScript", "Java", "Go"),
    List.of("Domain-driven design", "Messaging", "Event-driven systems"),
    "Java and Spring, through open-source work"
);
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=php%2Csymfony%2Cts%2Creact%2Cjava%2Cgo%2Cdocker%2Crabbitmq%2Cmysql&theme=dark">
  <img alt="PHP, Symfony, TypeScript, React, Java, Go, Docker, RabbitMQ, MySQL" src="https://skillicons.dev/icons?i=php,symfony,ts,react,java,go,docker,rabbitmq,mysql&theme=light">
</picture>

## Recent pull requests

<!-- recent_prs starts -->
- **HdrHistogram/HdrHistogram_rust**: [fix: consume all of a V2 + DEFLATE histogram when deserializing](https://github.com/HdrHistogram/HdrHistogram_rust/pull/165) (in review) · 2026-12-03
- **HdrHistogram/HdrHistogram_rust**: [fix: reject payloads that can't fit the histogram when deserializing](https://github.com/HdrHistogram/HdrHistogram_rust/pull/164) (in review) · 2026-12-03
- **finos/fluxnova-bpm-platform**: [fix(dmn-model): map the fluxnova namespace to the camunda namespace](https://github.com/finos/fluxnova-bpm-platform/pull/388) · 2026-12-01
- **apache/avro-rs**: [perf: Use rustc-hash for the out-of-order buffer of the record serializer](https://github.com/apache/avro-rs/pull/754) · 2026-11-29
- **apache/avro-rs**: [fix: Don't count map entries as written bytes when serializing a map as a record](https://github.com/apache/avro-rs/pull/751) · 2026-11-29
- **apache/avro-rs**: [perf: Avoid name lookups and hashing for record fields in schema order](https://github.com/apache/avro-rs/pull/753) (in review) · 2026-11-28
- **apache/avro-rs**: [fix: Resolve record field names and aliases through one lookup table](https://github.com/apache/avro-rs/pull/752) (in review) · 2026-11-28
- **apache/avro-rs**: [feat: Add the Avro JSON encoding for writing serde types](https://github.com/apache/avro-rs/pull/750) (in review) · 2026-11-28
- **finos/fluxnova-plugins**: [Keycloak identity provider](https://github.com/finos/fluxnova-plugins/pull/71) (in review) · 2026-11-13
- **finos/fluxnova-feel-scala**: [fix(feel-engine): reuse root context across evaluations](https://github.com/finos/fluxnova-feel-scala/pull/59) (in review) · 2026-11-13
- **moby/buildkit**: [cache: fix content hash leak for removed records](https://github.com/moby/buildkit/pull/7264) · 2026-11-03
- **spring-projects/spring-boot**: [Apply the readAllBytes() optimization to deflated nested jar entries](https://github.com/spring-projects/spring-boot/pull/52285) · 2026-10-18
- **spring-projects/spring-boot**: [JarUrlClassLoader rejects valid class names since #52271](https://github.com/spring-projects/spring-boot/pull/52284) · 2026-10-18
- **spring-projects/spring-boot**: [Improve uber jar performance by looking up classes and resources directly in nested jars](https://github.com/spring-projects/spring-boot/pull/52246) · 2026-10-17
- **spring-projects/spring-boot**: [Logback ColorConverter unnecessarily parses its options for every log event](https://github.com/spring-projects/spring-boot/pull/52228) · 2026-10-17
<!-- recent_prs ends -->
