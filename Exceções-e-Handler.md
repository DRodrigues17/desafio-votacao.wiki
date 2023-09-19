### Aqui vou explicar como funciona a tratativa de erros na aplicação 

## Handler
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
```

```java
public record ErroDTO(
        String mensagem,
        LocalDateTime horaDoErro
) {
}```

esse é apenas o corpo de erro que vai ser retornado para o "frontend" quando acontecer alguma exception no sistema

## Exceptions

Essas seguem como padrão um construtor sem parâmetros que já define uma mensagem pronta, com exceção de duas que têm um parâmetro para complementar a mensagem.

``` java
public class AssociadoJaVotouException extends RuntimeException {
    public AssociadoJaVotouException() {
        super("Esse associado já votou para essa pauta, logo não pode votar novamente");
    }
}```
Serve para quando o associado já votou para a sessão citada, mas tenta votar novamente.

``` java
public class DecisaoInvalidaException extends RuntimeException {
    public DecisaoInvalidaException(String decisao) {
        super("Decisão inválida: " + decisao);
    }
}```
Serve pra quando o associado tenta votar em uma decisão que não é válida

``` java
public class ObjetoNaoEncontradoException extends RuntimeException {
    public ObjetoNaoEncontradoException(String objeto) {
        super(objeto + " não encontrado/a");
    }
}```
serve pra quando o objeto requerido não existe, recebe como parâmetro o objeto que foi requerido


``` java
public class SessaoEncerradaException extends RuntimeException {
    public SessaoEncerradaException(Integer idSessao) {
        super("Sessão " + idSessao + " já encerrada, logo não é mais permitido votar");
    }
}```

serve para quando o associado tenta votar em uma sessão que já foi encerrada.