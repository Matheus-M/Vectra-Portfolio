# Marco 2 — Finance pelo portal e evolução do deploy

**Planejado.** O VectraCore terá um catálogo público. O VectraFinance será o primeiro módulo, com frontend, API, dados e deploy próprios na Oracle Cloud Infrastructure.

## Acesso pelo domínio do Core

Ao abrir o Finance pelo catálogo, a ideia é permanecer no domínio do Core. Um proxy reverso encaminhará a interface e a API para a OCI. A configuração vai considerar arquivos estáticos, rotas internas e recarregamento de páginas. Domínio e HTTPS permitirão o acesso de outros dispositivos. O SSM seguirá como canal de administração e deploy da EC2.

## Blue-green com Compose

Quero manter a versão atual atendendo enquanto a próxima sobe e passa pelas verificações. Depois, o proxy direcionará o tráfego à versão nova. O teste vai mostrar o custo de manter duas versões durante a troca.

O marco será validado quando eu conseguir usar o Finance pelo domínio do Core e demonstrar a troca de tráfego após validar a nova versão.

[Voltar ao portfólio](../../README.md)
