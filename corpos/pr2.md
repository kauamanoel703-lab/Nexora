## O que mudou

- `CONTRIBUTING.md`: preparação do clone (hooks, gitleaks e `gh`), o fluxo issue → branch → commits → PR → merge passo a passo, os formatos de issue, commit e PR, o que nunca fazer e as exceções.
- `.github/ISSUE_TEMPLATE/tarefa.md` e `bug.md`: modelos com as seções de §12.8.
- `.github/ISSUE_TEMPLATE/config.yml`: tira a issue em branco do seletor de quem não tem escrita no repositório.
- `.github/pull_request_template.md`: as seções de §12.8 e a checklist da DoD (§16).
- README: aponta para o `CONTRIBUTING.md`.

## Por quê

O fluxo (§1.6) e os formatos (§12.8) só existiam no prompt mestre, que é longo. O `CONTRIBUTING.md` é onde o GitHub e quem chega ao repositório procuram como contribuir, e os modelos põem as seções certas na frente de quem abre issue ou PR pelo site. Em caso de conflito, o `CONTRIBUTING.md` manda seguir o prompt mestre, para não haver duas fontes de verdade.

## Como testar

1. Na aba "Files changed", ler o `CONTRIBUTING.md` renderizado e conferir os links para §1.6, §12.6 e §12.8 do prompt mestre.
2. Depois do merge, em Issues → New issue: aparecem os modelos Tarefa e Bug, e a issue em branco aparece marcada como "Maintainers only", porque o desenvolvedor é dono do repositório. Quem só tem leitura ou triagem vê apenas os dois modelos.
3. Depois do merge, ao abrir um PR pelo site, o corpo já vem com as seções do modelo.

## Riscos e impacto em dados e segurança

Nenhum impacto em dados. O modelo de bug pede para não colar segredos, dados pessoais nem o passo a passo de uma falha de segurança, porque as issues ficam públicas quando o repositório abrir (D12).

## Nível

P

## Núcleo de aprendizado

Não

## Checklist (Definition of Done, §16)

- [x] Ligado à issue (`Closes #2` abaixo). O CI chega na entrega 0.8.
- [x] Commits com nome claro e descrição; título e corpo do PR no formato de §12.8, com o `Co-authored-by:` na última linha, porque o PR tem commits da IA.
- [x] Critérios de aceitação demonstrados (passos acima).
- [x] Entradas validadas e erros tratados: não se aplica.
- [x] Nenhum segredo nem conteúdo pessoal em código, logs ou fixtures.
- [x] README atualizado. O CHANGELOG fica para o PR de release (§12.6).
- [ ] Sei explicar o código linha a linha (marcado pelo desenvolvedor na revisão).
- [x] Camadas extras de §16: nenhuma se aplica.

Closes #2

Co-authored-by: Claude <noreply@anthropic.com>
