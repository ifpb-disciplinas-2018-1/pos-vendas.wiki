# Aula prática

Desenvolva uma aplicação que realize os seguintes requisitos para as entidades `Autor` e `Livro`. 
As funcionalidades precisam estar disponíveis com uma API REST e com uma UI (interface para o usuário) com um template usável.

```java
public class Autor {
    private int id;
    private String email;
    private String nome;
    private String abreviacao;
}

public class Livro {
    private int id;
    private String edicao;
    private String titulo;
    private String descricao;
    private List<Autor> autores;
}
```

**Requisitos:**
* **RF01**: Cadastrar um novo Autor.
* **RF02**: Cadastrar um novo Livro.
* **RF03**: Editar um Livro existente.
* **RF04**: Excluir um Livro existente.
* **RF05**: Listar todos os autores.
* **RF06**: Listar todos os livros.
* **RF07**: Listar os autores de determinado livro.
* **RF08**: Filtrar os autores por ordem nome.
* **RF09**: Filtrar os livros por seu título.
* **RF10**: Associar autores a determinado livro.


