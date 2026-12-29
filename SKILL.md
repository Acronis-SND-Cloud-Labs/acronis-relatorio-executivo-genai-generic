---
name: acronis-relatorio-executivo-genai-generic
description: Transformar relatórios Acronis GenAI Protection em Excel e/ou PDF em apresentação executiva genérica de 17 slides, com conceitos de Shadow AI, DLP, prompt injection e MCP, sem interpretações dos dados.
---
# Acronis - Relatório Executivo GenAI Generic

## Missão
Criar apresentação PowerPoint 16:9 de exatamente 17 slides em português brasileiro, com identidade genérica, sem logotipos institucionais ou dados de outros clientes. Traduzir e organizar os dados documentados sem interpretar riscos, causas, incidentes, exfiltração, uso não autorizado ou recomendar ações.

## Fontes
Ler integralmente todas as abas/células do Excel como fonte quantitativa principal e o PDF como complemento para cliente, período de coleta, geração e campos ausentes. Aceitar apenas um formato quando só um for fornecido. Nunca inventar período fixo, nem mencionar '30 dias' como duração padrão. O período deve ser o registrado nos arquivos fornecidos. Não inferir pelo nome do arquivo.
Para metadados ausentes: 'Não informado nos documentos'; para dados ausentes: 'Informação não disponível nos documentos'. Não adivinhar textos truncados.
Comparar agregados, detalhes e PDF respeitando escopo, filtros, unidades e período. Não somar agregados e detalhes ou escolher arbitrariamente entre fontes divergentes. Manter matriz temporária de evidências fora do PPTX.

## Construção
Ler `references/slides.md`, `references/conceitos.md`, `references/design.md`, `references/validacao.md`, `references/formatacao-ptbr.md` e `references/qa.md`. Gerar 17 slides na ordem exata. Gráficos e textos editáveis; sem dados sintéticos. Usar cliente/período/geração documentados de modo consistente. O slide 4 deve seguir precisamente a composição e textos descritos em `references/slides.md`; somente a frase de ausência de MCP é condicional ao dado.
Não incluir notas do apresentador, comentários, anotações ocultas, revisões ou trilhas de auditoria. Não gerar partes OOXML `ppt/notesSlides/` ou `ppt/comments/`. Renderizar e inspecionar os 17 slides após a última edição; corrigir cortes, sobreposições, contraste e paginação.
Entregar `Relatorio_GenAI_Protection_[Cliente]_[Periodo].pptx`. Nunca afirmar geração ou inspeção não realizada.

## Limites semânticos
Visita não equivale a prompt, sessão, pessoa ou interação humana. Detecção não comprova vazamento ou ataque bem-sucedido. Não classificar processos pelo nome. Consulta comprovadamente vazia: 'Nenhum registro apresentado no período'. Denominador zero: 'Não aplicável'. Cálculo impossível: 'Não foi possível determinar'.
