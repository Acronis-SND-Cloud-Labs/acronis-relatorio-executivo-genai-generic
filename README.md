# Acronis - Relatório Executivo GenAI Generic

**Versão 1.1.0 | PowerPoint com 17 slides | Identidade visual genérica**

Skill para transformar relatórios **GenAI Protection**, do Acronis Cyber Protect Cloud, em apresentações executivas descritivas, em português do Brasil. Organiza os dados fornecidos sem interpretações, hipóteses ou recomendações e sem logotipos institucionais.

## 📦 Download

**Versão 1.1.0:** [Baixar Acronis - Relatório Executivo GenAI Generic V1.1.0](https://github.com/Acronis-SND-Cloud-Labs/acronis-relatorio-executivo-genai-generic/releases/download/v1.1.0/Acronis-Relatorio-Executivo-GenAI-Generic-v1.1.0.zip)

Baixe o **ZIP anexado em Assets** na [Release V1.1.0](https://github.com/Acronis-SND-Cloud-Labs/acronis-relatorio-executivo-genai-generic/releases/tag/v1.1.0), e não os arquivos automáticos **Source code** do GitHub.

## Instalar a Skill no Microsoft Copilot

**Pré-requisitos:** acesso ao **Microsoft Copilot (Premium)** e permissão para abrir **Agentes e Habilidades**. A funcionalidade não está disponível no Copilot Chat básico, conforme a documentação da Microsoft.

1. Baixe o arquivo ZIP da seção **Download**. Não é necessário descompactá-lo para o carregamento.
2. Abra o **Microsoft Copilot** e vá para a **Página Inicial**.
3. Na área **Agentes**, abra **Mais agentes** (a documentação da Microsoft orienta clicar com o botão direito em **Agentes**).
4. No menu **Adicionar**, selecione **Carregar habilidade**.
5. Selecione o ZIP `Acronis-Relatorio-Executivo-GenAI-Generic-v1.1.0.zip`.
6. Confira o nome e a descrição apresentados e clique em **Salvar**.
7. Abra a habilidade instalada e revise as instruções e os arquivos incluídos.

**Documentação oficial Microsoft:** [Criar e editar habilidades com o Copilot](https://support.microsoft.com/pt-br/microsoft-365-copilot/create-edit-skills-copilot).

> **Observação:** se a opção **Carregar habilidade** não aparecer, confirme os pré-requisitos e as permissões com o administrador do Microsoft 365. A disponibilidade da interface pode variar.

## Preparar os relatórios no Acronis

1. Acesse o **Acronis Cyber Protect Cloud** e localize a área **Reports**.
2. Selecione o relatório **GenAI Protection** e o período de coleta desejado.
3. Exporte, preferencialmente, o mesmo relatório em **Excel (.xlsx)** e **PDF (.pdf)**.
4. Confira se ambos se referem ao mesmo cliente e período antes de enviá-los à Skill.

Consulte a documentação oficial **Reports - Cyber Protect Cloud Console - User Guide** da versão do console em uso para confirmar o procedimento de exportação e os formatos disponíveis.

O **Excel** é a fonte quantitativa principal; o **PDF** complementa identificação do cliente, período, data de geração e campos ausentes. A Skill também aceita somente um dos formatos quando for o único disponível.

## Utilizar a Skill

1. No Microsoft Copilot, selecione a Skill instalada.
2. Anexe o Excel e/ou PDF do relatório GenAI Protection.
3. Solicite a geração da apresentação executiva em PowerPoint.
4. Confira os dados, os 17 slides, os gráficos e o período de coleta antes de distribuir o resultado.

## Estrutura da apresentação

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

## Regras principais

- Utilizar exclusivamente o **período de coleta registrado nos arquivos fornecidos**, sem duração fixa presumida.
- Preservar a fidelidade aos dados de origem, sem inferir riscos, causas, incidentes ou recomendações.
- Manter números, percentuais e rótulos em **pt-BR**.
- Preservar gráficos e textos editáveis sempre que aplicável.
- Aplicar identidade visual genérica, sem logotipos institucionais.
- Não inserir notas ou comentários nos slides.
- Validar os 17 slides e reconciliar os indicadores com as fontes antes da entrega.

## Estrutura do projeto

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

## Versionamento

- **V1.1.0:** estrutura de 17 slides, contextualização conceitual e consolidação das regras técnicas.
- **V1.0.0:** versão inicial da Skill Generic.

Consulte as [Releases](https://github.com/Acronis-SND-Cloud-Labs/acronis-relatorio-executivo-genai-generic/releases) para obter o pacote publicado.
