## Essa camada serve para conectar a aplicação com o banco de dados, todas as interfaces seguem o mesmo padrão, então não explicarei cada uma detalhadamente, apenas as classes que têm um método criado por mim.

Em primeiro lugar, podemos ver que essas duas têm a anotação @Repository encima delas, que serve para indicar ao spring que são repositories e que precisam ser criadas antes da service. Outra coisa que elas têm por padrão, algo que além dessas duas está nas outras interfaces de repository, é esse trecho de  `<Associado, Integer>`, onde utilizamos o generics e defino no primeiro parâmetro o Tipo do objeto que vai ser mapeado, esse será a tabela em si e o segundo parâmetro é o "id", é a tipagem do id da tabela, o jpa precisa disso pra se guiar na hora de criar os metodos pra manipular e consultar os dados dessa tabela.

Agora falando um pouco mais dessa classe aqui, o método `findByCpf` é um método que criei para buscar o Associado pelo cpf, criei ele por achar mais correto buscar o associado pelo cpf do que por Id, até por que para votar o associado passa o cpf dele, então até seria uma busca mais performática se comparado com por exemplo, buscar todos os associados e dessa lista achar o que tem o cpf do associado.

```java
@Repository
public interface AssociadoRepository extends JpaRepository<Associado, Integer> {

    Optional<Associado> findByCpf(String cpf);
}
```

Já nessa classe eu declarei um método boolean que verifica se o associado já votou na sessão basicamente, ele busca no banco algum voto do associado X pra sessão Y e retorna true ou false para informar se já existe o voto ou não.

```java
@Repository
public interface VotoRepository extends JpaRepository<Voto, Integer> {

    boolean existsByAssociadoAndSessao(Associado associado, SessaoDeVoto sessao);
}
```

## Diagrama do banco 

![Captura de tela 2023-09-19 101326](https://github.com/DRodrigues17/desafio-votacao/assets/91800053/c8d6ff10-4b24-4ea5-b815-81fcd50d4c45)
