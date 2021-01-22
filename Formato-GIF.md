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

## Mais de uma afirmação correta

Exemplo em que duas afirmações são corretas:

```
::NUMQUESTAO::[html]Exemplo de questão com mais de uma alternativa correta. {
~%50%Esta alternativa vale 50 por cento da questão.
~%50%Esta alternativa vale 50 por cento da questão.
~Esta alternativa está incorreta.
~Esta alternativa está incorreta.
}
```

Exemplo em que quatro afirmações são corretas:

```
::NUMQUESTAO::[html]Exemplo de questão com mais de uma alternativa correta. {
~%25%Esta alternativa vale 25 por cento da questão.
~%25%Esta alternativa vale 25 por cento da questão.
~%25%Esta alternativa vale 25 por cento da questão.
~%25%Esta alternativa vale 25 por cento da questão.
~Esta alternativa está incorreta.
~Esta alternativa está incorreta.
~Esta alternativa está incorreta.
~Esta alternativa está incorreta.
}
}
```

## Associação 

```
::NUMQUESTAO::[html]Exemplo de questão de associação. Neste exemplo o aluno deve associar um esta à sua sigla. {
=Amazonas -> AM
=São Paulo  -> SP
=Bahia  -> BA
=Minas Gerais  -> MG
}
```


## Dissertativa

```
::NUMQUESTAO::[html]Exemplo de questão dissertativa:{}
```

## Resposta curta

```
```

## Verdadeiro ou Falso

 

 