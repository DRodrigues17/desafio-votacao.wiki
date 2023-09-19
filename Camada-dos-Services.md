## Aqui explicarei melhor as services, passando por seus métodos e decisões tomadas

Seguindo o padrão da documentação, vou abstrair do código aqui presente as anotações repetidas. Também vou remover as classes e deixar só os métodos para ficar algo mais limpo e focado nos métodos, pois nessa camada temos mais métodos com regras que precisam ser explicadas mais detalhadamente e acredito que por a classe na volta deles ia poluir um pouco a documentação.

**@Service** serve para marcar as classes como services, isso serve para que o spring entenda que precisa gerenciar as classes e que esta deve ser criada depois da repository e antes da controller.

**@RequiredArgsConstructor** serve para gerar um construtor com todos os campos requeridos, essa abordagem substitui o @Autowired encima de cada atributo das classes na camada de service e controller.

**@Transactional** serve para "controlar" métodos que fazem inserções ou alterações nos dados do banco, basicamente oque ele faz é cuidar para que quando ocorra algum erro na hora de inserir algum dado acidentalmente mesmo com erro.

### Associado service
Usa AssociadoRepository para seus métodos.

```java
    @Transactional
    public AssociadoResponse cadastrarAssociado(AssociadoRequest request) {
        Associado associado = AssociadoMapper.gerarAssociado(request);

        return AssociadoMapper.gerarResponse(repository.save(associado));
    }
```
Recebe um associado request (já validado) e mapeia ele para uma entidade, após isso salva no banco e mapeia a entidade para um response e retorna para o "frontend".

```
java

    public Associado buscarAssociado(String cpfAssociado) {
        return repository.findByCpf(cpfAssociado)
                .orElseThrow(() -> new ObjetoNaoEncontradoException("Associado/a " + cpfAssociado));
    }
}
```
Recebe o cpf do associado como parametro e busca no banco, se achar retorna o associado, se não achar lança uma exceção informando que o objeto não foi encontrado. A entidade não é convertida nesse método pois é usada de forma interna, então não precisa dessa conversão.

### Pauta service
Usa a PautaRepository para seus métodos.

```java
@Transactional
    public PautaResponse cadastrarPauta(PautaRequest request) {
        return PautaMapper.gerarResponse(repository.save(PautaMapper.gerarPauta(request)));
    }
```
Cadastra um request já válidado e convertido para entidade, retorna a pauta salva no banco.

```java
    public PautaResponse buscarPauta(Integer idPauta) {
        return PautaMapper
                .gerarResponse(buscarPautaNoBanco(idPauta));
    }
```
Busca a pauta no banco por id e retorna um response da entidade.

```java
    @Transactional
    public void alterarSituacaoDaPauta(Integer idPauta, SituacaoPauta situacao) {
        Pauta pauta = buscarPautaNoBanco(idPauta);
        pauta.setSituacao(situacao);
        repository.save(pauta);
    }
```
Altera a situação da pauta, recebe como parâmetro a pauta requerida e a a nova situação dessa pauta.

```java
    private Pauta buscarPautaNoBanco(Integer idPauta) {
        return repository.findById(idPauta).orElseThrow(() -> new ObjetoNaoEncontradoException("Pauta " + idPauta));
    }

}
```
esse é o método que busca a pauta no banco de fato, retorna a pauta requerida ou um lança uma exceção caso a mesma não seja encontrada

### Voto service

Usa esses parâmetros abaixo para seus métodos, como pode perceber eu dessa vez não chamei a voto repository apenas de repository, diferentemente de associado e pauta serivce. Fiz isso por acreditar que como essa service chama vários repositories e services, deixar o nome reduzido poderia gerar confusão.

```java
    private final VotoRepository votoRepository;
    private final AssociadoService associadoService;
    private final SessaoService sessaoService;
```

```java
    @Transactional
    public VotoResponse votar(VotoRequest request) {
        Associado associado = associadoService.buscarAssociado(request.cpfAssociado());
        SessaoDeVoto sessao = sessaoService.buscarSessaoNoBanco(request.idSessao());

        Voto voto = VotoMapper.gerarVoto(request, associado, sessao);
        fazerValidacoes(associado, sessao);

        return VotoMapper.gerarResponse(votoRepository.save(voto));
    }
```
Recebe um voto request, usa os métodos de associado service e sessão service para ver se ambos existem, se existirem ele pega eles e usa para gerar a entidade de voto e fazer duas validações no método abaixo, retorna um response do voto caso passe em todas as validações.

```java
    private void fazerValidacoes(Associado associado, SessaoDeVoto sessao) {

        if (votoRepository.existsByAssociadoAndSessao(associado, sessao)) {
            throw new AssociadoJaVotouException();
        } else if (LocalDateTime.now().isAfter(sessao.getHoraDeFechamento())) {
            throw new SessaoEncerradaException(sessao.getId());
        }
    }
}
```
Valida se a sessão já foi encerrada e se o associado já votou nessa sessão. Caso associado já tenha votado lança uma AssociadoJaVotoException e caso a sessão já tenha expirado ele lança uma SessaoEncerradaException passando o id da sessão requisitada para votar.

### Sessão service
Usa esses parametros como base para seus métodos, e aqui eu segui a mesma ideia de voto service para os nomes.

```java
    private final SessaoRepository sessaoRepository;
    private final PautaService pautaService;
```

```java
    public SessaoResponse abrirUmaSessao(SessaoRequest sessaoRequest) {
        SessaoDeVoto sesao = SessaoMapper.gerarSessao(sessaoRequest);

        return SessaoMapper.gerarResponse(sessaoRepository.save(sesao), pautaService.buscarPauta(sessaoRequest.idPauta()));
    }
```
Recebe um sessão request como parâmetro e salva a entidade dele no banco uma vez que ele passe nas validações, após isso retorna um response dessa sessão. Esse método também busca o id da pauta do request no banco para ver se ela existe mesmo, caso não exista lança uma ObjetoNaoEncontradoException informando que a pauta requerida não foi encontrada.

```java
    public SessaoComResultadoResponse buscarResultadoDaVotacao(Integer idSessao){
        SessaoDeVoto sessao = buscarSessaoNoBanco(idSessao);

        if (LocalDateTime.now().isAfter(sessao.getHoraDeFechamento())) {
            pautaService.alterarSituacaoDaPauta(sessao.getIdDaPauta(), sessao.descobrirResultadoDaVotacao());
        }

        return SessaoMapper.gerarResponseComResultados(sessao, pautaService.buscarPauta(sessao.getIdDaPauta()));
    }
```
Busca uma sessão no banco pelo id requerido e retorna o response com número de votos e a lista de votos. Caso a hora de fechamento já tenha passado, ela faz busca o resultado da seção com o método descobrirResultadoDaVotacao() e altera a situação da pauta no banco.

```java
    public SessaoDeVoto buscarSessaoNoBanco(Integer idSessao) {
        return sessaoRepository.findById(idSessao)
                .orElseThrow(() -> new ObjetoNaoEncontradoException("Sessão " + idSessao));
    }
}
```
esse é o método que faz a busca no banco de fato, retorna a entidade ou lança um ObjetoNaoEncontradoException caso não ache nenhuma sessão com esse id.
