# TDE9 — T5DE 1.4.3 para IMVU Classic 554.8

TDE9 é a build do **T5DE 1.4.3** (fork `raphagoo/t5de`) atualizada para o **IMVU Classic 554.8**, a última versão do client clássico que o instalador da IMVU ainda serve em `static-akm.imvu.com`. O T5DE original parou na 548.24, em dezembro de 2024; esta build traz o patch set atualizado até a 554.8 e mantém o comando `*use`.

Não é afiliado à IMVU. Créditos e licença no fim do documento.

## Download

- **Instalador:** [TDE9-1.4.3-554.8.exe](https://github.com/ronilsondesouza045-beep/tde9/releases/download/v1.4.3-554.8/TDE9-1.4.3-554.8.exe) (46 MB).
- **Código-fonte da build:** [TDE9-1.4.3-554.8-source.zip](https://github.com/ronilsondesouza045-beep/tde9/releases/download/v1.4.3-554.8/TDE9-1.4.3-554.8-source.zip).
- **SHA-256:** `6E251BBFFA7E9DC0AA1A8656B86DFC8A231E9EB3872A043CC78D3CBE18D3BA82`
- **Fonte desta build:** T5DE 1.4.3, commit `35a6e9e` (`raphagoo/t5de`), base `dhkatz/t5de` (MPL-2.0).

O Windows pode mostrar o SmartScreen porque o instalador não é assinado digitalmente. O arquivo é o mesmo que foi gerado e testado pelo `scripts/check_build.py` desta build.

## Instalação

1. Feche qualquer IMVU aberto.
2. Execute `TDE9-1.4.3-554.8.exe`.
3. Ele instala em `%LOCALAPPDATA%\TDE9` (não mexe no IMVU oficial de `%APPDATA%\IMVUClient`).
4. Abra o atalho **TDE9** ou `%LOCALAPPDATA%\TDE9\IMVUClient.exe`.
5. Faça login normalmente. Os dados de usuário continuam em `%APPDATA%\IMVU`.

O client é standalone: o TDE9 leva a cópia completa do IMVU Classic 554.8 com os patches, então pode rodar mesmo com o IMVU oficial fechado ou desatualizado.

## O que tem neste build

- `*use <id>` para carregar qualquer produto no avatar (o `ProductLoaderPatch` força `usableDirect = 1`).
- Photo mode liberado no shop (`*hiressnap`, `*hiresnobg`).
- Filtros de sala **Non-Empty** e **1 Person**.
- Live rooms: entrar como apresentador, chat e whisper, room card com ocupantes.
- Access Pass: produtos e outfits AP continuam visíveis e usáveis fora de salas AP.
- Slider de velocidade de animação em Settings → Advanced.
- Rádios da sala só tocam quando você aperta play.
- Telemetria e device fingerprint removidos; checksums de `library.zip`, `imvuContent.jar` e `devicefingerprint` pulados; update check desligado.
- Cache de texturas privatizado em `%APPDATA%\IMVU\AssetCache` com poda LRU e limite maior.

## Como o `*use` funciona

1. Você digita `*use <productId>` no chat da sala.
2. O client manda `authorizeProducts2` para o gateway da IMVU (`api.imvu.com`) com o seu `userId` e o `productId`.
3. O servidor devolve `cflUrl` + `cflChecksum` do produto.
4. O client baixa o CFL do CDN da IMVU, confere o checksum e carrega no avatar.
5. O T5DE só altera o passo final: em vez de obedecer `usableDirect = 0`, ele força `usableDirect = 1` e aceita o produto que o próprio servidor autorizou.

Ou seja: **o pedido é uma chamada normal da API da IMVU**; o patch muda apenas a decisão local de carregar. Não existe assinatura de "client modificado" no request.

## O que a IMVU registra

Registra mesmo em sala privada, porque o registro acontece no servidor:

- A mensagem do `*use` passa pelo servidor de chat/IMQ da sala (com `userId`, horário e `productId`).
- O `authorizeProducts2` fica no gateway com o seu `userId` e o `productId`.
- O room state com os pids aplicados vive no servidor da sala enquanto a sessão estiver ativa.
- Fatos de sessão (por exemplo `Change Seat`) continuam sendo enviados com `client_version` e o id da sala; o patch de telemetria não bloqueia tudo.

Sala privada significa **invisível para outros usuários**, não invisível para a IMVU.

## Por que dá ban

O histórico do T5DE e os relatos da comunidade apontam para estes gatilhos, em ordem de peso:

1. **Item não comprado exposto em sala pública.** Outro usuário vê, denuncia, ou a moderação entra. É o principal gatilho da onda de 2022.
2. **Outfit ou look salvo com item não comprado.** Fica gravado na conta no servidor, persiste offline e é fácil de auditar.
3. **Item AP sem o Access Pass/badge.** O catálogo AP é 18+ e a checagem de AP é server-side.
4. **Padrão de abuso:** `*use` em massa, loops, várias contas, flood de auth, entrar e sair de salas em série. Isso chama moderação automática independente do item.
5. **Auditoria server-side:** o servidor tem `usableDirect = 0` no auth e o pid aparecendo no room state; não há evidência pública de que a IMVU faça essa checagem automaticamente, mas os dois dados existem e podem ser cruzados.
6. **O client modificado em si:** não achei relato de ban só por abrir o T5DE; o que aparece são bans pelo comportamento acima. Ainda assim, client modificado viola os Termos de Uso da IMVU e a detecção pode mudar a qualquer momento.

O padrão que se repetiu sem ban: **sala privada/sozinho, um `*use`, pegar o que queria e sair rápido, sem salvar nada**. O padrão que derrubou conta: exposição pública longa, outfit salvo e uso em escala.

### A onda de ban de 2022

O issue #1 do repositório original do T5DE (`dhkatz/t5de`) tem o registro da época, de agosto de 2022. Os relatos da comunidade diziam que os bans vinham de:

- usar poses de mercado negro em salas públicas;
- salvar outfits com itens que a pessoa não tinha comprado;
- vestir itens AP sem ter comprado o Access Pass;
- usar creator tools/derive fora de conta criadora;
- `*use` em excesso — o próprio autor do T5DE respondeu que não sabia o gatilho exato, mas suspeitava de uso repetido demais do comando.

O que os relatos **não** mostram é onda de ban por uso em sala privada, sozinho, por pouco tempo. Quem usava assim continuou com a conta. A correlação mais forte de 2022 é sala pública + item não comprado visível + outfit salvo.

## Política

- **Termos da IMVU:** usar client modificado, explorar `*use` para item não comprado e contornar checagens de AP é contra os Termos de Uso da IMVU. A conta usada é sua responsabilidade; a IMVU pode suspender ou banir quando quiser, inclusive retroativamente.
- **Conteúdo:** as poses, roupas e produtos carregados via `*use` continuam pertencendo aos criadores e à IMVU. Este repositório não distribui nenhum arquivo de produto: o client pede o CFL direto para o CDN da IMVU, com o auth do próprio servidor.
- **Client:** o TDE9 redistribui uma cópia do IMVU Classic 554.8 com os patches do T5DE, para uso pessoal. Não é afiliado à IMVU, não tem suporte oficial e não tem garantia de funcionamento depois de atualizações da IMVU.
- **Licença do código:** MPL-2.0, a mesma do T5DE. O código-fonte completo está em `dhkatz/t5de` e no fork `raphagoo/t5de`, commit `35a6e9e`. O instalador desta release foi gerado a partir desse código com `scripts/install.nsi`.
- **Sem garantias:** use por sua conta e risco, de preferência em conta bot separada da principal.

## Como esta build foi gerada

- Base: `raphagoo/t5de`, commit `35a6e9e` (T5DE 1.4.3, VERSION 554.8).
- Python 2.7.18 + `requirements.txt` do projeto, `python -m t5de --patch`.
- `python scripts/check_build.py IMVUClient` passou (módulos, interface e `_t5de_kit`).
- Limpeza antes de empacotar: cache do Gecko (`ui/profile/Cache*`), cookies/places do perfil, `installer/SetupImvu_update.exe` (36 MB) e dados de sessão.
- Empacotamento: NSIS 3.13, `scripts/install.nsi` com marca TDE9, instalação em `%LOCALAPPDATA%\TDE9`.

## Créditos

- **dhkatz** — criador do T5DE original e do sistema de patches (MPL-2.0): https://github.com/dhkatz/t5de
- **raphagoo** — fork que manteve o T5DE atualizado na 554.8, adicionou o bypass de produto, Access Pass em salas GA, live rooms, animação e cache: https://github.com/raphagoo/t5de
- **VensGTH** e demais contribuidores do T5DE — patches de telemetria, segurança e room card.
- **TDE9** — apenas a build/empacotamento desta release; todo o mérito do client é dos autores acima.
