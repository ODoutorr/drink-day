# Painel Drink Day

Painel de controle web para gerenciar a contagem de shots durante as lives do evento Drink Day. Ele marca os "shots a pagar" e "shots pagos" da galera e atualiza tudo em tempo real na tela usando o Firebase.

Criei esse overlay para rodar direto no OBS, focado em agilizar a stream sem precisar anotar pontos na mão.

## Tecnologias
* HTML, CSS e JavaScript (puro/vanilla)
* Firebase Realtime Database

## Como usar o seu próprio painel
O projeto é 100% estático (não precisa de Node ou `npm install`), mas **você precisa conectar o seu próprio Firebase** para que os botões funcionem no seu banco de dados.

1. Crie um projeto no [Firebase](https://firebase.google.com/) e ative o Realtime Database.
2. Abra o arquivo `index.html` em um editor de código.
3. Encontre a variável `firebaseConfig` e substitua pelas chaves do seu projeto.
4. Salve o arquivo e dê um duplo clique no `index.html` para testar no navegador.
5. **No OBS Studio:** Crie uma "Fonte de Navegador" (Browser Source) apontando para o seu arquivo/link e ajuste a resolução.

## Personalização
Para alterar quem está participando, basta procurar a variável `galera` dentro do script no `index.html` e alterar os nomes. O banco de dados vai criar os campos automaticamente quando os botões forem clicados pela primeira vez.
