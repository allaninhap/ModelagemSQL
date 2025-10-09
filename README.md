# Artigo sobre os tipos de dados e regras na modelagem SQL

## Tipos de Dados

Em Banco de Dados SQL, cada coluna, variável local, expressão e parâmetro tem um tipo de dados relacionados. O tipo de dados é um atributo que especifica o tipo de dados que o objeto pode manter: dados inteiros, dados de caractere, dados monetários, data e hora, cadeias de caracteres binárias etc, sendo mais específico, os diferentes tipos de dados usados em SQL são: Os numéricos, de Caracteres e texto, de Data e Hora, Binários e Booleanos.

## Tipos de Dados Numéricos

Em SQL, dados numéricos são armazenados usando tipos de dados exatos (como INTEGER, BIGINT, DECIMAL, NUMERIC) para precisão total, e tipos aproximados (como FLOAT, REAL, DOUBLE PRECISION) para valores de ponto flutuante, onde a precisão exata não é crucial. A escolha entre eles depende da necessidade de precisão e do intervalo de valores, sendo DECIMAL ou NUMERIC ideais para valores decimais precisos, enquanto FLOAT é usado para números científicos ou com grande intervalo. 

## Números exatos

Estes tipos garantem que o valor seja armazenado com precisão total, sem aproximações. 
INTEGER (INT): Para números inteiros. 
SMALLINT: Para inteiros menores que INTEGER. 
BIGINT: Para inteiros com um intervalo de valores muito maior que INTEGER. 
DECIMAL(p,s) e NUMERIC(p,s): Para números decimais exatos, onde p é a precisão (número total de dígitos) e s é a escala (número de dígitos após o ponto decimal). 

## Números aproximados

Estes tipos armazenam valores numéricos usando uma representação aproximada, o que pode gerar pequenas imprecisões. 
FLOAT(p): Para valores decimais com um intervalo amplo, mas onde a aproximação é aceitável. 
REAL: Um sinônimo de FLOAT, mas pode ter precisão limitada.
DOUBLE PRECISION: Similar ao FLOAT, mas com maior precisão. 

## Tipos de dados CHAR (Caracteres)

No SQL, os tipos de dados para caracteres incluem CHAR (para dados de comprimento fixo, preenchidos com espaços à direita se necessário) e VARCHAR (para dados de comprimento variável, usando apenas o espaço necessário). Existem também outros tipos, como TEXT, para dados de caracteres não-Unicode de comprimento variável com um limite maior, e variantes de Unicode como NVARCHAR e NCHAR, usados para armazenar caracteres em várias línguas. 

## Tipos de dados DATE (Data)

Os tipos de dados de data e hora no SQL (como SQL Server) incluem DATE (apenas data), TIME (apenas hora) e diferentes tipos para data e hora como DATETIME, SMALLDATETIME e DATETIME2, que oferecem variados níveis de precisão e intervalos de datas e horas. As funcionalidades específicas e os formatos podem variar ligeiramente entre os diferentes bancos de dados SQL, mas os conceitos básicos de DATE e TIME são amplamente aceitos. 

## Tipos de dados BINARY (Binários)

Em SQL, tipos de dados binários armazenam dados não textuais como imagens e arquivos, sendo os principais BINARY e VARBINARY para dados de tamanho fixo e variável, respectivamente, com VARBINARY(MAX) para grandes volumes de dados. A escolha entre eles depende do tamanho e da variabilidade dos dados a serem armazenados, otimizando o espaço e a eficiência do banco de dados. 

## Tipos de dados BOOLEAN (Booleanos)

O tipo de dados booleano em SQL representa valores lógicos (VERDADEIRO/FALSO/DESCONHECIDO), mas sua implementação varia entre os bancos de dados: alguns (como Oracle, MySQL, PostgreSQL e Db2) suportam um tipo BOOLEAN direto, enquanto outros, como o SQL Server, usam o tipo BIT (0 para FALSO, 1 para VERDADEIRO) ou tipos de dados textuais para simular a funcionalidade booleana. 

