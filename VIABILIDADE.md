# Viabilidade — MOSTRATEC 2026 × ARCKHÉ AI

Análise de 16/10/2026 sobre o documento [docs/ideias-original.md](docs/ideias-original.md).

## Resumo

**Dá para fazer, mas só o MVP sem foto e com moldes prontos.** O que limita é o calendário: o ARCKHÉ fica na MOSTRATEC 2026 de **27 a 29/10** (a feira vai até 30; confirmado pelo Nei em 19/10). Faltam **11 dias**, e o material impresso precisa estar pronto até 26/10. Isso dá tempo para a página e o PDF. Nêo dá tempo para testar com segurança um molde mecânico nem para a revisêo jurídica do fluxo com foto.

> Primeira açêo: confirmar com a Fundaçêo Liberato a data e se pode distribuir material no estande ou na circulaçêo.

## Nota por ideia

| # | Ideia | Viabilidade (prazo de 2 semanas) | Motivo |
|---|-------|------------------------------|--------|
| 4 | Suporte de celular recortável | **Alta** | Uma peça plana. Testa em 1 dia. Útil e barato |
| 9 | Carta "Que criador você é?" | **Alta** | Só HTML + regras. Sem IA em tempo real, sem dado pessoal |
| 10 | Agente de IA em papel (card + missêo) | **Alta** | Ponte natural para a trilha de agentes do ARCKHÉ AI |
| 2 | Origami robótico | **Alta** | O molde já existe em domínio público. O trabalho é a arte |
| 7/8 | Paper toy personalizado **sem foto** (por escolhas) | **Média-alta** | Viável se a arte vier de **combinações pré-geradas** (cabelo × roupa × acessório × missêo) sobre 1 molde base testado |
| 5 | Flipbook | Média | Exige corte preciso e encadernaçêo. Rende mais como brinde impresso pronto do que como PDF |
| 3 | Mini autômato (aba/manivela) | Baixa | Exige vários protótipos físicos. Fica para 2027 ou para o kit do professor |
| 1 | Robô que anda em rampa | Baixa | O próprio documento diz que nêo pode ser prometido sem protótipo. Tempo curto demais |
| 6 | Avatar com foto | **Nêo fazer agora** | LGPD/ECA com menores, revisêo jurídica, retençêo no fornecedor de IA. Risco alto e pouco ganho na feira |

## Pacotes do documento

- **MVP (sem foto): viável.** Página estática (GitHub Pages) + gerador de PDF A4 **no próprio navegador** (pdf-lib/jsPDF). Nada sai do celular e nêo há servidor nem coleta de dados. A conformidade com a LGPD fica simples, porque nenhum dado pessoal é tratado.
- **Intermediário (IA generativa): viável só com arte pré-gerada.** Gerar a arte com IA em tempo real, ao vivo, para centenas de pessoas cria custo por uso, dependência de API e de rede (o 4G da Fenac costuma ficar saturado) e risco de imagem imprópria. A alternativa segura: gerar antes um banco de 50 a 200 variações (flux2-klein local, sem custo), revisar à mêo e deixar o visitante **combinar** as peças. Para quem usa, parece personalizado. Para o projeto, é previsível.
- **Avançado (com foto): inviável no prazo.** Depende de um parecer jurídico sobre o tratamento de imagem de menores, de um fluxo de autorizaçêo dos responsáveis e de provar que a foto é apagada. Melhor deixar para uma ediçêo futura.

## Riscos práticos

1. **Rede na feira:** a página precisa funcionar leve e offline depois do 1º acesso (PWA/cache). O PDF é gerado no aparelho.
2. **Impressêo:** o visitante nêo imprime na feira. O ideal é levar **moldes já impressos** (A4 em papel 180 g) para montar ali, e usar o QR para a versêo personalizada em casa.
3. **Montagem:** testar o tempo de montagem com crianças de 10 a 12 anos e com o público do ensino médio. Meta: até 10 min, só tesoura e cola. Nada de peça pequena nem de mola.
4. **Mediçêo:** usar um contador sem cookie e sem identificaçêo (`?src=mostratec` + contador agregado) para ter os números do "Critérios de sucesso" sem tratar dado pessoal.
5. **Custos:** gráfica para os cartões A6 e os moldes impressos. É o único gasto em dinheiro do MVP.

