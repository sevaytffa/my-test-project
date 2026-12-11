<!-- fluxo-github:inicio -->
## Fluxo de trabalho com GitHub (obrigatório)

Toda mudança passa por Pull Request revisado por outro dev. O dev nunca faz deploy: quem implanta é a equipe de produto, a partir de uma GitHub Release.

- Nunca commite nem faça push direto na branch principal. Se estiver nela, pare e crie a branch da demanda antes (`/fluxo-github:nova-demanda`).
- Branch: `<tipo>/<TICKET>-<resumo-em-kebab-case>`. Tipos: `feat`, `fix`, `chore`, `docs`, `refactor`, `hotfix`. Ex.: `feat/PROJ-142-agenda-semanal`.
- Commits em Conventional Commits, em português: `feat(api): valida horário passado`.
- PR sempre com `gh pr create`, título `[TICKET] tipo: resumo` e corpo seguindo `.github/pull_request_template.md` (use `/fluxo-github:abrir-pr`).
- Antes de abrir o PR: os comandos de "Verificação antes do PR" passando e varredura das mudanças da branch com o plugin Claude Security, sem achados altos ou críticos em aberto.
- Preencha "Notas para o deploy" do PR com migrations, variáveis de ambiente novas e passos manuais (ou "Nenhuma"). É dali que sai a Release.
- Nunca aprove um PR, nunca faça merge sem aprovação de outro dev e nunca use `--force`, `--admin` ou qualquer forma de pular a proteção da branch principal.
- Nunca faça deploy nem rode comandos contra produção. A entrega é a Release criada por `/fluxo-github:preparar-release`.

### Verificação antes do PR

Projeto estático (`index.html` e `style.css`), sem dependências, build ou testes automatizados.

1. Ambiente: nenhum.
2. Lint e formatação: nenhum.
3. Tipos ou compilação: nenhum.
4. Testes: abrir `index.html` no navegador e conferir se a página carrega com o estilo aplicado.
<!-- fluxo-github:fim -->
