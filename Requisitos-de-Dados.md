O aplicativo manipula principalmente dados relacionados às paróquias da Diocese. Os dados manipulados são obtidos de algumas formas:

Obs.: Os dados são coletados usando como base a paróquia Nossa Senhora do Carmo (id: 226).

* **API da Diocese:** Informações como id da paróquia (_id_), nome da paróquia (_alias_), endereço (_fulltext_ ou _introtext_), horários de missas (_fulltext_ ou _introtext_), detalhes de contato (_fulltext_ ou _introtext_), “sub-link” para a imagem da paróquia no site oficial da Diocese (_images_).


* **API de Geolocalização do Google:** É feita uma chamada de API para cada paróquia passando o endereço da paróquia, retornando as coordenadas dela (_geometry.location_).


* **Dados armazenados ou acessados no smartphone:** São armazenados no aparelho do usuário um vetor de paróquias favoritadas e uma de últimas paróquias acessada, sendo que as duas possuem a mesma estrutura, apenas alterando a chave (_favoritos_ e _histórico_).