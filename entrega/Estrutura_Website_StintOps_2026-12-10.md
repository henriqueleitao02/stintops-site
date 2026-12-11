# StintOps — Estrutura do website corporativo (versão de 10/12/2026)

Atualiza `Estrutura_Website_StintOps.md`, que se mantém como registo da versão anterior. Esta versão alinha o site com o protótipo atual: registos de corrida, correções e histórico por piloto. A estratégia e a IA passam a evolução.

Público-alvo: equipas de kart endurance, em especial quem trata dos tempos e da estratégia na box (chefe de equipa, pilotos, responsável de cronometragem).

## 1. Páginas e navegação

| Nível | Página | Ficheiro | Conteúdo |
| --- | --- | --- | --- |
| 0 | Homepage | `index.html` | Hero, estado do produto (disponível / em evolução), problema, quatro capturas reais, como funciona, sobre (resumo), notícias, CTA |
| 1 | Produto | `produto.html` | Funcionalidades com estado (protótipo, experimental, em evolução), capturas, como funciona, roteiro |
| 1 | Sobre nós | `sobre.html` | História, missão, visão, valores, equipa |
| 1 | Notícias | `noticias.html` | Agenda sem datas inventadas e publicações |
| 1 | FAQ | `faq.html` | Produto, dados e cronometragem, demonstração e colaboração |
| 1 | Contactos | `contactos.html` | Formulário (demonstração, colaborar, outro assunto), localização, o que acontece ao pedido |
| 2 | Privacidade | `privacidade.html` | Tratamento efetivo dos dados do formulário |

O cabeçalho e o rodapé são comuns a todas as páginas. O botão do cabeçalho passa a «Pedir demonstração». O rodapé deixou de mostrar o email provisório. O diagrama atualizado está em `sitemap_2026-12-10.svg`; `sitemap.svg` fica como registo da versão anterior.

## 2. Ação principal: «Pedir demonstração»

O utilizador pede para ver o protótipo a funcionar com dados sintéticos. O botão aparece no cabeçalho, no hero, no fim das páginas e leva a `contactos.html#demo`.

Porque mudou:

1. **É o que conseguimos cumprir hoje.** O protótipo ainda não foi testado numa prova real nem com cronometragem real, por isso não prometemos apoio numa prova.
2. **Não exige dados da equipa.** A demonstração usa dados sintéticos, o que baixa a barreira de entrada.
3. **Gera aprendizagem.** Cada demonstração é uma conversa sobre o que falta, que orienta o roteiro.

CTA secundário: «Colaborar», no mesmo formulário, para equipas que queiram ajudar a testar no futuro, sem datas nem condições prometidas. A newsletter foi retirada, porque não existe envio nem cancelamento de subscrição.

## 3. Conteúdos da homepage

- **Hero.** «Cada volta guardada. Cada correção com autor e motivo.» Descreve a receção dos tempos de todos os participantes, as correções sem perder a origem e o histórico por pista, prova e kart. Imagem: captura real do ecrã de uma prova, com dados sintéticos.
- **Estado do produto.** Três cartões: registos da corrida e correção pela equipa (disponíveis no protótipo), apoio à estratégia (em evolução). Nota: a ligação a uma sessão real ainda não foi testada.
- **Problema.** Depois da prova, os dados perdem-se: tempos num lado, correções noutro, sem histórico comparável.
- **Por dentro.** Quatro capturas reais: equipa, prova, voltas e correções, histórico do piloto.
- **Como funciona.** Ligar a prova à fonte, completar e corrigir, consultar o histórico.
- **Sobre.** Projeto de estudantes do Iscte; valores: origem à vista, não inventar dados, decisão da equipa, aprender com quem corre.
- **Notícias.** Três publicações, a mais recente sobre os registos e o histórico.
- **CTA final.** Pedir demonstração, com um quadro «O que ainda não fazemos».

Saíram: testemunhos-modelo, números de destaque sem evidência («8 regras», «0 contas»), agenda de 17/12, programa piloto apresentado como operacional e réplicas dos ecrãs de estratégia.

## 4. Formulário

O formulário envia para a API do StintOps (`POST /api/public/contact/`), que guarda o pedido. A confirmação «Pedido guardado com sucesso.» só aparece depois de a API responder. Em falha, o formulário diz que o pedido não foi guardado e mantém os dados. Em produção, o endpoint fica vazio até a API publicada ter este serviço; até lá, o formulário diz que não está ligado.

## 5. Pendente antes de publicar

- Confirmar o domínio e trocar o marcador `dominio-por-confirmar.invalid` no `sitemap.xml`; voltar a pôr `canonical` e `og:image` com o domínio real.
- Confirmar o email da equipa, se for para mostrar.
- Configurar o `formEndpoint` de produção e `STINTOPS_SITE_ORIGINS` na API.
