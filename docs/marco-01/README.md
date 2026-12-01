# Marco 1 — Core na EC2 com deploy automatizado

**Validado.** Implantei o Vue e o FastAPI em containers separados em uma EC2 x86_64. Primeiro fiz o deploy manual para confirmar o pull e a execução na máquina. Depois validei uma nova entrega pelo GitHub Actions.

1. O VectraInfra testa o backend e compila o frontend. Publica as duas imagens `linux/amd64` no GHCR com a mesma tag UTC.
2. O deploy recupera a tag e assume a role da AWS com OIDC. O SSM Run Command aciona o script versionado no Infra e instalado na EC2.
3. O Compose baixa as imagens direto do GHCR e atualiza os containers. Na validação manual, a página retornou HTTP 200 e `/api/v1/status` retornou JSON.
4. Abri a página no navegador do PC pelo túnel do Session Manager, mantendo a entrada da instância fechada.

<!-- ![Core no navegador](../../assets/images/vectracore-navegador.png) -->
<!-- ![Build e publicação](../../assets/images/github-actions-build.png) -->
<!-- ![Deploy via SSM](../../assets/images/github-actions-deploy.png) -->

[Voltar ao portfólio](../../README.md)
