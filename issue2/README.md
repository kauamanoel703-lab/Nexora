# Nexora

Espaço pessoal para aprender, pesquisar e organizar conhecimento: notas, livros, PDFs, revisões e planejamento de estudos num só lugar, com os dados sob controle de quem usa.

**Status:** Fase 0 (Fundação), em construção. Ainda não há versão publicada nem utilizável.

## Como o projeto é construído

- Contexto completo, decisões e roadmap: [`docs/prompt-mestre.md`](docs/prompt-mestre.md).
- Toda alteração entra por issue, branch e pull request, e o merge é feito por squash. O passo a passo está em [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Os hooks de git ficam em `.githooks/`. Depois de clonar, ative-os com:

  ```sh
  git config core.hooksPath .githooks
  ```

  O hook de pre-commit precisa do [gitleaks](https://github.com/gitleaks/gitleaks) no PATH.
