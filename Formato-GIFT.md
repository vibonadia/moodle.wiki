GIFT é um formato de arquivo que permite a criação de várias perguntas para serem importadas no moodle de forma simples e prática. A seguir estão alguns exemplos de sintaxe para criação de questões.

## Apenas uma alternativa correta

```
::NUMQUESTAO::[html]Exemplo de questão com apenas uma alternativa correta: {
~Alternativa incorreta 1.
~Alternativa incorreta 2.
~Alternativa incorreta 3.
=Alternativa correta.
}
```
![](https://github.com/vibonadia/moodle/blob/main/figuras-gift/1-alternativa-correta.png)

## Mais de uma afirmação correta

Exemplo em que duas afirmações são corretas:

```
::NUMQUESTAO::[html]Exemplo de questão com mais de uma alternativa correta. {
~%50%Esta alternativa vale 50 por cento da questão.
~%50%Esta alternativa vale 50 por cento da questão.
~%-50%Esta alternativa está incorreta (50% de desconto na nota).
~%-50%Esta alternativa está incorreta (50% de desconto na nota).
}
```
![](https://github.com/vibonadia/moodle/blob/main/figuras-gift/2-opcoes-corretas.png)

Exemplo em que quatro afirmações são corretas:

```
::NUMQUESTAO::[html]Exemplo de questão com mais de uma alternativa correta. {
~%25%Esta alternativa vale 25 por cento da questão.
~%25%Esta alternativa vale 25 por cento da questão.
~%25%Esta alternativa vale 25 por cento da questão.
~%25%Esta alternativa vale 25 por cento da questão.
~%-25%Esta alternativa está incorreta (25% de desconto na nota).
~%-25%Esta alternativa está incorreta (25% de desconto na nota)..
~%-25%Esta alternativa está incorreta (25% de desconto na nota).
~%-25%Esta alternativa está incorreta (25% de desconto na nota).
}
```
![](https://github.com/vibonadia/moodle/blob/main/figuras-gift/4-opcoes-corretas.png)

## Associação 

```
::NUMQUESTAO::[html]Exemplo de questão de associação. Neste exemplo o aluno deve associar um esta à sua sigla. {
=Amazonas -> AM
=São Paulo  -> SP
=Bahia  -> BA
=Minas Gerais  -> MG
}
```
![](https://github.com/vibonadia/moodle/blob/main/figuras-gift/associacao.png)

![](https://github.com/vibonadia/moodle/blob/main/figuras-gift/associacao-2.png)

## Dissertativa

```
::NUMQUESTAO::[html]Exemplo de questão dissertativa:{}
```

## Resposta curta

```
::NUMQUESTAO::[html]Exemplo de questão resposta curta. {=Resposta esperada. =resposta esperada}
```

![](https://github.com/vibonadia/moodle/blob/main/figuras-gift/resposta-curta.png)

## Verdadeiro ou Falso

Exemplo em que a afirmação é verdadeira:
```
::NUMQUESTAO::[html]Este é um exemplo de questão de V ou F, e a afirmação é verdadeira.{T}
```

Exemplo em que a afirmação é falsa:
```
::NUMQUESTAO::[html]Este é um exemplo de questão de V ou F, e a afirmação é falsa.{F}
```
![](https://github.com/vibonadia/moodle/blob/main/figuras-gift/V-ou-F.png)
 
## Referências
1. [GIFT format](https://docs.moodle.org/310/en/GIFT_format)
2. [Importando arquivos no formato "GIFT"](https://unasus.moodle.ufsc.br/help.php?module=quiz&file=formatgift.html)