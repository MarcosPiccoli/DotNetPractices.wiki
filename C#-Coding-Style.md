Neste documento está presente o Coding Style seguido pelo time Colombo ao codificar na linguagem **C#**. Seguir estes padrões é fundamental para garantir a consistência e a legibilidade do código-fonte, os quais são essenciais para o desenvolvimento de um software de qualidade.

## Regras estruturais
1. Utilizamos o padrão [Allman](https://en.wikipedia.org/wiki/Indentation_style#Allman_style) para chaves, no qual cada chave começa em uma nova linha. Uma instrução de somente uma única linha não precisa conter chaves, mas deve estar corretamente identado em sua própria linha (Veja regra de <a href="#regras-estruturais-if-unica-linha">if com única linha</a> para mais detalhes).
	``` cs
	// Incorreto
	if (x == y) something();
	if (x == y) { something(); }
	if (x == y) { 
		something(); 
	}
	
	// Correto
	if (x == y)
	{
		something();
	}
	
	if (x == y)
		something();
	```
  
1. Utilizamos quatro espaços de identação (no tabs).
1. Evitamos o uso do `this` a menos que seja absolutamente necessário.
1. Sempre especificamos a visibilidade, mesmo que seja a padrão (por exemplo, `private int _counter` e não `int _counter`). A Visibilidade deve ser sempre o primeiro modificador (por exemplo, `public abstract` e não `abstract public`).
1. As importações de `namespace` devem ser especificadas no topo do arquivo e devem estar ordenadas em ordem alfabética.
1. Todas as propriedades e campos de uma classe devem estar no topo da sua definição. Após devem ser definidos os métodos construtores (a partir do .NET 8 pode ser utilizado [primary constructor](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/primary-constructors)) e por final os métodos e eventos. Abaixo exemplo:
	``` cs
	public class Customer
	{
		// Campos e propriedades
		private string _firstName;
		private string _lastName;
		private DateTime _birthDate;
	
		public string Name => $"{_firstName} {_lastName}";
	
		public int Age
		{
			get
			{
				var today = DateTime.UtcNow;
				int age = today.Year - _birthDate.Year;
	
				if (_birthDate.Date > today.AddYears(-age))
					age--;
	
				return age;
			}
		}
	
		// Métodos contrutores
		public Customer(string firstName, string lastName, DateTime birthDate)
		{
			_firstName = firstName;
			_lastName = lastName;
			_birthDate = birthDate;
		}
	
		// Outros métodos e eventos...
	}
	```
1. Utilize o modificador `sealed` para todos os tipos, ao menos que a extensão deles seja necessária.
1. Objetos do tipo <a href="#regras-nomeclatura-dto-sufixo">DTO</a> devem ser do tipo `record`, vulgo casos muito específicos que se justifique o uso como `class`
1. Evite mais do que uma linha em branco em qualquer momento.
1. Evite espaços em branco desnecessário. Por exemplo, evite `if (x == 0),,,`, no qual cada `,` representa um espaço em branco.
1. Para tipos primitivos, utilizamos as palavras-chaves da linguagem ao invés de tipo [BCL](https://learn.microsoft.com/pt-br/dotnet/standard/class-library-overview#system-namespace) (por exemplo, `int, string, float` ao invés de `Int32, String, Single`) tanto para referências de tipo quanto para chamadas de método (por exemplo, `int.Parse` ao invés de `Int32.Parse`).
1. Utilizamos `nameof(ClassName)` ao invés de `"ClassName"` sempre que for possível, para classes, variáveis, etc.
1. Evite usar `goto` o máximo que possível. Caso seja necessário a utilização, idente o rótulo uma vez menos que a identação atual.
1. Ao incluir caracteres não ASCII no código-fonte, use sequências de escape Unicode (\uXXXX) em vez de caracteres literais (por exemplo, o caractere `é` não está presente na tabela ASCII padrão, podendo ser representado em Unicode como `\u00E9`). Caracteres literais não ASCII ocasionalmente são corrompidos por uma ferramenta ou editor.
1. <span id="regras-estruturais-if-unica-linha"></span> Ao utilizar um if de uma única linha, seguimos estas convenções:
	- Nunca use o comando inteiro em uma única linha, por exemplo: 
  	`if (value is null) throw new ArgumentNullException(nameof(value));`
  	- As chaves só poderão ser omitidas se o comando de cada bloco associado a uma declaração de `if`/`else if`/.../`else` estiver em uma única linha.
  		``` cs
      // Incorreto
      if (x == 0)
      		doSomething();
      else
      {
      		doSomething();
        	doSomethingElse();
      }
      
      // Correto
      if (x == 0)
      {
      		doSomething();
      }
      else
      {
      		doSomething();
          doSomethingElse();
      }
      
      if (x == 0)
      		doSomething();
      else
      		doSomethingElse();
    	```

## Regras de nomenclatura
> Todas as nomenclaturas de classes, campos, métodos, etc. devem ser escritos em inglês (por exemplo, `FindCustomerById()` ao invés de `BuscaClientePorId()`).
{.is-info}

### Nomeando campos, propriedades e contantes
1. Utilizamos *camelCase* com o prefixo <kbd>_</kbd> para nomear os campos privados e usamos `readonly` sempre que possível (por exemplo, `private readonly int _value;`).
1. Utilizamos *PascalCasing* para nomear as propriedades públicas. Campos públicos também devem ser nomeados seguindo o *PascalCasing*, mas devem ser usados com moderação.
1. Utilizamos *SCREAMING_SNAKE_CASE* para nomear constantes locais ou globais (por exemplo, `private const int TIME_OUT_SECONDS = 20`, `public static const CONFIGURATION_SECTION = "Configuration:Value"`).

### Nomeando declarações de tipo e seus métodos
1. Utilizamos *PascalCasing* para nomear os tipos `class`, `record` e `struct`.
1. Utilizamos *PascalCasing* com o prefixo `I` para nomear as abstrações do tipo `interface`.
1. Utilizamos *PascalCasing* para nomear todos os métodos, incluindo funções locais.
1. Utilizamos *camelCase* para nomear parâmetros de métodos e variáveis em geral.

#### Nomenclaturas por função da classe
1. Classes responsáveis por receber requisições do usuário, processar essas solicitações e coordenar a resposta devem possuir o sufixo `Controller` no seu nome (por exemplo, `ProductController`, `CustomerController`).
1. Classes responsáveis por implementar e conter a regra de negócio da aplicação, servindo como a ponte entre a camada de usuário e a de acesso a dados devem possuir o sufixo `Service` no seu nome (por exemplo, `ProductService`, `CustomerService`).
1. Classes responsáveis por realizar o acesso a dados devem conter o sufixo `Repository` (por exemplo, `ProductRepository`, `CustomerRepository`).
1. <span id="regras-nomeclatura-dto-sufixo"></span>Objetos responsáveis por realizar a transferência de dados entre aplicações (`DTOs`) devem possuir o sufixo de Request (quando são dados de entrada) ou Response (quando são dados de saída).

## Códigos de exemplo:
``` cs
public class CustomerModel
{
    public string CustomerId { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
}

public interface ICustomerRepository
{
    public CustomerModel Find(string customerId);
}

public abstract class SqlServerRepository(string connectionString)
{
    private readonly string _connectionString = connectionString;
    protected IDbConnection Connection() => new SqlConnection(_connectionString);
}

public class CustomerRepository(string connectionString) : SqlServerRepository(connectionString), ICustomerRepository
{
    public CustomerModel Find(string customerId)
    {
        // Mocked result
        return new() { CustomerId = customerId, Name = "Teste Cliente", Age = 22 };
    }
}

public interface ICustomerService
{
    public CustomerModel Find(string customerId);
}

public class CustomerService(ICustomerRepository repository) : ICustomerService
{
    private readonly ICustomerRepository _repository = repository;

    public CustomerModel Find(string customerId)
    {
        ArgumentException.ThrowIfNullOrEmpty(customerId);
        
        var customer = _repository.Find(customerId);

        if (customer is null)
        {
            throw new CustomerNotFoundException(customerId);
        }

        return customer;
    }
}

public class CustomerNotFoundException : Exception
{
    public CustomerNotFoundException(string customerId)
        : base($"Não foi possível localizar o cliente com o id {customerId}") { }
}
```