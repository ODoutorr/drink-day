# Painel Drink Day

Painel de controle web para gerenciar a contagem de shots durante as lives do evento Drink Day. Ele marca os "shots a pagar" e "shots pagos" da galera e atualiza tudo em tempo real na tela usando o Firebase.

Criei esse overlay para rodar direto no OBS, focado em agilizar a stream sem precisar anotar pontos na mão.

## Tecnologias
* HTML, CSS e JavaScript (puro/vanilla)
* Firebase Realtime Database
* Firebase Auth (login com Google)

## Acesso (login com Google)

O painel de controle é restrito à equipe. Só entra quem estiver na lista de e-mails permitidos.

**1. Ativar o login com Google no Firebase:**
1. Abra o [console do Firebase](https://console.firebase.google.com/) e entre no projeto do Drink Day.
2. Vá em **Authentication > Sign-in method** e ative o provedor **Google**.

**2. Publicar as regras do banco:**
1. No console do Firebase, vá em **Realtime Database > Regras**.
2. Cole o conteúdo do arquivo `database.rules.json` deste repositório e clique em **Publicar**.
3. A leitura fica pública (para o overlay do OBS funcionar sem login) e a escrita só é permitida para os e-mails da lista.

**3. Liberar alguém (Dout, editor ou moderador):**
* Adicione o e-mail na constante `ALLOWED_EMAILS` no topo do `index.html`.
* Adicione o mesmo e-mail nas regras em `database.rules.json` (nos dois lugares onde a lista aparece) e publique as regras novamente.
* Por enquanto a lista traz o e-mail de trabalho do Dout e dois marcadores (`editor@exemplo.com` e `moderador@exemplo.com`) — troque os marcadores pelos e-mails reais.

## Como usar o seu próprio painel
O projeto é 100% estático (não precisa de Node ou `npm install`), mas **você precisa conectar o seu próprio Firebase** para que os botões funcionem no seu banco de dados.

1. Crie um projeto no [Firebase](https://firebase.google.com/) e ative o Realtime Database.
2. Abra o arquivo `index.html` em um editor de código.
3. Encontre a variável `firebaseConfig` e substitua pelas chaves do seu projeto.
4. Salve o arquivo e dê um duplo clique no `index.html` para testar no navegador.
5. **No OBS Studio:** Crie uma "Fonte de Navegador" (Browser Source) apontando para o seu arquivo/link e ajuste a resolução.

## Participantes

Para alterar quem está participando, use o campo **+ Adicionar** no topo do painel (o nome é salvo no banco, em `participants`) ou o **✕** no card para remover. Se o banco ainda não tiver uma lista salva, o painel usa a lista padrão: ODoutorr, Dianinhax, Ninja Diferenças e Ayla.

Também dá para editar direto no código: procure a variável `participants` (lista padrão) dentro do script no `index.html`. O banco de dados vai criar os campos automaticamente quando os botões forem clicados pela primeira vez.

## Zerar tudo

O botão **Zerar tudo** no topo do painel zera os "shots a pagar" e "shots pagos" de todos os participantes de uma vez (pede confirmação antes). Use no começo de cada Drink Day.

## Modo overlay (para o OBS)

Para mostrar só os números na tela da live, sem botões e sem login, abra a página com `?view=overlay` no final da URL:

```
https://odoutorr.github.io/drink-day/?view=overlay
```

Use essa URL como Fonte de Navegador no OBS. O painel de controle normal (sem o `?view=overlay`) continua com os botões e exige login.
