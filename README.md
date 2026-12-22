# 📚 MyLibrary

Sistema para organizar uma biblioteca pessoal: cadastra livros, controla empréstimos e mostra o que está atrasado.

Projeto completo, com servidor em **Java e Spring Boot** e telas em **Angular**.

## O que ele faz

**Livros e categorias:** cadastro, busca por título ou autor e filtros por categoria e situação.

**Empréstimos:** registra para quem o livro foi emprestado, o telefone e as datas, e guarda o histórico de cada livro.

**Atrasos:** relatório com os empréstimos vencidos e os dias de atraso.

**Painel:** totais e os cinco últimos empréstimos.

## Regras que o sistema garante

Um livro emprestado não pode ser emprestado de novo nem excluído. Uma categoria que tem livros não pode ser apagada. Ao registrar a devolução, o livro volta a ficar disponível.

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Servidor | Java 17, Spring Boot 3, Spring Data JPA, Bean Validation |
| Telas | Angular 21, TypeScript, Reactive Forms |
| Banco de dados | H2, em memória, já com dados de exemplo |

## Como rodar

Servidor, em http://localhost:8080:

```bash
cd backend
mvn spring-boot:run
```

Telas, em http://localhost:4200:

```bash
cd frontend
npm install
npm start
```

## Principais endereços da API

| Endereço | Para que serve |
| --- | --- |
| `GET /api/livros?categoriaId=&status=&busca=` | Lista e filtra livros |
| `POST /api/livros` | Cadastra um livro |
| `GET /api/categorias` | Lista categorias |
| `POST /api/emprestimos/emprestar` | Registra um empréstimo |
| `POST /api/emprestimos/{id}/devolver` | Registra a devolução |
| `GET /api/emprestimos/atrasados` | Lista os atrasos |
| `GET /api/dashboard` | Dados do painel |

## Autor

Natanael Silva · [github.com/natanaelsilva-dev](https://github.com/natanaelsilva-dev)
