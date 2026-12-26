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
| Qualquer poster | + | Menu rápido: ver, abrir, biblioteca, Plan to Watch, completo, mais como este |
| Início | R, ou o cartão Ver mais | Ver o resto dessa fila no Descobrir |
| Continuar a ver | − | Abrir a página, sem começar a ver |
| Descobrir | L / R | Trocar entre Filmes, Séries, Anime e As minhas listas |
| Descobrir | Y | Ir para os filtros |
| Calendário | L / R | Mudar de semana |
| Pesquisa | L / R | Trocar entre Tudo, Filmes, Séries e Anime |
| Continuar a ver, detalhes, episódios | + | Escolher a fonte à mão |
| Episódios | L / R | Mudar de temporada |
| Episódios | X | Marcar como visto ou não visto |
| Episódios | Y | Descarregar para o cartão SD, ou apagar |
| Fontes | X | Mostrar as fontes escondidas |
| Fontes | Y | Usar sempre nesta série, preferir o grupo ou nunca o usar |
| Fontes | − | Descarregar essa fonte |
| Leitor | A | Pausar. Com o botão Saltar ou Próximo episódio no ecrã, faz isso |
| Leitor | ← / → | Recuar ou avançar 10 s |
| Leitor | ZL / ZR | Recuar ou avançar 85 s, a duração de uma abertura |
| Leitor | X | Legendas: idioma, versão, atraso, tamanho e altura |
| Leitor | Y | Episódios, fontes e opções, sem sair do vídeo. Nas fontes, X marca a favorita |
| Leitor | ↑ ou ↓ | Mostrar os controlos |
| Leitor | + | Áudio, legendas e imagem |

## Personalizar

- **As minhas filas:** as do teu início, por ordem e com a origem de cada uma. A agarra e move, Y põe no topo, X retira.
- **Adicionar filas:** todas as disponíveis, agrupadas por origem.
- **Aspeto:** tamanho dos posters, destaque no topo, faixa em baixo, animações e esconder spoilers (desfoca as imagens dos episódios por ver).
- **Leitor:** ver com um só toque, episódio seguinte automático, idioma do áudio e das legendas, salto de ZL/ZR, saltar abertura e o que o A faz em Continuar a ver.
- **Legendas:** idioma, OpenSubtitles, tamanho, cor, posição e fundo.
- **Fontes:** qualidade e tamanho preferidos, troca automática quando uma falha, grupos preferidos ou excluídos.
- **Atualizações:** instala a versão nova que estiver em Releases, sem tirar o cartão.
- **Cópia:** guarda as definições, o progresso e a biblioteca no cartão ou no telemóvel, e repõe-nos. As sessões e os links dos addons ficam de fora.

## Descobrir

Em anime podes juntar até três géneros, um ano e uma ordem. A lista Enemies to lovers, em As minhas listas, foi escolhida à mão, porque nenhum site tem esse género. Os outros resultados vêm do MyAnimeList, através do Jikan; se o Jikan não responder, vêm do addon Anime Kitsu, que só filtra por um género. O botão Surpreende-me sorteia um anime do teu Plan to Watch. Filmes e séries vêm do Cinemeta. Ao escolher um ano, o género é filtrado na consola e a ordem é a do Cinemeta.

## Descarregados e estatísticas

Estão os dois na Biblioteca. Os descarregamentos fazem-se um de cada vez, com a app aberta, e param enquanto vês um vídeo da rede. Em cartões FAT32, um ficheiro não pode passar dos 4 GB. As estatísticas ficam só na consola.

## Contas

**Stremio.** Em Contas, carrega em Ligar, lê o código com o telemóvel e aprova. A palavra-passe só se escreve no site do Stremio. Ficam partilhados com o PC: Continuar a ver (com o minuto), episódios vistos e biblioteca. Desmarcar um episódio noutro aparelho não o desmarca na Switch.

**MyAnimeList.**
1. Em https://myanimelist.net/apiconfig, cria uma app com o App Redirect URL exatamente `http://localhost/`. Com outro endereço, o MyAnimeList mostra uma página em branco com uma caixa a pedir utilizador e palavra-passe.
2. Em Contas, carrega em Ligar e lê o código com o telemóvel, na mesma rede Wi-Fi.
3. Na página que abre, cola o Client ID e o secret.
4. Carrega em Autorizar e aceita. O telemóvel diz que a página não abre: é normal. Copia o endereço dela.
5. Volta à página anterior, cola o endereço e carrega em Concluir.

Os animes ganham os botões Plan to Watch e Completo, e o teu progresso avança na lista aos 75% de cada episódio. Ao ver o primeiro episódio fica marcada a data de início, e ao ver o último a de fim. As datas que já lá estiverem não mudam, e marcar à mão não põe datas.

Sem rede, as alterações ficam guardadas e são enviadas depois. As sessões ficam em ficheiros no cartão SD, sem cifra: quem tiver o cartão tem acesso a elas. Desligar a conta em Contas apaga-as da consola; o Client ID e o secret do MyAnimeList ficam, para poderes voltar a ligar.

## AniSync e animes em Séries e Filmes

Aos 75% de um episódio de anime, a app avisa o AniSync e o MyAnimeList. Também funciona com animes abertos em Séries ou Filmes: a app pergunta ao addon Anime Kitsu a que anime e episódio correspondem. Se ele não souber, não marca nada. Marcar um episódio como visto também avisa.

Ao acabar um anime, podes dar-lhe nota e ver as temporadas e filmes que o continuam.

## Se um anime não tiver fontes

A app pergunta aos teus addons pelo número do Kitsu e, se não vier nada, pelo do IMDb. Se continuar vazio, os addons não têm esse episódio ou ele ainda não saiu.

## Se nada carregar

A app confirma os certificados dos sites, e para isso a data e a hora da consola têm de estar certas. Se mesmo assim nada carregar, podes desligar Verificar certificados em Contas. As contas verificam sempre. O vídeo em si é aberto pelo leitor, que não faz essa verificação.

## Licença

Apache 2.0. Vê `LICENSE` e `NOTICE`.
