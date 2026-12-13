# Jogo de adivinhação

Instituto Reciclar · TripleTen · Sprint 2 · Lógica de programação

O jogador tem seis tentativas para descobrir um número sorteado entre 1 e 100. Cada erro gera uma dica. O jogo verifica o acerto antes de encerrar a última rodada.

## Pseudocódigo

```text
INÍCIO
  secreto ← SORTEAR_INTEIRO(1, 100)
  tentativas ← 0
  acertou ← FALSO

  ENQUANTO tentativas < 6 E NÃO acertou FAÇA
    ESCREVER "Digite um palpite de 1 a 100"
    LER palpite
    tentativas ← tentativas + 1
    SE palpite = secreto ENTÃO
      acertou ← VERDADEIRO
      ESCREVER "Parabéns! Tentativas usadas", tentativas
    SENÃO SE palpite < secreto ENTÃO
      ESCREVER "O número secreto é maior"
    SENÃO
      ESCREVER "O número secreto é menor"
    FIM SE
  FIM ENQUANTO

  SE NÃO acertou ENTÃO
    ESCREVER "O número secreto era", secreto
  FIM SE
FIM
```

## Fluxograma

```mermaid
flowchart TD
  A([Início]) --> B["Sortear um inteiro de 1 a 100 e zerar tentativas"]
  B --> C["Pedir e ler o palpite"]
  C --> D["Somar 1 às tentativas"]
  D --> E{"Acertou?"}
  E -->|Sim| F["Parabenizar e informar tentativas usadas"]
  E -->|Não| G{"Palpite menor que o número secreto?"}
  G -->|Sim| H["Informar que o número secreto é maior"]
  G -->|Não| I["Informar que o número secreto é menor"]
  H --> J{"Usou menos de seis tentativas?"}
  I --> J
  J -->|Sim| C
  J -->|Não| K["Revelar o número secreto"]
  K --> L([Fim])
  F --> L
```

## Casos de teste

| Número secreto | Palpites | Resultado esperado |
| --- | --- | --- |
| 1 | 1 | Acerto na primeira tentativa |
| 42 | 30, 50, 42 | Dicas de maior e menor, acerto na terceira tentativa |
| 100 | 50, 75, 88, 94, 97, 100 | Acerto na sexta tentativa |
| 63 | 20, 40, 60, 70, 65, 64 | Fim após seis erros, com revelação de 63 |
