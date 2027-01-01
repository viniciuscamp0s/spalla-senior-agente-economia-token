# spalla-senior-agente-economia-token

> **English summary.** A zero-dependency Node tool for people who keep hitting the Claude Code usage limit. It reads
> the Claude Code transcripts already on your machine (`~/.claude/projects`), measures where your *new* tokens go
> (context rewritten after the 1-hour cache expires, session start-up cost, very long sessions, subagents running on
> the most expensive model, huge tool outputs, files re-read in full) and writes a plain-language report (HTML,
> Markdown and JSON). It can also install, **per project**, a small set of Claude Code hooks and settings that cut
> that waste, measure each one against a baseline a week later, and switch off on its own whatever didn't save
> anything. Windows, macOS and Linux. No API key, no network, nothing leaves your computer. MIT license.
> Docs below are in Brazilian Portuguese.

Você usa o Claude Code todo dia e bate no limite da assinatura antes do fim da semana? Este pacote mostra **para onde
os seus tokens estão indo** e liga, no seu projeto, as correções que comprovadamente economizam, medindo cada uma e
desligando sozinho a que não funcionar.

Só Node (18.17 ou mais novo). Sem dependência, sem chave, sem rede. Lê as transcrições que o próprio Claude Code já
guarda no seu computador e não envia nada para lugar nenhum.

## O problema, em números

O que pesa no limite não é o tamanho da conversa: é o que entra de **novo** (entrada, saída e escrita de cache). Reler o
cache quase não pesa. Numa semana real de uso intenso, medida pelo autor com este mesmo diagnóstico:

| O que aconteceu | Parte dos tokens novos da semana |
|---|---|
| Contexto reescrito inteiro depois de pausa de mais de 1 hora (o cache venceu) | **22,7%** |
| ... porque uma tarefa em segundo plano terminou e acordou a sessão | 8,8% |
| ... porque a pessoa voltou a escrever numa sessão parada | 4,9% |
| ... porque um robô retomou uma sessão parada | 4,4% |
| ... porque outra sessão mandou recado | 2,6% |
| Subagentes (57% deles rodando no modelo mais caro, a maioria só lendo e buscando) | 11,4% |
| Abrir uma sessão nova (mediana) | 83 mil tokens por sessão |

Quase um quarto da semana foi gasto **reescrevendo o que já estava pago**, só porque a sessão foi acordada depois de o
cache vencer.

## Instalação em 3 passos

