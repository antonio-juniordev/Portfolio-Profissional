# Analisador Automático de CNPJ

### Automação de análise cadastral com Inteligência Artificial

## Sobre o projeto

Solução de automação desenvolvida para apoiar processos de análise cadastral de empresas, integrando consulta de dados por API, processamento de informações e Inteligência Artificial generativa.

O projeto utiliza uma planilha Google Sheets como ponto de entrada, o Make para orquestrar as etapas, a BrasilAPI para consulta cadastral e o Google Gemini para interpretar os dados e gerar um parecer analítico.

## Objetivos

- Automatizar consultas cadastrais de empresas.
- Reduzir atividades manuais na coleta e organização de informações.
- Integrar APIs e ferramentas de produtividade.
- Aplicar Inteligência Artificial à análise de dados empresariais.
- Gerar pareceres que apoiem processos de análise e compliance.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Make | Orquestração da automação |
| BrasilAPI | Consulta de dados cadastrais por CNPJ |
| Google Sheets | Entrada e armazenamento das informações |
| Google Gemini | Interpretação dos dados e geração de parecer |
| HTTP | Comunicação com a API |

## Fluxo de funcionamento

1. **Entrada:** inclusão de um CNPJ em uma nova linha do Google Sheets.
2. **Monitoramento:** o Make identifica a nova linha.
3. **Consulta cadastral:** uma requisição HTTP acessa a BrasilAPI.
4. **Análise inteligente:** os dados retornados são enviados ao Google Gemini.
5. **Geração de parecer:** a IA interpreta as informações e produz uma análise textual.
6. **Registro:** o Make atualiza a planilha com os dados e o parecer gerado.

## Arquitetura da automação

```text
Google Sheets
     |
     v
Make - Watch New Rows
     |
     v
HTTP - BrasilAPI
     |
     v
Google Gemini AI
     |
     v
Google Sheets - Update a Row
```

## Informações processadas

A estrutura da planilha contempla:

- CNPJ.
- Razão social.
- Situação cadastral.
- Data de abertura.
- Capital social.
- CNAE principal.
- Parecer da IA.

## Aplicações práticas

- Análise cadastral de fornecedores.
- Apoio à avaliação inicial de clientes.
- Triagem de informações para compliance.
- Processos de onboarding de empresas.
- Organização e padronização de análises cadastrais.

## Desenvolvimento e participação

**Atividades realizadas:**

- Planejamento da solução e do fluxo de automação.
- Configuração dos módulos no Make.
- Integração com a BrasilAPI por requisição HTTP.
- Configuração da integração com Google Gemini.
- Elaboração e refinamento das instruções para IA.
- Mapeamento dos campos da planilha.
- Testes de execução e validação dos resultados.

## Demonstração do projeto

O projeto possui um repositório próprio com documentação e evidências visuais da automação.

**[Acessar repositório do Analisador Automático de CNPJ](https://github.com/antonio-juniordev/Analisador-Automatico-CNPJ)**

## Considerações

O parecer produzido pela Inteligência Artificial é um instrumento de apoio à análise e não substitui consultas oficiais, validações documentais ou avaliação profissional.

Este projeto demonstra a aplicação de automação e IA generativa em processos empresariais, conectando dados, integração de serviços e análise inteligente.

---

**Projeto desenvolvido na interseção entre Processos, Automação e Inteligência Artificial.**
