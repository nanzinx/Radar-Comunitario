# Etapa 7 – Gerência da Configuração de Software

Responsável: Renan

## Repositório
Repositório no GitHub com todos os integrantes como colaboradores. A branch `main` guarda a versão revisada do projeto e não recebe commits diretos.

## Branches
| Branch | Etapa | Responsável |
| --- | --- | --- |
| etapa/01-viabilidade | 1. Compreensão do problema e viabilidade | Henrique |
| etapa/02-processo | 2. Processo e metodologia | Guilherme |
| etapa/03-requisitos | 3. Engenharia de requisitos | Christian |
| etapa/04-modelagem | 4. Modelagem da solução | Renan |
| etapa/05-prototipo | 5. Prototipação | A definir |
| etapa/06-testes | 6. Testes e validação | A definir |
| etapa/07-gcs | 7. Gerência da Configuração | Renan |

Cada integrante trabalha na branch da sua etapa e abre um pull request para a `main`. Outro integrante revisa e faz o merge.

## Padrão de commits
- `docs:` criação ou alteração de documentos
- `feat:` novo artefato do protótipo
- `fix:` correção de algo que já estava no repositório
- `chore:` organização do repositório

## Versão entregue
A entrega final será marcada com a tag `v1.0`:

```
git tag -a v1.0 -m "Entrega final do projeto"
git push origin v1.0
```

## Contribuições
Cada integrante faz os commits com a própria conta. Para ver as contribuições: aba **Insights > Contributors** no GitHub ou `git shortlog -sn`.

## Histórico
```
git log --oneline --graph --all
```
