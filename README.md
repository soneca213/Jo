# QUEM É? — versão inicial

Jogo web em tempo real com:
- sala criada pelo anfitrião;
- QR Code para abrir o link da sala;
- entrada de jogadores por nome e código;
- papéis e palavras enviados individualmente pelo servidor;
- 5 rodadas, votação e resultado;
- layout adaptável a celular, tablet e TV;
- manifest PWA para instalação pelo navegador em Android compatível.

## Executar localmente
Requer Node.js 18 ou superior.

```bash
npm install
npm start
```
Abra `http://localhost:3000`.

## QR Code
O QR aponta para o endereço público da aplicação. Para testar com outros celulares, publique o servidor e use o endereço HTTPS público. `localhost` só funciona no próprio aparelho.

## Publicar
Publique este projeto num serviço que aceite aplicações Node.js persistentes e WebSocket (por exemplo, Render ou Railway). Configure o comando de instalação `npm install` e inicialização `npm start`. Não use hospedagem apenas estática: o servidor Socket.IO precisa permanecer ativo.

Depois de publicar:
1. Abra o endereço HTTPS numa TV/tablet.
2. Crie uma sala.
3. Os jogadores escaneiam o QR Code e entram.
4. Para instalar no Android, abra o endereço no Chrome e use o menu ⋮ > Adicionar à tela inicial / Instalar.

## Antes de lançar publicamente
Esta é uma primeira versão funcional para testes, não uma versão pronta para produção. Ela usa memória do servidor: salas são perdidas se o servidor reiniciar. Também é necessário adicionar reconexão de jogadores, autenticação do anfitrião, limites contra abuso, persistência, HTTPS no domínio final e testes em vários dispositivos. O endpoint de QR usa o endereço atual do site.
