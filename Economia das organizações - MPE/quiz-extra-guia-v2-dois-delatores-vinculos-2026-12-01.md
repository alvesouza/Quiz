---
quiz: "Extra · Quiz difícil — Guia 2.0 do jogo com dois delatores e seus vínculos com os seis artigos"
tags:
  estrutura: "Jogo de Sabino, ordem visível, limiar p̄ e estratégias completas"
  cegas: "Versão às cegas: dilema, índice σ*, dominância de risco e previsões"
  lucro: "A hipótese do lucro L e as contabilidades alternativas"
  vinculos: "Como Motta–Polo, Blatter et al., Leslie, Nunes e Marvão–Spagnolo entram no modelo"
---

## estrutura

Q: No jogo com dois delatores com ordem visível, E1 decide na raiz se propõe leniência; se propõe, E2 escolhe entre TCC e ficar de fora; se E1 cala, E2 decide se propõe e, se E2 propõe, E1 escolhe entre TCC e ficar de fora. Os payoffs são $S=L-pK$ (ninguém delata), $F=-\theta RC$ (primeira), $T=-(1-s)M-RC$ (segunda, TCC) e $O=L-K$ (de fora), com $T>O$ e $F\ge S$ sse $p\ge\bar p$. Escrevendo a estratégia de E1 como (raiz; nó do TCC) e a de E2 como (nó do TCC; nó após E1 calar), qual é o equilíbrio perfeito em subjogos quando $p\ge\bar p$?
- E1: (Propõe; TCC) e E2: (TCC; Não propõe), pois o nó de E2 após E1 calar nunca é alcançado e sua ação ali não afeta o equilíbrio
- E1: (Propõe; TCC) e E2: (TCC; Propõe); a ação Propõe de E2 após o silêncio, fora do caminho, é a ameaça que faz E1 propor
- E1: (Propõe; Fica de fora) e E2: (TCC; Propõe), pois E1 propõe no caminho e sua ação no nó do TCC nunca é alcançada
- E1: (Não propõe; TCC) e E2: (TCC; Propõe), pois E1 prefere esperar E2 propor e garantir o desconto $s$ do TCC
<!-- YW5zOjE= -->
> Por indução reversa, quem chega depois faz TCC ($T>O$); após o silêncio de E1, E2 propõe porque $F\ge S$; na raiz E1 compara $F$ com $T$ e propõe, pois $F-T=(1-s)M+(1-\theta)RC>0$. Caminho: $(F;T)$. O nó de E2 "após E1 calar" não é alcançado, mas é a ação ali que sustenta a proposta de E1, a mesma lógica do (Não propõe, Aceita) de Sabino.
> Com (TCC; Não propõe), E2 não joga a melhor resposta num subjogo ($F\ge S$), então o perfil pode ser Nash mas não é EPS. Ficar de fora no nó do TCC dá $O<T$, e um EPS exige melhor resposta também fora do caminho. Esperar dá $T<F$: E1 nunca ganha sendo a segunda.
> Ref: Guia 2.0, §4 passos 2–5 (pp. 8–9); Lecture 04, slide 17; Tadelis (2013), cap. 8

Q: No guia 2.0, o limiar de detecção é $\bar p=(L+\theta RC)/K$, com $K=A+M+2RC+C$; acima dele, delatar primeiro vale mais que calar ($F\ge S$). $L$ é o lucro do cartel, $A$ a sanção administrativa, $M$ a multa, $RC$ a reparação civil simples, $C$ o custo de litígio, $\theta$ a parte de $RC$ paga pela primeira e $s$ o desconto do TCC. Qual mudança reduz a "nota de corte" $\bar p$ para quaisquer valores dos parâmetros?
- Aumentar $s$, pois um TCC mais generoso torna delatar mais atraente e por isso desloca a nota de corte para baixo
- Aumentar $L$, pois um cartel mais lucrativo tem mais a perder com a condenação e por isso delata com menos detecção
- Aumentar $RC$ com $\theta=1$, pois o dano em dobro pesa sobre quem cala, então a nota de corte cai sempre
- Reduzir $\theta$ ou aumentar $A$, $M$ ou $C$: o primeiro reduz o numerador, e os outros só aumentam o denominador $K$
<!-- YW5zOjM= -->
> $\theta$ aparece só no numerador, e $A$, $M$, $C$ só em $K$, então essas mudanças baixam $\bar p$ sem ambiguidade (de $40/66\approx0{,}61$ para $20/66\approx0{,}30$ quando $\theta$ vai de 1 a 0). Com $\theta=1$, $\partial\bar p/\partial RC$ tem o sinal de $K-2(L+RC)=A+M+C-2L$: o limiar só cai se $A+M+C<2L$, ressalva que o registro de alterações acrescentou.
> $s$ não entra em $\bar p$: com ordem visível, ele só muda quanto a segunda paga. $L$ está no numerador, então um cartel mais lucrativo exige mais detecção para delatar. $RC$ aumenta o numerador e o denominador; "sempre" vale só se $A+M+C<2L$, como ocorre com os números do artigo ($26<40$).
> Ref: Guia 2.0, §2 passo 9 (p. 5), §4 passo 3 e tabela da nota de corte (pp. 8–9); Registro de alterações, §1 (p. 1)

