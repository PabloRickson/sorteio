# Changelog

## [1.3.0] - 2026-12-07
### Adicionado
- Entrada em cena: luzes apagam, palco se aproxima e cortinas abrem
- Pausa de meio segundo antes do giro
- Fade-out do palco de volta ao sistema

## [1.2.0] - 2026-12-07
### Adicionado
- Palco em tela cheia com cortinas presas nas laterais
- Roleta vertical com 3 posições (anterior, escolhido, próximo), 5 segundos
- Som de tambores e prato (Web Audio), com opção para desligar

### Alterado
- Após o resultado, o palco fica 3 segundos e volta à tela do sistema, que registra o histórico
- Substitui a roleta simples da 1.1.0

## [1.1.0] - 2026-12-07
### Adicionado
- Animação de suspense: roleta desacelerando, brilho pulsante e tambor
- Revelação com efeito de zoom e confete

### Alterado
- Campos e botões ficam bloqueados durante a animação

## [1.0.0] - 2026-12-07
### Adicionado
- Sorteio numérico com intervalo definido pelo usuário
- Sorteio por nomes (um por linha), com contador
- Escolha da quantidade de sorteados (até 1000)
- Opção de não repetir resultados no mesmo sorteio
- Aleatoriedade com `crypto.getRandomValues`, sem viés
- Histórico na tela, com data e hora
- Validação de entradas e layout responsivo
