++ README.md

# LiterAlura — Cliente Gutendex (exemplo em Java / Spring Boot)

Projeto de exemplo que consulta a API pública Gutendex (https://gutendex.com) para buscar livros do Project Gutenberg, desserializa as respostas JSON com Jackson e oferece:

- Um cliente HTTP (`GutendexClient`) que usa `java.net.http.HttpClient` para consultar a API;
- DTOs mapeadas com Jackson (`GutendexBook`, `GutendexAuthor`, `GutendexSearchResponse`);
- Um pequeno catálogo em memória que armazena o primeiro resultado de cada busca por título;
- Funcionalidade CLI (menu interativo) ativável via propriedade;
- Endpoints REST de exemplo (`GutendexController`) para consultar/search localmente.

Este README explica como construir, executar e testar o projeto e como usar as funcionalidades principais.

---

Pré-requisitos
- JDK 17+ (o projeto declara Java 17 em `pom.xml`; versões superiores também funcionam)
- Maven wrapper incluído (`./mvnw` / `mvnw.cmd`) — recomendado usar o wrapper fornecido

Build e testes

Use os comandos abaixo no PowerShell (Windows) a partir da raiz do projeto:

```powershell
cd 'C:\Users\Daniel\Downloads\LiterAlura\LiterAlura'
# Compilar (pulando testes)
.\mvnw -DskipTests package

# Executar a suíte de testes
.\mvnw test
```

Executar a aplicação

1) Como servidor Spring Boot (REST endpoints):

```powershell
.\mvnw spring-boot:run
```

Ao subir, a aplicação expõe endpoints no host padrão (porta 8080).

2) CLI (menu interativo)

O projeto inclui um menu interativo (classe `MainRunner` dentro de `LiterAluraApplication`) que fica desabilitado por padrão para evitar bloqueio em ambientes de CI. Para ativá-lo, inicie a aplicação passando a propriedade `app.cli.enabled=true`.

Exemplos (PowerShell):

```powershell
# Habilitar CLI ao iniciar
.\mvnw spring-boot:run -Dspring-boot.run.jvmArguments="-Dapp.cli.enabled=true"

# Ou definir via variável de ambiente / application.properties: app.cli.enabled=true
```

Ao usar o CLI você verá um menu com opções para:
- buscar livros por termo (salva o primeiro resultado no catálogo);
- consultar livro por id;
- adicionar/listar favoritos (memória);
- listar catálogo (todos ou por idioma);
- listar autores do catálogo;
- listar autores vivos em um ano específico.

REST API (endpoints de exemplo)

O projeto também expõe endpoints simples que fazem proxy para Gutendex e retornam o JSON:

- GET /gutendex/search?q={termo} — busca por termo (retorna o JSON bruto desserializado/re-serializado)
- GET /gutendex/book/{id} — obtém um livro por id

Exemplo de uso com PowerShell:

```powershell
Invoke-RestMethod -Uri 'http://localhost:8080/gutendex/search?q=pride' -Method GET
Invoke-RestMethod -Uri 'http://localhost:8080/gutendex/book/1342' -Method GET
```

Design e implementação

- `GutendexClient` — implementa as requisições HTTP e usa `ObjectMapper` (Jackson) para desserializar em DTOs Java.
- DTOs:
  - `GutendexSearchResponse` — representa a resposta paginada (count, next, previous, results)
  - `GutendexBook` — id, title, authors (lista), downloadCount, formats, languages
  - `GutendexAuthor` — name, birthYear, deathYear
- As classes DTO usam anotações Jackson como `@JsonIgnoreProperties` e `@JsonAlias` para mapear propriedades JSON (ex.: `download_count` → `downloadCount`).
- No catálogo e no CLI consideramos apenas o primeiro autor e o primeiro idioma de cada livro (requisito do desafio).

Configuração

- `src/main/resources/application.properties` contém `app.cli.enabled=false` por padrão.
- Se desejar alterar porta, datasource etc., utilize as propriedades padrão do Spring Boot.

Observações e limitações

- O catálogo e os favoritos são mantidos em memória (listas Java). Reiniciar a aplicação limpa o catálogo.
- A deduplicação de autores usa o nome como chave para simplicidade. Em casos reais é melhor ter um identificador único.
- O projeto adiciona `jackson-databind` (v2.16) explicitamente no `pom.xml` e também usa `spring-boot-starter-web`.

Contribuições e testes

Sinta-se livre para:
- adicionar persistência (JPA/H2) para salvar catálogo e autores;
- adicionar testes unitários para o cliente HTTP (mockando `HttpClient`) e para as funcionalidades do menu;
- melhorar o mapeamento de autores/idiomas conforme necessidade.

Estrutura de código (local relevante)

- `src/main/java/org/example/LiterAlura/GutendexClient.java` — cliente HTTP
- `src/main/java/org/example/LiterAlura/GutendexController.java` — endpoints REST de exemplo
- `src/main/java/org/example/LiterAlura/GutendexBook.java` — DTO livro
- `src/main/java/org/example/LiterAlura/GutendexAuthor.java` — DTO autor
- `src/main/java/org/example/LiterAlura/GutendexSearchResponse.java` — resposta de busca
- `src/main/java/org/example/LiterAlura/LiterAluraApplication.java` — aplicação e CLI (MainRunner)

Licença

Este é um projeto exemplo/instrucional. Adapte o código conforme sua finalidade e a licença desejada.

---

Se quiser, eu posso:

- (A) adicionar um exemplo de `CommandLineRunner` que grava o catálogo em disco (JSON);
- (B) persistir catálogo/autores em H2 com JPA;
- (C) converter os endpoints para também gravarem automaticamente os resultados no catálogo;
- (D) adicionar testes unitários para o `GutendexClient` e para os helpers do catálogo.

Diga qual dessas melhorias você quer que eu implemente em seguida.

