# Escolha Sua Poltrona 💺

Você compra passagem sem saber onde vai sentar? Esta experiência 3D deixa você **entrar no ônibus, andar pelo corredor, sentar na poltrona e ver a vista dela** antes de decidir.

Sou o Ian Pinheiro e estou aprendendo a criar soluções com IA para problemas reais. Este caso nasceu de uma ideia simples: escolher poltrona deveria ser visual, não um quadradinho num mapa.

> **Aviso honesto:** tudo aqui é inspiração e estudo para tentar resolver problemas reais. Não é um aplicativo terminado, não é uma solução pronta e **nada está à venda**. O link é gratuito para testar e opinar.

## A experiência
- Modelo 3D real de ônibus rodoviário em **GLB** (52 poltronas reclináveis, 13 fileiras × 4), com as poltronas reconstruídas em código com cara de poltrona real (tecido, pano branco no apoio de cabeça, cinto, mesinha, cortinas e luzes de leitura)
- Câmera girando ao redor do ônibus antes de entrar; dentro: olhar ao redor, andar pelo corredor, sentar e ver a vista
- Botão **Ver de perto**: a câmera desliza pelo corredor até a frente da poltrona tocada
- Preço transparente: cada poltrona livre mostra o preço no mapa 2D (degradê de um azul só — mais escuro, mais caro) e, ao tocar, abre a conta daquela poltrona (base + janela + fileira da frente)
- Seleção múltipla, mapa 2D sincronizado com o 3D e bilhete de demonstração com rota genérica (Origem → Destino)

## O método do preço
O preço não é aleatório: cada poltrona soma o valor base com o que ela tem de melhor.
- **Base:** R$ 129,90 por poltrona
- **Janela:** + R$ 24,00 (quem senta na janela vê a paisagem)
- **Fileiras da frente:** 1ª fileira + R$ 36,00 · 2ª + R$ 24,00 · 3ª + R$ 12,00 (perto da porta, desce primeiro)

Exemplo conferido: poltrona 01 (janela, 1ª fileira) = R$ 189,90; poltrona 02 (corredor, 1ª fileira) = R$ 165,90; as duas juntas = **R$ 355,80**.

## Crédito do modelo 3D
"Touring Coach" by [vinish.dev](https://vinish.dev/free-3d-models/), CC BY 4.0

## Testar
- **Testar grátis:** https://muse.ai/s/escolha-sua-poltrona-bxg71nxhwhxbjv/QKi43OG2i4UWH9_ExsSJq95smnTFdl4wn82b9BSSepg (também no link da bio do [@usa.developer](https://www.instagram.com/usa.developer/))
- **Vídeo ensinando:** "Você escolhe onde senta antes de pagar" — https://www.instagram.com/reel/Dg_D3djz3pn/

A versão publicada é a do ônibus 3D real em GLB (52 poltronas). O arquivo `prototipo.html` deste repositório é o meu protótipo original, guardado para mostrar de onde a ideia partiu.

## Arquivos
- `prototipo.html` — protótipo original em Three.js

> Demonstração: nenhuma reserva ou pagamento real é feito.

## Como funciona (para quem está avaliando)
- **Problema real:** passageiro compra passagem sem saber onde vai sentar nem o que vai ver da janela.
- **Método:** experiência 3D imersiva — entrar no ônibus, andar pelo corredor, sentar na poltrona e ver a vista dela antes de decidir; preço por posição com regra clara (base R$ 129,90 + janela R$ 24 + fileiras da frente R$ 36/24/12; exemplo 01+02 = R$ 355,80).
- **O que eu fiz:** protótipo em Three.js, depois evolução para um modelo GLB real de ônibus rodoviário (52 poltronas medidas no modelo: 13 fileiras × 4), com seleção por toque (raycasting + poltrona mais próxima), vista sentada, mapa 2D sincronizado e bilhete de demonstração. Na noite de 16/12, reconstruí as poltronas em código nas mesmas 52 posições — tecido com desenhinho, encosto alto reclinado, apoio de cabeça com pano branco, cinto, mesinha atrás, cortinas e luzes de leitura — usando InstancedMesh (um desenho por peça, carimbado 52 vezes) para não travar no celular. Em 17/12, adicionei o preço transparente (degradê no mapa 2D, conta aberta ao tocar e nomes acessíveis para leitor de tela), o botão **Ver de perto** e a correção do bolso de revista, que agora avança além da casca da poltrona. *Estado honesto: a versão nova está pronta e verificada com capturas de perto (tecido, pano branco, cinto, mesinha, bolso e cortina visíveis; preços 01 = R$ 189,90, 02 = R$ 165,90, 01+02 = R$ 355,80 conferidos); a republicação no link público aguarda minha aprovação final — até lá, o link serve a versão anterior, que também funciona.*
- **O que aprendi:** a trabalhar com modelos 3D GLB reais (geometria, coordenadas das poltronas, raycasting), a conferir o preço com um exemplo calculado à mão antes de publicar, a respeitar licenças (o modelo é CC BY 4.0, creditado) e que realismo em 3D vem de peça simples + luz certa — o mesmo truque da minha simulação de barco no rio.
- **Tecnologias:** Three.js + modelo GLB na versão publicada; melhoria contínua em rotação diária com as outras soluções.
