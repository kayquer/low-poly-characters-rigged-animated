# Low Poly Characters: 55 personagens 3D com esqueleto e animações, modelos 3D low poly em glTF/GLB (CC0)

🇬🇧 [English](README.md) · 🇧🇷 **Português** · 🇪🇸 [Español](README.es.md)

![Mosaico com os 55 personagens low poly: mentora de jaqueta laranja, piloto de macacão vermelho, locutora de fone no pescoço, chefes de equipe, sitiante de chapéu de palha, copilotos, pilotos e pessoas do público, parados, acenando, apontando e comemorando](docs/low-poly-characters-mosaic.jpg)

▶️ **[Veja o vídeo no YouTube](https://www.youtube.com/watch?v=Bqv8QLAiDzU)** · ⬇️ **[Baixe o zip na página do pacote](https://kkyqr.itch.io/low-poly-characters-rigged-animated)** (grátis, doação opcional)

**Low Poly Characters: Rigged & Animated 3D People** é uma coleção gratuita de 55 personagens 3D low poly com esqueleto (rigged) e animações, com o visual retrô dos jogos de 32 bits, prontos para jogos em tempo real: 31 personagens com nome (história, copilotos e pilotos de rali) e 24 variações de multidão. Cada personagem é um arquivo glTF 2.0 binário (`.glb`) de 231 a 378 KB com **uma malha contínua com pele** de 1.058 a 1.806 triângulos, o **mesmo esqueleto humanoide de 19 ossos** em todos (pose A no repouso, até 4 ossos por vértice), uma textura de 256×512 px pintada por código, com rosto, roupa e cabelo em pixels, luz e sombra assadas e filtro "nearest", e **10 animações em loop** no esqueleto: parado, andar, correr, empurrar, comemorar, acenar, pular, sentar, torcer, apontar. Foram feitos para um jogo de rali; nomes, rostos e roupas são inventados, sem marca, logotipo ou pessoa real.

## Resumo

| | |
|---|---|
| Personagens | 55: personagens da história (10) · copilotos (5) · pilotos (16) · multidão (24) |
| Formato | glTF 2.0 binário (`.glb`), um personagem por arquivo, textura embutida (também em PNG em `textures/`) |
| Malha | uma malha contínua com pele (sem peças soltas nas juntas), 1.058 a 1.806 triângulos (média 1.438); cabelo, nariz, orelhas e acessórios presos à cabeça na mesma malha |
| Esqueleto | 19 ossos, o mesmo em todos, pose A no repouso, até 4 ossos por vértice |
| Animações | 10 clipes em loop no esqueleto, amostrados a 15 quadros por segundo |
| Textura | 256×512 px por personagem, filtro "nearest" (pixels nítidos), luz e oclusão assadas; a metade de baixo tem o rosto em alta e quadros de olhos e boca para expressões (piscar, falar, sorrir) |
| Expressões | elenco (31): 4 morph targets na malha (`boca` abre a mandíbula, `sorriso`, `sobrancelha` sobe, `franze`), nomes em `extras.targetNames`; a multidão não tem |
| Tamanho | 231 a 378 KB por arquivo |
| Escala e eixos | metros, Y para cima, olhando para +Z, origem no chão entre os pés, 1,57 a 1,94 m de altura (com cabelo e chapéu) |
| Catálogo | [`catalog.json`](catalog.json): nome, seção, descrição, arquivo, triângulos, tamanho e altura de cada personagem, em inglês e português, mais o esqueleto e os clipes |
| Autor | Kayque Rotondo |
| Licença | domínio público, [CC0 1.0](LICENSE) |

## Animações

![Folha de poses: um personagem em seis quadros de cada um dos 10 clipes](docs/animation-pose-sheet.jpg)

| Clipe | Duração | O que faz |
|---|---|---|
| `parado` | 3,20 s | parado respirando, troca o peso de perna e olha em volta |
| `andar` | 1,00 s | ciclo de passos no lugar (1,37 m por ciclo: 1,37 m/s) |
| `correr` | 0,67 s | corrida no lugar (2,2 m por ciclo: 3,3 m/s) |
| `empurrar` | 1,33 s | empurrando um carro com as duas mãos, dando passos curtos (0,75 m/s) |
| `comemorar` | 0,80 s | pulando com os braços para cima |
| `acenar` | 1,60 s | acenando com a mão direita |
| `pular` | 1,20 s | agacha, pula e cai no lugar |
| `sentar` | 3,20 s | sentado (assento a ~0,45 m), gesticulando e olhando em volta |
| `torcer` | 1,20 s | torcendo com os braços para cima, quicando |
| `apontar` | 2,40 s | apontando para a frente com a mão direita, a outra na cintura |

Todos os clipes animam a rotação de todos os ossos (e a posição do `Quadril`), então trocar de um para outro nunca deixa sobra de pose. Andar, correr e empurrar são feitos no lugar: mova o personagem pelo jogo na velocidade indicada.

## Personagens da história

A mentora, o piloto rival, a locutora da rádio, os chefes de equipe, o dono da equipe rival, o chefe dos mecânicos e o sitiante da porteira. 10 personagens.

| Prévia (frente e 3/4) | Personagem | Triângulos | Tamanho |
|---|---|---|---|
| <img src="previews/mentor_zelia.jpg" width="240" alt="Zélia Brandão, personagem low poly: Mentora, chefe da Oficina Brandão: jaqueta aberta laranja sobre camiseta azul-marinho, calça jeans, botas, cabelo curto grisalho, óculos na testa, pano no ombro."> | **Zélia Brandão**<br>[`mentor_zelia.glb`](models/mentor_zelia.glb)<br>Mentora, chefe da Oficina Brandão: jaqueta aberta laranja sobre camiseta azul-marinho, calça jeans, botas, cabelo curto grisalho, óculos na testa, pano no ombro.<br>[poses](previews/mentor_zelia_poses.jpg) | 1.750 | 367,7 KB |
| <img src="previews/rival_driver_breno.jpg" width="240" alt="Breno Cardim, personagem low poly: Piloto rival: macacão de piloto vermelho com faixas brancas, sapatos, topete castanho."> | **Breno Cardim**<br>[`rival_driver_breno.glb`](models/rival_driver_breno.glb)<br>Piloto rival: macacão de piloto vermelho com faixas brancas, sapatos, topete castanho.<br>[poses](previews/rival_driver_breno_poses.jpg) | 1.570 | 331,3 KB |
| <img src="previews/radio_host_lu.jpg" width="240" alt="Lu Arantes, personagem low poly: Locutora da rádio: camisa de botões azul-claro, calça jeans, tênis, cabelo cacheado escuro, faixa no cabelo, fone no pescoço."> | **Lu Arantes**<br>[`radio_host_lu.glb`](models/radio_host_lu.glb)<br>Locutora da rádio: camisa de botões azul-claro, calça jeans, tênis, cabelo cacheado escuro, faixa no cabelo, fone no pescoço.<br>[poses](previews/radio_host_lu_poses.jpg) | 1.726 | 343,9 KB |
| <img src="previews/driver_academy_head_rafa.jpg" width="240" alt="Rafa Okumura, personagem low poly: Chefe de um programa de jovens pilotos: camisa polo vermelha de gola bege, calça social azul-marinho, tênis, cabelo espetado escuro, óculos."> | **Rafa Okumura**<br>[`driver_academy_head_rafa.glb`](models/driver_academy_head_rafa.glb)<br>Chefe de um programa de jovens pilotos: camisa polo vermelha de gola bege, calça social azul-marinho, tênis, cabelo espetado escuro, óculos.<br>[poses](previews/driver_academy_head_rafa_poses.jpg) | 1.614 | 330,7 KB |
| <img src="previews/privateer_team_founder_tiao.jpg" width="240" alt="Tião Mourão, personagem low poly: Fundador de um coletivo de pilotos independentes: camisa de botões verde de mangas curtas, calça social marrom, botas, bigode, boné."> | **Tião Mourão**<br>[`privateer_team_founder_tiao.glb`](models/privateer_team_founder_tiao.glb)<br>Fundador de um coletivo de pilotos independentes: camisa de botões verde de mangas curtas, calça social marrom, botas, bigode, boné.<br>[poses](previews/privateer_team_founder_tiao_poses.jpg) | 1.558 | 326,3 KB |
| <img src="previews/team_director_marta.jpg" width="240" alt="Marta Quintela, personagem low poly: Diretora de equipe: paletó roxo sobre camisa branca, calça social roxa, sapatos, coque escuro."> | **Marta Quintela**<br>[`team_director_marta.glb`](models/team_director_marta.glb)<br>Diretora de equipe: paletó roxo sobre camisa branca, calça social roxa, sapatos, coque escuro.<br>[poses](previews/team_director_marta_poses.jpg) | 1.606 | 332,5 KB |
| <img src="previews/rival_team_owner_augusto.jpg" width="240" alt="Augusto Cardim, personagem low poly: Dono da equipe rival: paletó bege com gravata vinho, calça social marrom, sapatos, topete branco, bigode."> | **Augusto Cardim**<br>[`rival_team_owner_augusto.glb`](models/rival_team_owner_augusto.glb)<br>Dono da equipe rival: paletó bege com gravata vinho, calça social marrom, sapatos, topete branco, bigode.<br>[poses](previews/rival_team_owner_augusto_poses.jpg) | 1.570 | 332,9 KB |
| <img src="previews/head_mechanic_dito.jpg" width="240" alt="Dito, personagem low poly: Chefe dos mecânicos: macacão de equipe azul-marinho com faixas azuis, botas, luvas, cabelo curto grisalho, bigode."> | **Dito**<br>[`head_mechanic_dito.glb`](models/head_mechanic_dito.glb)<br>Chefe dos mecânicos: macacão de equipe azul-marinho com faixas azuis, botas, luvas, cabelo curto grisalho, bigode.<br>[poses](previews/head_mechanic_dito_poses.jpg) | 1.570 | 309,8 KB |
| <img src="previews/team_boss_rosa.jpg" width="240" alt="Rosa, personagem low poly: Chefe de equipe: camisa polo laranja de gola azul-marinho, calça jeans, tênis, rabo de cavalo escuro."> | **Rosa**<br>[`team_boss_rosa.glb`](models/team_boss_rosa.glb)<br>Chefe de equipe: camisa polo laranja de gola azul-marinho, calça jeans, tênis, rabo de cavalo escuro.<br>[poses](previews/team_boss_rosa_poses.jpg) | 1.630 | 333,8 KB |
| <img src="previews/farmer_bento.jpg" width="240" alt="Seu Bento, personagem low poly: Sitiante da porteira: camisa de botões bege, calça jeans, botas, chapéu de palha."> | **Seu Bento**<br>[`farmer_bento.glb`](models/farmer_bento.glb)<br>Sitiante da porteira: camisa de botões bege, calça jeans, botas, chapéu de palha.<br>[poses](previews/farmer_bento_poses.jpg) | 1.702 | 338,1 KB |

## Copilotos

Cinco copilotos de rali, de macacão de equipe e fone de cabeça. 5 personagens.

| Prévia (frente e 3/4) | Personagem | Triângulos | Tamanho |
|---|---|---|---|
| <img src="previews/co_driver_caetano.jpg" width="240" alt="Caetano Brito, personagem low poly: Copiloto: macacão de equipe laranja com faixas azul-marinho, botas, cabelo curto escuro, fone de cabeça."> | **Caetano Brito**<br>[`co_driver_caetano.glb`](models/co_driver_caetano.glb)<br>Copiloto: macacão de equipe laranja com faixas azul-marinho, botas, cabelo curto escuro, fone de cabeça.<br>[poses](previews/co_driver_caetano_poses.jpg) | 1.690 | 340,5 KB |
| <img src="previews/co_driver_ines.jpg" width="240" alt="Inês Valadares, personagem low poly: Copiloto: macacão de equipe azul-marinho com faixas brancas, botas, rabo de cavalo castanho, fone de cabeça."> | **Inês Valadares**<br>[`co_driver_ines.glb`](models/co_driver_ines.glb)<br>Copiloto: macacão de equipe azul-marinho com faixas brancas, botas, rabo de cavalo castanho, fone de cabeça.<br>[poses](previews/co_driver_ines_poses.jpg) | 1.750 | 360,4 KB |
| <img src="previews/co_driver_cody.jpg" width="240" alt="Cody Harlan, personagem low poly: Copiloto: macacão de equipe vermelho com faixas brancas, botas, cabelo curto loiro."> | **Cody Harlan**<br>[`co_driver_cody.glb`](models/co_driver_cody.glb)<br>Copiloto: macacão de equipe vermelho com faixas brancas, botas, cabelo curto loiro.<br>[poses](previews/co_driver_cody_poses.jpg) | 1.570 | 338,5 KB |
| <img src="previews/co_driver_fiona.jpg" width="240" alt="Fiona Ashworth, personagem low poly: Copiloto: macacão de equipe verde com faixas bege, botas, cabelo cacheado castanho, fone de cabeça."> | **Fiona Ashworth**<br>[`co_driver_fiona.glb`](models/co_driver_fiona.glb)<br>Copiloto: macacão de equipe verde com faixas bege, botas, cabelo cacheado castanho, fone de cabeça.<br>[poses](previews/co_driver_fiona_poses.jpg) | 1.726 | 363,4 KB |
| <img src="previews/co_driver_lucia.jpg" width="240" alt="Lucía Moraleda, personagem low poly: Copiloto: macacão de equipe amarelo com faixas pretas, botas, trança escura."> | **Lucía Moraleda**<br>[`co_driver_lucia.glb`](models/co_driver_lucia.glb)<br>Copiloto: macacão de equipe amarelo com faixas pretas, botas, trança escura.<br>[poses](previews/co_driver_lucia_poses.jpg) | 1.726 | 330,4 KB |

## Pilotos

Dezesseis avatares de piloto de rali (8 homens e 8 mulheres, de 22 a 58 anos), de macacão de piloto, com rostos, peles e penteados variados. O rosto é pintado inteiro (sombreado, lábios e barba na própria textura), a partir de retratos gerados por IA ajustados ao quadro do rosto, com olhos grandes de cartum e quadros de expressão (falando, rindo, surpreso, bravo). 16 personagens.

| Prévia (frente e 3/4) | Personagem | Triângulos | Tamanho |
|---|---|---|---|
| <img src="previews/rally_driver_man_01.jpg" width="240" alt="Piloto H01, personagem low poly: Avatar de piloto (homem, 22 anos): macacão de piloto laranja com faixas azul-marinho, sapatos, cabelo espetado escuro."> | **Piloto H01**<br>[`rally_driver_man_01.glb`](models/rally_driver_man_01.glb)<br>Avatar de piloto (homem, 22 anos): macacão de piloto laranja com faixas azul-marinho, sapatos, cabelo espetado escuro.<br>[poses](previews/rally_driver_man_01_poses.jpg) | 1.614 | 372,0 KB |
| <img src="previews/rally_driver_woman_01.jpg" width="240" alt="Piloto M01, personagem low poly: Avatar de piloto (mulher, 25 anos): macacão de piloto laranja com faixas azul-marinho, sapatos, cabelo cacheado escuro."> | **Piloto M01**<br>[`rally_driver_woman_01.glb`](models/rally_driver_woman_01.glb)<br>Avatar de piloto (mulher, 25 anos): macacão de piloto laranja com faixas azul-marinho, sapatos, cabelo cacheado escuro.<br>[poses](previews/rally_driver_woman_01_poses.jpg) | 1.686 | 366,9 KB |
| <img src="previews/rally_driver_man_02.jpg" width="240" alt="Piloto H02, personagem low poly: Avatar de piloto (homem, 30 anos): macacão de piloto azul com faixas brancas, sapatos, careca."> | **Piloto H02**<br>[`rally_driver_man_02.glb`](models/rally_driver_man_02.glb)<br>Avatar de piloto (homem, 30 anos): macacão de piloto azul com faixas brancas, sapatos, careca.<br>[poses](previews/rally_driver_man_02_poses.jpg) | 1.462 | 339,8 KB |
| <img src="previews/rally_driver_woman_02.jpg" width="240" alt="Piloto M02, personagem low poly: Avatar de piloto (mulher, 34 anos): macacão de piloto azul-marinho com faixas brancas, sapatos, cabelo chanel escuro."> | **Piloto M02**<br>[`rally_driver_woman_02.glb`](models/rally_driver_woman_02.glb)<br>Avatar de piloto (mulher, 34 anos): macacão de piloto azul-marinho com faixas brancas, sapatos, cabelo chanel escuro.<br>[poses](previews/rally_driver_woman_02_poses.jpg) | 1.570 | 354,8 KB |
| <img src="previews/rally_driver_man_03.jpg" width="240" alt="Piloto H03, personagem low poly: Avatar de piloto (homem, 45 anos): macacão de piloto verde com faixas amarelas, sapatos, topete loiro, barba."> | **Piloto H03**<br>[`rally_driver_man_03.glb`](models/rally_driver_man_03.glb)<br>Avatar de piloto (homem, 45 anos): macacão de piloto verde com faixas amarelas, sapatos, topete loiro, barba.<br>[poses](previews/rally_driver_man_03_poses.jpg) | 1.570 | 372,6 KB |
| <img src="previews/rally_driver_woman_03.jpg" width="240" alt="Piloto M03, personagem low poly: Avatar de piloto (mulher, 48 anos): macacão de piloto verde com faixas laranja, sapatos, cabelo comprido ruivo."> | **Piloto M03**<br>[`rally_driver_woman_03.glb`](models/rally_driver_woman_03.glb)<br>Avatar de piloto (mulher, 48 anos): macacão de piloto verde com faixas laranja, sapatos, cabelo comprido ruivo.<br>[poses](previews/rally_driver_woman_03_poses.jpg) | 1.570 | 371,9 KB |
| <img src="previews/rally_driver_man_04.jpg" width="240" alt="Piloto H04, personagem low poly: Avatar de piloto (homem, 27 anos): macacão de piloto branco com faixas laranja, sapatos, cabelo curto escuro."> | **Piloto H04**<br>[`rally_driver_man_04.glb`](models/rally_driver_man_04.glb)<br>Avatar de piloto (homem, 27 anos): macacão de piloto branco com faixas laranja, sapatos, cabelo curto escuro.<br>[poses](previews/rally_driver_man_04_poses.jpg) | 1.570 | 362,5 KB |
| <img src="previews/rally_driver_woman_04.jpg" width="240" alt="Piloto M04, personagem low poly: Avatar de piloto (mulher, 29 anos): macacão de piloto azul com faixas brancas, sapatos, trança escura."> | **Piloto M04**<br>[`rally_driver_woman_04.glb`](models/rally_driver_woman_04.glb)<br>Avatar de piloto (mulher, 29 anos): macacão de piloto azul com faixas brancas, sapatos, trança escura.<br>[poses](previews/rally_driver_woman_04_poses.jpg) | 1.806 | 371,8 KB |
| <img src="previews/rally_driver_man_05.jpg" width="240" alt="Piloto H05, personagem low poly: Avatar de piloto (homem, 38 anos): macacão de piloto amarelo com faixas azul-marinho, sapatos, cabelo cacheado escuro, barba."> | **Piloto H05**<br>[`rally_driver_man_05.glb`](models/rally_driver_man_05.glb)<br>Avatar de piloto (homem, 38 anos): macacão de piloto amarelo com faixas azul-marinho, sapatos, cabelo cacheado escuro, barba.<br>[poses](previews/rally_driver_man_05_poses.jpg) | 1.570 | 360,1 KB |
| <img src="previews/rally_driver_woman_05.jpg" width="240" alt="Piloto M05, personagem low poly: Avatar de piloto (mulher, 22 anos): macacão de piloto rosa com faixas pretas, sapatos, rabo de cavalo castanho."> | **Piloto M05**<br>[`rally_driver_woman_05.glb`](models/rally_driver_woman_05.glb)<br>Avatar de piloto (mulher, 22 anos): macacão de piloto rosa com faixas pretas, sapatos, rabo de cavalo castanho.<br>[poses](previews/rally_driver_woman_05_poses.jpg) | 1.710 | 375,5 KB |
| <img src="previews/rally_driver_man_06.jpg" width="240" alt="Piloto H06, personagem low poly: Avatar de piloto (homem, 56 anos): macacão de piloto preto com faixas vermelhas, sapatos, topete grisalho, barba."> | **Piloto H06**<br>[`rally_driver_man_06.glb`](models/rally_driver_man_06.glb)<br>Avatar de piloto (homem, 56 anos): macacão de piloto preto com faixas vermelhas, sapatos, topete grisalho, barba.<br>[poses](previews/rally_driver_man_06_poses.jpg) | 1.570 | 349,5 KB |
| <img src="previews/rally_driver_woman_06.jpg" width="240" alt="Piloto M06, personagem low poly: Avatar de piloto (mulher, 41 anos): macacão de piloto amarelo com faixas azul-marinho, sapatos, cabelo comprido escuro."> | **Piloto M06**<br>[`rally_driver_woman_06.glb`](models/rally_driver_woman_06.glb)<br>Avatar de piloto (mulher, 41 anos): macacão de piloto amarelo com faixas azul-marinho, sapatos, cabelo comprido escuro.<br>[poses](previews/rally_driver_woman_06_poses.jpg) | 1.570 | 342,3 KB |
| <img src="previews/rally_driver_man_07.jpg" width="240" alt="Piloto H07, personagem low poly: Avatar de piloto (homem, 33 anos): macacão de piloto vermelho com faixas brancas, sapatos, cabelo curto escuro, barba."> | **Piloto H07**<br>[`rally_driver_man_07.glb`](models/rally_driver_man_07.glb)<br>Avatar de piloto (homem, 33 anos): macacão de piloto vermelho com faixas brancas, sapatos, cabelo curto escuro, barba.<br>[poses](previews/rally_driver_man_07_poses.jpg) | 1.570 | 360,1 KB |
| <img src="previews/rally_driver_woman_07.jpg" width="240" alt="Piloto M07, personagem low poly: Avatar de piloto (mulher, 58 anos): macacão de piloto azul-claro com faixas brancas, sapatos, coque branco, óculos."> | **Piloto M07**<br>[`rally_driver_woman_07.glb`](models/rally_driver_woman_07.glb)<br>Avatar de piloto (mulher, 58 anos): macacão de piloto azul-claro com faixas brancas, sapatos, coque branco, óculos.<br>[poses](previews/rally_driver_woman_07_poses.jpg) | 1.686 | 378,4 KB |
| <img src="previews/rally_driver_man_08.jpg" width="240" alt="Piloto H08, personagem low poly: Avatar de piloto (homem, 24 anos): macacão de piloto roxo com faixas brancas, sapatos, rabo de cavalo escuro."> | **Piloto H08**<br>[`rally_driver_man_08.glb`](models/rally_driver_man_08.glb)<br>Avatar de piloto (homem, 24 anos): macacão de piloto roxo com faixas brancas, sapatos, rabo de cavalo escuro.<br>[poses](previews/rally_driver_man_08_poses.jpg) | 1.630 | 361,7 KB |
| <img src="previews/rally_driver_woman_08.jpg" width="240" alt="Piloto M08, personagem low poly: Avatar de piloto (mulher, 31 anos): macacão de piloto vermelho com faixas brancas, sapatos, cabelo chanel ruivo."> | **Piloto M08**<br>[`rally_driver_woman_08.glb`](models/rally_driver_woman_08.glb)<br>Avatar de piloto (mulher, 31 anos): macacão de piloto vermelho com faixas brancas, sapatos, cabelo chanel ruivo.<br>[poses](previews/rally_driver_woman_08_poses.jpg) | 1.570 | 361,1 KB |

## Multidão

Variações para público, fiscais, mecânicos e figurantes: combinações de rosto, roupa, calça, calçado, penteado e acessórios. 24 personagens.

| Prévia (frente e 3/4) | Personagem | Triângulos | Tamanho |
|---|---|---|---|
| <img src="previews/crowd_spectator_man_blue_tshirt.jpg" width="240" alt="Torcedor de camiseta azul, personagem low poly: Homem do público: camiseta azul, calça jeans, tênis, cabelo curto escuro."> | **Torcedor de camiseta azul**<br>[`crowd_spectator_man_blue_tshirt.glb`](models/crowd_spectator_man_blue_tshirt.glb)<br>Homem do público: camiseta azul, calça jeans, tênis, cabelo curto escuro.<br>[poses](previews/crowd_spectator_man_blue_tshirt_poses.jpg) | 1.166 | 261,0 KB |
| <img src="previews/crowd_spectator_woman_green_polo.jpg" width="240" alt="Torcedora de camisa polo verde, personagem low poly: Mulher do público: camisa polo verde de gola branca, calça jeans, tênis, rabo de cavalo escuro."> | **Torcedora de camisa polo verde**<br>[`crowd_spectator_woman_green_polo.glb`](models/crowd_spectator_woman_green_polo.glb)<br>Mulher do público: camisa polo verde de gola branca, calça jeans, tênis, rabo de cavalo escuro.<br>[poses](previews/crowd_spectator_woman_green_polo_poses.jpg) | 1.226 | 250,0 KB |
| <img src="previews/crowd_spectator_old_man_straw_hat.jpg" width="240" alt="Torcedor mais velho de chapéu de palha, personagem low poly: Homem mais velho do público: camisa de botões azul-claro, calça social marrom, botas, chapéu de palha."> | **Torcedor mais velho de chapéu de palha**<br>[`crowd_spectator_old_man_straw_hat.glb`](models/crowd_spectator_old_man_straw_hat.glb)<br>Homem mais velho do público: camisa de botões azul-claro, calça social marrom, botas, chapéu de palha.<br>[poses](previews/crowd_spectator_old_man_straw_hat_poses.jpg) | 1.190 | 261,7 KB |
| <img src="previews/crowd_spectator_old_woman_navy_blazer.jpg" width="240" alt="Torcedora mais velha de paletó azul-marinho, personagem low poly: Mulher mais velha do público: paletó azul-marinho sobre camisa branca, calça social azul-marinho, sapatos, coque grisalho, óculos."> | **Torcedora mais velha de paletó azul-marinho**<br>[`crowd_spectator_old_woman_navy_blazer.glb`](models/crowd_spectator_old_woman_navy_blazer.glb)<br>Mulher mais velha do público: paletó azul-marinho sobre camisa branca, calça social azul-marinho, sapatos, coque grisalho, óculos.<br>[poses](previews/crowd_spectator_old_woman_navy_blazer_poses.jpg) | 1.202 | 264,6 KB |
| <img src="previews/crowd_spectator_man_gray_jacket.jpg" width="240" alt="Torcedor de jaqueta cinza, personagem low poly: Homem do público: jaqueta aberta cinza sobre camiseta vermelha, calça jeans, botas, topete castanho, barba."> | **Torcedor de jaqueta cinza**<br>[`crowd_spectator_man_gray_jacket.glb`](models/crowd_spectator_man_gray_jacket.glb)<br>Homem do público: jaqueta aberta cinza sobre camiseta vermelha, calça jeans, botas, topete castanho, barba.<br>[poses](previews/crowd_spectator_man_gray_jacket_poses.jpg) | 1.166 | 254,2 KB |
| <img src="previews/crowd_marshal_man_orange_vest.jpg" width="240" alt="Fiscal de colete refletivo laranja, personagem low poly: Homem do público: colete refletivo laranja sobre camisa azul, calça social azul-marinho, botas, careca, fone de cabeça."> | **Fiscal de colete refletivo laranja**<br>[`crowd_marshal_man_orange_vest.glb`](models/crowd_marshal_man_orange_vest.glb)<br>Homem do público: colete refletivo laranja sobre camisa azul, calça social azul-marinho, botas, careca, fone de cabeça.<br>[poses](previews/crowd_marshal_man_orange_vest_poses.jpg) | 1.178 | 254,5 KB |
| <img src="previews/crowd_spectator_man_red_tshirt_shorts.jpg" width="240" alt="Torcedor de camiseta vermelha e bermuda, personagem low poly: Homem do público: camiseta vermelha, bermuda azul-marinho, tênis, cabelo espetado castanho, fone no pescoço."> | **Torcedor de camiseta vermelha e bermuda**<br>[`crowd_spectator_man_red_tshirt_shorts.glb`](models/crowd_spectator_man_red_tshirt_shorts.glb)<br>Homem do público: camiseta vermelha, bermuda azul-marinho, tênis, cabelo espetado castanho, fone no pescoço.<br>[poses](previews/crowd_spectator_man_red_tshirt_shorts_poses.jpg) | 1.306 | 283,0 KB |
| <img src="previews/crowd_mechanic_man_navy_overalls.jpg" width="240" alt="Mecânico de macacão azul-marinho, personagem low poly: Homem do público: macacão de equipe azul-marinho com faixas laranja, botas, luvas, cabelo curto castanho, bigode."> | **Mecânico de macacão azul-marinho**<br>[`crowd_mechanic_man_navy_overalls.glb`](models/crowd_mechanic_man_navy_overalls.glb)<br>Homem do público: macacão de equipe azul-marinho com faixas laranja, botas, luvas, cabelo curto castanho, bigode.<br>[poses](previews/crowd_mechanic_man_navy_overalls_poses.jpg) | 1.166 | 238,9 KB |
| <img src="previews/crowd_spectator_woman_purple_jacket.jpg" width="240" alt="Torcedora de jaqueta roxa, personagem low poly: Mulher do público: jaqueta aberta roxa sobre camiseta branca, calça jeans, botas, cabelo cacheado escuro, faixa no cabelo."> | **Torcedora de jaqueta roxa**<br>[`crowd_spectator_woman_purple_jacket.glb`](models/crowd_spectator_woman_purple_jacket.glb)<br>Mulher do público: jaqueta aberta roxa sobre camiseta branca, calça jeans, botas, cabelo cacheado escuro, faixa no cabelo.<br>[poses](previews/crowd_spectator_woman_purple_jacket_poses.jpg) | 1.226 | 258,0 KB |
| <img src="previews/crowd_spectator_man_white_polo.jpg" width="240" alt="Torcedor de camisa polo branca, personagem low poly: Homem do público: camisa polo branca de gola azul-marinho, calça social cinza, sapatos, cabelo curto escuro, óculos."> | **Torcedor de camisa polo branca**<br>[`crowd_spectator_man_white_polo.glb`](models/crowd_spectator_man_white_polo.glb)<br>Homem do público: camisa polo branca de gola azul-marinho, calça social cinza, sapatos, cabelo curto escuro, óculos.<br>[poses](previews/crowd_spectator_man_white_polo_poses.jpg) | 1.166 | 249,1 KB |
| <img src="previews/crowd_spectator_old_man_green_tshirt_cap.jpg" width="240" alt="Torcedor mais velho de camiseta verde e boné, personagem low poly: Homem mais velho do público: camiseta verde, bermuda marrom, sapatos, bigode, boné."> | **Torcedor mais velho de camiseta verde e boné**<br>[`crowd_spectator_old_man_green_tshirt_cap.glb`](models/crowd_spectator_old_man_green_tshirt_cap.glb)<br>Homem mais velho do público: camiseta verde, bermuda marrom, sapatos, bigode, boné.<br>[poses](previews/crowd_spectator_old_man_green_tshirt_cap_poses.jpg) | 1.154 | 263,7 KB |
| <img src="previews/crowd_spectator_old_woman_headscarf.jpg" width="240" alt="Torcedora mais velha de lenço na cabeça, personagem low poly: Mulher mais velha do público: camisa de botões laranja, calça jeans, tênis, lenço na cabeça."> | **Torcedora mais velha de lenço na cabeça**<br>[`crowd_spectator_old_woman_headscarf.glb`](models/crowd_spectator_old_woman_headscarf.glb)<br>Mulher mais velha do público: camisa de botões laranja, calça jeans, tênis, lenço na cabeça.<br>[poses](previews/crowd_spectator_old_woman_headscarf_poses.jpg) | 1.166 | 248,9 KB |
| <img src="previews/crowd_driver_man_blue_racing_suit.jpg" width="240" alt="Piloto no público de macacão azul, personagem low poly: Homem do público: macacão de piloto azul com faixas brancas, sapatos, cabelo curto escuro."> | **Piloto no público de macacão azul**<br>[`crowd_driver_man_blue_racing_suit.glb`](models/crowd_driver_man_blue_racing_suit.glb)<br>Homem do público: macacão de piloto azul com faixas brancas, sapatos, cabelo curto escuro.<br>[poses](previews/crowd_driver_man_blue_racing_suit_poses.jpg) | 1.166 | 258,7 KB |
| <img src="previews/crowd_driver_woman_green_racing_suit.jpg" width="240" alt="Pilota no público de macacão verde, personagem low poly: Mulher do público: macacão de piloto verde com faixas amarelas, sapatos, trança castanha."> | **Pilota no público de macacão verde**<br>[`crowd_driver_woman_green_racing_suit.glb`](models/crowd_driver_woman_green_racing_suit.glb)<br>Mulher do público: macacão de piloto verde com faixas amarelas, sapatos, trança castanha.<br>[poses](previews/crowd_driver_woman_green_racing_suit_poses.jpg) | 1.322 | 271,3 KB |
| <img src="previews/crowd_spectator_man_red_shirt_cap.jpg" width="240" alt="Torcedor de camisa vermelha e boné, personagem low poly: Homem do público: camisa de botões vermelha, calça jeans, botas, barba, boné."> | **Torcedor de camisa vermelha e boné**<br>[`crowd_spectator_man_red_shirt_cap.glb`](models/crowd_spectator_man_red_shirt_cap.glb)<br>Homem do público: camisa de botões vermelha, calça jeans, botas, barba, boné.<br>[poses](previews/crowd_spectator_man_red_shirt_cap_poses.jpg) | 1.154 | 253,3 KB |
| <img src="previews/crowd_spectator_man_green_jacket_bald.jpg" width="240" alt="Torcedor careca de jaqueta verde, personagem low poly: Homem do público: jaqueta aberta verde sobre camiseta bege, calça social cinza, sapatos, careca, óculos na testa."> | **Torcedor careca de jaqueta verde**<br>[`crowd_spectator_man_green_jacket_bald.glb`](models/crowd_spectator_man_green_jacket_bald.glb)<br>Homem do público: jaqueta aberta verde sobre camiseta bege, calça social cinza, sapatos, careca, óculos na testa.<br>[poses](previews/crowd_spectator_man_green_jacket_bald_poses.jpg) | 1.190 | 263,9 KB |
| <img src="previews/crowd_spectator_man_navy_suit_tie.jpg" width="240" alt="Torcedor de terno azul-marinho e gravata, personagem low poly: Homem do público: paletó azul-marinho com gravata vermelha, calça social azul-marinho, sapatos, topete castanho."> | **Torcedor de terno azul-marinho e gravata**<br>[`crowd_spectator_man_navy_suit_tie.glb`](models/crowd_spectator_man_navy_suit_tie.glb)<br>Homem do público: paletó azul-marinho com gravata vermelha, calça social azul-marinho, sapatos, topete castanho.<br>[poses](previews/crowd_spectator_man_navy_suit_tie_poses.jpg) | 1.166 | 239,6 KB |
| <img src="previews/crowd_marshal_man_red_vest.jpg" width="240" alt="Fiscal de colete refletivo vermelho, personagem low poly: Homem do público: colete refletivo vermelho sobre camisa branca, calça social azul-marinho, botas, cabelo curto escuro, fone de cabeça."> | **Fiscal de colete refletivo vermelho**<br>[`crowd_marshal_man_red_vest.glb`](models/crowd_marshal_man_red_vest.glb)<br>Homem do público: colete refletivo vermelho sobre camisa branca, calça social azul-marinho, botas, cabelo curto escuro, fone de cabeça.<br>[poses](previews/crowd_marshal_man_red_vest_poses.jpg) | 1.286 | 260,3 KB |
| <img src="previews/crowd_spectator_woman_pink_tshirt.jpg" width="240" alt="Torcedora de camiseta rosa, personagem low poly: Mulher do público: camiseta rosa, bermuda azul, tênis, coque castanho."> | **Torcedora de camiseta rosa**<br>[`crowd_spectator_woman_pink_tshirt.glb`](models/crowd_spectator_woman_pink_tshirt.glb)<br>Mulher do público: camiseta rosa, bermuda azul, tênis, coque castanho.<br>[poses](previews/crowd_spectator_woman_pink_tshirt_poses.jpg) | 1.202 | 272,2 KB |
| <img src="previews/crowd_spectator_man_green_jacket_jeans.jpg" width="240" alt="Torcedor de jaqueta verde e calça jeans, personagem low poly: Homem do público: jaqueta aberta verde sobre camiseta bege, calça jeans, tênis, topete escuro."> | **Torcedor de jaqueta verde e calça jeans**<br>[`crowd_spectator_man_green_jacket_jeans.glb`](models/crowd_spectator_man_green_jacket_jeans.glb)<br>Homem do público: jaqueta aberta verde sobre camiseta bege, calça jeans, tênis, topete escuro.<br>[poses](previews/crowd_spectator_man_green_jacket_jeans_poses.jpg) | 1.166 | 243,6 KB |
| <img src="previews/crowd_spectator_old_man_blue_polo.jpg" width="240" alt="Torcedor mais velho de camisa polo azul, personagem low poly: Homem mais velho do público: camisa polo azul, calça social marrom, sapatos, careca, óculos."> | **Torcedor mais velho de camisa polo azul**<br>[`crowd_spectator_old_man_blue_polo.glb`](models/crowd_spectator_old_man_blue_polo.glb)<br>Homem mais velho do público: camisa polo azul, calça social marrom, sapatos, careca, óculos.<br>[poses](previews/crowd_spectator_old_man_blue_polo_poses.jpg) | 1.058 | 256,1 KB |
| <img src="previews/crowd_mechanic_woman_orange_overalls.jpg" width="240" alt="Mecânica de macacão laranja, personagem low poly: Mulher do público: macacão de equipe laranja com faixas azul-marinho, botas, luvas, rabo de cavalo escuro."> | **Mecânica de macacão laranja**<br>[`crowd_mechanic_woman_orange_overalls.glb`](models/crowd_mechanic_woman_orange_overalls.glb)<br>Mulher do público: macacão de equipe laranja com faixas azul-marinho, botas, luvas, rabo de cavalo escuro.<br>[poses](previews/crowd_mechanic_woman_orange_overalls_poses.jpg) | 1.226 | 263,1 KB |
| <img src="previews/crowd_worker_man_light_blue_shirt.jpg" width="240" alt="Ajudante de camisa azul-clara com pano no ombro, personagem low poly: Homem do público: camisa de botões azul-claro, bermuda marrom, botas, cabelo curto castanho, pano no ombro."> | **Ajudante de camisa azul-clara com pano no ombro**<br>[`crowd_worker_man_light_blue_shirt.glb`](models/crowd_worker_man_light_blue_shirt.glb)<br>Homem do público: camisa de botões azul-claro, bermuda marrom, botas, cabelo curto castanho, pano no ombro.<br>[poses](previews/crowd_worker_man_light_blue_shirt_poses.jpg) | 1.214 | 267,8 KB |
| <img src="previews/crowd_spectator_man_white_tshirt_beard.jpg" width="240" alt="Torcedor barbudo de camiseta branca, personagem low poly: Homem do público: camiseta branca, calça jeans, tênis, cabelo cacheado escuro, barba."> | **Torcedor barbudo de camiseta branca**<br>[`crowd_spectator_man_white_tshirt_beard.glb`](models/crowd_spectator_man_white_tshirt_beard.glb)<br>Homem do público: camiseta branca, calça jeans, tênis, cabelo cacheado escuro, barba.<br>[poses](previews/crowd_spectator_man_white_tshirt_beard_poses.jpg) | 1.166 | 230,7 KB |

## Esqueleto

Os mesmos nomes e a mesma hierarquia em todos os arquivos, para trocar animações entre personagens (e reaproveitar animações de outros esqueletos humanoides mapeando osso a osso):

```
Quadril (raiz)
├── Coluna → Peito
│            ├── Pescoco → Cabeca
│            ├── Ombro_E → Braco_E → Antebraco_E → Mao_E
│            └── Ombro_D → Braco_D → Antebraco_D → Mao_D
├── Coxa_E → Canela_E → Pe_E
└── Coxa_D → Canela_D → Pe_D
```

`_E` = esquerda do personagem (+X), `_D` = direita. Em inglês: Quadril = hips, Coluna = spine, Peito = chest, Pescoco = neck, Cabeca = head, Ombro = clavicle, Braco = upper arm, Antebraco = forearm, Mao = hand, Coxa = thigh, Canela = shin, Pe = foot.

## Pastas

- `models/<id>.glb`: o personagem pronto, com malha, pele, esqueleto, textura e os clipes.
- `textures/<id>.png`: a textura de 256×512 px (a mesma que vai dentro do `.glb`).
- `previews/<id>.jpg`: frente e três-quartos; `previews/<id>_poses.jpg`: um quadro de cada clipe.
- `catalog.json`: todos os personagens com nome, tipo, descrição, triângulos, tamanho, altura e caminhos dos arquivos, mais o esqueleto e os clipes.
- `docs/`: mosaico e folha de poses.

## Como usar os modelos

- Metros, eixo Y para cima, o personagem olha para +Z, a origem fica no chão entre os pés.
- Use filtro "nearest" na textura (já vem assim no arquivo) e um material difuso simples: a luz e a sombra principais já estão pintadas.
- As animações estão no esqueleto: toque qualquer clipe pelo nome, em loop. Para multidão, toque o mesmo clipe com tempos de início diferentes.

Exemplo em JavaScript, com o carregador de glTF e o misturador de animações da sua biblioteca web 3D:

```js
const glb = await gltfLoader.loadAsync("models/mentor_zelia.glb");
scene.add(glb.scene);
const mixer = new AnimationMixer(glb.scene);
const walk = glb.animations.find((c) => c.name === "andar"); // andar
mixer.clipAction(walk).play();
// a cada quadro: mixer.update(dt)
```

## Perguntas frequentes

### Em que formato estão os personagens?

Em glTF 2.0 binário (`.glb`), um arquivo por personagem, com malha, pele, esqueleto, material, textura e animações embutidos. A textura também está solta em PNG na pasta `textures/`.

### Posso importar em qualquer motor de jogo ou programa 3D?

Sim, em qualquer motor, biblioteca web ou editor 3D que leia glTF 2.0 com pele (skinning). Não há extensões proprietárias.

### Posso trocar animações entre personagens?

Sim. Todos têm o mesmo esqueleto (mesmos nomes, hierarquia e pose de repouso), então qualquer clipe de um personagem toca em qualquer outro.

### Posso usar num jogo comercial?

Sim. Os personagens estão em domínio público (CC0 1.0): use, modifique e redistribua sem pedir licença nem dar crédito. O crédito é bem-vindo (veja [`CITATION.cff`](CITATION.cff)).

### Os personagens imitam pessoas, marcas ou jogos reais?

Não. Nomes, rostos, roupas e cores são inventados; os macacões e roupas não têm logotipo, marca ou texto de empresa real.

### Por que os nomes dos arquivos mudaram?

Desde dezembro de 2026 o pacote tem nome novo e os arquivos têm nomes em inglês com o papel antes (`mentor_zelia.glb`, `co_driver_ines.glb`, `crowd_marshal_man_orange_vest.glb`). Os modelos são os mesmos; o `catalog.json` traz o nome antigo de cada arquivo em `former_id`.

### Como foram feitos?

Por script: o corpo é uma malha de anéis costurados (tronco e cabeça de 12 lados, braços de 6, pernas de 7), com UV pensada para o rosto e pesos de pele por anel; a textura é pintada por código região por região (rosto, roupa, calça, calçado e cabelo) e as animações são calculadas quadro a quadro no esqueleto. Cada arquivo foi aberto de novo e teve todos os clipes tocados para conferir que nenhuma junta rasga.

## Licença

Domínio público ([CC0 1.0](LICENSE)): use, modifique e redistribua, inclusive em projetos comerciais, sem pedir licença nem dar crédito. O crédito a Kayque Rotondo é bem-vindo; os metadados de citação estão em [`CITATION.cff`](CITATION.cff).
