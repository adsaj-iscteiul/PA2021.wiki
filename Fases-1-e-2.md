- Serializer
Trata-se do visitor responsável pela serialização dos JSONValue.
De forma a serializar qualquer JSONValue, basta utilizar a terminologia ".serialize()" no mesmo.

- Searcher
Trata-se do visitor responsável pela pesquisa dos JSONValue.
Recebe um parâmetro de pesquisa (parameters), utilizado para comparar com os JSONValue que percorre.
De forma a pesquisar qualquer JSONValue, basta utilizar a terminologia ".search(parameters)" no mesmo.

- Generator
Responsável pela conversão de objetos, a partir de um padrão de instanciação, para JSONValue, bem como da geração de ficheiros JSON.
Deve ser criado um Generator() e utilizar a função .toJSON() para conversão e a função .generateJSON() para a criação de ficheiro.
Todos os ficheiros criados irão para a pasta JSON_Files, sendo que cada Generator() origina uma "geração" de ficheiros.

- Anotações (Identifier, Ignore, Index)
Responsáveis pela gestão dos dados pertencentes a uma data class que irão ser passados para o JSONValue gerado.