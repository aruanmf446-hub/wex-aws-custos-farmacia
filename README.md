# Relatório de proposta de implementação de serviços AWS

**Data:** 2 de dezembro de 2026  
**Projeto:** Redução dos custos em farmácias com AWS  
**Empresa:** Rede de farmácias fictícia, para fins acadêmicos

## Introdução

A proposta cobre arquivos de operação, geração de relatórios e rotinas de integração de estoque. A implantação começaria com um piloto e uma linha de base de custos. Os benefícios descritos são esperados e dependem dos resultados do piloto.

## Etapa 1 — Amazon S3

**Foco:** armazenar relatórios e exportações operacionais.  
**Implementação:** organizar os objetos por filial e período, bloquear acesso público e aplicar regras de ciclo de vida conforme retenção e frequência de acesso. Comparar o custo de armazenamento, solicitações e recuperação antes de arquivar arquivos.  
**Indicadores:** custo mensal por GB, volume arquivado e tempo de recuperação.

## Etapa 2 — AWS Lambda

**Foco:** processar arquivos de estoque quando chegarem ao S3 sem manter um servidor dedicado a essa rotina.  
**Implementação:** validar o arquivo, consolidar quantidades e gravar a saída em um prefixo separado para evitar que ela dispare a mesma função. Registrar falhas e usar a identificação do objeto para impedir processamento duplicado.  
**Indicadores:** custo por arquivo processado, duração e taxa de falhas.

## Etapa 3 — AWS Budgets

**Foco:** detectar desvios de gasto e permitir intervenção antes do fechamento mensal.  
**Implementação:** definir um orçamento mensal a partir da linha de base e enviar alertas de gasto realizado e previsto aos responsáveis. Usar tags por ambiente e centro de custo para investigar os desvios.  
**Indicadores:** gasto mensal em relação ao orçamento e tempo de resposta aos alertas.

## Validação e conclusão

Comparar um ciclo mensal completo da operação atual com um ciclo do piloto, normalizando volume de arquivos e transações. Avaliar custo total, incluindo armazenamento, requisições, transferência, execução e logs. Expandir para outras filiais se o piloto reduzir o custo por arquivo e atender aos requisitos de processamento, retenção e recuperação.
