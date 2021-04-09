### Introdução

<p>Este projeto faz uso da API APOD(Astronomy Picture of the Day) da NASA, onde ela tem um amplo acervo de imagens sobre astronomia, neste projeto estes arquivos desejados poderão ser retornados no terminal, onde será dada a opção para o usuário de baixar o arquivo ou retorna-lo no terminal</p>


### Requisitos

* Biblioteca Pandas
* Biblioteca Requests
* Biblioteca Json


### Configurações de uso da aplicação

* API KEY: Para acessar a API, deve-se gerar a chave pelo site: https://api.nasa.gov/#signUp. Criar o arquivo <b>api_key.txt</b> e inserir sua chave pessoal, sem aspas.

<b>Path: No arquivo <i>model.py</i> é necessário alterar o path antes de iniciar a aplicação:</b> 

* Alterar Path da variável path, dentro da classe NasaModel.
* Alterar os métodos retorna_json e retorna_csv.