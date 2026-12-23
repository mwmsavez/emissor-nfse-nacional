# Emissor de NFS-e pelo padrão nacional

Aplicativo Windows que emite, consulta e cancela Nota Fiscal de Serviço eletrônica direto na API do
Emissor Nacional (Sefin Nacional), com o certificado digital A1 da empresa.

> Este repositório é uma vitrine do projeto. O código é privado, porque contém configurações e dados
> de empresas reais. Todas as telas usam empresas, clientes e notas inventados.

![Emissão de nota com serviço e descrição lembrados da última nota do cliente](telas/emitir-nota.png)

## O problema

No fim de 2026, o município migrou a nota de serviço para o Emissor Nacional. Pelo site do governo,
quem emitia convivia com quedas, instabilidade e burocracia para entrar, emitir e baixar a nota. A
alternativa era integrar um sistema próprio à API oficial.

## Para quem serve

Microempresas e empresas de pequeno porte do Simples Nacional que emitem nota de serviço em
municípios conveniados ao Emissor Nacional. Há duas versões da mesma base:

| | Sem retenção | Com retenção |
|---|---|---|
| ISS retido pelo tomador | Não | Sim, com alíquota informada |
| Distribuição | Duas marcas (white-label) | Marca neutra |

## O que faz

- Emite, valida sem enviar, consulta e cancela NFS-e
- Importa as empresas a partir dos certificados instalados no Windows
- Busca nome e endereço do cliente pelo CNPJ
- Lembra o serviço e a descrição da última nota de cada cliente
- Inclui IBS e CBS nas notas de competência a partir de janeiro de 2027, com os códigos da tabela oficial
- Atende serviços de obra e de eventos, com os dados que o governo exige neles
- Confere o CEP e procura o correto pela rua quando o do cadastro não existe mais
- Valida o XML no XSD oficial e nas regras do regime antes de enviar
- Consulta a API antes de reenviar, para não duplicar a nota quando a conexão cai
- Guarda XML e PDF em pasta por mês, com o nome do cliente
- Linha de comando para suporte e automação

## Telas

| ISS retido, com o valor a receber | Validação sem enviar |
|---|---|
| ![ISS retido pelo tomador](telas/iss-retido.png) | ![Resultado da validação](telas/so-validar.png) |
| **Notas emitidas** | **Início** |
| ![Histórico de notas](telas/notas-emitidas.png) | ![Tela inicial](telas/inicio.png) |
| **IBS e CBS, na competência de 2027** | **Configurações** |
| ![Campos de IBS e CBS preenchidos](telas/ibs-cbs.png) | ![Escolha do ambiente e da pasta das notas](telas/configuracoes.png) |

## Como funciona

```mermaid
flowchart TD
    App["App WPF"] --> Aplic["Aplicacao"]
    Cli["CLI"] --> Aplic
    Aplic --> Core["Core"]
    Core -->|mTLS| Sefin["Sefin Nacional"]
    Core -->|mTLS| ADN["ADN"]
    Core --> Publicos["Cadastro de CNPJ e consulta de CEP"]
```

| Projeto | Papel |
|---|---|
| `NfseNacional.Core` | Modelo da DPS (o arquivo que o governo transforma em nota), XML em dois leiautes, assinatura XMLDSIG, validação XSD, numeração, clientes HTTP |
| `NfseNacional.Aplicacao` | Configuração, serviço de emissão, histórico, memória por cliente |
| `NfseNacional.App` | Aplicativo WPF, com marca e edição escolhidas na compilação |
| `NfseNacional.Cli` | Executável de linha de comando |
| `NfseNacional.Tests` | Testes em xUnit |

## Tecnologias

C# · .NET 8 · WPF · XML, XSD e XMLDSIG · mTLS com certificados ICP-Brasil · xUnit · Inno Setup · PowerShell

## Situação

Em uso. 488 testes automatizados. Emissão, consulta e cancelamento autorizados no ambiente de testes
do governo (produção restrita).

A versão de 23/12/2026 já inclui IBS e CBS, com cinco notas autorizadas nesse mesmo ambiente.
Faltam dois campos do Simples Nacional que o governo previa publicar em 24/12/2026.

Fora do escopo: MEI, regime geral, exportação de serviço, retenção de tributos federais e locação
(item 99). Obra e eventos são atendidos só na cidade da empresa. A tabela de códigos de serviço embutida é a de um município; nos outros, o código é digitado. O PDF da nota é
baixado do portal do governo pelo usuário.

## Como foi feito

Idealização, escopo fiscal, requisitos e testes em produção por **Max William Minetto**
([Savez](https://savez-portfolio.vercel.app)). Código e testes automatizados escritos com IA
(Claude Code), sob essa direção.
