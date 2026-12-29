# Acronis - Relatório Executivo GenAI Generic

**Versão 1.1.0 | PowerPoint com 17 slides | Identidade visual genérica**

Skill para transformar relatórios **GenAI Protection**, do Acronis Cyber Protect Cloud, em apresentações executivas descritivas no PowerPoint, em português do Brasil, sem interpretações, hipóteses ou recomendações.

## 📦 Download

**[Baixar Skill Acronis - Relatório Executivo GenAI Generic V1.1.0](https://github.com/Acronis-SND-Cloud-Labs/acronis-relatorio-executivo-genai-generic/releases/download/v1.1.0/Acronis-Relatorio-Executivo-GenAI-Generic-v1.1.0.zip)**

Utilize o ZIP disponibilizado em **Assets** na [Release V1.1.0](https://github.com/Acronis-SND-Cloud-Labs/acronis-relatorio-executivo-genai-generic/releases/tag/v1.1.0), e não os arquivos automáticos *Source code*.

## 1. Instalar a Skill diretamente no PowerPoint

O procedimento abaixo descreve como instalar e habilitar a Skill no **PowerPoint para Microsoft 365 com Copilot**.

1. Abra o **PowerPoint** e uma apresentação em branco.
2. Abra o painel lateral do **Copilot**.
3. No canto superior direito do painel, clique nos **três pontos (`...`)**.
4. Selecione **Gerenciar plugins**.
5. Na tela **Gerenciar plugins**, clique em **Adicionar**.
6. No menu aberto, selecione **Carregar** (não escolha *Registrar uma habilidade* nem *Criar manualmente*).
7. Na tela **Carregar habilidade**, clique em **Procurar** ou arraste o arquivo para a área indicada.
8. Selecione o ZIP `Acronis-Relatorio-Executivo-GenAI-Generic-v1.1.0.zip`, baixado da Release.
9. Aguarde o processamento e retorne a **Gerenciar plugins → Habilidades personalizadas**.
10. **Habilite a Skill:** localize `acronis-relatorio-executivo-genai-generic` (o nome pode aparecer abreviado) e mova a chave individual à direita para **Ligado**. Se a chave estiver desligada, ative-a antes de utilizar a Skill.
11. Confira também se a chave geral **Habilidades personalizadas** está ligada. Se necessário, use o botão de atualização (seta circular) e confirme que a Skill permanece habilitada. Se houver erro, revise a mensagem exibida pelo PowerPoint.

**Importante:** os arquivos da habilidade são armazenados na pasta de habilidades do **OneDrive**. O carregamento é pessoal; a implantação para toda a organização possui procedimento e requisitos próprios.

**Documentação oficial Microsoft:** [Utilizar competências personalizadas com o Copilot no PowerPoint](https://support.microsoft.com/pt-br/powerpoint/copilot/copilot-in-powerpoint-skills).

## 2. Gerar e baixar o relatório GenAI Protection no Acronis

1. Acesse a **Cyber Protect Console** do ambiente/cliente que será analisado.
2. No menu da console, abra **Reports (Relatórios)**.
3. Na lista de relatórios, localize **GenAI Protection** e clique no nome para abri-lo. Se ele não estiver na lista, use **Add report (Adicionar relatório)** e escolha o relatório predefinido **GenAI Protection**, quando disponível para sua conta.
4. Confira o **período de coleta** e, se necessário, ajuste-o nas configurações do relatório (**Settings**) antes da exportação.
5. Selecione o relatório e, no canto superior direito, clique em **Download (Baixar)**.
6. Selecione **Excel (.xlsx)** e **PDF (.pdf)** como formatos de exportação. Ao selecionar os dois formatos, a Acronis disponibiliza um **arquivo ZIP** contendo os relatórios.
7. Extraia os arquivos Excel e PDF do ZIP e confira se correspondem ao **mesmo cliente e período**. Envie esses dois arquivos à Skill no PowerPoint.

**Documentação oficial Acronis:** [Reports - Cyber Protect Cloud Console 26.12 - User Guide](https://www.acronis.com/en/support/documentation/CyberProtectionService/reports.html).

> **Observações:** a disponibilidade do relatório depende dos serviços e das quotas habilitadas para a conta. A documentação informa limite de até **1.000 itens em PDF** e **10.000 itens em XLSX**; para volumes maiores, há a opção **Dump data**, que exporta CSV, mas esse não é o formato principal de entrada desta Skill.

O **Excel** é a fonte quantitativa principal. O **PDF** complementa a identificação do cliente, o período, a data de geração e campos ausentes. A Skill também aceita um único formato quando for o único disponível.

## 3. Utilizar a Skill no PowerPoint

1. Abra uma **apresentação em branco** no PowerPoint e o painel do **Copilot**. Verifique antes que a Skill esteja **habilitada** em **Gerenciar plugins → Habilidades personalizadas**.
2. Na caixa de solicitação do Copilot, clique em **+ → Carregar imagens e arquivos**.
3. Selecione os relatórios **`report.xlsx`** e **`report.pdf`** exportados do GenAI Protection. Aguarde até que os dois apareçam anexados na caixa de solicitação. O PowerPoint pode informar que uma cópia será enviada ao OneDrive corporativo.
4. **Invoque a Skill:** na mesma caixa de solicitação, digite `@` e escolha `acronis-relatorio-executivo-genai-generic` na lista de habilidades. Confira que a referência à Skill foi inserida no pedido, além dos dois anexos.
5. Escreva a solicitação de geração da apresentação e envie pelo botão de seta.
6. Ao finalizar, confira os **17 slides**, os valores e gráficos, o período de coleta dos documentos, a formatação pt-BR e a identidade visual antes de salvar o PowerPoint.

**Exemplo de solicitação:**

> [Selecionar com `@` a Skill acronis-relatorio-executivo-genai-generic] Gere uma apresentação executiva de 17 slides com base nos arquivos `report.xlsx` e `report.pdf` anexados. Siga integralmente a sequência, os textos conceituais e o layout definidos na Skill. Utilize somente o período de coleta documentado, sem interpretações, recomendações ou notas nos slides.

**Atenção:** mencionar o nome da Skill apenas como texto comum não substitui a seleção da habilidade pelo `@`. Após a seleção, confirme que a referência à habilidade aparece identificada no campo da solicitação. Se não aparecer na lista, volte a **Gerenciar plugins**, habilite a chave individual e atualize a lista.

**Este projeto é destinado ao uso pelo PowerPoint com Copilot.** Não recomendamos gerar a apresentação pelo Copilot Chat, pois o layout aprovado não foi preservado nesse fluxo durante os testes.

## 4. Estrutura da apresentação

| Slide | Conteúdo |
|---|---|
| 1 | Identificação do relatório |
| 2 | Como ler este relatório |
| 3 | Por que proteger o uso de IA generativa (Shadow AI) |
| 4 | O que o Acronis GenAI Protection monitora |
| 5 | Resumo executivo |
| 6 | Visitas por aplicação |
| 7 a 15 | Indicadores técnicos do relatório |
| 16 | Glossário: termos usados neste relatório |
| 17 | Encerramento: Obrigado! |

## 5. Regras principais

- Período de coleta obtido exclusivamente dos documentos fornecidos, sem duração fixa presumida.
- Excel como fonte quantitativa principal e PDF como fonte complementar.
- Sem inferências, hipóteses ou recomendações sobre os indicadores.
- Formatação numérica e textual em português do Brasil.
- Gráficos e textos editáveis sempre que aplicável.
- Identidade visual genérica, sem logotipos institucionais.
- Sem notas ou comentários nos slides.
- Conferência dos 17 slides e reconciliação dos dados antes da entrega.

## 6. Estrutura do projeto

```text
SKILL.md
agents/
  ui_metadata.yaml
references/
  conceitos.md
  design.md
  formatacao-ptbr.md
  qa.md
  slides.md
  validacao.md
```

## 7. Versionamento

| Versão | Principais características |
|---|---|
| **V1.1.0** | Primeira versão publicada neste repositório recriado; 17 slides, nova sequência, explicações conceituais, glossário e layout genérico. |

A **Release V1.1.0 já está publicada** e contém o ZIP de distribuição em **Assets**.