Q: No jogo 1 de Sabino, Lara e Sarto (regra atual), a Requerente propõe ou não a leniência e o CADE, vendo a proposta, aceita ou rejeita. Sem acordo, os payoffs (Requerente; CADE) são $(-13;\ 41{,}5)$; com proposta aceita, $(-20;\ 80)$; com proposta rejeitada, $(-13;\ 41{,}5)$. Que perfis são equilíbrios de Nash, e o que sobra eliminando estratégias fracamente dominadas?
- (Não propõe, Aceita) e (Não propõe, Rejeita) são Nash; rejeitar é fracamente dominado para o CADE, e sobra o EPS (Não propõe, Aceita)
- Só (Não propõe, Aceita) é Nash, pois rejeitar seria uma ameaça não crível; a eliminação de dominadas confirma esse perfil
- (Propõe, Aceita) é Nash, pois aceitar é dominante para o CADE; a eliminação de dominadas também deixa esse perfil como solução
- (Não propõe, Rejeita) é o EPS, pois o CADE nunca decide no caminho de equilíbrio; a eliminação de dominadas deixa os dois perfis
<!-- YW5zOjA= -->
> Contra Aceita, a Requerente compara $-20$ com $-13$ e não propõe; contra Rejeita, fica indiferente ($-13$ nos dois casos). Contra Não propõe, o CADE é indiferente. Logo os dois perfis com Não propõe são Nash. Aceitar dá 80 contra 41,5 se houver proposta e empata se não houver, então domina fracamente; eliminado Rejeita, sobra (Não propõe, Aceita), o EPS. O artigo só reconhece os dois Nash no jogo 2.
> Uma ameaça não crível não impede um perfil de ser Nash; ela impede que seja EPS. Com Aceita, propor dá $-20<-13$, então (Propõe, Aceita) não é Nash no jogo 1. A ação do CADE fora do caminho faz parte do EPS, e Rejeita falha nesse subjogo.
> Ref: Guia 2.0, §1.4–1.7 (p. 3), §2 passos 7–8 (p. 4), §5.4 (p. 15); revisão, §1 crítica (f); Sabino et al. (2024), pp. 351–353

## cegas

Q: Na versão às cegas do jogo com dois delatores, as duas empresas decidem ao mesmo tempo; se as duas propõem, cada uma é a primeira com chance $\tfrac12$ e recebe $B=(F+T)/2$. Com imunidade civil ($\theta=0$), $s=40\%$ e os números de Sabino ($p=0{,}5$, $K=66$, $L=20$), tem-se $F=0$, $T=-32$, $S=-13$ e $\bar p=20/66\approx0{,}30$. Como se classifica o jogo?
- Coordenação com dois equilíbrios (silêncio e corrida), pois $(\text{Propõe},\text{Propõe})$ é sempre equilíbrio e $S>B$
- Corrida eficiente: propor é dominante e $(\text{Propõe},\text{Propõe})$ é Pareto superior ao silêncio, pois $B>T$
- Dilema dos prisioneiros: propor é dominante, pois $p>\bar p$, e o resultado $B=-16$ é pior que $S=-13$ para as duas
- Silêncio dominante: como $S>B$, cada empresa prefere calar, e $(\text{Não propõe},\text{Não propõe})$ é o único equilíbrio
<!-- YW5zOjI= -->
> Contra quem propõe, propor dá $B$ e calar $T$, com $B-T=(F-T)/2>0$; contra quem cala, propor dá $F=0$ e calar $S=-13$, pois $p=0{,}5>\bar p$. Propor é dominante, e $B=(0-32)/2=-16<S=-13$: as duas ficam pior que no silêncio. O guia 2.0 só chama o jogo de dilema com as duas condições, $p\ge\bar p$ e $B<S$.
> O silêncio deixa de ser equilíbrio acima de $\bar p$, porque contra o silêncio a outra prefere $F>S$. $B>T$ mostra que a corrida é equilíbrio, não que seja Pareto superior. $S>B$ compara células de colunas diferentes; não diz o que cada empresa prefere contra uma dada ação da outra.
> Ref: Guia 2.0, §4 passos 6–7 (pp. 9–10), §5.1 item 3 (p. 12); Registro de alterações, §1 (p. 1); Tadelis (2013), cap. 3

