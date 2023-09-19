## Aqui farei uma breve explicação sobre a camada de controller

De inicio, você pode notar pelo código que eu criei uma interface controller e uma classe que a implementa, eu fiz isso porque na camada de controller está presente a documentação do swagger e como a mesma te suas próprias anotações, preferi separar para não misturar com as anotações que declaram os endpoints da classe. Aqui seguirei o padrão da documentação, então vou apagar algumas anotações que estiverem repetidas e explicar elas aqui encima.

A documentação do swagger pode ser vista ao executar a aplicação e acessar a url http://localhost:8080/v1/swagger-ui/index.html#/

**@RestController** serve para indicar ao spring que essa classe é um rest controller com métodos http.

**@RequestMapping("/associados")** serve para definir o endpoint dessa classe, a url que vou precisar para acessar os métodos http definidos aqui. esse url é definido por url + request mapping, Então seguindo o exemplo citado, se eu teria um endpoint http://localhost:8080/v1/associados, pois http://localhost:8080/v1 é a url base e /associados é o request mapping dessa classe. Essa abordagem é utilizada para evitar conflito entre os endpoints.

**@RequiredArgsConstructor** serve para gerar um construtor com todos os campos requeridos, essa abordagem substitui o @Autowired encima de cada atributo das classes na camada de service e controller.

**@PostMapping** serve para definir aquele método como um post, um método http que serve para a criação de objetos no banco de dados.

**@RequestBody** serve para definir o parâmetro do método como corpo de requisição, geralmente utilizado para posts e puts.

**@Valid** serve para validar as anotações presente nos dtos de requests, sem isso as anotações não faria o seu serviço, que é o de validar o objeto que se está recebendo.

**@GetMapping("/{id}")** serve para definir aquele método como um get, um método http que serve para a busca de objetos no banco de dados, nesse exemplo tempos um "/{id}" que indica uma path variable, explicarei melhor na anotação abaixo.

**@PathVariable** seguindo o que foi dito acima, é uma variavél que é passada junto com o resto da url, então pegando o exemplo das pautas por exemplo, temos um método para buscar uma pauta por id, o id é uma path variable e deve ser explicitado na url para que seja encontrado na hora que a requisição for feita. A url dessa busca de pauta por id ficaria algo tipo "http://localhost:8080/v1/pautas/1" onde o 1 no fim da url é o id da pauta, a path variable.

Outro ponto que você pode ver aqui de inicio, é que todas as controllers chamam uma service, isso se deve ao fato de eu estar utilizando a arquitetura MCV. 

### Associado Controller

Contem apenas um método para criar um Associado.

```java
@RequestMapping("/associados")
public class AssociadoControllerImpl implements AssociadoController {
    private final AssociadoService service;

    @PostMapping
    @Override
    public ResponseEntity<AssociadoResponse> cadastrarAssociado(@RequestBody @Valid AssociadoRequest request) {
        return new ResponseEntity<>(service.cadastrarAssociado(request), HttpStatus.CREATED);
    }
}
```

### Pauta Controller

Contém um método para criar uma pauta e outro para buscar essa mesma pauta.


```java
@RequestMapping("/pautas")
public class PautaControllerImpl implements PautaController {
    private final PautaService service;

    @Override
    @PostMapping
    public ResponseEntity<PautaResponse> cadastrarPauta(@RequestBody @Valid PautaRequest request) {
        return new ResponseEntity<>(service.cadastrarPauta(request), HttpStatus.CREATED);
    }

    @Override
    @GetMapping("/{id}")
    public ResponseEntity<PautaResponse> buscarPauta(@PathVariable Integer id) {
        return ResponseEntity.ok(service.buscarPauta(id));
    }
}
```

### Sessao Controller

Contem um método para abrir uma sessão de voto e outro para buscar o resultado dessa sessão.

```java
@RequestMapping("/sessoes")
public class SessaoControllerImpl implements SessaoController {
    private final SessaoService service;

    @Override
    @PostMapping
    public ResponseEntity<SessaoResponse> abrirSessaoDeSesao(@RequestBody @Valid SessaoRequest request) {
        return new ResponseEntity<>(service.abrirUmaSessao(request), HttpStatus.CREATED);
    }

    @GetMapping("/{id}")
    @Override
    public ResponseEntity<SessaoComResultadoResponse> buscarResultadoSessao(@PathVariable Integer id) {
        return ResponseEntity.ok(service.buscarResultadoDaVotacao(id));
    }
}
```

### Voto Controller

Essa contem apenas um método para votar.

```java
@RequestMapping("/votos")
public class VotoControllerImpl implements VotoController {
    private final VotoService service;

    @PostMapping
    @Override
    public ResponseEntity<VotoResponse> votar(@RequestBody @Valid VotoRequest request) {
        return new ResponseEntity<>(service.votar(request), HttpStatus.CREATED);
    }
}
```