Precisa de [Node.js](https://nodejs.org) e do Git instalados. Rode no terminal, **dentro da pasta do seu projeto**:

**1. Veja o diagnóstico** (só leitura, não muda nada):

```bash
npx github:viniciuscamp0s/spalla-senior-agente-economia-token diagnostico --abrir
```

Mede os últimos 7 dias de todos os seus projetos e abre o relatório no navegador. Os arquivos ficam em
`./relatorio-economia-de-cota/`.

**2. Ligue as correções neste projeto:**

```bash
npx github:viniciuscamp0s/spalla-senior-agente-economia-token instalar
```

Grava em `.claude/settings.local.json` do projeto (só você, só este projeto: nunca na configuração global sem você
pedir) e guarda a medida de antes de cada ação. Vale para as sessões abertas a partir daí.

**3. Uma semana depois (8 dias), deixe ele decidir:**

```bash
npx github:viniciuscamp0s/spalla-senior-agente-economia-token semanal
```

Compara a semana que fechou com a medida de antes. O que economizou 5% ou mais fica; o que não economizou é
desligado na hora. O relatório da semana fica em `.claude/economia-de-cota/relatorios/`.

Para tirar tudo: `npx github:viniciuscamp0s/spalla-senior-agente-economia-token desinstalar`. As suas outras configurações e
variáveis voltam exatamente como eram.

> Prefere sem `npx`? `git clone https://github.com/viniciuscamp0s/spalla-senior-agente-economia-token` e troque
> `npx github:viniciuscamp0s/spalla-senior-agente-economia-token` por `node <pasta-do-clone>/bin/cli.mjs`.

## O que ele mede

| Medida | Como sabe | Por que importa |
|---|---|---|
| **Reescrita depois de pausa** | resposta com escrita de cache de 40 mil tokens ou mais logo depois de mais de 60 min parada; separa o que acordou a sessão (você, tarefa em segundo plano, recado de outra sessão, compactação) | o cache dura cerca de 1 hora; depois disso, a conversa inteira é cobrada de novo |
| **Custo de abrir sessão** | escrita de cache da primeira resposta de cada sessão | CLAUDE.md, memória, skills e ferramentas MCP entram de novo em toda sessão |
| **Sessões longas** | tokens gastos depois da resposta 150 | cada resposta carrega a conversa inteira até ali |
| **Subagentes por modelo** | transcrições de subagente, tokens por modelo | subagente sem modelo escolhido herda o modelo caro da sessão |
| **Saídas grandes** | resultado de ferramenta acima de 30 mil caracteres | log enorme fica no contexto pelo resto da sessão |
| **Leitura repetida** | o mesmo arquivo lido inteiro 3 vezes ou mais na sessão | cada releitura põe o arquivo inteiro no contexto de novo |

Cada achado vem com o número, de onde ele saiu, o que fazer e o risco. Os limiares são ajustáveis (veja Configuração).

## O que ele muda (só se você rodar `instalar`)

| Ação | O que faz | Como é medida |
|---|---|---|
| `compactacao-ociosa` | Sessão parada perto de 1 hora é resumida **antes** de o cache vencer, a partir de 100 mil tokens (o padrão do Claude Code é 200 mil). Requer Claude Code 2.1.290 ou mais novo. | reescrita depois de pausa quando você volta ou outra sessão escreve |
| `retomada-cara` | Ao escrever numa sessão de 200 mil tokens ou mais parada há mais de 1 hora, segura a mensagem **uma vez**, grava um resumo de passagem (sem IA) e oferece: seguir ali (qualquer texto, sua mensagem volta junto) ou abrir sessão nova com o resumo. | reescrita depois de pausa quando você volta |
| `espera-curta` | Recusa `sleep` de mais de 45 min ou laço "espere até X" em segundo plano e oferece o `esperar.mjs`, que acorda em no máximo 45 min, com o cache ainda quente. | reescrita quando uma tarefa em segundo plano termina |
| `subagente-barato` | Subagente sem modelo escolhido roda no Sonnet, e a busca (Explore) no Haiku. Quem passa o modelo na chamada continua decidindo. | parte do modelo mais caro nos tokens de subagente |

Escolha só algumas: `instalar --acoes espera-curta,subagente-barato`. Veja a descrição de todas: `acoes`.

**Onde instala:**

- padrão: `<projeto>/.claude/settings.local.json` (só você, só este projeto);
- `--compartilhado`: `<projeto>/.claude/settings.json`, que vai para o git e vale para o time;
- `--usuario`: `~/.claude/settings.json`, para toda sessão da máquina. **Só com essa opção explícita.**

Os ganchos são copiados para `.claude/economia-de-cota/ganchos/` do projeto, então continuam funcionando mesmo se o
cache do `npx` for limpo. Variável que você já tinha definido não é sobrescrita. Antes da primeira gravação fica uma
cópia do arquivo (`settings.local.json.antes-economia-de-cota`). Todo gancho falha aberto: se der qualquer erro, o
Claude Code segue como se ele não existisse.

## Mudança que você faz à mão também se mede

As ações acima se medem e se desfazem sozinhas. Mas boa parte da economia vem de mudanças que nenhum catálogo cobre:
uma regra nova no `CLAUDE.md` ("sem texto entre chamadas de ferramenta"), uma skill que só carrega numa fase do
trabalho, um job agendado que usa IA. **Sem medida, elas viram peso permanente:** ninguém sabe se economizaram, e
ninguém tira. Por isso toda mudança desse tipo nasce registrada, com quatro campos, antes de ser aplicada:

| Campo | O que escrever | Exemplo neutro |
|---|---|---|
| **Base** | a semana anterior à mudança, que serve de comparação | semana de 18 a 24/11 |
| **Métrica** | o número que tem de cair, e de onde ele sai | tokens de saída por resposta (campo `usage` das transcrições); tokens que o resultado de subagente devolve ao contexto principal |
| **Medir em** | a data da conferência (uma semana inteira depois, no mínimo) | 02/12 |
| **Regra de saída** | o corte abaixo do qual a mudança sai, **e a trava de qualidade** | economia abaixo de 5% (ou 3%, se a mudança é só uma frase), **ou qualquer entrega que voltou incompleta ou com escopo cortado por causa dela**: sai, e a saída fica registrada |

A trava de qualidade vale mesmo quando a economia passou do corte: uma regra que economiza tokens deixando a resposta
final incompleta, ou cortando o que foi pedido, sai do mesmo jeito. Economia nunca baixa a régua da entrega.

**Peça que roda sozinha e gasta IA** (um job noturno, uma triagem agendada) se mede contra a própria estimativa: anote
quanto cada execução deveria custar e um teto por lote; meça em duas datas (a semana em que o acúmulo inicial é
processado e a semana de regime). Se a média passar do teto depois do acúmulo, ou se várias semanas seguidas não
produzirem nada útil, os limites dela caem (menos itens por rodada) e isso vai para o relatório.

**Mudança que mira qualidade, não token** (um passo de revisão numa skill, um roteiro de conferência) se mede pelo
retrabalho: a métrica é quantas rodadas de ajuste cada entrega pediu depois da primeira versão, contra as entregas do
mês anterior. "Medir em" vira "na data X **ou** depois de N entregas com o passo, o que vier por último", porque uma
semana pode não ter entrega nenhuma. Se as rodadas não caírem, ou se o passo nunca achou defeito real antes da entrega
em N usos seguidos, ele sai. Se o passo gasta IA (um subagente juiz, por exemplo), anote também os tokens dele por
rodada.

**Mudança de custo zero** (script sem IA, trava de commit, conferência automática) também se registra, porque o peso
dela não é token, é ruído: a métrica é achado verdadeiro contra alarme falso. Ela sai se em N usos só deu alarme falso.
E se barrar trabalho legítimo uma vez, a regra do script se corrige no mesmo dia, nunca se contorna.

**Conferência automática sai por dois lados.** Não basta não errar: ela sai se em N usos **nada do que acusou virou
ajuste** (ou nenhum achado mudou uma decisão, no caso de uma pré-checagem ou triagem), **ou** se acusou, fora da
tolerância, uma entrega que foi aprovada sem aquela mudança. Quando o alarme falso vem de uma situação planejada (um
efeito proposital que o detector lê como defeito), ajusta-se o limiar no mesmo dia. Exemplo neutro: um script que
compara o ritmo de um vídeo com o da referência e acusa diferença acima de 20%; ele se mede por quantas vezes essa
acusação virou correção antes da entrega e por quantas vezes a pessoa pediu "está lento" ou "está corrido".

**Exceção: a trava contra a falha mais cara pode ficar calada.** Quando a conferência não usa IA, leva segundos e cobre o
pior erro possível (um arquivo quebrado nas mãos de quem recebe), silêncio não é motivo de saída: ela só sai se der
alarme falso. A prova é um defeito plantado que a checagem antiga deixa passar. Exemplo real: um vídeo cortado a 60%
passou na conferência de especificações, que lê o cabeçalho e mostrava a duração cheia; só decodificar o arquivo inteiro
(o `ffmpeg` faz isso sem gerar saída) acusou, e os arquivos bons saíram limpos. A métrica continua anotada, com os dois
lados: arquivo barrado antes de chegar a alguém, e arquivo que passou e mesmo assim chegou travado ou mudo. A data de
medir pode ser "daqui a três meses ou depois de 10 entregas conferidas", e a saída é: em 10 entregas, deu alarme em
arquivo que tocava inteiro e em sincronia.

**Serviço que fica ligado** (um monitor, um vigia de rotinas) se mede por três números: alertas que chegaram **antes**
do aviso que você já tinha sobre a mesma falha, alarmes falsos por semana e o recurso que ele ocupa (memória, por
exemplo, com um teto escrito). Ele sai se até a data nenhum alerta se antecipou, se os alarmes falsos passarem do teto
mesmo depois de ajustado ou se estourar o recurso. Anote também como desligar. E aviso de segurança novo do projeto se
lê, e a versão se atualiza, antes de seguir usando.

**A regra de saída diz o que apagar.** Escreva no registro a peça e **todas as linhas que apontam para ela** (a skill,
o prompt, o `CLAUDE.md`, o agendamento). Peça removida com o ponteiro vivo continua gastando contexto e manda a IA
procurar o que não existe. O que custa zero e vale sozinho pode ficar, e o registro diz qual parte é essa.

**Ponteiro morto se confere por script.** Arquivo de regra envelhece: um documento muda de lugar e o `CLAUDE.md`
continua mandando a IA consultá-lo. Uma conferência sem IA resolve: todo caminho entre crases, todo link e todo
`@include` de `CLAUDE.md`, `AGENTS.md`, `SKILL.md` e dos seus arquivos de regra tem de existir.

- **Avisa, não bloqueia:** roda no `pre-commit`, só para o arquivo de regra que está entrando no commit.
- **Olhe tudo:** o validador de skills confere todo `SKILL.md`, não só os da raiz, e caminho com espaço também conta
  (teste isso antes de adotar uma ferramenta pronta).
- **Espere alarme falso** em caminho de outro repositório e em arquivo que só existe numa máquina. Num workspace real
  (142 arquivos, meio segundo, 36 acusados), cerca de 19 eram ponteiros mortos de verdade.
- **Medida e saída:** conte os ponteiros corrigidos a partir do aviso contra os alarmes que alguém teve de ignorar. Se
  em dois meses nenhum aviso virou correção, ou se mais da metade foi falsa, apague o script, o teste e as linhas do
  `pre-commit`.

**Comando citado nas regras também apodrece.** A mesma conferência de ponteiros pode olhar os comandos: um `npm run nome`
que um arquivo de regra manda rodar e que não existe mais no `package.json` faz a IA tentar, falhar e gastar turnos
procurando. Sem IA, o aviso sai no commit, junto do de caminho morto.

- **Prova:** num caso real, achou um comando citado em duas skills e ausente da branch principal do projeto (um defeito
  já anotado à mão); o aviso o teria mostrado um mês antes.
- **Medida:** comando morto corrigido contra alarme falso.
- **Saída, três meses depois:** sai se não achou nenhum comando morto novo, ou se mais da metade dos avisos foi falsa.

**Conferência que aproveita o que já rodou.** Antes de criar um passo de verificação, veja se algum passo do fluxo já
produz o que ela precisa. Exemplo: a narração gerada por voz sintética já era ouvida de volta por uma transcrição; um
aviso de **trecho engolido** (parte da fala que sumiu do áudio) usa essa mesma escuta, sem IA paga e sem ouvir duas
vezes.

- **Prova, com os dois lados:** 7 falas boas passaram sem alarme, e 14 de 14 cortes foram acusados.
- **Medida:** avisos que fizeram gerar a fala de novo contra alarmes falsos.
- **Saída, três meses depois ou após 20 vídeos narrados, o que vier primeiro:** sai se nenhum aviso foi real, ou se mais da metade
  foi falsa.

**Aviso que não reprova também se mede, e a prova é um controle positivo.** Uma conferência pode só avisar, sem entrar
no código de saída e sem barrar a entrega (por exemplo: altura de tela fixa em `100vh` e imagem sem medida, que pula a
página quando carrega). Mesmo assim ela entra no registro, com a mesma regra de saída: **aviso que virou correção antes de
publicar** contra aviso que acusou algo que não existia. A prova antes de adotar tem dois lados: um caso plantado que o
aviso tem de acusar (controle positivo: o defeito escrito de propósito apareceu, e o mesmo elemento já corrigido não) e
algumas páginas reais em que ele tem de ficar calado. Regra de saída: sai, com as linhas que apontam para ele, se em 5
páginas conferidas nenhum aviso virou correção, ou se acusou algo que não pulava. Aviso que olha o que a página carrega
(recurso que não abriu, erro de script, campo de formulário com fonte pequena demais) tem uma saída a mais: **se mais da
metade dos avisos do período foram ruído** (rastreador de terceiro, extensão do navegador, algo que só existe no teste),
ele sai. A prova é a mesma: uma página de controle com os defeitos escritos de propósito (todos acusados, inclusive o que
só aparece no celular) e uma página real em que o aviso mostra um defeito verdadeiro, como um ícone que dá 404.

**Meça o efeito, não só a causa provável, e faça o aviso apontar o culpado.** Procurar no código o que costuma fazer a
página pular (imagem sem medida, altura em `100vh`) deixa passar o que pula por outro motivo, como uma faixa que entra
depois do texto. Meça o salto acontecendo: some o deslocamento de layout (CLS) durante a carga, com o
`PerformanceObserver` do próprio navegador, avise acima de 0,1 e diga qual elemento mais se moveu, para ninguém gastar
uma sessão procurando. Não tem custo fixo por sessão. O controle positivo é uma página com um bloco alto injetado
depois da carga: o aviso tem de acusar, na largura de celular e na de computador, e ficar calado em página real que não
pula. Regra de saída: sai a medição, a chamada dela e o aviso se em 5 páginas conferidas nenhum aviso virou correção, ou
se mais da metade foi alarme sem deslocamento visível.

**Peça de uso raro se mede por uso, e o custo fixo se anota à parte.** Uma skill carregada só quando o pedido aparece
(um tipo de vídeo, uma auditoria, um passo de depuração) pode passar meses sem ser chamada. Três regras:

- **Anote o custo fixo separado do custo de uso.** A descrição de toda skill instalada entra no contexto de **toda**
  sessão (cerca de 70 tokens a de uma skill curta); o corpo só entra quando ela carrega. O registro diz os dois números.
  Peça que nem é skill (um script lido só quando o trabalho pede) tem custo fixo zero e diz isso.
- **Ferramenta que gera um produto tem duas contas.** Anote o texto que ela soma a cada leitura da skill (no nosso caso,
  um gerador de ilustração soma cerca de 60 tokens) e o custo de cada peça nova (cerca de 25 mil tokens). A métrica é
  peça entregue de verdade; se em três meses não virou nenhuma, sai a pasta, a linha da skill **e a cópia instalada em
  servidor**.
- **Duas saídas por uso.** Ela sai se **nunca foi usada** até a data (o fixo era peso sem retorno), ou se foi usada e a
  métrica de qualidade não mexeu (por exemplo, em 5 sessões nenhuma fez a coisa que a skill existe para fazer). Se foi
  usada e funcionou, fica. Peça cuja data depende de um pedido que pode não vir ("o primeiro vídeo de tal tipo") marca
  uma data limite: sem pedido até ela, sai, e a pasta e a linha do índice saem juntas.
- **Sem caso real na hora, declare o ganho esperado em vez de inventar prova.** "Passou na conferência de cabeçalho e não
  há defeito vivo hoje; o ganho esperado é o passo X antes da hipótese, não a limpeza" é um registro honesto, e a métrica
  mede esse passo nas sessões que carregaram a peça.

**Conte o sinal a favor, e ferramenta de pré-varredura se atualiza e se roda em casa.** Quando uma conferência (a que
olha a segurança de terceiro antes de você instalar) ganha versão nova, a versão fixada se troca no registro e ela passa
**nos seus próprios arquivos**: a nova pode achar o que a anterior não via (numa rodada, uma credencial esquecida, um modo
de teste sem trava e um instalador remoto). Isso entra no registro como 1 das N análises em que o achado mudou algo, que
é justamente o que a regra de saída conta. Cópia de terceiro que você fixa fora do repositório (um acervo grande de
sons, por exemplo) registra tamanho, licença e versão, e a saída apaga a pasta, a seção que a lê e a linha do ignore.

**Medição sem grupo de controle é inconclusiva, e a peça fica.** Quando chega a data de medir e não existe a semana de
comparação (o histórico da ferramenta começa depois da base, ou a máquina nunca teve registro), não se inventa
comparação: registre os números só como registro, escreva que a comparação não vale porque são tarefas de outro tipo, e
**troque a métrica por uma que a base ainda tenha**. Exemplo neutro: tokens de saída por resposta pedem transcrição; se a
transcrição do período anterior não existe, meça linhas adicionadas por tarefa pelo `git diff --stat` dos commits, que
estão no repositório mesmo sem transcrição. Marque a nova data, mantenha a mesma regra de saída (economia abaixo do
piso, ou entrega que voltou com escopo cortado por causa da peça) e registre a decisão "inconclusiva, a peça fica" no
relatório semanal. Peça sem prova de que funciona nem de que atrapalha continua valendo só até a nova data.

**Varredura que propõe corte se mede pelo que o plano aceitou.** Uma ferramenta sem IA que lista código sem uso, trechos
duplicados e dependência sobrando entra como insumo do diagnóstico antes do plano de limpeza, e custa só o texto que a
manda rodar. Três regras:

- **Prova com os dois lados.** Rode num sistema real e confira o que ela apontou: o número de trechos e de linhas, e
  **quantos arquivos ou dependências ela acusou por engano** (o certo é zero). Biblioteca de terceiro e arquivo gerado
  são os erros típicos e se descartam à mão.
- **Métrica pelo que virou corte.** Conte os itens do scan que entraram no plano aprovado e as linhas a menos medidas no
  commit, contra os itens que o modelo descartou. Data: três meses depois, ou depois do primeiro diagnóstico que a usou.
- **Saída.** Sai (apague o parágrafo que a chama e a linha no índice) se nenhum diagnóstico a usou até a data, ou se mais
  da metade dos itens dela foi descartada.

**Reescrita de módulo congela a contagem antes de mexer.** Antes de trocar um módulo, registre quantos testes e quantas
checagens ele passa hoje e o tamanho do código. A versão nova só vale se não passar menos que isso: teste a menos ou
checagem que deixou de passar barra a troca. Mede-se por quantas reescritas foram barradas por essa contagem e pelo ganho
em tamanho de código; se em 3 reescritas ela não barrou nada e o registro do tamanho não mudou nenhuma decisão, o
adendo sai. Sem reescrita no dia, o registro diz "prova pendente" e que a primeira reescrita decide.

**Suíte de testes verde se confere com defeito plantado.** Teste passando não prova que o teste pega erro. Uma ferramenta
sem IA troca de propósito um ponto do código por vez (um `>` por `>=`, um `e` por `ou`, um retorno invertido), roda a
suíte e desfaz; o defeito com que a suíte continua verde **sobreviveu**. Custa zero de IA e cerca de 25 segundos de
processador para 30 defeitos numa suíte rápida. Entra no passo de revisão do código, antes de aceitar a entrega.

- **Cada sobrevivente tem destino:** vira correção no teste, ou é descartado porque a troca não muda comportamento.
- **Prova:** num caso real, a suíte verde de um conjunto de regras deixou passar 8 de 30 defeitos plantados, e dois
  viraram teste no mesmo dia.
- **Medida e saída:** sobreviventes que viraram correção de teste contra os descartados, conferidos três meses depois.
  Sai (a ferramenta e todas as linhas que mandam rodá-la) se nenhuma rodada a usou, ou se em 10 rodadas mais de 3/4 dos
  sobreviventes foram descartados.

**Aprovação presa à peça.** Quando um agente publica ou envia algo depois do seu "aprovado", o sim vale para o que
estava na tela naquele momento, e o arquivo pode mudar até a hora do envio. No clique, grave o sha256 do que foi
mostrado; o envio agendado leva essa aprovação junto e **recusa a peça que mudou depois**, que volta para você ver.
Custa zero de IA e nada fixo por sessão.

- **Prova:** testes da tela de aprovação e do envio, mais um ensaio completo com a aprovação numa máquina e o envio em
  outra.
- **Medida:** envios que saíram com a aprovação amarrada, peças trocadas que foram barradas e barradas à toa (mudança
  que você não precisava rever).
- **Saída, três meses depois:** sai (a trava e o registro das peças aprovadas) se nenhum envio a usou, ou se barrou à toa
  mais vezes do que com razão.

**O "não" de um detector se confere onde a coisa pode estar escondida.** Uma varredura que responde "este site não usa
tal marcação" lendo só a página erra quando a marcação é carregada por outro arquivo, um gerenciador ou uma configuração
que a página chama. Antes de usar o "não" numa decisão, a ferramenta lê também essa segunda fonte, quando ela é pública,
e só então responde. Custa zero de IA e nada fixo por sessão. O mesmo vale para "esta dependência não é usada" ou "esta
opção não está ligada".

- **Prova:** em 180 sites já coletados, ler a segunda fonte fez uma marcação passar de 7 para 15 achados e outra de 10
  para 13. A peça entrou com 8 testes, e os 6 defeitos plantados foram todos pegos.
- **Medida:** achados que só apareceram pela segunda fonte e mudaram uma conclusão, e achados desmentidos na conferência.
- **Saída, três meses depois ou após 5 relatórios, o que vier por último:** sai (a ferramenta, o teste e a chamada dela) se não mudou
  nenhuma conclusão, ou se 2 achados foram desmentidos.

**Aviso novo em gancho custa contexto a cada disparo.** Um gancho que confere cada edição de arquivo devolve texto para a
conversa toda vez que acha algo. Ensiná-lo a achar mais um defeito (por exemplo, texto com contraste baixo numa página)
não custa chamada de IA, mas aumenta o que volta: no nosso caso, de cerca de 0,3 KB para até 2,8 KB (uns 700 tokens) por
edição com defeito. Registre esse tamanho junto da mudança, e pese o aviso e a biblioteca que o sustenta em cortes
separados: o aviso pode valer e o leitor pesado que veio com ele, não.

- **Prova:** 10 testes, e nenhum alarme falso em 3 páginas e 17 textos reais.
- **Medida:** defeito corrigido antes de publicar, alarme falso, e quantos achados do gancho viraram correção.
- **Saída, três meses depois ou após 5 páginas, o que vier primeiro:** o aviso sai se 2 forem alarme falso ou nenhum
  virar correção; as bibliotecas de leitura que ele instalou saem se menos de 1 em 5 achados do gancho virar correção.

**Com poucos casos, é direção, não vencedor.** Quando um relatório compara duas opções por custo (2 resultados contra 1,
por exemplo), a diferença ainda pode ser sorte. Deixe essa conta num script, sem IA e sem rede, que responde "ainda não
prova" quando os números não sustentam o veredito, em vez de o modelo decidir de cabeça a cada relatório. Vale também
para o antes e depois das suas próprias mudanças de economia.

- **Prova:** 11 testes, os 11 defeitos plantados foram todos pegos, e um caso real de 2 contra 1 saiu "ainda não prova".
- **Medida:** quantas vezes um "vencedor" virou "direção" num relatório.
- **Saída, três meses depois:** sai (o script, o teste e a chamada dele) se ninguém usou.

**Antes do teste, calcule se ele consegue provar.** A mesma conta roda ao contrário, antes de gastar: quanto cada opção
precisa consumir para a diferença que você espera virar prova. Para custo por resultado, com 95% de confiança e 80% de
chance de detectar, o gasto de **cada** opção é `7,84 × C × (2 − d) ÷ ln(1 − d)²`, em que `C` é o custo atual por
resultado e `d` é a redução esperada (0,30 para 30% mais barato). Com `C` = 40 e `d` = 0,30, dá cerca de 4.200 por opção.
Se o orçamento não alcança, redesenhe o teste (uma diferença maior, menos opções) ou não o proponha; com o gasto fixo, a
conta também responde qual é a menor diferença que ele consegue provar.

- **Prova:** uma simulação confirmou de 70% a 90% de chance de provar com o gasto calculado; 16 testes, e um defeito
  plantado na fórmula foi pego por 3 deles.
- **Medida:** testes redesenhados ou não propostos por causa da conta.
- **Saída, três meses depois:** sai se ninguém usou.

**Nota de auditoria diz quanto foi conferido.** Uma nota única ("o projeto está em 82") esconde o que ninguém conseguiu
olhar. Calcule ao lado a **cobertura**: o peso dos itens que tiveram resposta dividido pelo peso dos itens que se
aplicam, com os mesmos pesos da nota.

| Cobertura | O que se publica |
|---|---|
| 80% ou mais | a nota, com a cobertura ao lado |
| 60% a 79% | a nota marcada como **provisória**, com a lista do que faltou ver |
| menos de 60% | **sem nota**: só o que foi visto, o que falta e como obter |

Falta de acesso nunca vira aprovado nem reprovado: o item sai da nota e conta contra a cobertura. O que não se aplica sai
das duas. Item crítico sem prova abre a lista de prioridades, mesmo com cobertura alta.

- **Medida:** auditorias que saíram "provisória" ou "sem nota".
- **Saída, três meses depois:** sai se ninguém usou.

**Trava que o diff tira se confere primeiro.** Um corte feito para economizar (código, texto, passo do fluxo) pode levar
junto uma proteção. Na revisão, leia **antes as linhas removidas**: para cada trava que a mudança tira, afrouxa, move ou
contorna (login, papel, dono do dado, validação de formato, limite, assinatura, escape, cabeçalho), o que ela garantia, e
isso ainda vale em todo caminho até a operação? Mudou retorno, erro, valor padrão ou tipo: quem dependia do contrato
antigo? Caminho novo para a mesma operação passa pelas travas da rota irmã? Um varredor sem IA marca a trava que sumiu do
arquivo, mas **não vê limite aumentado nem condição invertida**: esses continuam na leitura.

- **Prova:** 12 testes; em 130 commits reais o sinal acendeu em 3, e nos três a função inteira tinha saído junto, sem
  falha.
- **Medida:** trava tirada sem querer e recolocada, contra alarme falso.
- **Saída, três meses depois:** sai se nenhum aviso foi real, ou se mais da metade foi falsa.

**Receita nova em arquivo de referência também tem custo.** Texto que você acrescenta a um documento lido só sob demanda
(uma receita a mais no guia de uma skill, um exemplo, uma seção) não pesa em toda sessão, mas pesa **em toda leitura
daquele arquivo**, mesmo quando a tarefa não usa o trecho: no nosso caso, uma receita de animação (a peça que encaixa numa
estrutura sem atravessá-la) somou cerca de 700 tokens. Não custa chamada de IA; anote esse número junto da mudança.

- **Prova, dizendo o alcance dela:** um teste com os quadros lado a lado, o jeito antigo (a peça atravessa a estrutura num
  dado instante) contra a receita (não atravessa). Se foi só desenho de teste, o registro diz que ainda não há caso real.
- **Medida:** entregas que usaram a receita e correções que a pessoa ainda pediu sobre o defeito que ela deveria evitar.
- **Saída, três meses depois ou após 3 entregas em que ela se aplicaria:** a seção sai se nenhuma a usou, ou se o
  resultado dela foi reprovado.

**Prova antes de registrar.** Toda mudança roda uma vez num caso real antes de entrar no registro, e o resultado vai
junto ("acusou o defeito plantado no teste e ficou calada em 5 casos reais"). Quando a prova não dá para fazer ainda
(depende de um acesso que falta), o registro diz "prova pendente" e o porquê, qual é a fonte provisória (o número tirado
à mão de uma tela, por exemplo) e que o **primeiro caso real** decide: se o resultado sair pior que o de antes, a mudança
sai e volta para análise.

**Meça o desperdício antes de construir a peça.** Antes de criar qualquer coisa para cortar um gasto, meça o tamanho
dele nas transcrições. Se for pequeno (por exemplo, abaixo de 1% do uso daquele tipo de ferramenta na semana), a peça
não se constrói: registre como **medido e descartado**, com o número e o gatilho para reabrir ("reabrir se o
diagnóstico semanal mostrar esse gasto acima de 1% da cota"). Assim a mesma ideia não volta a ser analisada do zero.

O `claude-economia-de-cota` ainda não calcula essas métricas sozinho: até elas virarem ação do catálogo, a conferência
é pela leitura das transcrições na data marcada. Guarde o registro ao lado do estado do diagnóstico (por exemplo, numa
seção "Ações registradas para medir" do seu contrato de eficiência), para que a conferência semanal o encontre.

## Exemplo de relatório

> **EXEMPLO COM NÚMEROS FICTÍCIOS.** Gerado por `npm run exemplo` a partir de sessões inventadas. O relatório completo
> está em [`exemplos/relatorio-exemplo.md`](exemplos/relatorio-exemplo.md) e em HTML em
> [`exemplos/relatorio-exemplo.html`](exemplos/relatorio-exemplo.html).

```text
Em 7 dias você gastou 24,8 milhões de tokens novos em 38 sessões.
O maior vazamento: sessões com mais de 150 respostas, cerca de 8,6% do total.

  1. Sessões com mais de 150 respostas ............ ganho alto, cerca de 8,6%
  2. Contexto reescrito depois de pausa de 1 h+ ... ganho alto, cerca de 6%
     (tarefa em segundo plano 7,2%, você voltou a escrever 3,9%, outra sessão 3%)
  3. Subagentes no modelo mais caro ............... ganho médio, cerca de 3,3%

Ações instaladas (exemplo):
  espera-curta        funcionou e fica ligada   antes 8,1%  depois 1,2%
  subagente-barato    funcionou e fica ligada   antes 58%   depois 19%
  retomada-cara       não ajudou e foi desligada
  compactacao-ociosa  medindo
```

## Todos os comandos

```text
diagnostico   (padrão) mede os últimos 7 dias e grava HTML, Markdown e JSON
instalar      liga as ações seguras neste projeto, com a medida de antes
semanal       mede a semana que fechou, mantém o que economizou, desliga o que não economizou
status        mostra o que está instalado e onde
desinstalar   tira tudo o que o pacote pôs
acoes         lista as ações do catálogo

--projeto <pasta>   projeto alvo (padrão: a pasta atual); no diagnóstico, filtra as sessões dele
--dias <n>          tamanho do período do diagnóstico (padrão 7)
--desde / --ate     período por data (AAAA-MM-DD; --ate é exclusivo)
--saida <pasta>     onde gravar o relatório
--formato html,md,json
--usuario | --compartilhado   escopo da instalação
--acoes a,b         instalar só estas ações
--simular           instalar: mostra o que mudaria, sem gravar
--abrir             abre o relatório no navegador
--config <arquivo>  configuração opcional
```

## Rodar toda semana sozinho (opcional)

macOS e Linux (`crontab -e`), toda segunda às 9h:

```cron
0 9 * * 1 cd /caminho/do/projeto && npx -y github:viniciuscamp0s/spalla-senior-agente-economia-token semanal
```

Windows (Agendador de Tarefas, num terminal):

```powershell
schtasks /Create /SC WEEKLY /D MON /ST 09:00 /TN "Economia de cota" /TR "cmd /c cd /d C:\caminho\do\projeto && npx -y github:viniciuscamp0s/spalla-senior-agente-economia-token semanal"
```

## Configuração (opcional)

Um arquivo `economia-de-cota.config.json` na pasta onde você roda (ou `--config <arquivo>`):

```json
{
  "limiares": { "sessaoLonga": 150, "pausaCacheMin": 60, "saidaGrande": 30000 },
  "gatilhos": { "meu-robo": "^\\[robo\\]" },
  "tokensPorPorcento": 750000,
  "subagentes": { "Explore": "haiku", "general-purpose": "sonnet" },
  "retomada": { "contextoMin": 200000, "paradaMin": 60, "liberarSe": "^\\[robo\\]" }
}
```

- `gatilhos`: se você tem um robô que retoma sessões, dê um nome ao texto que ele manda; a reescrita causada por ele
  aparece separada no relatório.
- `tokensPorPorcento`: quantos tokens novos valem 1% do limite semanal **do seu plano**. A Anthropic não publica esse
  número; para calibrar, anote o percentual de uso no começo e no fim de uma semana e divida os tokens novos do
  diagnóstico dessa semana pela diferença. Com ele, o relatório mostra também a porcentagem do limite.
- `subagentes` e `retomada`: ajustes dos ganchos, gravados junto deles na instalação.

## Perguntas

**Manda alguma coisa para fora?** Não. Não usa rede. Lê os arquivos `.jsonl` que o Claude Code grava em
`~/.claude/projects` (ou em `CLAUDE_CONFIG_DIR`) e grava o relatório no seu disco. O relatório mostra nomes de
arquivo e começo de comando seus: revise antes de compartilhar.

**Por que "tokens novos" e não o total?** Porque reler o cache é quase de graça no limite. O que consome é o contexto
que entra de novo (abrir sessão, reescrever depois de pausa, ler arquivo, saída de ferramenta) e o que o modelo escreve.

**Os ganhos são exatos?** São estimativas com a conta à mostra em cada achado. O peso de cada modelo no limite não é
publicado; onde isso importa, o relatório diz qual suposição usou.

**Posso usar no trabalho, em equipe?** Pode: `instalar --compartilhado` grava na configuração do projeto que vai para o
git. Estado, relatórios e resumos de passagem ficam fora do git (o instalador grava o `.gitignore`).

## Desenvolvimento

```bash
npm test          # testes (node --test), sem dependências
npm run exemplo   # regenera o relatório de exemplo com números fictícios
node ferramentas/varredura.mjs   # varredura de privacidade (e-mail, telefone, caminho pessoal, chave) antes de publicar um fork
```

## Licença e créditos

MIT. Feito por Vinicius Campos ([@viniciuscamp0s_](https://www.instagram.com/viniciuscamp0s_/) no Instagram), a
partir do agente que mede e corta o desperdício de cota no dia a dia dele.
