# Acronis - Relatório Executivo GenAI Generic

**Versão 1.1.0 | PowerPoint com 17 slides | Identidade visual genérica**

Skill para transformar relatórios **GenAI Protection**, do Acronis Cyber Protect Cloud, em apresentações executivas descritivas, em português do Brasil. Organiza os dados fornecidos sem interpretações, hipóteses ou recomendações e sem logotipos institucionais.

## 📦 Download

**Versão 1.1.0:** [Baixar Acronis - Relatório Executivo GenAI Generic V1.1.0](https://github.com/Acronis-SND-Cloud-Labs/acronis-relatorio-executivo-genai-generic/releases/download/v1.1.0/Acronis-Relatorio-Executivo-GenAI-Generic-v1.1.0.zip)

> **Atenção:** o link acima só funcionará depois da publicação da Release `v1.1.0` com o arquivo `Acronis-Relatorio-Executivo-GenAI-Generic-v1.1.0.zip` anexado em **Assets**. Utilize o ZIP anexado à Release, não os arquivos automáticos *Source code*.

[Consultar as Releases](https://github.com/Acronis-SND-Cloud-Labs/acronis-relatorio-executivo-genai-generic/releases)

## 1. Preparar os relatórios no Acronis

1. Entre no **Acronis Cyber Protect Cloud** e localize a área **Reports**.
2. Selecione o relatório **GenAI Protection** e o período de coleta desejado.
3. Exporte preferencialmente o mesmo relatório em **Excel (.xlsx)** e **PDF (.pdf)**.
4. Confirme que ambos se referem ao mesmo cliente e período antes de enviá-los à Skill.

Consulte a documentação oficial **Reports – Cyber Protect Cloud Console – User Guide** da versão do console em uso para confirmar o procedimento de exportação e os formatos disponíveis.

O **Excel** é a fonte quantitativa principal; o **PDF** complementa identificação do cliente, período, data de geração e campos ausentes. A Skill também aceita somente um dos formatos quando for o único disponível.

## 2. Instalar e utilizar a Skill

1. Baixe o ZIP da versão 1.1.0 na seção **Download**.
2. Instale a Skill na interface de Skills disponível em seu Copilot, conforme a documentação da Microsoft para o ambiente utilizado.
3. Forneça o relatório GenAI Protection em Excel e, quando disponível, o PDF correspondente.
4. Solicite: **“Gere o relatório executivo GenAI Protection com a Skill Generic, mantendo fidelidade aos dados e 17 slides.”**
5. Revise os indicadores da apresentação com os documentos originais antes de distribuí-la.

## 3. Estrutura da apresentação

| Slide | Conteúdo |
|---|---|
| 1 | Identificação do relatório |
| 2 | Como ler este relatório |
| 3 | Por que proteger o uso de IA generativa (Shadow AI) |
| 4 | O que o Acronis GenAI Protection monitora |
| 5 | Resumo executivo |
| 6 | Visitas por aplicação |
| 7 | Dispositivos |
| 8 | Inventário de aplicações |
| 9 | Série diária |
| 10 | Dados sensíveis |
| 11 | Injeção de prompt |
| 12 | Servidores MCP |
| 13 | Processos e usuários |
| 14 | Indicadores complementares |
| 15 | Síntese numérica |
| 16 | Glossário: termos usados neste relatório |
| 17 | Encerramento: “Obrigado!” |

## 4. Regras principais

- **Período:** utilizar exclusivamente o período de coleta registrado nos arquivos fornecidos; não presumir uma duração fixa.
- **Fidelidade:** não inventar números, completar lacunas por suposição ou atribuir riscos e incidentes ao cliente.
- **Reconciliação:** comparar totais e detalhes, sem dupla contagem nem escolha arbitrária entre fontes divergentes.
- **Conceitos:** preservar as explicações de Shadow AI, DLP, injeção de prompt e MCP nos slides conceituais.
- **Layout:** identidade genérica, com barra azul-marinho à esquerda, sem logotipos ou contatos institucionais.
- **Formato:** números e datas em pt-BR; gráficos e textos editáveis.
- **Entrega:** apresentação PowerPoint 16:9 com exatamente 17 slides, sem notas do apresentador, comentários ou anotações ocultas.

## 5. Estrutura do projeto

```text
acronis-relatorio-executivo-genai-generic/
├── SKILL.md
├── agents/
│   └── ui_metadata.yaml
└── references/
    ├── conceitos.md
    ├── design.md
    ├── formatacao-ptbr.md
    ├── qa.md
    ├── slides.md
    └── validacao.md
```

O `README.md` documenta o repositório; o pacote de instalação contém os arquivos necessários à Skill.

## 6. Versionamento

| Versão | Principais características |
|---|---|
| **V1.1.0** | 17 slides; nova sequência; explicações conceituais e glossário; slide 4 com quatro cartões; período documental; encerramento genérico. |
| V1.0.0 | Versão inicial Generic, com 16 slides. |

**Publicação:** a versão 1.1.0 deve ser publicada como uma nova Release, mantendo a V1.0.0 disponível para referência.
