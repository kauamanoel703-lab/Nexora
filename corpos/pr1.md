## O que mudou

- `LICENSE`: o texto oficial da Apache License 2.0, igual byte a byte ao de https://www.apache.org/licenses/LICENSE-2.0.txt.
- `NOTICE`: o nome do projeto e a linha de copyright.
- README: seção "Licença", que aponta para os dois arquivos.

## Por quê

A D13 escolheu a Apache-2.0. Sem um `LICENSE`, vale o direito autoral padrão: ninguém além do autor pode reproduzir, distribuir nem criar obras derivadas do código. Quando o repositório ficar público (D12), os Termos de Serviço do GitHub só acrescentam o direito de ver o repositório e fazer fork dentro do site. O `NOTICE` é o lugar que a própria licença prevê para os avisos de atribuição (seção 4(d)).

## Como testar

1. No PowerShell, na raiz do repositório e com a branch do PR em checkout (`gh pr checkout chore/1-licenca-apache`): `(Get-FileHash LICENSE).Hash` deve dar `CFC7749B96F63BD31C3C42B5C471BF756814053E847C10F3EB003417BC523D30`, o SHA-256 do arquivo oficial.
2. Na aba "Files changed", abrir o `NOTICE`: são só duas linhas, `Nexora` e `Copyright 2026` seguido do titular, sem nenhum marcador a preencher.
3. Ainda em "Files changed", abrir o README renderizado e conferir os dois links da seção "Licença".
4. Depois do merge, a página inicial do repositório mostra "Apache-2.0 license".

## Riscos e impacto em dados e segurança

Nenhum: só texto, sem código nem dados.

## Nível

P

## Núcleo de aprendizado

Não

## Checklist (Definition of Done, §16)

- [x] Ligado à issue (`Closes #1` abaixo). O CI chega na entrega 0.8.
- [x] Commits com nome claro e descrição; título e corpo do PR no formato de §12.8, com o `Co-authored-by:` na última linha, porque o PR tem commits da IA.
- [x] Critérios de aceitação demonstrados (passos acima).
- [x] Entradas validadas e erros tratados: não se aplica.
- [x] Nenhum segredo nem conteúdo pessoal em código, logs ou fixtures.
- [x] README atualizado. O CHANGELOG fica para o PR de release (§12.6).
- [ ] Sei explicar o código linha a linha (marcado pelo desenvolvedor na revisão).
- [x] Camadas extras de §16: nenhuma se aplica.

Closes #1

Co-authored-by: Claude <noreply@anthropic.com>
