#Welcome to the Jasmine Persistence Framework#

## Introdução
**Jasmine** é framework de persistência em versão alpha com a ideologia de persistir objetos, nada de tabelas ou de ORMs, apenas crie o seu objeto e salve-o com o **Jasmine**.

## Primeiros Passos
Usar Jasmine é muito fácil, não é preciso configurações e nada disso, basta apenas adicionar os arquivos.jar ao classpath da aplicação e só.
### Criar Database
Esse passo é relativamente simples, não é preciso criar nada de fato, apenas especificar o diretório de residência do database. Para isso é utilizado a interface **Jasmine** e a sua constante **INSTANCE** para obter uma instância de **JasmineDB**.

`JasmineDB jasmineDB = Jasmine.INSTANCE.open("diretorioDeResidenciasDoDatabase");`

### Salvar Objetos
Salvar objetos é simples embora seja preciso seguir algumas regras, na verdade existe uma regra fundamental que o objeto a ser persistido deve seguir, implementar a interface `java.io.Serializable`, além disso, na definição de métodos da classe, deve conter um que seja anotado com `@Oid`, que é uma anotação que identifica o método que retornará uma chave única para o objeto a ser salvo.
 
`jasmineDB.add(meuObjetoSerializado);`

### Pesquisar Objetos
**Jasmine** define uma camada de pesquisa simples e descomplicada. Para realizar uma pesquisa é necessário conseguir uma instância da interface `Criteria` e em seguida caso seja necessário criar filtros `Criterion`. Esses filtros `Criterion` são passados para o método set de `Criteria`. E por último após a definição dos filtros `Criterion`, basta invocar o método `query` de `Criteria` para conseguir um objeto `Result` que dará acesso ao método `objects` que retornará uma coleção de objetos, podendo a mesma ser vazia caso nenhum objeto seja encontrado.

Objetos `Criterion` são construídos através de `Restrictions` que contém métodos estáticos para a construção de filtros `Criterion`. Esses métodos estáticos na maioria das vezes recebem como argumentos uma `String` e um `Object` representando o nome da propriedade que deseja ser acessada e o valor dessa propriedade, respectivamente.

`final JasmineSession session = jasmineDB.getSession();`

`final Criteria criteria = session.createCriteria(ClasseASerPesquisada.class)`
         `.set(Restrictions.$iequal("nomeDaPropriedade", valorDaPropriedade)`
             `.and(Restrictions.equal("nomeDaSegundaPropriedade", valorDaSegundaPropriedade)));`

`List<?> objectList = criteria.query().objects();`


### Deletar Objetos
Em **Jasmine** os objetos para serem deletados primeiro precisam ser pesquisados, só então os mesmos podem ser deletados. Para deletar objetos basta apenas invocar o método `remove` de `JasmineDB`.

`jasmineDB.remove(objetoASerDeletado);`


