# MusicShare — Guia Educativo: Mapeando OOP e SQL no Projeto

Este README é um guia didático que mapeia conceitos de Programação Orientada a Objetos (OOP) em Java e conceitos de persistência/SQL (via JPA/Hibernate) para o código existente neste projeto. Serve para estudantes, desenvolvedores e para você usar como material de estudo ou estabelecimento de exercícios práticos.

Notas rápidas
- Linguagem: Java 17
- Framework backend: Spring Boot (Web, Data JPA, WebSocket)
- Banco para dev: H2 em memória (configurado em application.properties)
- Estrutura de pacotes (duas sub-bases no repositório que você tem):
  - Código inicial/CLI: `src/main/java/dev/ninee/music/...`
  - Backend Spring Boot: `src/main/java/com/example/musicshare/...`
- Rodar localmente (backend): `mvn spring-boot:run`
  - Swagger UI: http://localhost:8080/swagger-ui/index.html
  - H2 Console: http://localhost:8080/h2-console (JDBC URL: `jdbc:h2:mem:musicshare`)

O que eu fiz
- Criei este README educativo que documenta onde cada princípio de OOP aparece no projeto, mapeia os conceitos SQL/JPA e propõe exercícios práticos e issues para aprender com o código real.

Índice
1. Visão geral do design orientado a objetos
2. Mapeamento de conceitos OOP para arquivos do projeto
3. Padrões de projeto usados e onde encontrá-los
4. Mapeamento persistência / SQL / JPA
5. Transações e consistência (exemplos)
6. Exercícios práticos (com passos e arquivos de referência)
7. Sugestões de melhorias/next steps para aprender mais
8. Referências e leitura adicional

---

1) Visão geral do design orientado a objetos
O sistema está organizado em camadas e responsabilidades:
- Entidades / modelos — representação do domínio (Song, Playlist, GroupSession, etc.)
- Serviços — lógica de negócio (PlaylistService, SessionService, MoodService...)
- Repositórios — abstração de persistência (Spring Data JPA)
- Controllers — endpoints REST e pontos de integração WebSocket
- Utilitários / Helpers — Sorter, Filters, RecommendationService

Essa separação ajuda a aplicar princípios SOLID, facilitar testes e tornar o sistema extensível.

---

2) Mapeamento de conceitos OOP para arquivos do projeto

Encapsulamento
- Exemplo: `src/main/java/dev/ninee/music/MediaItem.java`
  - Campos privados (`id`, `title`, `duration`) com getters. Validação no construtor.
- Em `com/example/musicshare/entity/*` todas as entidades JPA usam encapsulamento por getters/setters gerados via Lombok.

Abstração e Herança
- `MediaItem` (abstrata) → `Song` (concreta) no código do pacote `dev.ninee.music`.
  - Arquivo: `src/main/java/dev/ninee/music/MediaItem.java`
  - Arquivo: `src/main/java/dev/ninee/music/Song.java`

Imutabilidade (parcial) e Builder Pattern
- `Song` (no pacote inicial) é `final` e construído via `Song.Builder`.
  - Arquivo: `src/main/java/dev/ninee/music/Song.java`
- Na base Spring Boot, as entidades JPA são mutáveis (requisito do JPA). Use DTOs/Builders para criar instâncias controladas.

Polimorfismo e Interfaces
- Atualmente o código usa classes concretas para a maioria dos serviços. Para praticar polimorfismo:
  - Crie uma interface `Player` e duas implementações (`LocalPlayer`, `ExternalPlayer`) — exemplo de exercício abaixo.

Composição e Agregação
- `Playlist` contém `PlaylistItem` que referencia `Song`.
  - Arquivo: `src/main/java/com/example/musicshare/entity/Playlist.java`
  - Arquivo: `src/main/java/com/example/musicshare/entity/PlaylistItem.java`

Princípio da Responsabilidade Única (SRP)
- Services como `PlaylistService` e `SessionService` focam em suas responsabilidades principais.
  - Arquivos: `src/main/java/com/example/musicshare/service/PlaylistService.java`
            `src/main/java/com/example/musicshare/service/SessionService.java`

