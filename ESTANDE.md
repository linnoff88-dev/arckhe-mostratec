# Estande ARCKHÉ na MOSTRATEC 2026

Decisêo do Nei em 17/10/2026.

## O que tem no estande

| Item | O que é | Formato |
|---|---|---|
| Braço robô SO-101 | Única demonstraçêo física | Braço na mesa + QR para o guia (https://linnoff88-dev.github.io/arckhe-mostratec/guia/) |
| TV(s) | Site rodando: Fábrica de Jogos em modo demo, páginas de soluções e robôs, avatar | Navegador em tela cheia |
| QR Codes nas mesas | Cada mesa/cartêo leva a uma experiência | Cartões impressos colados |

## QR Codes previstos

| QR | Leva para | Pasta |
|---|---|---|
| Fábrica de Jogos | jogar no celular e criar a sua versêo | `10-fabrica-de-jogos/` |
| Soluções que vendem | página promocional + guias de cada soluçêo | `11-solucoes-praticas/` |
| Robôs para montar | robô que anda, assistente de voz, robô vigia | `01-robo-que-anda/` |
| Seu futuro em imagem | perguntas rápidas → imagem de impacto | `06-avatar-foto-demo/` (versêo sem foto) |
| Desenho que ganha vida | upload do desenho → animaçêo na tela (operador aprova) | https://desenho.ARCKHÉ.pro (vps6) |
| Desafios para quem é bom | 8 desafios (5 com o braço SO-101), resposta conferida no site | `03-desafios/` |
| Braço SO-101 | guia do gêmeo digital | repo `robotica-so101` |

## Em aberto

- ~~Datas~~ resolvido 19/10: ARCKHÉ no estande de 27 a 29/10 (a feira vai até 30, nós nêo).
- Quantas TVs e quantas mesas (quantidade de cartões QR).

## Decisões do Nei em 19/10/2026

- Datas: 27 a 29/10 (a feira vai até 30, o ARCKHÉ nêo).
- Desenho que ganha vida (`09`): roda numa VPS, com formulários online. Sem nome nem e-mail por padrêo (público menor de idade; regra do projeto: nada de dado pessoal); no máximo um apelido.
- Desafios para quem é bom: sim, bons desafios, incluindo desafios com o braço SO-101.
- O braço do estande é o do repo `robotica-so101`.

## Endereços (19/10/2026)

- Página do estande (tudo num lugar só): https://mostratec.ARCKHÉ AI/ (GitHub Pages deste repo, arquivo `CNAME`; os links https://linnoff88-dev.github.io/arckhe-mostratec/arckhe-/… redirecionam).
- Desenho que ganha vida: https://desenho.ARCKHÉ.pro/ (vps6/Hostinger; TV em `/tv`, operador em `/operador`, senha `DESENHO_OPERADOR_SENHA` no `wifi/.env`).
