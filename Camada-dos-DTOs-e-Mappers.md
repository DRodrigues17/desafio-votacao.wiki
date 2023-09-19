## Essa é a camada responsável por fazer mapeamento de DTO pra entidade e vice versa, vou passar brevemente pelos DTOs de request e response, quanto aos mappers vou passar por aqueles que têm alguma lógica, pois no geral todos são só para mapeamento de objetos, então ficaria repetitivo passar por cada um.

## DTOs de Request

Aqui na camada dos DTOs eu vou seguir a mesma abordagem da camada de modelo, então não estranhe se tiver algumas diferenças no código, pois vou tirar as anotações repetidas e deixar elas só aqui no inicio, explicando o que cada uma delas fazem.

**@NotNull** serve para validar que o campo não está nulo, e que tem algum valor preenchendo ele. Em alguns campos utilizei ele ao invés de notblank, pois notblack só consegue validar strings, outros tipos ele já não consegue validar.

**@NotBlank** serve para além de validar que o campo não está nulo, validar que não é composto apenas por campos em branco.

**@Size** Serve para definir o tamanho do campo, pode conter um tamanho mínimo e máximo.

### Associado
**@CPF** é uma anotação que valida se o cpf passado é válido, seguindo um cálculo que é feito para gerar os CPFs das pessoas.

```java
public record AssociadoRequest(
        @CPF(message = "cpf inválido")
        String cpf,
        String nome
) {
}
```
### Pauta
```java
public record PautaRequest(
        String nome,
        String descricao
) {
}
```
### Sessão de voto
```java
public record SessaoRequest(
        Integer idPauta,
        Optional<LocalDateTime> horaDeFechamento
) {
}
```

### Voto
```java
public record VotoRequest(
        String cpfAssociado,
        Integer idSessao,
        Decisao decisao
) {
}
```

## DTOs de Response

Todos os DTOS de response só têm a anotação de **@builder** para simplificar na hora de criar os DTOs nos mappers. Deixei abaixo apenas 2 dos DTOs de response, pois são os únicos que precisam de alguma atenção na hora de usar.

### Sessão response e Sessão com resultado response

A diferença entre esses 2 é basicamente os campos e onde estão sendo utilizados. o sessão response é utilizado quando a pessoa abre uma sessão, só para retornar o objeto com as informações cadastradas na hora de abertura, já o sessão com resultado é utilizado quando a pessoa quer buscar o resultado da votação. Ele retorna além dos campos de sessão response, o número de votos, e a lista com cada um dos votos.

```java
@Builder
public record SessaoResponse(

        Integer idSessao,
        LocalDateTime horaDeAbertura,
        LocalDateTime horaDeFechamento,
        PautaResponse pauta
) {
}

@Builder
public record SessaoComResultadoResponse(
        Integer idSessao,
        LocalDateTime horaDeAbertura,
        LocalDateTime horaDeFechamento,
        List<VotoResponse> votos,
        int numeroDeVotos,
        PautaResponse pauta
) {
}
```

## Mappers

Todos os mappers seguem o padrão do de sessão de voto, onde são interfaces por conta dos métodos estáticos e com métodos para gerar entidades e DTOs de response.

Escolhi documentar apenas apenas a interface de sessão mapper pois ela tem alguns pontos que acredito que precise ser comentado.

O método de gerar Sessão recebe um request e converte pra entidade, onde se o request não tiver uma hora de fechamento definida, ele defini como 1 minuto após a abertura.

o método de gerar lista de votos response, serve basicamente para converter a lista de votos na entidade sessão, para a lista de votos response que serão recebidos pelo dto de response da sessão. Optei por deixar esse método aqui na interface, pois só seria utilizado aqui, não seria utilizado em qualquer outro lugar, então acredito que o lugar mais indicado para ele era nessa classe

```java
public interface SessaoMapper {

    static SessaoDeVoto gerarSessao(SessaoRequest request) {
        if (request.horaDeFechamento().isEmpty()) {
            return SessaoDeVoto.builder()
                    .horaDeAbertura(LocalDateTime.now())
                    .horaDeFechamento(LocalDateTime.now().plusMinutes(1))
                    .idDaPauta(request.idPauta())
                    .build();
        }
        return SessaoDeVoto.builder()
                .horaDeAbertura(LocalDateTime.now())
                .idDaPauta(request.idPauta())
                .horaDeFechamento(request.horaDeFechamento().get())
                .build();
    }

    static SessaoResponse gerarResponse(SessaoDeVoto sessao, PautaResponse pauta) {
        return SessaoResponse.builder()
                .idSessao(sessao.getId())
                .horaDeAbertura(sessao.getHoraDeAbertura())
                .horaDeFechamento(sessao.getHoraDeFechamento())
                .pauta(pauta)
                .build();
    }

    static SessaoComResultadoResponse gerarResponseComResultados(SessaoDeVoto sessao, PautaResponse pauta) {
        return SessaoComResultadoResponse.builder()
                .idSessao(sessao.getId())
                .horaDeAbertura(sessao.getHoraDeAbertura())
                .horaDeFechamento(sessao.getHoraDeFechamento())
                .votos(gerarListaDeVotosResponse(sessao.getVotos()))
                .numeroDeVotos(sessao.getVotos().size())
                .pauta(pauta)
                .build();
    }

    private static List<VotoResponse> gerarListaDeVotosResponse(List<Voto> votosDaEntidade) {
        List<VotoResponse> listaDeVotosResponse = new ArrayList<>();

        votosDaEntidade.forEach(voto ->
                listaDeVotosResponse.add(VotoMapper.gerarResponse(voto))
        );

        return listaDeVotosResponse;
    }
```