## As restrições de integridade no SQL

Alguns dados, como a idade do usuário, podem ser opcionais porque não impedem que os usuários acessem nosso aplicativo. No entanto, ter uma senha para cada usuário é essencial para fins de login. Para resolver isso, implementamos uma restrição de integridade na coluna de senha da tabela do nosso usuário para garantir que cada entrada nessa tabela inclua uma senha.
Em essência, as restrições de integridade são cruciais para:

Evitar a falta de dados. 
Garantir que todos os dados estejam de acordo com os tipos e intervalos de valores esperados.
Manter links adequados entre os dados de diferentes tabelas.

**Integridade de entidade:** Em SQL, a Integridade da Entidade é uma regra que garante que cada linha (ou "tupla") em uma tabela seja identificada de forma única e que o valor da sua chave primária nunca seja nulo (NULL). Isso é alcançado através de uma chave primária (PRIMARY KEY), que deve conter um valor não nulo e exclusivo para cada registro, assegurando que cada linha represente uma instância distinta da entidade modelada pela tabela. Essa regra impede que existam registros duplicados ou sem identificação, o que preserva a consistência e a confiabilidade dos dados armazenados. Por exemplo, em uma tabela de clientes, o campo id_cliente não pode se repetir nem ficar em branco — cada cliente deve possuir um identificador próprio. Essa restrição é essencial para que operações como atualizações, exclusões e relacionamentos entre tabelas possam ser realizadas corretamente, sem confusões ou ambiguidades.

**Integridade referencial:** A Integridade Referencial é o princípio que mantém a coerência dos relacionamentos entre tabelas dentro de um banco de dados. Ela impede que existam dados “órfãos”, ou seja, registros que fazem referência a outros que não existem. Isso é garantido através das chaves estrangeiras (FOREIGN KEYS), que ligam uma tabela a outra. Por exemplo, impede que um pedido seja registrado para um cliente que não existe na tabela de clientes, ou que um aluno seja vinculado a uma turma inexistente. Além disso, essa integridade também controla o que acontece quando registros são excluídos ou atualizados — por exemplo, é possível configurar para que, ao deletar um cliente, todos os seus pedidos sejam excluídos automaticamente (ON DELETE CASCADE), ou que a exclusão seja bloqueada caso ainda existam pedidos relacionados. Dessa forma, a integridade referencial mantém o banco de dados logicamente correto, evitando inconsistências e preservando a relação entre os dados.

**Integridade da chave:** A Integridade da Chave refere-se às regras que definem as chaves primárias e as chaves únicas (UNIQUE), garantindo a unicidade e a identificabilidade dos registros dentro de uma tabela. Ela assegura que cada registro possa ser diferenciado dos demais e que os valores usados como chaves não se repitam de maneira indevida. Enquanto a chave primária não pode conter valores nulos e deve ser única, a chave única também garante exclusividade, mas permite valores nulos (dependendo do sistema gerenciador de banco de dados). Essa integridade é fundamental para garantir que os dados sejam acessados e manipulados de forma precisa. Por exemplo, um campo de CPF pode ser definido como UNIQUE, evitando que dois funcionários sejam cadastrados com o mesmo número. Em resumo, a integridade da chave é o que dá suporte à estrutura do banco, assegurando que cada registro seja único e que suas chaves mantenham a coerência e a organização dos dados.

## Exemplo de um Banco de dados que criamos

<img width="632" height="559" alt="tabela" src="https://github.com/user-attachments/assets/c110f187-1bdc-483e-84e6-eac57d341574" />

## Refêrencias

https://learn.microsoft.com/pt-br/sql/t-sql/data-types/data-types-transact-sql?view=sql-server-ver17

https://www.w3schools.com/sql/sql_datatypes.asp

https://www.dio.me/articles/tipos-de-dados-sql

https://www.datacamp.com/pt/tutorial/integrity-constraints-sql

https://www.youtube.com/watch?v=GVxy-SkKyo4

