## Vídeo de apresentação
youtube.com

## Tema do sistema
MyMovies tem uma temática diretamente ligada aos filmes. A ideia geral é ajudar aqueles que precisam de uma forma fácil e prática de salvar informações sobre seus títulos favoritos, desde filmes que pretendem assistir até obras que já assistiram, além de trazer locais para comentários e momentos especiais relacionados a essas experiências.

MyMovies pode ser vista como uma rede social para aqueles que compartilham um grande interesse por filmes. Trazendo interação entre usuários, avaliações e recomendações.

## Descrição do sistema  
O sistema apresenta, para o usuário, as seguintes funcionalidades fundamentais:  

- Criar uma conta de forma simples;  
- Visualizar o catálogo de filmes:  
  - Salvar filmes para assistir e marcá-los como assistidos;  
  - Criar comentários sobre os filmes;  
  - Marcar amigos para assistirem juntos;  
  - Postar fotos para relembrar o dia em que assistiram.  

O sistema utilizará uma API que disponibilizará o catálogo de filmes para o usuário final, como a [The Movie Database](https://developer.themoviedb.org/docs/getting-started)
(a equipe ainda está avaliando qual será a melhor API a ser utilizada).  

O administrador terá o papel de moderador do sistema como um todo, podendo:  

- Remover comentários que comprometam a convivência no site;  
- Apagar imagens e eventos criados pelos usuários;  
- Excluir contas de usuários.  

## Impacto Esperado
Com o My Movies espera-se que os usuários possam utilizar o mesmo para avaliar filmes já vistos, adicionando notas e comentários de suas experiencias, além disso o projeto espera também facilitar encontros entre os usuários para assistir a filmes ainda não vistos, além de criar momentos de de convívio entre a comunidade de entusiastas em cinema.

## Requisitos Técnicos
O My Movies será desenvolvido utilizando as seguintes tecnologias:

* Docker e Docker Compose
* PHP
* Angular
* Tailwind
* MariaDB
* [API TMDB (The Movies DataBase)](https://developer.themoviedb.org/docs/getting-started)