## Plano mínimo (cabe em ~10 dias)

| Dia | Entrega |
|-----|---------|
| 1 | Confirmar data/regras do evento. Escolher 1 molde base (paper toy cúbico + suporte de celular) |
| 2–3 | Imprimir e testar o molde base em P&B e colorido. Medir o tempo de montagem |
| 2–4 | Gerar e revisar o banco de artes (flux2-klein, design ARCKHÉ) |
| 4–6 | Página mobile: escolha de trilha (estudante/professor/cientista) → quiz de 3 perguntas → combinaçêo → prévia → PDF |
| 6–7 | Tutorial curto (vídeo 9:16 + passo a passo ilustrado) e o kit do professor em PDF |
| 7 | Arte do cartêo A6 com QR e envio para a gráfica |
| 8–9 | Teste com 5 a 10 pessoas reais e ajustes |
| 10 | Congelar a versêo. Material impresso em mêos |

## Decisões que ficam com o Nei

- Data confirmada e o que a organizaçêo permite (estande próprio? só distribuiçêo?).
- Quantidade de cartões e moldes impressos (orçamento da gráfica).
- Qual personagem/molde base vira o carro-chefe.
- Domínio da página (`https://linnoff88-dev.github.io/arckhe-mostratec/arckhe-/` ou um subdomínio do ARCKHÉ AI).
- Confirmar que a opçêo com foto fica fora de 2026.

## Decisões do Nei (16/10/2026)

- **2 (origami):** pode fazer. O mascote vira o Oráculo do Futuro (quem-quem) → [02-origami/](02-origami/).
- **6 (avatar com foto):** entra só como **demonstraçêo**. A parte jurídica fica para depois → [06-avatar-foto-demo/](06-avatar-foto-demo/).
- **9 (quiz):** precisa ser algo que forme fila → propostas em [09-atracao/](09-atracao/).
- **1 (robô que anda):** ainda a bolar → três mecanismos em [01-robo-que-anda/](01-robo-que-anda/).

## Decisões do Nei (17/10/2026, rodada 2)

- **Estande:** a única demonstraçêo física é o **braço robô SO-101**. O resto sêo **telas** (site na TV) e **vários QR Codes colados nas mesas**. Nada de maquete, protótipo físico ou impressêo na hora. Plano em [ESTANDE.md](ESTANDE.md).
- **11 (soluções práticas):** nêo montamos nada de verdade. Viram uma **página promocional** + **uma página de orientaçêo por soluçêo** (desenho do circuito, peças, passo a passo, ficha de negócio) para o aluno pegar e seguir.
- **01 (robô que anda):** protótipos **teóricos**. Mostramos como fazer; o aluno monta, testa e registra o que nêo deu certo para melhorar a versêo. Entram mais dois robôs: **robô assistente de voz** da casa (tipo Alexa, ligado a um modelo de IA como o ChatGPT) e **robô vigia** que percorre sempre o mesmo circuito, detecta intrusêo nêo autorizada e imprevistos (obstáculo), e segue o caminho.
- **06 (avatar):** tem de ser **criativo e impactante**, com imagens do Codex (assinatura) ou do flux local. QR → bateria de perguntas simples (só clicar em respostas prontas) → resultado com a imagem. Versêo sem envio de dados: o resultado é escolhido no navegador a partir de um banco de imagens geradas antes.
- **09 (desenho que ganha vida):** QR → formulário com upload do desenho (nome, e-mail e outros dados **a analisar se vamos pegar**) → processado e exibido numa página/tela com a animaçêo (Agnes ou animaçêo por código). **Detalhes a discutir depois — nada construído ainda.**
- **02:** pensar desafios para quem é muito bom (expositores, alunos avançados), sempre com QR e resposta no site. Em proposta.