Q: A versão anterior do guia dizia que "descontos maiores no TCC atrasam os pedidos de leniência"; a versão 2.0 escreve a previsão P1 como "descontos maiores no TCC tornam a corrida para delatar menos provável ($\sigma^*$ sobe)", em que $\sigma^*$ é a probabilidade de a outra delatar que deixa a empresa indiferente entre delatar e calar. Por que a troca?
- Porque os dados do CADE depois das faixas de TCC de 2013 mostraram que os pedidos de leniência não atrasaram de fato
- Porque o jogo tem um só período: $\sigma^*$ mede quanta desconfiança basta para a corrida, e "atrasar" fala do tempo
- Porque $\sigma^*$ cai com $s$, então um desconto maior acelera a corrida em vez de atrasá-la, invertendo a previsão
- Porque Marvão e Spagnolo mostram que descontos generosos geram delações simultâneas, nunca atrasadas, nos experimentos
<!-- YW5zOjE= -->
> O modelo é estático: não há datas, só a escolha simultânea entre propor e calar. Um $s$ maior reduz $E=(F-T)/2$ em $M/2$ e eleva $\sigma^*=N/(N+E)$, ou seja, exige mais desconfiança para a corrida começar. "Atrasar" seria uma afirmação dinâmica, que o guia deixa como extensão ("numa versão dinâmica, a carona viraria a decisão de quando delatar").
> O trabalho é teórico e não testa P1; o guia só sugere como testá-la. $\sigma^*$ sobe com $s$, não cai, e o sinal da previsão não mudou. O survey não é a razão da troca, e ele não sustenta P1 diretamente.
> Ref: Guia 2.0, §4 passos 10–11 (pp. 10–11), §5.3 (p. 15); Registro de alterações, §1 (p. 1)

Q: Na versão às cegas, abaixo do limiar há dois equilíbrios, e a corrida é dominante em risco sse $(F-T)/2>S-F$. Com $\theta=1$, $p=0{,}5$ e os números de Sabino, $S-F=7$, $F=-20$ e $T=-(1-s)M-RC$ com $M=RC=20$. A política de TCC do CADE dá ao primeiro compromissário desconto $s$ entre 30% e 50%. Para que valores de $s$ nessa faixa a corrida é dominante em risco?
- Para nenhum: seria preciso $(1-s)M/2>S-F$, isto é, $s<0{,}3$, abaixo da faixa; o silêncio domina em risco
- Para todos: como $B>T$ para qualquer $s<1$, $(\text{Propõe},\text{Propõe})$ é o equilíbrio dominante em risco
- Só para $s$ perto de 50%, pois um desconto maior aumenta o ganho $E=(F-T)/2$ de delatar junto com a outra
- Só para $s>0{,}4$, pois a partir daí a perda $S-F$ fica abaixo de $(F-T)/2$ e a corrida passa a prevalecer
<!-- YW5zOjA= -->
> Com $\theta=1$, $F-T=(1-s)M$, então $(F-T)/2=10(1-s)$, que supera 7 sse $s<0{,}3$. Na faixa do CADE o silêncio é dominante em risco, no máximo empatando em $s=0{,}3$; com $s=40\%$, $6<7$ e $\sigma^*=7/13\approx0{,}54$. Um TCC mais generoso só afasta a corrida, que é a previsão P1.
> $B>T$ prova que a corrida é equilíbrio, não que domina em risco. Um $s$ maior reduz $E$ em vez de aumentá-lo. $S-F=L-pK+\theta RC$ não contém $s$, então não cai quando o desconto sobe.
> Ref: Guia 2.0, §3.1 (p. 6), §4 passos 8–10 (p. 10); Harsanyi e Selten (1988); Tadelis (2013), cap. 6

