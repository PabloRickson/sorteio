# Contexto — Sistema de Sorteio

## Estado atual
Versão 1.3.0. Um único arquivo (`index.html`), sem servidor nem banco de dados.

## Feito
- Modos Números e Nomes, múltiplos sorteados, opção sem repetição, histórico
- Palco com cortinas, roleta de 3 posições, tambores e confete

## Falta (ideias, não solicitadas)
- Salvar histórico (localStorage ou PHP/MySQL)
- Remover o ganhador da lista nos próximos sorteios
- Identidade visual do cliente

## Decisões técnicas
- HTML, CSS e JavaScript puros
- `crypto.getRandomValues` com rejeição de sobra, em vez de `Math.random`

- A animação é só visual: o resultado é sorteado antes dela

## Regras de negócio
- Intervalo inclui os dois extremos e aceita negativos
- Mínimo de 2 nomes; linhas vazias são ignoradas
- Nomes repetidos contam como entradas separadas (mais chances)
- "Não repetir" vale por posição e só dentro do mesmo sorteio

## Fluxo
Escolher modo → preencher → Sortear → luzes apagam → palco se aproxima → cortinas abrem → pausa 0,5 s → giro (5 s) → vencedor (3 s) → fade-out → volta à tela com resultado e histórico

Com vários sorteados, a roleta para no primeiro e o palco lista todos.

## Por onde começar
Abrir `index.html` no navegador e definir o próximo ajuste.

## Em aberto
- O sorteio precisa de registro permanente ou auditoria (backend)?
