# Changelog

## 2027-01-01

- README, seção "Mudança que você faz à mão também se mede": quatro acréscimos. Conta, antes do teste, de quanto cada
  opção precisa gastar para provar uma diferença (com a fórmula); nota de auditoria acompanhada da cobertura
  (provisória ou sem nota); revisão que começa pelas travas que o diff removeu, com o limite do varredor; e ferramenta
  que gera produto com os dois custos anotados (por leitura e por peça).

## 2026-12-31

- README, seção "Mudança que você faz à mão também se mede": a conferência de ponteiros mortos passa a olhar também comando
  citado nas regras que não existe mais, e uma conferência nova aproveita o que o fluxo já produz (exemplo: trecho engolido
  em narração), as duas com prova, medida e regra de saída.

## 2026-12-30

- README, seção "Mudança que você faz à mão também se mede": receita acrescentada a um arquivo de referência anota o custo
  por leitura, diz o alcance da prova (teste ou caso real) e tem regra de saída por uso.

## 2026-12-29

- README, seção "Mudança que você faz à mão também se mede": aviso novo em gancho de edição registra quanto texto passa
  a devolver ao contexto, com corte separado para o aviso e para a biblioteca que veio com ele.
- Mesma seção: comparação de custo com poucos casos sai como direção, não como vencedor, calculada por script sem IA.

## 2026-12-24

- README, seção "Mudança que você faz à mão também se mede": o "não" de um detector se confere na fonte onde a coisa
  pode estar escondida (carga indireta) antes de virar decisão, com a prova, a medida e a regra de saída.

## 2026-12-23

- README, seção "Mudança que você faz à mão também se mede": aprovação presa à peça. O aprovado grava o sha256 do que
  estava na tela e o envio agendado recusa a peça que mudou depois, com a prova, a medida e a regra de saída.

## 2026-12-22

- README, seção "Mudança que você faz à mão também se mede": aviso de página que pula mede o deslocamento de layout
  durante a carga (efeito, não a causa provável), aponta o elemento culpado, tem controle positivo e regra de saída.

## 2026-12-16

- README, seção "Mudança que você faz à mão também se mede": suíte de testes verde se confere com defeito plantado
  (ferramenta sem IA troca um ponto do código por vez; sobrevivente vira correção de teste ou é descartado), com a prova
  e a regra de saída.

## 2026-12-15

- README, seção "Mudança que você faz à mão também se mede":
  - varredura sem IA que propõe corte (código sem uso, duplicado, dependência sobrando) se prova com os dois lados
    (trechos achados e arquivos acusados por engano, o certo é zero) e se mede pelos itens que viraram corte no plano
    contra os descartados; sai se ninguém a usou até a data ou se mais da metade foi descartada;
  - reescrita de módulo congela antes a contagem de testes, checagens e o tamanho do código: versão nova que passa menos
    é barrada, e o adendo sai se em 3 reescritas não barrou nada.

## 2026-12-12

- README, seção "Mudança que você faz à mão também se mede":
  - aviso que olha o que a página carrega sai também se mais da metade dos avisos foi ruído (rastreador, extensão), com
    página de controle e caso real como prova;
  - peça de uso raro: custo fixo (descrição da skill em toda sessão) anotado à parte, saída por "nunca usada até a
    data" e por "usada e sem efeito", e ganho esperado declarado quando não há caso real;
  - sinal a favor entra na contagem da regra de saída; ferramenta de pré-varredura com versão nova se atualiza e passa
    nos próprios arquivos; cópia de terceiro fixada fora do repositório registra tamanho, licença e versão.

## 2026-12-07

- README, seção "Mudança que você faz à mão também se mede": exceção à saída por dois lados. Trava sem IA contra a falha
  mais cara fica mesmo calada e só sai por alarme falso; prova com defeito plantado que a checagem antiga deixava passar
  (arquivo de vídeo cortado, com a duração cheia no cabeçalho).

## 2026-12-06

- README, seção "Mudança que você faz à mão também se mede":
  - aviso que não reprova a página também se mede, com controle positivo (defeito plantado que ele acusa, caso real em
    que fica calado) e regra de saída em 5 páginas;
  - medição sem grupo de controle é inconclusiva: a peça fica, a métrica troca por uma que a base ainda tenha (linhas
    por tarefa no git) e a nova data é marcada.

## 2026-12-05

- README, seção "Mudança que você faz à mão também se mede": nova regra da conferência de ponteiros mortos nos arquivos
  de regra (o que conferir, aviso sem bloqueio, onde dá alarme falso, medida e regra de saída).

## 2026-12-03

- README, seção "Mudança que você faz à mão também se mede":
  - conferência automática sai por dois lados: nada do que acusou virou ajuste ou decisão, ou acusou uma entrega
    aprovada sem a mudança; alarme falso em situação planejada ajusta o limiar no mesmo dia;
  - serviço que fica ligado se mede por alerta antecipado, alarmes falsos por semana e teto de recurso, com o jeito de
    desligar anotado e o aviso de segurança do projeto lido antes de seguir;
  - a regra de saída lista a peça e todas as linhas que apontam para ela;
  - mudança com prova pendente anota a fonte provisória e é decidida no primeiro caso real.

## 2026-12-01

- README, seção "Mudança que você faz à mão também se mede", quatro regras novas:
  - mudança que mira qualidade se mede pelas rodadas de retrabalho por entrega, numa data ou depois de N entregas (o que
    vier por último), e sai se o retrabalho não cair ou se o passo nunca achou defeito real em N usos;
  - mudança de custo zero (script, trava) se mede por achado verdadeiro contra alarme falso; falso positivo que barra
    trabalho legítimo se corrige no script no mesmo dia;
  - toda mudança roda uma vez num caso real antes de entrar no registro, com o resultado anotado (ou "prova pendente" e
    o porquê);
  - antes de construir uma peça para cortar um gasto, mede-se o gasto; se for pequeno, a peça fica registrada como
    "medido e descartado", com o número e o gatilho de reabertura.

## 2026-11-26

- README: nova seção "Mudança que você faz à mão também se mede". Toda mudança fora do catálogo de ações (regra no
  `CLAUDE.md`, skill carregada só numa fase, job agendado com IA) nasce registrada com base, métrica, data de
  conferência e regra de saída, incluindo a trava de qualidade (entrega incompleta ou com escopo cortado por causa
  dela = a mudança sai, mesmo que tenha economizado). Peça que roda sozinha e gasta IA se mede contra a própria
  estimativa e um teto por lote, com os limites reduzidos se passar do teto ou não produzir nada.

## 1.0.0 (2026-11-18)

- Primeira versão: diagnóstico semanal do consumo do Claude Code e ações seguras com medida e desfazer.
