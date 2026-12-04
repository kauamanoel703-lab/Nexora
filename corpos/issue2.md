## Contexto

O fluxo issue → branch → PR com merge por squash (§1.6) e os formatos de issue, commit e PR (§12.8) só existem no prompt mestre. Quem chega ao repositório precisa achar o passo a passo no `CONTRIBUTING.md`, e quem abre issue ou PR pelo site precisa dos modelos. A entrega 0.1 pede que eles entrem já pelo fluxo de issue e PR.

- **O quê:** `CONTRIBUTING.md` com a preparação do clone, o fluxo de §1.6 e os formatos de §12.8, mandando seguir o prompt mestre em caso de conflito; modelos `tarefa.md` e `bug.md`; `config.yml` que tira a issue em branco do seletor de quem não tem escrita; modelo de PR com a checklist de §16; link no README.
- **Como testar:** ler o `CONTRIBUTING.md` renderizado na aba "Files changed" e conferir os links; depois do merge, em Issues → New issue aparecem os modelos Tarefa e Bug, e um PR aberto pelo site já vem com as seções do modelo.
- **Risco:** baixo; só documentação. O cuidado é não contradizer o prompt mestre. O modelo de bug pede para não colar segredos nem dados pessoais, porque as issues ficam públicas quando o repositório abrir (D12).

## Critérios de aceitação

- [ ] `CONTRIBUTING.md` com a preparação do clone (hooks, gitleaks e `gh`), o fluxo de §1.6 passo a passo, os formatos de §12.8 e o que nunca fazer.
- [ ] `.github/ISSUE_TEMPLATE/tarefa.md` e `bug.md` com as seções de §12.8: contexto, critérios de aceitação, o que fica fora, nível e núcleo de aprendizado.
- [ ] `.github/ISSUE_TEMPLATE/config.yml` tira a issue em branco do seletor de quem não tem escrita no repositório.
- [ ] `.github/pull_request_template.md` com as seções de §12.8 e a checklist da DoD (§16).
- [ ] O README aponta para o `CONTRIBUTING.md`.
- [ ] Nada contradiz o prompt mestre, e o `CONTRIBUTING.md` diz que, em caso de conflito, vale o prompt.
- [ ] Se este for o último PR da entrega 0.1 a entrar na `main`, ele também passa o "Estado atual" do prompt mestre para `Entrega atual: 0.2`. A IA acrescenta esse commit depois do merge do PR da issue #1 e atualiza o corpo deste PR (`gh pr edit --body-file`), porque o corpo vira a mensagem do squash.

## Fora do escopo

- O job `convencoes`, que confere título e corpo do PR (entrega 0.8).
- O `SECURITY.md` (entrega 0.2).
- O ruleset da `main`.

## Nível

P (entrega 0.1).

## Núcleo de aprendizado

Não.
