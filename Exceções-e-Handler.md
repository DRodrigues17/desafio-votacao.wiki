### Aqui vou explicar como funciona a tratativa de erros na aplicação 

## Handler

Esse tem como função tratar as exceções que podem acontecer na API, vou explicar aqui no as anotações e métodos dele.

**@Slf4j** serve para instanciar um log, esse log é usado no método que constrói a entidade de erro para informar no servidor que ocorreu um erro.

**@RestControllerAdvice** serve para sinalizar o spring que essa classe é um tratador de exceções e o spring por sua vez toma o handler como base pra tratar as exceções do projeto, retornando o erro com mensagem e status code.

**@ExceptionHandler(RuntimeException.class)** é uma anotação que vai encima de todos os métodos de tratamento de erro para sinalizar qual exceção o método vai tratar, fazendo com que o spring o utilize o método quando a exceção passada pra ele por essa anotação for lançada

Agora aqui na parte do handler, os métodos seguem como padrão o recebimento da exceção como parâmetro seguido do retorno da mensagem do erro e seu status code. 

O método de construção da entidade de erro, serve para criar a entidade de erro com a mensagem e status code passados e retornar para que o spring faça o reto, ele também loga o erro tratado para que haja alguma informação no servidor de qual erro foi tratado

```java
@Slf4j
@RestControllerAdvice
public class ExceptionHandlerCustomizado {

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ErroDTO> tratarErrosInesperados(RuntimeException erroInesperado) {
        return construirEntidadeDeErro("erro inesperado: " + erroInesperado.getMessage(), HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErroDTO> tratarViolacaoDeConstraint(MethodArgumentNotValidException e) {
        List<String> detalhesDosErros = new ArrayList<>();
        for (ObjectError erro : e.getBindingResult().getAllErrors()) {
            detalhesDosErros.add(erro.getDefaultMessage());
        }

        return construirEntidadeDeErro("Alguns dados não foram preenchidos corretamente, revise-os e tente novamente " + detalhesDosErros
                , HttpStatus.UNPROCESSABLE_ENTITY);
    }

    @ExceptionHandler(DecisaoInvalidaException.class)
    public ResponseEntity<ErroDTO> tratarViolacaoDeConstraint(DecisaoInvalidaException e) {
        return construirEntidadeDeErro(e.getMessage(), HttpStatus.UNPROCESSABLE_ENTITY);
    }


    @ExceptionHandler(AssociadoJaVotouException.class)
    public ResponseEntity<ErroDTO> tratarAssociadoTentandoVotarMaisDeUmaVez(AssociadoJaVotouException e) {
        return construirEntidadeDeErro(e.getMessage(), HttpStatus.BAD_REQUEST);
    }


    @ExceptionHandler(SessaoEncerradaException.class)
    public ResponseEntity<ErroDTO> tratarSessaoJaEncerrada(SessaoEncerradaException e) {
        return construirEntidadeDeErro(e.getMessage(), HttpStatus.METHOD_NOT_ALLOWED);
    }

    @ExceptionHandler(ObjetoNaoEncontradoException.class)
    public ResponseEntity<ErroDTO> tratarSessaoJaEncerrada(ObjetoNaoEncontradoException e) {
        return construirEntidadeDeErro(e.getMessage(), HttpStatus.NOT_FOUND);
    }


    private ResponseEntity<ErroDTO> construirEntidadeDeErro(String mensagem, HttpStatus statusCode) {
        ErroDTO corpoDoErro = new ErroDTO(mensagem, LocalDateTime.now());
        log.info("erro tratado " + corpoDoErro);
        return new ResponseEntity<>(corpoDoErro, statusCode);
    }
}
```

```java
public record ErroDTO(
        String mensagem,
        LocalDateTime horaDoErro
) {
}
```


esse é apenas o corpo de erro que vai ser retornado para o "frontend" quando acontecer alguma exception no sistema



## Exceptions

Essas seguem como padrão um construtor sem parâmetros que já define uma mensagem pronta, com exceção de duas que têm um parâmetro para complementar a mensagem.

``` java
public class AssociadoJaVotouException extends RuntimeException {
    public AssociadoJaVotouException() {
        super("Esse associado já votou para essa pauta, logo não pode votar novamente");
    }
}
```
Serve para quando o associado já votou para a sessão citada, mas tenta votar novamente.

``` java
public class DecisaoInvalidaException extends RuntimeException {
    public DecisaoInvalidaException(String decisao) {
        super("Decisão inválida: " + decisao);
    }
}
```
Serve pra quando o associado tenta votar em uma decisão que não é válida

``` java
public class ObjetoNaoEncontradoException extends RuntimeException {
    public ObjetoNaoEncontradoException(String objeto) {
        super(objeto + " não encontrado/a");
    }
}
```
serve pra quando o objeto requerido não existe, recebe como parâmetro o objeto que foi requerido


``` java
public class SessaoEncerradaException extends RuntimeException {
    public SessaoEncerradaException(Integer idSessao) {
        super("Sessão " + idSessao + " já encerrada, logo não é mais permitido votar");
    }
}
```

serve para quando o associado tenta votar em uma sessão que já foi encerrada.