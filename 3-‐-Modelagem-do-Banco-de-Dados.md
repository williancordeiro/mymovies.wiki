## Video explicativo

[Link para o video no youtube](https://youtu.be/El_76hlp8YI)

O nosso banco de dados foi projetado para armazenar informações do usuários, filmes, avaliações e listas personalizadas criadas. Ele permite que o usúario registre filmes favoritos, crie listas de filmes e avalie filmes.

## Diagrama do Banco

<img width="1200" alt="my-movies-database_2026-04-30T02_12_56 205Z" src="https://github.com/user-attachments/assets/ccc44159-cadf-463d-982c-a47689e2f251" />

## Descrição das Tabelas

### Tabela: users

Armazena as informações dos usuários do sistema.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador único do usuário |
| username | VARCHAR(64) | Nome de usuário |
| email | VARCHAR(64) | Email do usuário |
| password | VARCHAR(255) | Senha criptografada |
| is_admin | BOOLEAN | Indica se o usuário possui privilégios administrativos |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data da última atualização |

**Uso no sistema:**
- `id`: usado para relacionar com listas, avaliações, comentários e favoritos  
- `username`, `email`, `password`: usados no login/autenticação  
- `is_admin`: controle de acesso (área administrativa)  
- `created_at`, `updated_at`: auditoria básica do usuário  

---

### Tabela: movies

Armazena informações sobre os filmes disponíveis no sistema.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador único do filme |
| title | VARCHAR(100) | Título do filme |
| score | FLOAT | Nota média do filme |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data da última atualização |

**Uso no sistema:**
- `id`: referência para avaliações, comentários, favoritos e listas  
- `title`: exibido na interface (cards, listas, detalhes)  
- `score`: exibição de nota média do filme  
- `timestamps`: controle interno de sincronização/dados  

---

### Tabela: favorite_movies

Relaciona usuários e filmes favoritos.

| Campo | Tipo | Descrição |
|------|------|-----------|
| user_id | INTEGER (FK) | Usuário |
| movie_id | INTEGER (FK) | Filme |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data da atualização |

**Uso no sistema:**
- `user_id`: identifica quem favoritou  
- `movie_id`: identifica o filme favoritado  
- usado para listar “meus favoritos”  
- timestamps: controle de quando foi favoritado  

---

### Tabela: ratings

Armazena as avaliações dos usuários.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador |
| user_id | INTEGER (FK) | Usuário |
| movie_id | INTEGER (FK) | Filme |
| value | TINYINT | Nota (1 a 5) |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data da atualização |

**Uso no sistema:**
- `user_id` + `movie_id`: define quem avaliou qual filme  
- `value`: nota usada para cálculo de média  
- usado na exibição de avaliações  
- timestamps: controle de edição/criação  

---

### Tabela: movie_lists

Listas de filmes criadas pelos usuários.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador |
| user_id | INTEGER (FK) | Dono da lista |
| title | VARCHAR(100) | Nome da lista |
| description | VARCHAR(255) | Descrição |
| visibility | BOOLEAN | Pública ou privada |
| sort_by | ENUM('a-z','z-a','rating') | Ordenação |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data da atualização |

**Uso no sistema:**
- `user_id`: vincula lista ao usuário  
- `title`, `description`: exibidos na interface  
- `visibility`: controla se outros usuários podem ver  
- `sort_by`: define ordenação dos filmes na lista  
- timestamps: controle de criação/edição  

---

### Tabela: movie_list_items

Relaciona filmes com listas.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador |
| movie_list_id | INTEGER (FK) | Lista |
| movie_id | INTEGER (FK) | Filme |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data da atualização |

**Uso no sistema:**
- `movie_list_id`: identifica a lista  
- `movie_id`: identifica o filme adicionado  
- usado para montar o conteúdo das listas  
- timestamps: controle de quando foi adicionado  

---

### Tabela: comments

Comentários dos usuários sobre filmes.

| Campo | Tipo | Descrição |
|------|------|-----------|
| id | INTEGER (PK) | Identificador |
| user_id | INTEGER (FK) | Usuário |
| movie_id | INTEGER (FK) | Filme |
| content | TEXT | Comentário |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data da atualização |

**Uso no sistema:**
- `user_id`: identifica quem comentou  
- `movie_id`: filme associado ao comentário  
- `content`: texto exibido na interface  
- timestamps: ordenação e histórico dos comentários  
