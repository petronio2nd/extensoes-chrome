# Política de privacidade

Vale para as extensões **Salvar post** e **3visão · trava de pagamento**, publicadas na Chrome Web Store (a trava também no Edge Add-ons).

Última atualização: 27/12/2026.

## Resumo

Nenhuma delas envia, vende ou guarda em servidor nosso os dados de quem usa. O que elas leem é tratado no próprio navegador.

## O que cada extensão lê, e para quê

- **Salvar post** lê o post que você pede para salvar (no Instagram, no LinkedIn, no TikTok, no Facebook ou no Reddit) pela própria página da rede, com a sua sessão, e grava o texto, as fotos, os vídeos, a legenda e, no Reddit, os comentários mais bem votados na sua pasta de downloads. No Facebook, quando o feed mostrou só a foto pequena, pode abrir a página da foto numa aba em segundo plano por alguns segundos, para pegar a original. Guarda no Chrome só a pasta escolhida nas opções e o caminho do último post salvo. Se a sincronização do Chrome estiver ligada, o próprio Chrome leva a pasta escolhida para os seus outros computadores, pela sua conta Google; o caminho do último post fica só naquele computador.
- **3visão · trava de pagamento** é uma ferramenta interna da 3visão e só roda nas páginas dos sistemas de vistoria Qualit e SisVistorias.
  - **O que lê:** quando alguém pede para finalizar um laudo (ou, na Qualit, mandá-lo para análise), ela consulta esse laudo na API do próprio sistema, com a sessão de quem está usando. Confere a forma e a situação do pagamento, o valor e o tipo do serviço, o nome do cliente ou solicitante, o CPF ou CNPJ do cliente e o parceiro comercial. No SisVistorias, lê também a identificação do acesso em uso (nome e unidade), para saber qual é a unidade.
  - **O que faz com isso:** compara com a tabela de preços. Se algo não confere, o laudo não é finalizado e aparece um aviso na tela. Ela não altera os dados do laudo, não guarda o que leu dele e não o envia a outro lugar: a consulta fica na memória da página.
  - **A tabela de preços:** é baixada de um arquivo da 3visão hospedado no GitHub (gist.githubusercontent.com), quando o navegador ou uma página desses sistemas abre. Nenhum dado do laudo ou de quem usa vai nesse pedido; como em qualquer acesso a um site, o GitHub recebe o endereço IP. Ficam guardadas no navegador só a última tabela, que traz preços e a identificação de clientes e parceiros, e a hora da última busca.

## O que não fazem

- Não têm servidor próprio, análise de uso, anúncios nem rastreamento.
- Não leem senhas, mensagens nem páginas de outros sites.
- Não compartilham nem vendem dados a terceiros.

## Contato

Pelo e-mail de contato da página da extensão na Chrome Web Store (ou no Edge Add-ons).