## lucro

Q: O guia 2.0 explicita a hipótese herdada de Sabino: quem confessa abre mão do lucro $L$ do ano ($F=-\theta RC$, $T=-(1-s)M-RC$), e quem é condenado sem confessar já o realizou ($S=L-pK$, $O=L-K$), com $K=A+M+2RC+C$. Testa então a alternativa "$L$ só existe se o cartel continuar": $S=(1-p)L-pK$ e $O=-K$. O que muda, segundo o guia?
- Os sinais da estática comparativa se invertem: um $L$ maior passa a reduzir $\sigma^*$, e mais lucro acelera a corrida
- O limiar cai para $\theta RC/K$ e propor fica dominante em qualquer $p$, pois $L$ se cancela de $S-F$
- A condição do TCC passa a depender de $p$, pois $O$ perde $L$ e a segunda só faz TCC se a detecção for alta
- O limiar vira $(L+\theta RC)/(K+L)$, cerca de 0,47 hoje; com $p=0{,}5$ já se delataria, e os sinais não mudam
<!-- YW5zOjM= -->
> $F\ge S\iff -\theta RC\ge(1-p)L-pK\iff p\ge(L+\theta RC)/(K+L)$: $40/86\approx0{,}47$ com $\theta=1$ e $20/86\approx0{,}23$ com imunidade. Como $0{,}5>0{,}47$, a empresa já delataria na regra atual. A condição do TCC, $T\ge -K$, vira $sM+RC+A+C\ge0$ e vale sempre; os sinais de $\sigma^*$ ficam iguais, só a linha do $L$ muda de intensidade ($\partial N/\partial L=1-p$).
> $L$ continua elevando $N=S-F$, então $\sigma^*$ ainda sobe com $L$. O limiar $\theta RC/K$ é o da outra contabilidade, com $L$ em todos os ramos, criticada na revisão. A condição do TCC fica mais fácil, não dependente de $p$, pois o lado de fora perde o $L$.
> Ref: Guia 2.0, §3.2 hipótese 6 e §3.3 (pp. 6–7); revisão, §7 item 1

Q: O guia 2.0 admite que a hipótese de que a empresa condenada sem confessar fica com o lucro $L$ do ano ($S=L-pK$ e $O=L-K$, com $K=A+M+2RC+C$) "é forte e não tem base legal direta". Qual é o argumento legal que o próprio guia dá contra ela?
- A Lei 14.470/22 manda devolver às vítimas o dobro de $L$, então $O$ deveria descontar $L$ duas vezes do condenado
- O art. 86 da Lei 12.529/11 extingue a multa da leniente, então a primeira delatora deveria manter o lucro $L$
- O art. 37 já faz a multa $M\ge L$ devolver a vantagem obtida, então nada na lei garante que o condenado retenha $L$
- O art. 47 exclui da reparação civil quem é condenado sem acordo, então $O$ deveria ser $L-A-M-C$ e não $L-K$
<!-- YW5zOjI= -->
> O art. 37, inciso I, fixa a multa em pelo menos a vantagem auferida, de modo que a lei já "devolve" $L$ por meio de $M$; manter $L$ em $O$ é uma escolha de contabilidade, não uma regra jurídica. Por isso o guia a declara hipótese, a escreve no slide 4 e nos limites, e responde que os sinais não dependem dela, só os limiares.
> A Lei 14.470/22 dobra a reparação civil $RC$, não o lucro $L$. A leniência extingue a punição administrativa, mas a hipótese do guia é que quem confessa perde $L$, não que o mantém. O art. 47 faz o condenado sem acordo pagar $2RC$, que é exatamente o que entra em $K$.
> Ref: Guia 2.0, §3.3 (pp. 6–7), §2 passos 1–2 (p. 4); Lei 12.529/11, arts. 37 e 47; Lei 14.470/22

## vinculos

