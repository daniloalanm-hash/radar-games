---
titulo: Valve desliga matchmaking cooperativo de Portal 2 após suspeita de falha grave
data: 2026-12-07
categoria: games
posicao: 9
slug: valve-desabilita-matchmaking-cooperativo-de-portal-2
fonteUrl: https://www.press-continue.com/news/portal-2-patch-coop-matchmaking-off-source-exploit-warning/
fonteNome: Press Continue
plataformas: PC
imagem: https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/620/faffc0f560786e2f05104a8d2fac837c6969bf13/header.jpg?t=1790187113
imagemCredito: Divulgação/Valve
imagemOrigem: oficial
---

## Valve desliga matchmaking cooperativo de Portal 2 após suspeita de falha grave

**Patch lançado de madrugada cita apenas "correções de segurança" e desativa o "Find a Partner Online", enquanto a comunidade aponta uma brecha no codec de voz CELT que pode afetar outros jogos no motor Source**

A **Valve** lançou um patch silencioso para **Portal 2** na madrugada de **7 de dezembro de 2026**, por volta das **00h52** (horário central dos EUA). A atualização desativou o recurso **"Find a Partner Online"**, responsável por parear jogadores aleatórios na campanha cooperativa de dois jogadores. A nota de patch não detalha o motivo: só diz "security fixes and improvements" (correções e melhorias de segurança).

A empresa não confirmou publicamente qual vulnerabilidade motivou a mudança nem respondeu aos comentários sobre o assunto até a publicação da notícia original. Não há informação sobre se convidar amigos pela Steam para jogar coop também foi afetado.

## A suspeita: uma falha antiga no codec CELT

A comunidade relaciona o patch a um relatório aberto no rastreador de bugs da Valve no GitHub (edição **8508**). Segundo o documento, um servidor malicioso pode enviar um número de versão negativo durante a configuração de voz pelo codec **CELT**, um sistema antigo de compressão de áudio usado em jogos da própria Valve.

Isso causaria uma leitura fora dos limites de memória no cliente que entra nesse servidor, resultando em um travamento ("crash remoto"). O autor da prova de conceito afirma que, somando esse bug a outras falhas e contornando a proteção **ASLR**, seria possível alcançar execução remota de código, o chamado RCE. A demonstração usada para ilustrar o risco simulou esse cenário com injeção de DLL.

Vale reforçar: essa é uma suspeita da comunidade baseada no relatório do GitHub, não uma confirmação da Valve. A falha, segundo o próprio relato, afeta apenas servidores comunitários, não os servidores oficiais da empresa.

## Outros jogos Source podem estar na lista

O alerta que circula entre jogadores cita como possivelmente vulneráveis **Team Fortress 2**, **Garry's Mod**, **Left 4 Dead**, **Left 4 Dead 2**, **Day of Defeat: Source**, **Counter-Strike: Source**, **Portal 2**, **CS:GO** e **Half-Life 2: Deathmatch**. O relatório do GitHub chega a sugerir que "todos os jogos Source 1 são afetados".

Mas há ressalvas importantes. Especialistas questionam se **TF2** realmente corre risco, já que o número de versão do codec pode estar fixado no código (hardcoded) nesse jogo. Para **Portal 2**, existe relato de um caso possível em uma build antiga, sem confirmação de que o problema persiste na versão atual. Muitos títulos baseados no Source 1 já migraram para o codec de voz da própria Steam, o que reduziria a exposição.

A Valve já havia aplicado patches de segurança em **Portal 2** em setembro de 2026, em **Left 4 Dead** em novembro e também em **Team Fortress 2**, embora sem confirmar relação direta com essa falha específica do CELT.

E você, acha que a Valve deveria divulgar detalhes técnicos completos sobre falhas de segurança logo que surgem, ou prefere que a empresa espere o problema estar corrigido para evitar que o exploit se espalhe antes do patch?

🎮 **Quer aproveitar seus próximos jogos?**

Na **Loja dos Gifts**, você encontra **jogos, Gift Cards e créditos digitais** para PlayStation, Xbox, Nintendo, PC, mobile e outras plataformas.

👉 **Acesse a Loja dos Gifts e confira as ofertas:**
[**www.lojadosgifts.com.br**](https://www.lojadosgifts.com.br/)

**Fonte:** Press Continue | GameBeacon
