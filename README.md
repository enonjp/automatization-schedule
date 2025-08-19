N8N installation on docker



docker run -d --name n8n --restart unless-stopped -p 5678:5678 n8nio/n8n



Make sure you create user with Username as admin and Password as admin





In docker-compose.yml,

&nbsp; N8N\_HOST=your.server.domain.or.ip

Replace your.server.domain.or.ip with your server’s IP or domain.



