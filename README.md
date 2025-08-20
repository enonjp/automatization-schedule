N8N installation on docker

Use docker-compose.yml in compose path of DokPloy
DokPloy will imstall N8N using the image in docker-compose.yml

After this, add domain using 5678 as the port and Lets Encrypt as Https certificate provider.
Access N8N using after validating the DNS

In docker-compose.yml,

N8N_EDITOR_BASE_URL=your.server.domain.or.ip
and
WEBHOOK_URL=your.server.domain.or.ip

Replace your.server.domain.or.ip with your server’s IP or domain.

create User Account on N8N and import Shecduler.json as a new workflow
Set the google credentials
and make sure the workflow is in active state.


