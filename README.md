Carlos Alberto Guedes RM:566022
Eduardo Novaes Mollo RM:561515
Filippo Dal Medico Tolone RM:562329
Luan Peixoto Marins RM: 562258
Mathaus Victor Souza Marcelino RM: 564146


Bug #1
Arquivo e camada: repository/BookRepository.java — Repository
O que estava errado: Query JPQL com parâmetros min e max invertidos: BETWEEN
:max AND :min
Como você percebeu: BookRepositoryTest.findByPriceRange retornava 0 resultados
(busca BETWEEN 60 AND 40 nunca retorna nada)
O que você corrigiu: BETWEEN :min AND :max

Bug #2
Arquivo e camada: service/BookService.java — Service
O que estava errado: O método create não verificava ISBN duplicado antes de criar o
livro
Como você percebeu: BookServiceTest.create_duplicateIsbn esperava
BusinessException mas recebia ResourceNotFoundException; create_success e
create_authorNotFound tinham UnnecessaryStubbingException pois o mock de
existsByIsbn nunca era chamado
O que você corrigiu: Adicionei o check if (bookRepository.existsByIsbn(...)) throw new
BusinessException(...) antes da busca do autor

Bug #3
Arquivo e camada: service/BookService.java — Service
O que estava errado: Em getGenreStats, os índices do array estavam trocados: row[1]
era usado para genre e row[0] para count, mas a query retorna (genre, count, avg)
nessa ordem
Como você percebeu: BookServiceTest.getGenreStats lançava ClassCastException:
Long cannot be cast to String
O que você corrigiu: Troquei para row[0] → genre e row[1] → count

Bug #4
Arquivo e camada: service/AuthorService.java — Service
O que estava errado: O método delete não verificava se o autor possuía livros antes de
deletar
Como você percebeu: AuthorServiceTest$Delete.shouldThrowWhenHasBooks
esperava BusinessException mas nenhuma exceção era lançada
O que você corrigiu: Adicionei if (!author.getBooks().isEmpty()) throw new
BusinessException("Cannot delete author...")

Bug #5
Arquivo e camada: controller/AuthorController.java — Controller
O que estava errado: O endpoint POST /api/v1/authors retornava ResponseEntity.ok()
(HTTP 200) em vez de 201 Created
Como você percebeu: AuthorControllerTest.create_valid esperava status 201 mas
recebia 200
O que você corrigiu: Troquei para ResponseEntity.created(URI.create(...)).body(model)

Bug #6
Arquivo e camada: service/AuthorService.java — Service
O que estava errado: @CachePut no método create usava key = "#id", mas o
parâmetro do método se chama request (sem id) — a chave resolvia para null, fazendo
o Caffeine lançar exceção e causar HTTP 500 nos testes de integração
Como você percebeu: LibraryIntegrationTest.createAuthor retornava 500, quebrando
todos os testes subsequentes que dependiam do authorId
O que você corrigiu: Troquei para key = "#result.id" para usar o id do autor retornado
