# Painel Drink Day

Painel de controle web para gerenciar a contagem de shots durante as lives do evento Drink Day. Ele marca os "shots a pagar" e "shots pagos" da galera e atualiza tudo em tempo real na tela usando o Firebase.

Criei esse overlay para rodar direto no OBS, sem precisar ficar anotando os pontos na mão ou usando blocos de notas na stream.

## Tecnologias
* HTML, CSS e JavaScript (puro/vanilla)
* Firebase Realtime Database

## Como usar na Live
O projeto é 100% estático, não precisa de servidor Node ou `npm install`.

1. **Para testar:** Dê um duplo clique no arquivo `index.html` para abrir no navegador.
2. **No OBS Studio:** Crie uma nova "Fonte de Navegador" (Browser Source), cole o link do GitHub Pages (ou o caminho local do arquivo) e ajuste a resolução para encaixar no layout da live.

## Configuração e Edição
Se precisar alterar o banco de dados ou a galera que está participando, basta abrir o `index.html` em qualquer editor de código:

* **Conexão:** As chaves do Firebase estão na variável `firebaseConfig`. É só substituir se for criar um banco novo.
* **Participantes:** Os nomes (ODoutorr, Dianinhax, Ninja Diferenças) estão no array `galera` dentro da tag `<script>`. Para adicionar ou remover alguém da tela, basta editar essa lista. O banco de dados cria os campos automaticamente assim que os botões são clicados.