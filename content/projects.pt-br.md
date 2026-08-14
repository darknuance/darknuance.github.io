+++
title = "Projetos"
slug = "projects"
+++

Eu foco em projetos que resolvem problemas do mundo real ou aprofundam meu conhecimento de Linux, infraestrutura e fluxo de trabalho de desenvolvimento. Cada projeto inclui links para o código-fonte e um write-up técnico detalhado:

1. Infraestrutura de Website Linux ([post do blog]({{< relref "posts/project-web-infrastructure.pt-br.md" >}}))

   Site estático auto-hospedado implantado no Ubuntu para ganhar experiência prática com administração de sistemas linux e infraestrutura de produção.
   - Feito com Hugo (sem Github Pages ou Netflify)
   - Proxy reverso com Nginx
   - DNS + TLS com Cloudflare
   - Monitoramento de produção (planejado)
   - Backups automatizados (planejados)

   Links:
   - [configuração do backend](https://github.com/darknuance/sam-portfolio-config)
   - [arquivos hugo](https://github.com/darknuance/sam-portfolio-production)

2. Setup de Homelab ([post do blog]({{< relref "posts/project-homelab.pt-br.md" >}}))

   Servidor para uso doméstico feito com Debian e um notebook reaproveitado, para ganhar experiência prática com aplicativos úteis auto-hospedados.
   - Aplicativos Docker com configurações do Compose
   - DuckDNS para hospedar servidor de Minecraft
   - Samba para armazenamento compartilhado em rede
   - Cockpit para administração via painel web
   - Tailscale para acesso seguro de fora da rede local

   Links:
   - [arquivos do docker compose](https://github.com/darknuance/sam-homeserver-compose)

3. Jogo feito do zero usando Raylib e C

   - *planned*