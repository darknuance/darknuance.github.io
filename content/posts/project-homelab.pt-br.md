+++
authors = ["Samuel Rodrigues (dark_nuance)"]
title = "Projeto de Portfólio: Homelab com Notebook"
date = "2026-06-30"
description = "Como eu criei um servidor doméstico sem gastar nada"
tags = [
    "sysadmin",
    "homelab",
    "docker",
    "debian",
	"self-host",
]
+++


### Parte 1: Hardware & Configuração
Para o meu segundo projeto, vou mostrar meu homelab. Ele usa meu antigo notebook gamer que estava parado, o que me levou a dar uma nova utilidade para ele.

Ele já é um pouco antigo pelos padrões de hoje, mas ainda tem especificações razoáveis:
- CPU: Intel Core i5-10300H 4.5GHz
- RAM: 16Gb DDR4 2933MHz
- Disco 1: SSD NVMe de 240Gb
- Disco 2: HDD externo de 1Tb montado
- Nvidia GTX 1650 Ti (embora eu não esteja usando ela aqui)

...e é mais do que suficiente para rodar softwares como Jellyfin, Samba e Minecraft.

![O notebook em questão](/images/homelab/homelab_setup.jpg)
O notebook em questão.

Bom, a primeira coisa foi escolher um sistema operacional. Para este projeto, originalmente tirei muitas informações do [guia do Kalos](https://chriskalos.notion.site/The-0-Home-Server-Written-Guide-5d5ff30f9bdd4dfbb9ce68f0d914f1f6#685e74e1db434bd9860278aec432fc34), e havia instalado e configurado tudo no Ubuntu 24.04 LTS.

Mas, para um homelab privado, o Debian continuava me chamando. O sistema deles é mais enxuto, feito inteiramente pela comunidade e menos opinativo. Então decidi apagar tudo e fazer uma instalação limpa do Debian 13, agora que eu já sabia tudo o que queria rodar e tinha adquirido experiência suficiente configurando o Ubuntu.

Também movi coisas que antes rodavam diretamente no sistema, como Jellyfin e Crafty (um painel de gerenciamento para servidores de Minecraft), para rodarem em Docker, o que me permitiu manter o sistema base mais limpo. Gostei particularmente do fato de poder manter diretórios separados dentro de /home para cada programa, com um docker-compose.yml dentro de cada um contendo todos os parâmetros que eu precisava, facilitando atualizações e manutenção.

A instalação do Debian é diferente da do Ubuntu, e você precisa prestar atenção em duas coisas:

- Deixar a senha da conta root em branco, o que faz com que um usuário com sudo seja criado automaticamente
- Desmarcar todos os ambientes de desktop para que o sistema rode headless (bom, não exatamente, já que é um notebook, mas ele pode ser configurado para funcionar com a tampa fechada)

Depois disso, garanti que o IP local do notebook estivesse devidamente reservado no DHCP do roteador e que eu conseguisse fazer login com o OpenSSH instalado.

A primeira coisa que fiz foi montar meu HD externo de 1Tb, que eu usaria para o Jellyfin. Depois, atualizei os pacotes do sistema e parti para a instalação dos softwares.
Também defini `HandleLidSwitch=ignore` dentro de `/etc/systemd/logind.conf`, o que, novamente, impede que o notebook entre em suspensão quando a tampa é fechada.

![Debian em toda a sua glória](/images/homelab/deb_fastfetch.jpg)
Debian em toda a sua glória.

### Parte 2: Software & Configuração
Aqui está uma lista básica dos softwares que instalei:
- Samba (para criar volumes de rede)
- Docker Engine (a partir do repositório oficial deles)
- Tailscale (também a partir do repositório oficial)
- Cockpit (painel web de administração)
- Uncomplicated Firewall (não afeta aplicações em Docker, mas ainda é uma boa prática)
- Fail2Ban (apenas algo que sempre instalo por segurança)
- Btop (para uma análise rápida dos processos)
- E, só por diversão, Fastfetch

Depois, habilitei o UFW deixando abertas apenas as portas de que precisava, como a 22 para SSH e a 445 para Samba.
O Cockpit também me dá acesso a um painel onde consigo gerenciar atualizações com facilidade, verificar métricas de armazenamento e desempenho, além dos logs do sistema.

Vamos passar rapidamente pelo Samba: no arquivo de configuração, adicionei o disco externo a partir de `/mnt` e configurei o nome e o caminho do compartilhamento SMB. Depois disso, outros dispositivos na rede podem simplesmente montar uma unidade de rede usando o IP privado do servidor, e o gerenciador de arquivos deles exibirá uma nova unidade de armazenamento onde poderão guardar arquivos. Isso é muito útil, por exemplo, quando estou editando vídeos e preciso mostrar rapidamente uma pré-renderização para alguém.
Também me permite adicionar mídia ao Jellyfin com facilidade, já que montei o armazenamento de mídia dentro do caminho SMB!

### Parte 3: Docker
Agora, e quanto ao Jellyfin & Crafty? Em vez de instalá-los diretamente no sistema, optei pelas imagens Docker oficiais de ambos.

Este é o fluxo de trabalho básico:
- Novo diretório em /home -> criar um docker-compose.yml dentro dele
- Importar o compose recomendado pelo fornecedor, modificando-o de acordo com as minhas necessidades (como volumes em `/mnt`, portas etc.)
- Executar `docker compose up -d` e o software já está rodando.
- Para atualizar, primeiro garanto que o container esteja parado com `docker compose down`, depois executo `docker compose pull` e inicio novamente.

Depois disso, tudo o que faltava era configurar o Jellyfin e o Crafty do jeito que eu queria. Criei um usuário no Jellyfin, adicionei bibliotecas e testei algumas mídias.
Para o Minecraft, porém, ainda havia algumas configurações a serem feitas.

Abri novamente o painel do meu roteador e fiz o encaminhamento da porta 25565, para que as pessoas pudessem se conectar diretamente ao IP público do meu servidor. Serviços como o [PlayitGG](https://playit.gg/) existiam e permitiam fazer proxy reverso, mas adicionavam latência extra devido aos saltos adicionais entre o usuário e o host. Também havia outro problema: o IP público do meu servidor era dinâmico e mudava periodicamente.

Então, esta foi a solução:

- Peguei outro domínio que eu tinha parado na Hostinger
- Adicionei um registro CNAME apontando para um subdomínio que criei no DuckDNS
- Configurei um cron job simples no meu servidor que atualizaria esse subdomínio com o IP público dele a cada 5 minutos

Com isso, tudo o que meus amigos precisam fazer é digitar `play.secretdomain.com` e eles conseguem se conectar ao meu mundo, porque, na prática, estão se conectando ao subdomínio do DuckDNS, que está sempre atualizado com o IP atual do notebook.

E, por enquanto, é basicamente isso. Obviamente, houve outras peculiaridades com as quais precisei lidar, como o NVMe esquentando e gerando logs de alerta, algo que resolvi instalando um dissipador de calor, entre outras coisas.

Vou me certificar de adicionar links para novos posts do blog expandindo sobre futuros projetos que eu implementar neste homelab. Então fiquem de olho!