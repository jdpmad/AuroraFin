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
   Também podes saltar este passo e colar os links pelo telemóvel: na app, em **Definições**, Addons, carrega em Pelo telemóvel e lê o código. O que lá mudares fica nesse ficheiro.
3. Abre a app pelo Homebrew Menu com **R** premido num jogo, não pelo Álbum.

A secção **Addons** das Definições mostra o que cada link carregou, ou o erro que deu.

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
| Episódios | Y | Descarregar para o cartão SD, da melhor fonte ou de uma à escolha; ou apagar |
| Episódios | − | Vários: vistos até aqui, não vistos daqui para a frente, descarregar o que falta ver da temporada, descarregar sozinho os episódios novos |
| Fontes | X | Mostrar as fontes escondidas |
| Fontes | Y | Usar sempre nesta série, preferir o grupo ou nunca o usar |
| Fontes | − | Descarregar essa fonte |
| Descarregados | A / X / Y | Pausar ou continuar / cancelar ou apagar / apagar os vistos |
| Leitor | A | Pausar. Com o botão Saltar ou Próximo episódio no ecrã, faz isso |
| Leitor | ← / → | Recuar ou avançar 10 s |
| Leitor | ZL / ZR | Recuar ou avançar 85 s, a duração de uma abertura |
| Leitor | X | Ligar ou desligar as legendas |
| Leitor | Y | Episódios e fontes |
| Leitor, em Fontes ou Legendas | X | Marcar como favorita: é usada em todos os episódios desse título |
| Leitor | ↓ / ↑ | Mostrar os controlos, com o cursor nos botões / na barra |
| Leitor | + | Definições: episódios, fontes, legendas, áudio, reprodução e imagem |

## Definições

- **Filas do início:** as tuas filas, por ordem e com a origem de cada uma. A agarra e move, Y põe no topo, X retira. Em Adicionar filas estão todas as disponíveis.
- **Aspeto:** tamanho dos posters, destaque no topo, faixa em baixo, animações, esconder spoilers e títulos dos animes originais ou em inglês.
- **Leitor:** ver com um só toque, episódio seguinte automático, saltar abertura, idioma do áudio, a partir de que parte um episódio conta como visto, e os saltos de ←/→ e ZL/ZR.
- **Legendas:** idioma, OpenSubtitles, tamanho, cor, posição e fundo.
- **Fontes:** qualidade (também 1080p na TV e 720p na mão) e tamanho preferidos, troca automática quando uma falha, que fonte usar ao descarregar, apagar os descarregados depois de vistos, espaço máximo para eles, grupos preferidos ou excluídos.
- **Contas:** Stremio e MyAnimeList.
- **Addons:** os que tens, e juntar ou remover pelo telemóvel.
- **Sistema:** atualizações sem tirar o cartão, idioma da app, verificar certificados, cópia de segurança (sem sessões nem links dos addons), registo de erros, limpar dados temporários e repor as opções.

## Descobrir

Se poucos animes tiverem todos os géneros escolhidos, a seguir vêm os que só não têm um deles. Em anime podes juntar até três géneros, um ano, uma estação e uma ordem. Em Excluir escolhes géneros que não queres ver e podes esconder tudo o que já tens na lista do MyAnimeList; a escolha fica guardada. A lista Enemies to lovers, em As minhas listas, foi escolhida à mão, porque nenhum site tem esse género. Com o MyAnimeList ligado em Contas, os outros resultados vêm diretamente de lá e ficam guardados durante um dia. Sem conta ligada vêm do Jikan, que é mais lento, e se ele não responder vêm do addon Anime Kitsu, que só filtra por um género; a app avisa quando isso acontece. O botão Surpreende-me sorteia um anime do teu Plan to Watch. Filmes e séries vêm do Cinemeta. Ao escolher um ano, o género é filtrado na consola e a ordem é a do Cinemeta.

## Descarregados e estatísticas

Estão os dois na Biblioteca. Os episódios novos das séries que escolheres são procurados de hora a hora, até três à frente do que viste. Os descarregamentos fazem-se um de cada vez, com a app aberta, e param enquanto vês um vídeo da rede. Ao descarregar uma temporada, a fonte de cada episódio só é procurada quando chega a vez dele, para o link não expirar na fila. As legendas online, no teu idioma e em inglês, ficam guardadas com o vídeo. Em cartões FAT32, um ficheiro não pode passar dos 4 GB. As estatísticas ficam só na consola.

## Contas

As contas ligam-se em Definições, Contas.

**Stremio.** Em Contas, carrega em Ligar, lê o código com o telemóvel e aprova. A palavra-passe só se escreve no site do Stremio. Ficam partilhados com o PC: Continuar a ver (com o minuto), episódios vistos e biblioteca. Desmarcar um episódio noutro aparelho não o desmarca na Switch.

