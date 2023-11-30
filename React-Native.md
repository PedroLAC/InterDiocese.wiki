### Linguagens e Frameworks

**- React Native (versão 0.72.6):** É um framework de desenvolvimento de aplicativos móveis baseado em React, uma biblioteca JavaScript para criar interfaces de usuário. React Native permite que você use os mesmos componentes de interface de usuário que o Android interpreta, mas com sintaxe JavaScript. Isso facilita o desenvolvimento de aplicativos, reduzindo o tempo e o custo. Além disso, React Native tem uma grande comunidade de desenvolvedores e uma ampla documentação disponível.


**- Expo (versão 49.0.15):** É uma ferramenta e plataforma que simplifica o desenvolvimento de aplicativos móveis usando React Native. Ele visa resolver desafios de processo de configuração e compilação, fornecendo uma experiência de desenvolvimento mais fácil e rápida. Ele oferece um conjunto de ferramentas e serviços que simplificam tarefas como configuração de projeto, compilação de aplicativos e implementação de funcionalidades nativas.

### Bibliotecas e módulos
**- Async Storage (versão 1.18.2):** Fundamental para o armazenamento de dados de forma assíncrona em aplicativos React Native de maneira bem simples, já que utiliza armazenamento de pares chave-valor. Em aplicações móveis, muitas vezes é necessário salvar e recuperar informações localmente, como preferências do usuário, configurações ou até mesmo dados temporários. No nosso caso, foi utilizada para armazenar as paróquias favoritadas e as últimas paróquias acessadas (histórico).


**- Navigation Stack (6.3.20):** É um módulo fornecido pela biblioteca React Navigation, que é amplamente utilizada para facilitar a navegação entre telas em aplicativos React Native. O Stack especificamente se concentra em oferecer uma navegação baseada em pilha para os aplicativos, ou seja, as telas são empilhadas uma sobre a outra. À medida que o usuário navega para uma nova tela, ela é adicionada ao topo da pilha, e ao voltar, a tela superior é removida.


**- Expo Location (16.1.0):** É um módulo da biblioteca Expo para React Native que fornece uma interface simplificada para acessar informações de localização em aplicativos móveis, podendo acessar latitude e longitude do usuário.


**- React Native Maps (1.7.1):** Biblioteca que facilita a integração de mapas interativos em aplicativos móveis. Desenvolvida para simplificar a inclusão de mapas em plataformas iOS e Android. Ela possui uma interface para a exibição de mapas, marcações personalizadas, interações de usuário e integração com serviços de mapas, como Google Maps.


**- Cheerio (1.0.0-rc.4):** Biblioteca para analisar e manipular dados HTML no ambiente backend. Proporciona uma sintaxe semelhante à do jQuery, simplificando a manipulação de documentos HTML, permitindo usar seletores para navegar e extrair informações de uma página da web. No caso do projeto foi utilizado para extrair as informações do html retornado pela API da Diocese.


**- Expo Notifications (0.20.1):** Estrutura de desenvolvimento para React Native, que facilita a implementação de notificações push em aplicativos móveis. Através dela temos uma solução simples e eficaz para envio de mensagens push em dispositivos 

### Justificativa
A escolha dessas tecnologias levou em consideração a familiaridade da equipe, suporte à plataforma e requisitos de desempenho. Nosso grupo já possui o conhecimento prévio de JavaScript e React, portanto possuímos uma certa facilidade em implementar a aplicação com estas ferramentas. Os requisitos de desempenho são atendidos pelo React Native, que usa componentes nativos do sistema operacional.
