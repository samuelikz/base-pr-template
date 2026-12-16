# base-pr-template

Repositório template base para novos projetos, com template de Pull Request e checklist de qualidade.

## Opção 1: criar um projeto a partir deste template

1. Clique em **Use this template > Create a new repository**.
2. Defina o nome e a visibilidade.
3. Clique em **Create repository**.

O template de PR já vem junto.

## Opção 2: criar o template em um projeto do zero

1. Clique em **+ > New repository**.
2. Informe o nome, ligue **Add README** e clique em **Create repository**.
3. Clique em **Add file > Create new file**.
4. Nomeie o arquivo como `.github/pull_request_template.md`.
5. Cole o conteúdo:

```markdown
## Descrição

**O que mudou:**
> _Escreva aqui_

**Por que mudou:**
> _Escreva aqui_

**Issue relacionada:** Closes #

## Tipo de mudança
- [ ] Correção de bug
- [ ] Nova funcionalidade
- [ ] Refatoração
- [ ] Documentação
- [ ] Breaking change

## Como testar
<!-- Passos para reproduzir e validar a mudança -->
1.
2.

## Checklist
- [ ] Testes adicionados ou atualizados
- [ ] Documentação atualizada, se necessário
- [ ] Nenhum secret ou dado sensível no diff
- [ ] Lint e build passam localmente

## Evidências
<!-- Screenshots, logs ou links. Opcional. -->
```

6. Faça o commit direto na `main`.
7. (Opcional) Em **Settings > General**, marque **Template repository**.

## Testar

1. Crie uma branch, altere um arquivo e abra um PR.
2. A descrição deve vir preenchida com o template.
