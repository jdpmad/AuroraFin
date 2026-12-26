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
| Todo o lado | faixa em baixo | Mostra o que cada botão faz nessa página |
| Início | Y | Pesquisar filmes, séries e anime |
| Início | X | Juntar à biblioteca, ou tirar de Continuar a ver |
| Pesquisa | L / R | Trocar entre Tudo, Filmes, Séries e Anime |
| Continuar a ver, detalhes, episódios | + | Escolher a fonte à mão |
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

- **As minhas filas:** as do teu início, por ordem e com a origem de cada uma. A agarra e move, Y põe no topo, X retira.
- **Adicionar filas:** todas as disponíveis, agrupadas por origem.
- **Aspeto:** tamanho dos posters, destaque no topo e faixa em baixo.
- **Leitor:** ver com um só toque, episódio seguinte automático, idioma do áudio e das legendas, salto de ZL/ZR e fontes 4K/AV1.

## Contas

**Stremio.** Em Contas, carrega em Ligar, lê o código com o telemóvel e aprova. A palavra-passe só se escreve no site do Stremio. Ficam partilhados com o PC: Continuar a ver (com o minuto), episódios vistos e biblioteca. Desmarcar um episódio noutro aparelho não o desmarca na Switch.

**MyAnimeList.**
1. Em https://myanimelist.net/apiconfig, cria uma app com o App Redirect URL `http://localhost/`.
2. Em Contas, carrega em Ligar e lê o código com o telemóvel, na mesma rede Wi-Fi.
3. Na página que abre, cola o Client ID e o secret.
4. Carrega em Autorizar e aceita. O telemóvel diz que a página não abre: é normal. Copia o endereço dela.
5. Volta à página anterior, cola o endereço e carrega em Concluir.

Os animes ganham um botão Plan to Watch, e o teu progresso avança na lista aos 75% de cada episódio.

Sem rede, as alterações ficam guardadas e são enviadas depois. As sessões ficam em ficheiros no cartão SD, sem cifra: quem tiver o cartão tem acesso a elas. Desligar a conta em Contas apaga-as da consola; o Client ID e o secret do MyAnimeList ficam, para poderes voltar a ligar.

## AniSync

Aos 75% de um episódio de anime, a app avisa o AniSync, que atualiza a tua conta. Isto só acontece com animes que têm ID do Kitsu ou do MyAnimeList, não com séries da pesquisa normal. Marcar um episódio como visto também avisa.

## Se nada carregar

A app confirma os certificados dos sites, e para isso a data e a hora da consola têm de estar certas. Se mesmo assim nada carregar, podes desligar Verificar certificados em Contas. As contas verificam sempre. O vídeo em si é aberto pelo leitor, que não faz essa verificação.

## Licença

Apache 2.0. Vê `LICENSE` e `NOTICE`.
