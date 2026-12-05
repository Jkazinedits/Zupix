# ZUPIX v8 (v7 + interface do lobby) - o que mudou

Feito por cima da v6, sem recriar nada. Scripts novos foram ADICIONADOS; os antigos receberam
só pequenos trechos novos (listados abaixo).

IMPORTANTE: eu não tenho a Godot aqui, então NADA disto foi rodado no jogo. O servidor Python foi
testado de verdade. O resto foi escrito com cuidado e conferido por leitura, mas pode ter erros
de sintaxe ou de comportamento. Mande print do erro que eu corrijo.

## Novo
- Apresentação do mapa (item 2): faixas de cinema, câmera passeando pelo percurso (ou em volta
  da arena no Block Dash), nome do mapa, botão PULAR, depois contagem 3-2-1.  `systems/apresentacao.gd`
- Tela de resultados (item 7): 1º colocado, classificação completa, eliminados, moedas, XP, nível,
  JOGAR NOVAMENTE (sorteia outro mapa) e LOBBY, com confete na vitória.  `ui/resultados.gd`
- Áudio (item 11): sons e músicas gerados por código + volume de música/efeitos em Configurações.
  Para usar sons seus, coloque arquivos em `assets/audio/` (nomes em `systems/som.gd`).  `systems/som.gd`
- Loja (item 8): prévia 3D girando (botão VER 3D), abas por categoria (Todas, Comuns, Raras,
  Épicas, Lendárias, Passe), preços e raridades, comprar e equipar. Sem caixas aleatórias.
- Resgatar código (item 10): botão na Loja. Fala com o servidor.  `systems/servidor.gd`
- Painel do dono + servidor (item 9): pasta `servidor/` (veja `servidor/LEIA-ME.md`).
- Tutorial (item 15): aparece na primeira vez e em Configurações > VER TUTORIAL.  `ui/tutorial.gd`
- Efeitos (item 14): confete na vitória, clarão vermelho na eliminação.
- Save (item 16): agora criptografado no aparelho (saves antigos continuam funcionando).
- Android (item 17): ajustes pequenos de sombra e importação de texturas no project.godot.

## Arquivos antigos que receberam trechos novos
partida.gd, block_dash.gd, lobby.gd, janelas.gd, estilo.gd (som de clique em todo botão),
jogador.gd (sons de pulo/dash), coletavel.gd (som), dados_jogador.gd (save), project.godot
(autoloads Som e Servidor).

## NÃO feito (precisa de mais etapas ou de infraestrutura)
- Amigos, salas privadas, convites e multiplayer online (12 e 13): exigem servidor de jogo
  (netcode), matchmaking e contas. Nada disso existe ainda; o jogo continua com bots.
- Compras e moedas validadas no servidor (16): exige contas online.
- Remodelagem completa de personagens e animações novas de vitória/derrota (5).
- Otimização medida no celular (17): sem rodar no aparelho não dá para medir FPS; fiz só ajustes seguros.
- Bots (6): a v6 já faz todos nascerem na largada; falta você testar se o bug sumiu.

## Como testar (nesta ordem)
1. Abrir o projeto na Godot 4.7 e rodar. O tutorial deve aparecer.
2. JOGAR: ver a apresentação do mapa, a contagem e jogar até o fim (resultados).
3. Testar o modo Block Dash e JOGAR NOVAMENTE.
4. Loja: VER 3D, abas, comprar e equipar. Configurações: volumes.

## v8 - Interface principal e JOGAR
- Ícones 3D cartoon nos botões LOJA, MEUS ZUPITOS, PASSE e MISSÕES e no botão JOGAR.
  As imagens foram RECORTADAS da arte que você enviou (não desenhei do zero) e estão em
  `assets/ui/` (loja.png, zupitos.png, passe.png, missoes.png, jogar.png). Para trocar por arte
  nova, substitua o arquivo mantendo o mesmo nome. Se uma imagem faltar, o botão de texto antigo aparece.
- JOGAR sorteia sozinho um dos 5 mapas (o jogador não escolhe), mostra o aviso "Mapa Aleatório!"
  (dado rolando + botão Ok!, fecha sozinho em ~2,4 s) e começa a partida. Sorteio novo a cada partida,
  chances iguais, sem repetir o anterior.
- À prova de erro: o sorteio só considera mapas que existem e carregam (`maps/catalogo_mapas.gd`);
  se algum estiver quebrado ele é pulado e a partida não trava.
- Block Dash continua com arena única (não há sorteio de mapa nesse modo).