Uso de coleções imutáveis e Optional
- `MusicLibrary.getSongs()` e métodos semelhantes usam coleções não modificáveis e `Optional` para evitar NPEs.
  - Arquivo: `src/main/java/dev/ninee/music/playlist/Playlist.java`
  - Arquivo: `src/main/java/dev/ninee/music/service/MusicLibrary.java`

---

3) Padrões de projeto usados e onde encontrá-los

Builder
- `dev.ninee.music.Song.Builder` (exemplo clássico do Builder Pattern).
  - `src/main/java/dev/ninee/music/Song.java`

Strategy / Comparator Chain
- `Sorter` constrói `Comparator` dinamicamente a partir de `SortRule`s (Strategy-like).
  - `src/main/java/dev/ninee/music/service/Sorter.java`

Repository (DAO) e Service Layer
- `com.example.musicshare.repo.*` — interfaces `JpaRepository` (padrão Repository)
- `com.example.musicshare.service.*` — classes com regras de negócio (Service Layer)

Observer (via WebSocket)
- A comunicação via STOMP/WebSocket funciona como Observer: servidor publica tópicos e clientes escutam eventos:
  - `src/main/java/com/example/musicshare/config/WebSocketConfig.java`
  - Controllers usam `SimpMessagingTemplate` para broadcast (ex.: `MoodController`, `SongMomentCommentController`, `ChallengeController`).

Factory (sugestão de melhoria)
- Para as estratégias de geração de playlists por "match", crie um `MatchPlaylistFactory` que retorne a estratégia adequada.

---

4) Mapeamento persistência / SQL / JPA

Entidades JPA
- Ex.: `com/example/musicshare/entity/Song.java` (tabela `song`)
- Ex.: `com/example/musicshare/entity/Playlist.java`, `PlaylistItem.java`
- Ex.: `com/example/musicshare/entity/GroupSession.java`, `GroupSessionPlaylist.java`

Repositórios Spring Data JPA
- Ex.: `com/example/musicshare/repo/SongRepo.java` (extends JpaRepository<Song, Long>)
- Os repositórios fornecem métodos prontos (`save`, `findById`, `findAll`) e podem declarar queries customizadas.

Mapping básico e coleções
- `@ElementCollection` para categorias (`song_categories`)
  - Veja `Song` entity `@ElementCollection` em `com.example.musicshare.entity.Song`

Índices e constraints
- Algumas tabelas têm `@Index` e `@UniqueConstraint` (por ex. `UserScore`).
  - Verifique `com/example/musicshare/entity/*.java` para exemplos.

DDL e migração
- Atualmente o projeto usa `spring.jpa.hibernate.ddl-auto=update`. Para produção/formação, substitua por Flyway ou Liquibase.
  - Config: `src/main/resources/application.properties`

Consultas avançadas
- Exemplos a criar (exercício): JPQL para "top tracks por gênero", Criteria API para filtros dinâmicos.

---

5) Transações e consistência (exemplos e onde estudar no código)

Operações transacionais já usadas
- `PlaylistService.moveItem(...)` e `PlaylistService.removeItem(...)` usam `@Transactional` para garantir consistência ao reordenar itens.
  - Arquivo: `src/main/java/com/example/musicshare/service/PlaylistService.java`

Problemas clássicos a observar/praticar
- Concor­rência: se dois usuários moverem itens ao mesmo tempo, teste comportamento; implementar locking optimista pessimista.
- Restaurar sessão: `GroupSession` e `GroupSessionPlaylist` são persistidos para permitir recuperação após restart.

Exemplo prático (SQL/JPQL)
- Encontrar contagem de itens por playlist (JPQL)
  - `SELECT COUNT(pi) FROM PlaylistItem pi WHERE pi.playlist.id = :playlistId`

---

6) Exercícios práticos (do mais simples ao avançado)

