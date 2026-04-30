## Video explicativo

[Link para o video no youtube](https://youtu.be/El_76hlp8YI)

O nosso banco de dados foi projetado para armazenar informações do usuários, filmes, avaliações e listas personalizadas criadas. Ele permite que o usúario registre filmes favoritos, crie listas de filmes e avalie filmes.

## Diagrama do Banco

<img width="6096" height="3348" alt="my-movies-database_2026-04-30T02_12_56 205Z" src="https://github.com/user-attachments/assets/ccc44159-cadf-463d-982c-a47689e2f251" />

## Descrição das Tabelas

### Tabela: users

Armazena as informações dos usuários do sistema.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador único do usuário |
| username | VARCHAR(64) | Nome de usuário |
| email | VARCHAR(64) | Email do usuário |
| password | VARCHAR(255) | Senha criptografada |
| admin | DECIMAL(1) | Indica se o usuário possui privilégios administrativos |
| created_at | TIMESTAMP | Data de criação do usuário |
| updated_at | TIMESTAMP | Data da última atualização |

**Relacionamentos**

- Um usuário pode possuir vários filmes favoritos.
- Um usuário pode avaliar vários filmes.
- Um usuário pode criar várias listas de filmes.

---

### Tabela: movie

Armazena informações sobre os filmes disponíveis no sistema.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador único do filme |
| title | VARCHAR(100) | Título do filme |
| score | FLOAT | Nota média ou pontuação geral do filme |

**Relacionamentos**

- Um filme pode ser favoritado por vários usuários.
- Um filme pode possuir várias avaliações.
- Um filme pode aparecer em várias listas de usuários.

---

### Tabela: favorite_movies

Tabela responsável por armazenar os filmes favoritos de cada usuário.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador do registro |
| user_id | INTEGER (FK) | Usuário que favoritou o filme |
| movie_id | INTEGER (FK) | Filme marcado como favorito |
| created_at | TIMESTAMP | Data de criação do favorito |
| updated_at | TIMESTAMP | Data da última atualização |

**Relacionamentos**

- Pertence a um usuário.
- Referencia um filme.
- Representa um relacionamento **N:N entre usuários e filmes**.

---

### Tabela: rating

Armazena as avaliações que os usuários fazem dos filmes.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador da avaliação |
| user_id | INTEGER (FK) | Usuário que realizou a avaliação |
| movie_id | INTEGER (FK) | Filme avaliado |
| rating | TINYINT | Nota atribuída ao filme (1 a 5) |
| created_by | TIMESTAMP | Data de criação da avaliação |
| updated_by | TIMESTAMP | Data da última atualização |

**Relacionamentos**

- Um usuário pode avaliar vários filmes.
- Um filme pode receber várias avaliações.
- Representa um relacionamento **N:N entre usuários e filmes**, com um atributo adicional (nota).

---

### Tabela: user_list

Armazena listas de filmes criadas pelos usuários.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador da lista |
| user_id | INTEGER (FK) | Usuário que criou a lista |
| title | VARCHAR(100) | Título da lista |
| description | VARCHAR(255) | Descrição da lista |
| visibility | DECIMAL(1) | Indica se a lista é pública ou privada |
| sort_by | ENUM('a-z','z-a','rating') | Forma de ordenação dos filmes |
| created_by | TIMESTAMP | Data de criação da lista |
| update_by | TIMESTAMP | Data da última atualização |

**Relacionamentos**

- Cada lista pertence a um usuário.
- Uma lista pode conter vários filmes.

---

### Tabela: list_movie

Tabela responsável por associar filmes às listas criadas pelos usuários.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador do registro |
| list_id | INTEGER (FK) | Lista que contém o filme |
| movie_id | INTEGER (FK) | Filme presente na lista |
| updated_by | TIMESTAMP | Data da última atualização |

**Relacionamentos**

- Pertence a uma lista.
- Referencia um filme.
- Representa um relacionamento **N:N entre listas e filmes**.

### Tabela: comments

Armazena os comentários feitos pelos usuários sobre filmes.  
Essa tabela permite que os usuários compartilhem opiniões ou observações sobre um determinado filme.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador único do comentário |
| user_id | INTEGER (FK) | Usuário que realizou o comentário |
| movie_id | INTEGER (FK) | Filme ao qual o comentário está associado |
| comment | TEXT | Conteúdo textual do comentário |
| created_at | TIMESTAMP | Data de criação do comentário |
| updated_at | TIMESTAMP | Data da ultima atualização do comentário |

**Relacionamentos**

- Cada comentário pertence a **um usuário**.
- Cada comentário está associado a **um filme**.
- Um usuário pode realizar **vários comentários**.
- Um filme pode possuir **vários comentários**.
