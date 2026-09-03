+++
authors = ["Samuel Rodrigues (dark_nuance)"]
title = "Projeto de Portfólio: Infraestrutura de Website"
date = "2026-06-27"
description = "Como eu criei este website"
tags = [
    "sysadmin",
    "nginx",
    "cloudflare",
    "ubuntu",
	"hugo",
]
+++

O primeiro projeto a ser destacado neste site é bem... o próprio site.
Eu tinha originalmente decidido configurar uma página web do zero para aprender mais sobre fluxos de trabalho de produção em linux.
Este é um projeto prático para me forçar a ficar preso em problemas e solucioná-los.
Aqui estão alguns dos problemas que encontrei e como os resolvi:

### Onde hospedar o website
Eu tenho outro projeto em que reaproveito meu antigo laptop gamer como um homelab, mas não é isso que está sendo usado aqui.
Eu sabia que, para um site voltado ao público, eu queria algo isolado e mais confiável do que um dispositivo doméstico (que depende da estabilidade da minha eletricidade e conexão de internet),
então decidi usar uma VPS na nuvem.

No começo, eu tinha decidido usar a Hetzer por causa do seu custo-benefício, mas configurar uma conta foi um pesadelo, e o sistema deles simplesmente não quis funcionar
na verificação da minha identidade. Acabei ficando com a DigitalOcean, já que eles têm um plano barato de 4$ (mais do que suficiente para um site), e um crédito grátis de 5$ para novas contas.
No geral funciona bem e o painel deles é fácil de operar.

### Protegendo meu host
Depois que eu já tinha um VPS, o Ubuntu me pareceu a escolha lógica. Escolhi o 24.04, já que o 26.04 ainda não tinha recebido o primeiro point release, e eu não estava disposto a arriscar problemas de estabilidade, especialmente por causa do recém-chegado kernel 7.0.

A primeira coisa que fiz foi instalar atualizações, e alterar o hostname para incluir meu domínio.
Depois, adicionei um usuário não-root com `adduser` , e dei permissões sudo para ele com `usermod -aG sudo`.
Por fim, ajustei `/etc/ssh/sshd_config` para desativar o login root, além de forçar autenticação SSH baseada em chave.

### Adicionando DNS da Cloudflare
Depois que o servidor estava estável e protegido, adicionei meu domínio samuelrodrigues.com à minha conta cloudflare para configurar registros DNS para o IP do meu servidor.
Cloudflare foi a escolha óbvia aqui porque o plano gratuito deles é notavelmente generoso, com HTTPS automático e ótimo desempenho.
Criei um registro A para o endereço IPv4 do meu servidor, um registro AAAA para o IPv6, e um CNAME para [www.samuelrodrigues.com](http://www.samuelrodrigues.com), ativando o proxy para os três.

## Fazendo o Nginx funcionar com SSL
Esta foi uma das partes em que tive mais dificuldade. Consegui eventualmente entender tudo através de um [post-guia da DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-host-a-website-using-cloudflare-and-nginx-on-ubuntu-22-04) e da [documentação](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/) da Cloudflare.
Basicamente, uma configuração do Nginx com o domínio como nome precisa ser criada dentro de `/etc/nginx/sites-available/`, e ter um link simbólico para `/etc/nginx/sites-enabled/`.
Dentro, a sintaxe será algo parecido com isto:
```
   server {
   listen 80;
   listen [::]:80;
   server_name your_domain www.your_domain;
   return 301 https://$server_name$request_uri;
   }

   server {

   	# SSL configuration
   	# path for the cloudflare origin certificate, and the private key 

       listen 443 ssl http2;
       listen [::]:443 ssl http2;
       ssl_certificate         /etc/ssl/cert.pem; 
       ssl_certificate_key     /etc/ssl/key.pem;

   	# additional path for TLS client auth
   	# helps prevent connections directly to nginx that circumvent cloudflare
   	ssl_client_certificate /etc/ssl/cloudflare.crt;
   	ssl_verify_client on;

       server_name your_domain www.your_domain;

   	# path of the main html file to serve
       root /var/www/your_domain/html;
       index index.html;

       location / {
           	try_files $uri $uri/ =404;
   	}
   }
```

### Criando o conteúdo do site
Então minha infraestrutura básica estava funcionando, protegida, e devidamente configurada. Eu já tinha uma página HTML vibe-coded como placeholder, mas sabia que precisava fazer melhor.
Meu objetivo era evitar gastar tempo aprendendo desenvolvimento de web stack, já que isso não está dentro do meu escopo. Ao mesmo tempo, eu queria algo eficiente e seguro; então escolhi [Hugo](https://gohugo.io/).

O Hugo é incrível para criar um website: você baixa, cria um diretório, roda `git init`, depois adiciona um template (chamado "themes") como um submódulo git. A partir daí, tudo o que você precisa fazer é editar `hugo.toml` e os arquivos markdown com suas informações, e seus posts/projetos. Isso também me permitiu entender mais sobre Git e como manter um repositório, algo crucial para o meu website.