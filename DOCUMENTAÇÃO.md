<h1 align="center">⭐️ DOCUMENTAÇÃO ⭐️</h1> 

### Introdução e estrutura do projeto

<p>Este projeto faz uso da API <b>APOD</b> (<i>Astronomy Picture of the Day</i>) da <b>NASA</b>.</p>

<p>Para obter os dados da API, a pessoa usuária deve solicitar a <b>quantidade</b> de eventos que gostaria de receber. Logo em seguida, deve <b>solicitar</b> se gostaria de visualizar os eventos no terminal ou baixá-los em JSON ou CSV.</p>

<p>Para executar essa aplicação, é necessário realizar configurações de chave de acesso da API e <i>path</i>. Confira a seção '<b>Configurações de uso da aplicação</b>' para maiores detalhes. 


### Requisitos
* Biblioteca _Pandas_
* Biblioteca _Requests_
* Biblioteca _Json_


### Configurações de uso da aplicação

* API KEY:

Para criar a sua chave individual, acesse o site [NASA API](https://api.nasa.gov/#signUp), realize o cadastro e em alguns instantes você deverá receber sua chave via e-mail. A chave deve se parecer com algo assim: `F8pxcg3lpaCoKgUISPrEQZwVKGY5D2IOdkkbywfu`.

Dentro do projeto 'Vamo Aí nas Estrelas' crie o arquivo `api_key.txt` e insira sua chave pessoal. 

Essa etapa é necessária pois a chave é um dado sensível e pessoal, ela não pode ser divulgada de forma pública.

* _path_:

<p>No arquivo `model.py` é necessário alterar o _path_ antes de iniciar a aplicação:</p> 

* Alterar o caminho da variável _path_, dentro da classe NasaModel para o caminho correspondente em sua máquina;
* Alterar o caminho dentro dos métodos `retorna_json` e `retorna_csv`.