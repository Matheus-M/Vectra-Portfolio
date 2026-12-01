# VectraCore | Projeto pessoal com CI/CD na AWS

Estou construindo o VectraCore para uso próprio, como um portal de acesso às minhas aplicações. No primeiro marco, coloquei o frontend Vue e a API FastAPI em uma EC2 e validei uma nova entrega automatizada pelo GitHub Actions.

## O projeto funcionando

A página consulta a API e mostra o estado da conexão. O Nginx entrega a interface e encaminha as chamadas da API ao FastAPI. Validei a página e a API na EC2 e abri a aplicação no navegador pelo túnel do Session Manager.

<!-- ![VectraCore no navegador com a API online](assets/images/vectracore-navegador.png) -->

## Marcos do projeto

| Marco | Estado | Entrega |
|---|---|---|
| 1. Core na EC2 | Validado | Deploy manual e nova entrega automatizada, com acesso pelo navegador via SSM. [Saiba mais sobre o marco 1](docs/marco-01/README.md) |
| 2. Finance pelo portal | Planejado | Finance na OCI pelo domínio do Core, acesso HTTPS e evolução para blue-green. [Saiba mais sobre o marco 2](docs/marco-02/README.md) |

## Como uma versão chega à EC2

```mermaid
flowchart TD
    Core["Código do VectraCore"] --> Actions["GitHub Actions"]
    Actions -->|"Publica imagens"| GHCR["GHCR"]
    Actions -->|"Envia a tag"| SSM["AWS Systems Manager"]
    SSM -->|"Aciona o script"| EC2["EC2 com Docker Compose"]
    GHCR -->|"A EC2 baixa as imagens"| EC2
```

O workflow no VectraInfra busca uma revisão do Core, testa o backend, compila o frontend e publica as duas imagens no GHCR com a mesma tag. O deploy recupera essa tag, assume uma role via OIDC e aciona o script na EC2 pelo SSM. A própria instância baixa as imagens, atualiza os containers e verifica a resposta da aplicação.

<!-- ![Build e publicação no GitHub Actions](assets/images/github-actions-build.png) -->
<!-- ![Resultado do deploy via SSM no GitHub Actions](assets/images/github-actions-deploy.png) -->

## Decisões de infraestrutura

| Escolha | Por que fiz assim | Quando revisaria |
|---|---|---|
| Docker Compose em uma EC2 | Dois serviços em uma máquina, com operação simples e breve interrupção aceitável durante a atualização. | Quando precisar validar a próxima versão antes de transferir o tráfego. |
| OIDC com AWS STS | O job recebe credenciais temporárias e a role define o que ele pode fazer. | Com novos ambientes, separaria as roles e permissões por ambiente. |
| AWS Systems Manager | O Run Command aciona o deploy e o Session Manager permite abrir a aplicação no PC com a entrada da EC2 fechada. | Para acesso por outros dispositivos, acrescentaria uma entrada HTTPS para o portal. |

## Como resolvi o acesso do pipeline à EC2

Eu precisava atualizar a EC2 a partir do GitHub Actions mantendo a entrada da instância fechada. SSH direto do runner exigiria administrar uma chave e criar um caminho de entrada até a máquina. Escolhi o SSM porque o agente inicia a comunicação de saída. O pipeline pode solicitar o deploy pela API da AWS.

Na primeira execução automatizada, o Actions assumiu a role via OIDC e recebeu um `AccessDenied` em `ssm:SendCommand`. A autenticação já funcionava. Ajustei a policy da role para autorizar o comando no alvo do Core e validei uma nova entrega. Se eu adicionar outras máquinas, posso registrá-las no Systems Manager e delimitar quais instâncias cada pipeline pode acionar.

## Demonstração sob demanda

Quer ver o VectraCore em execução ou conversar sobre as decisões de infraestrutura? Me chame pelo LinkedIn. Posso mostrar a aplicação na EC2, acompanhar uma entrega no GitHub Actions e apresentar as partes relevantes dos repositórios privados.