Exercício A — Mapear OOP básico (10–20 min)
- Abra `MediaItem` e `Song` (pacote `dev.ninee.music`). Identifique onde estão encapsulamento, validação e imutabilidade.
- Tarefa: adicionar novo campo `year` à `Song.Builder` mantendo imutabilidade.

Exercício B — Introduzir Interface e Polimorfismo (2–4h)
- Crie `interface Player { void play(Long trackId); void pause(); }`.
- Implemente `LocalPlayer` (mock que faz logging) e `ExternalPlayer` (mock que simula provider).
- Substitua chamadas diretas por injeção da interface (use `@Service`).

Exercício C — Tests unitários (4–8h)
- Escreva testes JUnit para `PlaylistService.addSong`, `PlaylistService.moveItem`.
- Escreva um teste de integração que inicia `GroupSession.startSingle` e verifica que `SimpMessagingTemplate` recebeu evento (mock com Mockito).

Exercício D — Queries avançadas / JPQL (2–6h)
- Implemente um método custom no `SongRepo` para buscar músicas por gênero e ordenar por duração.
- Crie um endpoint que aceita filtros dinâmicos (genre, minDuration, category) e retorna resultados paginados.

Exercício E — Transações & Locking (6–12h)
- Simule duas threads movendo itens na mesma playlist; observe inconsistências.
- Implemente optimistic locking adicionando `@Version` em `PlaylistItem` e trate `OptimisticLockException`.

Exercício F — Migrações (1–2h)
- Adicione Flyway e um script SQL `V1__init.sql` que cria tabelas principais.
- Ajuste `spring.jpa.hibernate.ddl-auto` para `validate` em dev.

Exercício G — Implementar Match Playlist (feature sugerida)
- Use `RecommendationService` como base e implemente `MatchPlaylistService` seguindo a estratégia round-robin.
- Crie endpoints: POST `/api/groups/{groupId}/match-playlists` e POST `/api/groups/{groupId}/match-playlists/{id}/start`.

---

7) Sugestões de melhorias e tópicos avançados para estudo

Arquitetura e padrões
- Introduzir DTOs e Mappers (MapStruct) para separar entidade ↔ payload.
- Implementar CQRS se o app crescer (separar leitura/escrita).
- Adicionar Circuit Breaker e padrões resilientes (Resilience4j) para integrações externas.

Segurança
- Implementar autenticação JWT e autorização por roles.
- Proteger endpoints mutáveis (playlist privada, iniciar sessão).

Escalabilidade e infraestrutura
- Substituir broker WS simples por broker redis/rabbitmq para múltiplas instâncias.
- Migrar H2 para PostgreSQL e configurar connection pool (HikariCP).

Observability
- Integrar Micrometer/Prometheus + Grafana; adicionar logs estruturados (JSON).
- Adicionar testes de carga para sessões e WebSocket.

Machine Learning
- Implementar collaborative filtering/ALS para recomendações de grupo (opcional).

---

8) Referências e leitura adicional
- “Effective Java” — Joshua Bloch (boas práticas OOP em Java)
- “Design Patterns: Elements of Reusable Object-Oriented Software” — Gamma et al.
- Spring Data JPA docs: https://spring.io/projects/spring-data-jpa
- Baeldung: artigos sobre JPQL, Transactions e Locking
- Spotify API docs (para energy/valence metadata)

---

Como usar este README no repo
- Coloque este arquivo como `README_OOP_SQL.md` na raiz do seu repositório.
- Use os exercícios como issues (cada exercício → uma issue) para transformar o aprendizado em tarefas.
- Se quiser, eu posso gerar automaticamente as issues correspondentes e templates de PR para cada exercício.

Obrigado — criei este README educativo mapeando conceitos OOP e SQL ao código já presente no projeto. Se quiser, eu gero agora:
- as issues para os exercícios (com labels e estimativas), ou
- os arquivos de código de exemplo (ex.: interface Player + duas implementações + testes), ou
- um README formatado como `README.md` principal pronto para o repositório.