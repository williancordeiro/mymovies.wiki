## Vídeo explicativo

[Link para o video no youtube](https://youtu.be/fOfJOEwIPyw)

## Os diagramas de atividade

Dentro do contexto do sistema _MyMovies_, os diagramas de atividades foram utilizados para ilustrar o funcionamento de algumas das principais interações realizadas pelos usuários dentro do sistema.

Nesta seção são apresentados três diagramas de atividades que representam funcionalidades centrais do sistema:
- A avaliação de filmes pelos usuários;
- A utilização da seção de comentários;

- A criação e gerenciamento de listas de filmes.

### Usuário faz a avaliação do Filme
![AvaliacaoFilme](https://github.com/user-attachments/assets/d204f4b9-0189-4426-8ff5-b845bedd46a3)


### Usuário usa a sessão de Comentários

Esse diagrama representa o usuário criando um comentário na sessão de um filme, cada comentário passa por uma validação que determina se o comentário viola ou não a diretriz de conteúdo ofensivo, abusivo ou ilegal através de uma black-list com palavras que são consideradas impróprias ou indevidas.
![Comentarios](https://github.com/user-attachments/assets/a7c87816-91ff-422c-a351-f0190de38dc7)


### Usuário usa a funcionalidades de lista

Este diagrama de atividades apresenta o fluxo de criação e busca de listas no sistema. O usuário pode optar por criar uma nova lista, preenchendo um formulário cujas informações são armazenadas pelo sistema, ou buscar listas existentes. Após o armazenamento, o sistema verifica se a lista será pública ou privada, definindo quem poderá visualizá-la. No caso de busca, o sistema retorna as listas públicas correspondentes ao termo pesquisado.

![CriarListas](https://github.com/user-attachments/assets/3fa71ea9-ca12-44cb-9a51-e0601dc448ab)
