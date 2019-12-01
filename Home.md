# Trabalho Final (5):

Janela de visualização: 500x500 pixels.
Arena: x e y lidos do svg, z = 8 * diâmetro do jogador.
Jogador: esfera verde (usado apenas para colisão).
Inimigos: esferas vermelhas (usadas apenas para colisão).
Bases inimigas: esferas laranjas, com metade dentro do chão da arena.

Canhão: limitado a 30 graus para todos os lados.
Movimento dos inimigos similar ao TC4, incluindo subida e descida.

Modelos de iluminação:
- Pontual: ilumina a arena toda no modo normal.
- Direcional: ilumina a arena a partir do farol do jogador
no modo noturno.

Keyboard inputs:
'w' -> jogador sobe.
's' -> jogador desce.
'n' -> troca para modo noturno.
'1' -> troca para câmera 1.
'2' -> troca para câmera 2.
'3' -> troca para câmera 3.

Mouse inputs:
Up -> canhão move para cima.
Down -> canhão move para baixo.
Left -> canhão move no sentido anti-horário.
Right -> canhão move no sentido horário.

Mouse click inputs:
Left -> atira um projétil.
Right -> lança uma bomba.

Câmeras:
1 -> câmera default, perspectiva, posicionada no cockpit olhando para
a frente.
2 -> câmera perspectiva, posicionada em cima do canhão como se fosse
uma mira (parte do canhão deve ser visível.
3 -> câmera perspectiva em terceira pessoa, posicionada atrás do
jogador, em uma altura superior a ele, olhando para o centro dele.
Pode ser rotacionada em torno do jogador (-180 a 180 em torno do
jogador, -60 a 60 de cima para baixo).
4 -> câmera ortogonal que representa o minimapa, representando o
jogador (verde), inimigos (vermelhos), bases (amarelas). O chão do
mapa deve ser transparente (arena deve ser uma circunferência).
O mapa é posicionado no canto inferior direito, com largura de 1/4 da
largura da janela.

EXTRAS:
Câmera 5 -> câmera perspectiva, posicionada no centro da bomba e
olhando para baixo. A janela do jogo deve ser 500x700, para que essa
outra janela seja posicionada no canto. Enquanto a bomba não for
lançada, a janela deve mostrar preta.

Modelo de avião complexo, importado da internet.

OBS: deve ser incluído um README.txt explicando as funcionalidades.