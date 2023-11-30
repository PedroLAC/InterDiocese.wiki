## Geral: 
● O aplicativo deve realizar uma requisição à API da Diocese na tela inicial para obter informações atualizadas sobre as paróquias.

● Através do endereço das paróquias retornado pela API, deve fazer uma requisição para a API de geolocalização do Google para coletar as coordenadas das paróquias.

● O aplicativo deve ser capaz de armazenar localmente as paróquias Favoritas e as últimas paróquias acessadas.

● Deve receber notificações sobre eventos da Diocese de Santos.

Tela inicial 

## Tela Home:

● Deve exibir um mapa interativo com marcadores representando as localizações das paróquias obtidas da API, um ponto marcando a localização do usuário e um botão para poder centralizar o mapa com a localização do usuário.

● Ao apertar num marcador deve abrir um modal contendo o nome da paróquia, um botão para fechar o modal e um botão para mais informações, levando para a tela Paróquia.

● Deve conter um campo de pesquisa de paróquias, onde mostra nome – endereço, direcionando para tela Paróquia caso uma seja selecionada.

● No footer da tela Home deve conter uma área com duas opções de listagem: Favoritos e Histórico, sendo a Favoritos a opção inicial/padrão. 

● Ao alternar entre elas ocorre a listagem entre paróquias favoritadas e as últimas 4 paróquias acessadas. 

● Cada item da listagem contém uma paróquia (nome e endereço).

● Apertando em algum dos itens direciona para a tela Paróquia.

## Tela Paróquia:

● A tela deve conter detalhes da paróquia selecionada e um botão de voltar para a tela Home.

● Deve exibir a foto da paróquia (onde a URL da imagem é retornada pela API da Diocese) e informações detalhadas sobre a paróquia.

● Opção de Favoritar ou Remover favorito, caso já seja.

● Opção (Como chegar) para redirecionar para o aplicativo externo Google Maps com a rota para a paróquia a partir da localização atual do usuário.

● Exibir detalhes sobre a paróquia: nome, endereço, informações de contato, horários das missas, etc.
