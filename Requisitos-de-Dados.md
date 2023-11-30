O aplicativo manipula principalmente dados relacionados às paróquias da Diocese. Os dados manipulados são obtidos de algumas formas:

**Obs.:** Os dados são coletados usando como base a paróquia Nossa Senhora do Carmo (id: 226).

* **API da Diocese:** Informações como id da paróquia (_id_), nome da paróquia (_alias_), endereço (_fulltext_ ou _introtext_), horários de missas (_fulltext_ ou _introtext_), detalhes de contato (_fulltext_ ou _introtext_), “sub-link” para a imagem da paróquia no site oficial da Diocese (_images_).

![Retorno API Diocese](https://i.imgur.com/AF0RJDT.png)


* **API de Geolocalização do Google:** É feita uma chamada de API para cada paróquia passando o endereço da paróquia, retornando as coordenadas dela (_geometry.location_).

![Retorno API Geiolocalizacao do Google](https://i.imgur.com/v5Zek9A.png)

* **Dados armazenados ou acessados no smartphone:** São armazenados no aparelho do usuário um vetor de paróquias favoritadas e uma de últimas paróquias acessada, sendo que as duas possuem a mesma estrutura, apenas alterando a chave (_favoritos_ e _histórico_).

![Paroquias Armazenadas](https://i.imgur.com/CVxhIJ6.png)

**Obs.:** O atributo fulltext está com “Conteúdo extraído das tags html” pois é uma string contendo todo o conteúdo extraído do html retornado da API da Diocese. Portanto, precisamos utilizar quebras de linhas para separar as informações, sendo assim uma string enorme, impossibilitando caber numa foto objetiva.

* No primeiro acesso ao aplicativo é solicitada a permissão para acesso a localização do smartphone, retornando _Location.LocationAccuracy.Highest_.
