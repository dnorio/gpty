# Upstream

Código canônico do motor: **[jerlendds/gpty](https://github.com/jerlendds/gpty)**.

Este repositório é um **fork de rastreio** para o ecossistema [dnorio/gpt-cli](https://github.com/dnorio/gpt-cli):

- Releases com wheels pré-compilados: use **jerlendds/gpty** (ou espelho de tags aqui quando publicadas).
- Workflow `upstream-sync.yml` faz merge semanal de `upstream/main` → `main`.
- Mudanças de protocolo ChatGPT: contribuir upstream primeiro; patches de terminal/Herdr ficam em **gpt-cli**.

Instalação recomendada para usuários finais:

```bash
curl -fsSL https://github.com/jerlendds/gpty/main/install.sh | bash -s -- -y
curl -fsSL https://github.com/dnorio/gpt-cli/releases/latest/download/install-release.sh | bash
```