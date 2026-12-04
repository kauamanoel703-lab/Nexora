# Como contribuir com o Nexora

Toda alteração no repositório segue o mesmo caminho: **issue → branch → commits → pull request → merge por squash**. A IA que assiste o projeto prepara issues, branches, commits e PRs; quem analisa e faz o merge é sempre o desenvolvedor.

Este guia é o resumo prático. As regras completas estão no prompt mestre: o fluxo em [§1.6](docs/prompt-mestre.md#16-fluxo-de-entrega-issue-branch-commits-e-pr) e os formatos em [§12.8](docs/prompt-mestre.md#128-convenções-de-issue-branch-commit-e-pr). Se os dois discordarem, vale o prompt mestre.

## Antes do primeiro commit

1. Clone o repositório fora de pastas sincronizadas (OneDrive, Dropbox), porque a sincronização briga com o `.git` e com os volumes do Docker.
2. Ative os hooks. A configuração não vem junto com o clone, então é preciso repetir em todo clone novo:

   ```sh
   git config core.hooksPath .githooks
   ```

3. Instale o [gitleaks](https://github.com/gitleaks/gitleaks) e deixe-o no PATH. No Windows:

   ```powershell
   winget install --id Gitleaks.Gitleaks
   ```

   Sem ele, o hook de pre-commit recusa o commit.
4. Instale o [GitHub CLI](https://cli.github.com/) (`gh`) e autentique com `gh auth login`.

Os hooks conferem três coisas:

| Hook | O que faz |
|---|---|
| `pre-commit` | Procura segredos no que está staged, com o gitleaks. |
| `commit-msg` | Confere o formato do título e se a mensagem tem corpo. |
| `pre-push` | Recusa push para a `main` que já existe no remoto. |

## O fluxo, passo a passo

### 1. Issue

Toda alteração nasce de uma issue, por menor que seja.

- **Título:** `[entrega] Resultado esperado`, por exemplo `[0.9] Criar, renomear e listar workspaces`. Fora de uma entrega (release, mudança no prompt mestre, bug achado no uso), `[Fase N] Resultado esperado`.
- **Corpo:** use o modelo de tarefa ou de bug. As seções são: contexto, critérios de aceitação verificáveis, o que fica fora, nível (P/M/G) e se é núcleo de aprendizado.
- **Rótulos:** um de `nivel:P`, `nivel:M` ou `nivel:G`; `nucleo` quando é núcleo de aprendizado; `sensivel` quando toca autenticação, upload, exportação, IA ou backup.
- **Milestone:** o da fase, por exemplo `Fase 0 (v0.1.0)`.
- **Tarefa com mais de uma fatia:** uma issue-mãe com o plano ou a RFC e uma sub-issue por fatia. A mãe é criada primeiro. Cada sub-issue leva `--parent N`, com o número da mãe, e, quando depende de outra fatia, `--blocked-by N`, com o número dessa fatia. A mãe não tem branch e fecha no PR da última sub-issue, que leva o `Closes` das duas.

Pelo terminal:

```sh
gh issue create --title "[0.9] Criar, renomear e listar workspaces" --body-file corpo.md --label nivel:M --milestone "Fase 0 (v0.1.0)"
```

Sub-issue de uma tarefa com mais de uma fatia (a mãe é a #20, e esta fatia depende da #21):

```sh
gh issue create --title "[0.7] Entrar e sair com sessão e CSRF" --body-file corpo.md --label nivel:G --label sensivel --label nucleo --milestone "Fase 0 (v0.1.0)" --parent 20 --blocked-by 21
```

### 2. Branch

Uma branch por issue, criada da `main` atualizada e ligada à issue:

```sh
gh issue develop 12 --name feat/12-crud-workspaces --base main --checkout
```

O nome segue `tipo/N-descricao-curta`: minúsculas, sem acento, palavras separadas por hífen.

### 3. Commits

Só na branch da issue. O formato segue o [Conventional Commits 1.0.0](https://www.conventionalcommits.org/pt-br/v1.0.0/): tipos e rodapés em inglês, resumo e corpo em pt-BR.

```text
feat(identity): adiciona hash de senha com Argon2id

Troca o encoder padrão pelo Argon2PasswordEncoder, com os parâmetros
medidos na máquina de 8 GB (ADR-005). Ainda não há senhas gravadas,
então não precisa migrar hash antigo.

Fica para depois: refazer o hash no login quando os parâmetros mudarem.

Refs: #14
```

- **Título:** `tipo(escopo): resumo`, com até 72 caracteres (o ideal é perto de 50). O resumo começa por um verbo em minúscula que complete a frase "este commit…" (`adiciona`, `corrige`, `remove`) e não termina com ponto. Siglas e nomes de tecnologia mantêm a grafia (`PUT`, `Argon2id`).
- **Tipos:** `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore` e `revert`.
- **Escopos:** o módulo (`identity`, `workspace`, `notes`…) ou `infra`, `ci`, `deps`, `docs`, `design` e `release`.
- **Quebra de compatibilidade:** `!` logo antes dos dois-pontos (`feat(workspace)!: …`) e o rodapé `BREAKING CHANGE:`.
- **Corpo obrigatório**, com linhas de até 72 caracteres: o que mudou, por quê e o que ficou para depois.
- **Rodapé:** no último parágrafo, só com trailers: `Refs: #N`. Commit feito pela IA também leva `Co-authored-by: Claude <noreply@anthropic.com>`.

### 4. Pull request

Um PR por branch, aberto quando a fatia está completa e os testes passam na máquina.

- **Título:** no formato do commit, com até 65 caracteres e sem `(#N)`. O GitHub acrescenta ` (#N)` no squash, e o título vira o nome do commit na `main`.
- **Corpo:** pelo modelo de PR, com `Closes #N` (e o da issue-mãe, no último PR da tarefa). Se o PR tem commits da IA, a última linha do corpo repete o `Co-authored-by:`, porque o squash usa a descrição do PR como mensagem.
- O `gh pr create` não usa o modelo quando recebe o corpo pronto, então quem abre pelo terminal escreve as mesmas seções no arquivo do `--body-file`.
- **Sem PRs empilhados:** a issue que depende de outra só começa depois do merge dela. Issues independentes podem ter PRs abertos ao mesmo tempo, no máximo três.
- **CHANGELOG:** PR comum não edita o `CHANGELOG.md`, para os PRs abertos não entrarem em conflito nesse arquivo. Ele é compilado no PR de release (`chore(release): prepara a vX.Y.Z`), a partir dos títulos dos PRs do milestone ([§12.6](docs/prompt-mestre.md#126-documentação)).

Pelo terminal, a branch vai para o GitHub antes de o PR ser aberto:

```sh
git push -u origin HEAD
gh pr create --title "feat(workspace): cria, renomeia e lista workspaces" --body-file corpo-pr.md
```

### 5. Revisão e merge

- Ajuste pedido na revisão vira **commit novo** na mesma branch, nunca reescrita de histórico, e chega ao PR com `git push`.
- Branch atrasada ou em conflito com a `main` recebe a `main` por merge, que gera um commit novo, e o `git push` leva esse commit ao PR:

  ```sh
  git fetch origin
  git merge origin/main
  git push
  ```

  Se o merge parar em conflito, resolva os arquivos, marque-os com `git add` e conclua com `git commit` antes do `git push`. A mensagem automática do merge passa no hook `commit-msg`.

- O merge é do desenvolvedor, no github.com, por **squash**: cada branch vira um commit na `main`, com o título e a descrição do PR. Os commits da branch continuam visíveis no PR, na aba Commits.
- O que aparecer fora do escopo da issue vira issue nova, não commit extra no PR.

### 6. Depois do merge

```sh
git switch main
git pull --ff-only
git branch -D feat/12-crud-workspaces
```

O `-D` é necessário porque, depois do squash, o git não reconhece a branch como mergeada. A branch remota é apagada pelo GitHub.

## O que nunca fazer

- Commitar ou dar push direto na `main`.
- Usar `--force`, `--force-with-lease`, `--no-verify` ou `git commit -n`.
- Fazer rebase de uma branch que já está no remoto.
- Commitar segredos. Configuração local fica no `.env`, que o git ignora; o `.env.example` mostra as variáveis, sempre sem valores reais.
- Colocar dados pessoais ou conteúdo real de notas em fixtures, seeds, screenshots, issues ou PRs.

## Exceções ao fluxo

- O commit inicial do repositório, feito direto na `main`.
- Os PRs do Dependabot, que não têm issue mas também esperam o merge do desenvolvedor.
