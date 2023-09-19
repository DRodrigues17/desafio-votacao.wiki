**## Aqui explicarei brevemente algumas abordagens escolhidas na camada de modelo**

Antes de passar por cada uma eu vou explicar as anotações que estão em todas ou em algumas das classes, então vou deixar elas aqui no inicio e remover do código presente aqui na wiki, então não estranhe se o código estiver um pouco diferente sem algumas anotações.

**@Getter** serve para gerar os métodos de get para os atributos das classes, que servem para pegar os valores dos atributos.

**@EqualsAndHashCode** serve para gerar os métodos de equals e hashcode do java, o equals serve para validar se os valores das classes são iguais e o hashcode serve para objetods do tipo collection organizarem seus elementos.

**@Entity** serve para sinalizar que essa classe é uma entidade no banco, logo uma tabela.

**@NoArgsConstructor** serve para criar o construtor default das classes java, o construtor vazio e sem parâmetros.

**@Id** basicamente para definir o campo como o Id da tabela, a chave primária que diferencia um objeto de outro.

**@GeneratedValue(strategy = GenerationType.IDENTITY)** serve basicamente para explicar qual a estratégia que usarei para gerar as chaves primárias dos objetos, optei pela estratégia IDENTITY para usar a coluna de id para salvar a chave primária

**@Builder** serve para gerar o código que me permite utilizar o padrão de projeto builder, que facilita  na hora da criação de projetos, ela pode ser utilizada a nível de classe, mas preferi deixar encima do construtor que defini nas classes para abstrair alguns campos como o Id.

**@Getter(AccessLevel.NONE)** serve para que ao gerar os getters da classe não gerar getter para o atributo com essa anotação

**@Column(length = 14, unique = true)** serve para definir o atributo como uma coluna, não é necessário se tu não quiser por alguma regra a mais na tabela, mas nesse exemplo eu quis definir uma largura máxima pro campo e também definir ele como único.

**@Enumerated(EnumType.STRING)** serve para mapear enums no banco de dados, nesses caso eu ainda botei o EnumType.STRING para definir o enum no banco como uma string e passar os valores ele de fato.

**@Setter** serve para gerar setters para os atributos das classes, que são métodos que servem para mudar os valores dos atributos, eles também podem ser passados a nível de classe para gerar setters para todos os atributos, mas preferi anotar apenas os atributos que considerei necessário.

### Associado
```java
public class Associado {
    @Getter(AccessLevel.NONE)
    private Integer id;
    @Column(length = 14, unique = true)
    private String cpf;
    @Column(length = 50)
    private String nome;

    @Builder
    public Associado(String cpf, String nome) {
        this.cpf = cpf;
        this.nome = nome;
    }
}
```

### Pauta
```java
public class Pauta {
    private Integer id;
    private String nome;
    private String descricao;
    @Enumerated(EnumType.STRING)
    @Setter
    private SituacaoPauta situacao;

    @Builder
    public Pauta(String nome, String descricao) {
        this.nome = nome;
        this.descricao = descricao;
        this.situacao = SituacaoPauta.PARA_VOTAR;
    }
}
```

### Voto
```java
public class Voto {
    @Getter(AccessLevel.NONE)
    private Integer id;

    @ManyToOne
    @JsonBackReference
    @JoinColumn(name = "id_sessao")
    private SessaoDeVoto sessao;

    @ManyToOne
    @JoinColumn(name = "id_associado")
    private Associado associado;

    @Enumerated(EnumType.STRING)
    private Decisao decisao;

    @Builder
    public Voto(Associado associado, SessaoDeVoto sessao, Decisao decisao) {
        this.associado = associado;
        this.sessao = sessao;
        this.decisao = decisao;
    }
}
```

### Sessao de voto
Aqui nessa classe botei algumas anotações que eu acredito que precisam ser citadas até por se "comunicarem" com anotações da classe de voto.

**@ElementCollection** serve para identificar no banco que uma lista é uma coleção de objetos, nesse caso seria uma coleção de votos.

**@JsonManagedReference** serve para não gerar repetição na hora de retornar essa informação para o usuário na camada de controller, no caso da classe de sessão seria a classe "mãe"

**@OneToMany(mappedBy = "sessao", fetch = FetchType.EAGER)** serve para relacionamento de um pra muitos, no caso eu marquei a lista de votos com essa anotação para sinalizar que é uma sessão para vários votos, passei os parâmetros de mappedBy para informar que ela é mapeada pelo atributo "sessão" presente na classe voto e passei o atributo fetch = FetchType.EAGER para informar qual a estratégia de busca de dados no banco, no caso EAGER seria pra ele buscar todos os dados da lista de uma vez, a outra opção seria a LAZY que busca de forma mais lenta, à medida que são requeridas.

Nessa classe, eu criei um método para contabilizar os votos negativos e positivos, que retorna se a pauta foi aprovada ou não, no caso ele percorre toda a lista de votos e retorna "aprovada" se tiver mais votos positivos do que negativos, retorna "recusada se tiver mais votos negativos ou se tiver um nomero igual de votos negativos e positivos.


```java
public class SessaoDeVoto {
    private Integer id;
    private LocalDateTime horaDeAbertura;
    private LocalDateTime horaDeFechamento;
    private Integer idDaPauta;

    @ElementCollection
    @JsonManagedReference
    @Setter
    @OneToMany(mappedBy = "sessao", fetch = FetchType.EAGER)
    private List<Voto> votos = new ArrayList<>();

    @Builder
    public SessaoDeVoto(LocalDateTime horaDeAbertura, LocalDateTime horaDeFechamento, Integer idDaPauta) {
        this.horaDeAbertura = horaDeAbertura;
        this.horaDeFechamento = horaDeFechamento;
        this.idDaPauta = idDaPauta;
    }

    public SituacaoPauta descobrirResultadoDaVotacao() {
        int votosNegativos = 0;
        int votosPositivos = 0;

        for (Voto voto : votos) {
            if (voto.getDecisao().equals(Decisao.SIM)) {
                votosPositivos += 1;
            } else {
                votosNegativos += 1;
            }
        }
        return votosPositivos <= votosNegativos ? SituacaoPauta.RECUSADA : SituacaoPauta.APROVADA;
    }
}

```

## Enums


### Situação da pauta
Representa a situação da pauta, onde para é se ainda não rolou uma votação para ela, recusada é se ela foi recusada e aprovada é pra caso aprovaram a pauta.

```java
public enum SituacaoPauta {
    PARA_VOTAR,
    APROVADA,
    RECUSADA
}
```

### Decisão
Representa a decisão do associado ao votar, suas opções são apenas sim e não.

O método nesse enum serve para gerar uma decisão a partir do valor passado, criei ele para tratar algum erro que possa vim do usuário, no caso se a pessoa passar algum valor que não tá listado aqui ele lança uma exceção explicando isso, esse método não está no enum de situação da pauta pois aquele enum só é utilizado de forma interna no sistema, logo é improvável esse erro ocorrer.

```java
public enum Decisao {
    SIM,
    NAO;

@JsonCreator
    public static Decisao gerarDecisaoApartirDoValor(String valor) {
        if (valor.equalsIgnoreCase(NAO.name()) || valor.equalsIgnoreCase("Não")) {
            return NAO;
        } else if (valor.equalsIgnoreCase(SIM.name())) {
            return SIM;
        }

        throw new DecisaoInvalidaException(valor);
    }
}
```


