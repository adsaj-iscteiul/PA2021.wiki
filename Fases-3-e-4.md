- Window
Irá representar a GUI apresentada ao utilizador.

- WindowActions
Conjunto de ações possíveis de executar na Window - utilizando a interface WindowAction.
--> GenerateFile: irá gerar um ficheiro a partir do item da árvore selecionado
--> PreviewFile: irá abrir uma janela alternativa para a visualização do item selecionado
--> EditProperties: irá editar as propriedades do item selecionado (exceto JSONArray)
--> AddProperties: irá adicionar propriedades ao item selecionado (apenas JSONObject e JSONArray)
--> RemoveProperties: irá remover propriedades ao item selecionado (apenas JSONObject e JSONArray)

- WindowSetups
Conjunto de configurações possíveis de implementar para a Window - utilizando a interface WindowSetup.
--> DefaultSetup: a configuração-base e predefinida
--> DetailedSetup: uma configuração mais detalhada da árvore, com ícones específicos
--> CleanSetup: uma configuração mais simples da árvore, com ícones específicos, e com apoio visual a nível de cores de botões

- Injector
Será responsável pela criação da Window a partir dos valores contidos no ficheiro "di.properties". É a partir deste ficheiro que o utilizador controlará o que será a GUI apresentada e o que esta irá conter.