Q: No jogo às cegas do guia, se as duas empresas propõem, cada uma é a primeira com chance $\tfrac12$. Motta e Polo (1999/2003) analisam restringir o desconto à primeira empresa que revela, que o obtém com chance $1/n$ quando todas revelam, num jogo repetido em que o silêncio se sustenta pelas rendas futuras $(1-p)(\pi_M-\pi_N)$. Como o sorteio do grupo se relaciona com esse artigo?
- É a regra da primeira com $n=2$; mas lá a segunda paga a multa cheia, e no jogo de um período somem as rendas futuras
- É a regra do líder designado de antemão de Motta e Polo, adaptada ao CADE com o sistema de senha e o desconto $s$
- É a multa dividida de Motta e Polo: quando todas revelam, cada uma paga $F/n$, que com $n=2$ dá exatamente $B=(F+T)/2$
- Não tem relação: Motta e Polo dão o desconto a todas as que revelam, e o sorteio vem só de Blatter, Emons e Sticher
<!-- YW5zOjA= -->
> A regra da primeira de Motta e Polo dá o desconto com chance $1/n$ quando todas revelam; com $n=2$ é o sorteio $\tfrac12$. Duas diferenças precisam ser ditas: em Motta e Polo a segunda paga a multa cheia, e o TCC devolve parte do efeito pró-colusão que essa regra eliminava; e, num jogo de um período, as rendas futuras desaparecem, de modo que o modelo trata a corrida após o cartel formado, não sua formação.
> Reservar o desconto a uma empresa designada é outra proposta do artigo, considerada ainda melhor, mas não é o sorteio. Não há divisão da multa: há uma média sobre quem chega primeiro. Motta e Polo analisam e defendem justamente a regra da primeira, então o vínculo existe.
> Ref: revisão, §2 (Extensões e Uso no trabalho); Motta e Polo (1999), pp. 16–17; Guia 2.0, §3.2 hipótese 4 (p. 6)

Q: O guia cita Blatter, Emons e Sticher para a hipótese do sorteio. Nesse artigo, a condenação tem probabilidade $p_i=1-(1-p)(1-\rho_i)$ se só $i$ delata e $p_2$ se ambas delatam, com provas $\rho_a\le\rho_b$, e a multa esperada de cada uma quando as duas delatam é $p_2F/2$. No modelo do grupo, depois de uma delação a outra é condenada com certeza. O que isso implica?
- O grupo herda a assimetria de provas $\rho_a\le\rho_b$, e é ela que gera o limiar $\bar p$ e o índice de confiança $\sigma^*$
- Como $p_a=p_2=1$, a assimetria de provas some; e $B=(F+T)/2$ é a média do sorteio, como $p_2F/2$, agora com o TCC
- Blatter et al. dividem a multa entre as duas delatoras, e por isso $B=(F+T)/2$ é a soma das multas dividida por dois
- Blatter et al. já modelam o desconto da segunda delatora, base direta do TCC, e o grupo só troca a multa pelo dano civil
<!-- YW5zOjE= -->
> Com condenação certa após uma delação, $p_i=p_2=1$: as provas parciais deixam de importar, e o jogo do grupo é o caso de prova perfeita do qual o artigo se afasta. $p_2F/2$ não divide a multa: é a média entre pagar zero (primeira) e $p_2F$ (segunda, sem desconto na regra americana). Com o TCC, a média passa a ser entre $F$ e $T$, o $B$ do guia.
> $\bar p$ e $\sigma^*$ vêm de $L$, $K$, $\theta$ e $s$, não de provas assimétricas. A multa esperada é uma média sobre o sorteio, não uma divisão. O artigo nunca modela desconto para a segunda; a nota 11 só distingue acordo com confissão (settlement) de leniência.
> Ref: revisão, §3 (Modelo, crítica (f), Uso no trabalho); Blatter, Emons e Sticher (2017), pp. 8–10; Guia 2.0, §3.2 hipótese 4 (p. 6)

