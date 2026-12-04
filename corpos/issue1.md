## Contexto

O Nexora é Apache-2.0 (D13, §7.5 do prompt mestre). A entrega 0.1 pede `LICENSE` e `NOTICE` na raiz, e o README ainda não diz qual é a licença.

- **O quê:** `LICENSE` com o texto oficial, sem alteração; `NOTICE` com `Nexora` e a linha de copyright; seção "Licença" no fim do README, com links relativos para os dois arquivos.
- **Como testar:** `(Get-FileHash LICENSE).Hash` igual ao SHA-256 dos critérios abaixo (o PowerShell mostra em maiúsculas); o `NOTICE` tem só as duas linhas; os dois links da seção "Licença" do README renderizado abrem os arquivos; depois do merge, a página do repositório mostra "Apache-2.0 license".
- **Risco:** baixo; só texto, sem código nem dados.

## Critérios de aceitação

- [ ] `LICENSE` com o texto oficial da Apache License 2.0, sem nenhuma alteração: o mesmo arquivo de https://www.apache.org/licenses/LICENSE-2.0.txt (SHA-256 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`).
- [ ] `NOTICE` com só duas linhas: `Nexora` e `Copyright 2026` seguido do titular escolhido pelo desenvolvedor. Sem marcador a preencher, sem resumo da licença, sem e-mail e sem atribuições de dependências.
- [ ] README com uma seção "Licença" que aponta para os dois arquivos.
- [ ] Depois do merge, a página do repositório mostra a licença como Apache-2.0.
- [ ] Se este for o último PR da entrega 0.1 a entrar na `main`, ele também passa o "Estado atual" do prompt mestre para `Entrega atual: 0.2`. A IA acrescenta esse commit depois do merge do PR da issue #2 e atualiza o corpo deste PR (`gh pr edit --body-file`), porque o corpo vira a mensagem do squash.

## Fora do escopo

- Cabeçalho de licença em cada arquivo de código: ainda não há código.
- Atribuições de terceiros no `NOTICE`: entram quando uma dependência exigir (§7.5).

## Nível

P (entrega 0.1).

## Núcleo de aprendizado

Não.
