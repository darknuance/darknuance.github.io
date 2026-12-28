+++
authors = ["Samuel Rodrigues"]
title = "Website no GitHub Pages"
date = "2026-06-27"
description = "Como eu criei este website"
tags = [
    "linux",
    "ci-cd",
    "github-pages",
    "cloudflare",
    "hugo",
]
+++

O primeiro projeto a ser destacado neste site é, bem... o próprio site.
Originalmente, decidi configurar uma página web do zero para aprender mais sobre fluxos de trabalho de produção em Linux.
Este é um projeto prático para me forçar a travar em problemas e solucioná-los.
Aqui estão alguns dos problemas que encontrei e como os resolvi:

# Onde hospedar o website
Eu tenho outro projeto em que reaproveito meu antigo laptop gamer como um homelab, mas não é isso que está sendo usado aqui.
Eu sabia que, para um site voltado ao público, queria algo isolado e mais confiável do que um dispositivo doméstico (que depende da estabilidade da minha energia elétrica e da conexão de internet), então decidi começar com uma VPS na nuvem.

No começo, tinha decidido usar a Hetzner pelo custo-benefício, mas configurar uma conta foi um pesadelo e o sistema deles simplesmente não quis verificar minha identidade. Fiquei brevemente na DigitalOcean, onde aprendi a configurar um host Linux e protegê-lo para a web pública. Hoje em dia, uso o GitHub Pages com GitHub Actions, assim qualquer alteração no site pode ser enviada e compilada automaticamente graças à magia do CI/CD.

# Adicionando DNS da Cloudflare
Depois que a hospedagem estava estável e configurada, adicionei meu domínio samuelrodrigues.com à minha conta na Cloudflare para configurar os registros DNS.
A Cloudflare foi a escolha óbvia aqui porque o plano gratuito deles é extremamente generoso.
Criei os registros A apontando meu domínio para o GitHub, além dos registros TXT e CNAME, mas como o Pages já cuida do HTTPS, deixei os registros configurados apenas como DNS (DNS only).

# Criando o conteúdo do site
Com a infraestrutura básica configurada e funcionando, eu já tinha uma página HTML vibe-coded como placeholder, mas sabia que precisava fazer algo melhor.
Meu objetivo era evitar gastar tempo aprendendo desenvolvimento web completo, já que isso não está dentro do meu foco. Ao mesmo tempo, queria algo eficiente e seguro — então escolhi o [Hugo](https://gohugo.io/).

O Hugo é incrível para criar um site: você baixa, cria um diretório, inicializa um repositório e adiciona um tema. A partir daí, é só editar com o seu próprio conteúdo. Isso também me ajudou a entender melhor como o Git funciona e como manter um repositório, algo essencial para o meu site.