Q: O guia usa Nunes (2016) para justificar "olharmos só para o CADE". Nunes compara a leniência do CADE com a da CGU e usa um jogo bayesiano em que a líder do cartel tem custo de expansão alto com probabilidade $1/3$, concluindo que a leniente potencial deve sair do cartel. Que papel o artigo pode ter no trabalho?
- Fornecer o jogo bayesiano cujo prior $1/3$ calibra o índice de confiança $\sigma^*$ do modelo com dois delatores
- Mostrar que na esfera civil "não há falar em jogo", o que justifica tratar a parte $\theta$ do dano como exógena
- Dar ao grupo a comparação CADE–CGU como um jogo resolvido em variáveis, que o modelo replica com duas empresas
- Justificar o foco no CADE, cuja leniência protege na esfera penal; e, como teoria, servir de contraexemplo
<!-- YW5zOjM= -->
> Só a leniência do CADE suspende a prescrição, impede a denúncia e extingue a punibilidade penal (art. 87), daí o foco. Como teoria, Nunes tira uma regra geral de um exemplo numérico: permanecer passaria a compensar com prior do tipo de custo alto acima de $1/2$, e o resultado vem do $1/3$, não da lei. O grupo evita isso resolvendo o jogo em variáveis.
> O $\sigma^*$ sai da indiferença entre payoffs do CADE, não de um prior sobre custos. A afirmação sobre a esfera civil era fraca em 2016 (a solidariedade liga as empresas) e foi superada pela Lei 14.470/22. A comparação CADE–CGU é análise jurídica de dominância, não um jogo resolvido.
> Ref: revisão, §5 (Método, críticas (b) e (e), Uso no trabalho); Nunes (2016), pp. 151–158; Guia 2.0, §5.3 (p. 14)

Q: Na seção 1.9, o guia 2.0 diz que Leslie (2006) lista como custos de confessar "perda dos lucros do cartel, reparação civil, exposição penal, processos em outros países e reputação", e que daí sai a variável $RC$ de Sabino et al. Qual leitura é fiel a Leslie?
- Está correta: Leslie inclui a exposição penal, e Sabino et al. a usam para justificar $RC$ e as sanções a pessoas físicas
- Leslie lista apenas a reparação civil como custo de confessar, de modo que $RC$ é o único acréscimo ao dilema clássico
- Leslie cita lucros, ações de dano, valores mobiliários, processos no exterior e reputação; a exposição penal vem de Sabino
- Leslie conclui que esses custos tornam confessar dominante, de modo que a lista só reforça o dilema dos prisioneiros
<!-- YW5zOjI= -->
> Os custos de Leslie (pp. 458–460) são a perda dos lucros e de cartéis futuros, ações privadas de reparação, responsabilidade pela legislação de valores mobiliários, processos em outros países, o transtorno do processo e a reputação. A "exposição a persecução por crimes conexos" é atribuída a Leslie por Sabino et al. (p. 343), e o guia herdou o deslize. A ligação com $RC$ continua válida pelas ações de dano.
> A lista tem vários custos além do dano civil. Com eles, a Tabela 3 de Leslie vira coordenação (caça ao cervo), não dilema: confessar deixa de ser dominante, e ele diz que a desconfiança "não pode criar um verdadeiro dilema dos prisioneiros" (p. 471).
> Ref: Leslie (2006), pp. 458–461, 471; revisão, §1 crítica (c), §4 crítica (e); Guia 2.0, §1.9 (p. 4)

Q: Marvão e Spagnolo (2016) relatam o experimento de Hinloopen e Soetevent (2008a): numa versão "explorável" do programa, em que ambas recebem 90% de desconto se delatam juntas, 70% dos pares delataram juntos e o bem-estar caiu. A previsão P1 do guia diz que descontos maiores no TCC tornam a corrida menos provável. Como esse resultado se relaciona com P1?
- Confirma P1: com desconto generoso para a segunda, os pares adiaram as delações até a autoridade abrir a investigação
- Vai no sentido oposto: generosidade gerou delação conjunta, um canal de exploração ex ante que o jogo de um período não tem
- É irrelevante para P1, pois o experimento só dava imunidade à primeira e nada à segunda, como a regra americana
- Confirma P2: com detecção acima de meio, o dano em dobro acelerou as delações dos pares nos tratamentos explorados
<!-- YW5zOjE= -->
> No experimento, a generosidade com quem chega junto produziu delações simultâneas e menos bem-estar: as empresas coludem e delatam juntas para colher o desconto, o risco de exploração que o survey usa contra programas generosos. Esse canal é ex ante (formação do cartel), ausente num jogo de um período; por isso P1 deve ser apresentada como resultado do modelo do grupo, não do survey.
> O experimento não mede atraso nem envolve a abertura de investigação nesse sentido. A versão explorável dava 90% a ambas, e o outro experimento dos mesmos autores (2008b) dava 50% à segunda, então não é "nada à segunda". O experimento não tem reparação civil nem dano em dobro, logo nada diz sobre P2.
> Ref: Marvão e Spagnolo (2016), pp. 20–21, 27 (páginas do PDF); revisão, §6 (Experimentos, Uso no trabalho); Guia 2.0, §4 passo 11 (p. 11)