**MyAnimeList.**
1. Em https://myanimelist.net/apiconfig, cria uma app com o App Redirect URL exatamente `http://localhost/`. Com outro endereço, o MyAnimeList mostra uma página em branco com uma caixa a pedir utilizador e palavra-passe.
2. Em Contas, carrega em Ligar e lê o código com o telemóvel, na mesma rede Wi-Fi.
3. Na página que abre, cola o Client ID e o secret.
4. Carrega em Autorizar e aceita. O telemóvel diz que a página não abre: é normal. Copia o endereço dela.
5. Volta à página anterior, cola o endereço e carrega em Concluir.

Cada anime tem um botão com o seu estado na lista. Abre um painel com o Estado (Watching, Plan to Watch, On Hold, Dropped, Completed e Tirar da lista) e a Nota. Se ainda não estiver na lista, mostra logo os estados. O + num poster também lá chega. Um anime em Dropped sai de Continuar a ver.

**Rever um anime.** Num anime completo, o mesmo painel tem Rever, com Rever desde o início. Os episódios voltam a aparecer por ver, o MyAnimeList passa a mostrar que estás a rever, e o último episódio soma 1 ao contador. A nota e as datas ficam como estavam. Vezes revisto muda o contador à mão, e Parar de rever volta a completo sem contar. Se o título tiver várias temporadas, escolhe-a primeiro em Temporada.

**Ver sem contar.** Para ver partes sem mexer no que já tens. Carrega em Y na página de qualquer título; também está no + de um poster e no leitor (Definições, Reprodução). O que vires desse título não vai para o MyAnimeList, o AniSync, o Stremio, Continuar a ver nem as estatísticas. A app guarda só o minuto em que paraste. A página mostra "sem contar" até carregares em Y outra vez.

O teu progresso avança na lista aos 75% de cada episódio (podes mudar em Definições, Leitor). Ao ver o primeiro episódio fica marcada a data de início, e ao ver o último a de fim. As datas que já lá estiverem não mudam, e marcar à mão não põe datas.

Sem rede, as alterações ficam guardadas e são enviadas depois. As sessões ficam em ficheiros no cartão SD, sem cifra: quem tiver o cartão tem acesso a elas. Desligar a conta em Contas apaga-as da consola; o Client ID e o secret do MyAnimeList ficam, para poderes voltar a ligar.

## AniSync e animes em Séries e Filmes

Aos 75% de um episódio de anime, a app avisa o AniSync e o MyAnimeList. Também funciona com animes abertos em Séries ou Filmes: a app pergunta ao addon Anime Kitsu a que anime e episódio correspondem. Se ele não souber, não marca nada. Marcar um episódio como visto também avisa.

Também funciona ao contrário: ao abrir, e de 10 em 10 minutos, a app vê no MyAnimeList e no Stremio o que já viste noutros aparelhos, e o Continuar a ver passa para o episódio certo.

Ao acabar um anime, podes dar-lhe nota e ver as temporadas e filmes que o continuam.

## Se um anime não tiver fontes

A app pergunta aos teus addons pelo número do Kitsu e, se não vier nada, pelo do IMDb. Se continuar vazio, os addons não têm esse episódio ou ele ainda não saiu.

## Se a app fechar sozinha

O erro fica guardado no cartão. Ao voltares a abrir a app, ela pergunta se o queres enviar e mostra um código para o copiares no telemóvel. O registo não leva links de addons, chaves nem sessões. Também está em Definições, Sistema.

## Quando aparecem os botões Saltar abertura e Próximo episódio

A app usa os capítulos do próprio ficheiro e, se não houver, os tempos do AniSkip. Se nenhum souber onde acaba o episódio, o Próximo episódio aparece a 90 segundos do fim. Se andares para trás e voltares a passar por essa parte, o botão aparece outra vez.

## Quando o TorBox ainda está a carregar o torrent

Nesse caso o addon devolve um vídeo de poucos MB. A app reconhece-o pelo tamanho: no leitor passa a outra fonte ou avisa, sem marcar o episódio como visto; nos descarregados volta a tentar de 5 em 5 minutos, e depois de 20 em 20.

## Sem rede

O início mostra primeiro o que está no cartão. As outras filas ficam como estavam da última vez.

## Ordem para ver e histórico

Na página de um anime, Ordem para ver mostra as temporadas, filmes e extras pela data em que saíram (precisa do MyAnimeList ligado). Em Biblioteca, Histórico tem o que foi marcado como visto nesta consola, e o X desfaz.

## O que o leitor guarda

Por título: a fonte favorita, as legendas favoritas, o idioma do áudio e o atraso das legendas (este também por fonte). Perto do fim, a app procura já a mesma fonte para o episódio seguinte.

## Se nada carregar

A app confirma os certificados dos sites, e para isso a data e a hora da consola têm de estar certas. Se mesmo assim nada carregar, podes desligar Verificar certificados em Definições, Sistema. As contas verificam sempre. O vídeo em si é aberto pelo leitor, que não faz essa verificação.

## Licença

Apache 2.0. Vê `LICENSE` e `NOTICE`.
