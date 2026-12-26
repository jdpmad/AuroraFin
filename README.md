# AuroraFin

Cliente não oficial de addons do Stremio para a Nintendo Switch com homebrew, pensado para anime. É uma versão modificada do [StreamFinEX](https://github.com/Kirbosh/StreamFinEX), que vem do [StreamFin](https://github.com/scamNscoot/StreamFin) e do [Switchfin](https://github.com/dragonflylee/switchfin).

A app não traz conteúdos: mostra e reproduz o que os teus addons devolvem.

## Instalar

1. Copia `AuroraFin.nro` para a pasta `/switch/` do cartão SD.
2. Na mesma pasta, cria `aurorafin-addon.txt` com os links dos teus addons, um por linha:

   ```
   # AuroraFin
   https://LINK-DO-ANISYNC/manifest.json
   https://LINK-DO-ADDON-COM-TORBOX/manifest.json
   ```

   Se já tens `streamfin-addon.txt`, a app usa esse ficheiro.
3. Abre a app pelo Homebrew Menu com **R** premido num jogo, não pelo Álbum.

O ecrã **Addons** mostra o que cada link carregou, ou o erro que deu.

## Controlos

| Onde | Botão | O que faz |
|---|---|---|
| Início | Y | Pesquisar filmes, séries e anime |
| Início | X | Juntar à biblioteca, ou tirar de Continuar a ver |
| Episódios | L / R | Mudar de temporada |
| Episódios | X | Marcar como visto ou não visto |
| Fontes | X | Mostrar as fontes 4K/AV1 escondidas |
| Leitor | A | Pausar |
| Leitor | ← / → | Recuar ou avançar 10 s |
| Leitor | ZL / ZR | Recuar ou avançar 85 s, a duração de uma abertura |
| Leitor | X | Legenda seguinte |
| Leitor | Y, ↑ ou ↓ | Mostrar os controlos |
| Leitor | + | Áudio, legendas e imagem |

## Personalizar

- **Filas:** A liga ou desliga, X agarra e move, Y põe no topo.
- **Opções:** tamanho dos posters, destaque no topo, episódio seguinte automático, salto de ZL/ZR e fontes 4K/AV1.

## AniSync

Aos 75% de um episódio de anime, a app avisa o AniSync, que atualiza a tua conta. Isto só acontece com animes abertos a partir de filas de anime (IDs do Kitsu ou MyAnimeList). Marcar um episódio como visto também avisa; desmarcar só altera a Switch.

## Licença

Apache 2.0. Vê `LICENSE` e `NOTICE`.
