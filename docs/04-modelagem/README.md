# Etapa 4 – Modelagem e representação da solução

Responsável: Renan

Representações simplificadas das principais funcionalidades e fluxos do Radar Comunitário. O texto completo está no documento do projeto.

## Figura 1 – Diagrama de casos de uso
Atores: Cidadão, Morador (usuário cadastrado) e Órgão público.

![Casos de uso](figura-1-casos-de-uso.png)

## Figura 2 – Diagrama de atividades: registrar ocorrência
Fluxo principal do MVP, com a checagem de dados completos e de registros duplicados.

![Atividades](figura-2-atividades-registrar-ocorrencia.png)

## Figura 3 – Fluxograma do ciclo de vida da ocorrência
Aberta → Confirmada pela comunidade → Encaminhada ao órgão público → Em andamento → Resolvida (ou Descartada pela moderação).

![Fluxograma de status](figura-3-fluxograma-status.png)

## Arquivos de origem
Os arquivos da pasta `fontes` permitem editar os diagramas. Os `.dot` são gerados com Graphviz (`dot -Tpng arquivo.dot -o saida.png`) e o de casos de uso é um SVG dentro de um HTML.
