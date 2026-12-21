---
title: Migrando sua empresa para GitHub Actions
description: Planeje e execute uma migração assistida por IA do sistema de CI/CD existente para GitHub Actions, movendo repositórios em ondas sem interromper a entrega.
product: GitHub Actions
documentType: article
lang: pt-BR
plan: free-pro-team@latest
source: https://docs.github.com/pt/actions/tutorials/migrate-to-github-actions/migrate-an-enterprise
captured: '2026-12-21'
section: Tutorials / Migrate to github actions
---

# Migrando sua empresa para GitHub Actions

_Planeje e execute uma migração assistida por IA do sistema de CI/CD existente para GitHub Actions, movendo repositórios em ondas sem interromper a entrega._

## Introduction

Este guia é para administradores que estão migrando muitos pipelines de um sistema de CI/CD existente, como Jenkins, Azure DevOps, GITLab CI/CD ou CircleCI, para GitHub Actions.

Ao final deste guia, você terá:

* Um design de destino que melhora sua configuração atual
* Um inventário dinâmico de quais repositórios usam qual sistema de CI/CD e até onde cada um deles migrou
* Um grupo de migração piloto e um plano para futuras ondas de migração
* Ferramentas de IA para converter a sintaxe de pipeline nos padrões da sua organização
* Um plano para desativar o sistema de CI/CD antigo

Este guia se baseia em [actions-migrations-via-copilot](https://github.com/github/actions-migrations-via-copilot), um projeto código aberto de GitHub. Você pode usar o projeto para sua migração ou aplicar os mesmos princípios para planejar uma migração usando suas próprias ferramentas.

## Escolher um grupo piloto

Ao usar este guia, recomendamos começar com um piloto. Escolha um pequeno grupo de primeiros usuários e um punhado de pipelines que representam a variedade da sua configuração atual, como seu tipo de build mais comum, um pipeline de implantação e um pipeline com aprovações. Em seguida, você seguirá este guia para migrar esses repositórios antes de expandir para o restante da sua empresa.

## Planeje o estado de destino

Antes de converter qualquer coisa, decida como deve ser sua GitHub Actions configuração. Trate a migração como uma chance de melhorar seu sistema de CI/CD em vez de uma migração linha por linha. Os pipelines que cresceram ao longo dos anos em outro sistema geralmente contêm credenciais desnecessariamente amplas ou lógica duplicada.

Para cada padrão em seu sistema existente, escolha o equivalente a GitHub Actions que você deseja obter ao final.

| Em seu sistema existente | Apontar para GitHub Actions |
| --- | --- |
| Um repositório de credenciais global simples que cada pipeline pode ler | Segredos com escopo para a organização, repositório ou ambiente que precisam deles |
| Credenciais de nuvem de longa duração armazenadas no sistema de CI | Tokens de curta duração emitidos por meio do OpenID Connect (OIDC). Consulte [OpenID Connect](../../concepts/security/openid-connect.md). |
| Etapas manuais de aprovação e promoção | Ambientes com regras de proteção de implantação. Consulte [Gerenciar ambientes para implantação](../../how-tos/deploy/configure-and-manage-deployments/manage-environments.md). |
| Lógica de pipeline copiada entre muitos repositórios | Um pequeno número de fluxos de trabalho reutilizáveis que as equipes chamam. Consulte [Reutilizar fluxos de trabalho](../../how-tos/reuse-automations/reuse-workflows.md). |
| Criar agentes com amplo acesso | Executores com escopo para as organizações e repositórios que precisam deles, com permissões de privilégio mínimo `GITHUB_TOKEN` em cada fluxo de trabalho |

Identifique os portões e verificações em seu sistema existente e verifique se você pode implementá-los com GitHub Actions. Identifique todos os processos, integrações e ferramentas de terceiros que serão afetadas pela sua migração e faça um plano para quaisquer atualizações que você precise fazer.

Considere como a migração pode afetar suas preocupações de conformidade. Por exemplo, as ferramentas de análise de segurança e verificação de credenciais existentes funcionarão com GitHub Actions, ou você precisará usar novas ferramentas?

## Faça o inventário dos seus pipelines

Registre o sistema de CI/CD de origem de cada repositório e o status de migração em um inventário compartilhado. Identifique quais pipelines são usados ativamente e precisam ser migrados e quais podem ser deixados para trás.

Seu inventário também deve incluir todos os pipelines definidos fora de um repositório, como trabalhos freestyle jenkins ou Azure DevOps pipelines de lançamento clássicos.

Se os repositórios estiverem GitHubhospedados, você poderá usar propriedades personalizadas para criar um rastreador de migração ao vivo junto com seu inventário de pipelines individuais. Por exemplo, você pode usar:

* `ci_source`, com valores como `Jenkins`, `Azure DevOps`e `GitLab`
* `migration_status`, com valores como `Not started`, `In progress`, `Side by side`, `Migrated` e `Retired`

Em seguida, você pode filtrar repositórios para selecionar uma onda de migração, por exemplo, com `org:YOUR-ORG props.ci_source:Jenkins props.migration_status:"Not started"`. Consulte [Como gerenciar propriedades personalizadas para repositórios na sua organização](https://docs.github.com/pt/organizations/managing-organization-settings/managing-custom-properties-for-repositories-in-your-organization).

Seja qual for o método de acompanhamento usado, mantenha-o atualizado durante toda a migração. Se o código-fonte estiver hospedado em outro lugar, inclua movê-lo para GitHub no plano de migração.

## Classificar seus segredos e variáveis

Antes de converter os pipelines, faça o inventário das credenciais e dos valores de configuração que eles usam. Essa é a sua chance de restringir o acesso em vez de levar credenciais amplas para GitHub Actions.

Para cada valor que um pipeline usa, decida:

* **É sensível?** Armazene credenciais, tokens e chaves como segredos. Armazene configurações não confidenciais, como nomes de região e sinalizadores de recursos, como variáveis. Confira [Usar segredos em ações do GitHub](../../how-tos/write-workflows/choose-what-workflows-do/use-secrets.md) e [Armazenar informações em variáveis](../../how-tos/write-workflows/choose-what-workflows-do/use-variables.md).
* **Quem precisa disso?** Armazene-o no nível mais estreito que funciona: um ambiente, um repositório ou uma organização com acesso limitado a repositórios selecionados.
* **Você pode removê-lo?** Se o valor for uma credencial de nuvem de longa duração, planeje substituí-lo pelo OIDC, em que o provedor de nuvem e a implantação dão suporte a ele.

Registrar nomes e escopos de segredo em seu inventário, nunca valores secretos.

Você desejará criar novas credenciais com escopo restrito para GitHub Actions em vez de copiar as credenciais do sistema antigo. Isso significa que você poderá revogar as credenciais antigas na descontinuação sem quebrar nada.

## Criar ferramentas de IA para migração

Muitas empresas tiveram sucesso usando agentes de IA para converter pipelines. Os agentes são bons em lidar com a imprevisibilidade de pipelines do mundo real e na implementação dos padrões da sua organização.

[actions-migrations-via-copilot](https://github.com/github/actions-migrations-via-copilot) inclui mapeamentos de sintaxe e um conjunto de linha de base de padrões de migração, como fixar ações para confirmar SHAs verificados e definir permissões de privilégio mínimo. Trate-os como um ponto de partida e estenda-os com os próprios padrões da sua organização.

Se você estiver criando ferramentas personalizadas, poderá criar agentes personalizados, habilidades ou plug-ins com padrões de migração compartilhados.

### Definir padrões de migração compartilhados

Defina os padrões de migração da sua organização. Por exemplo:

* **Ações aprovadas.** Especifique as ações aprovadas e verifique suas referências de dependência.
  Se suas organizações usarem os arquivos de bloqueio de dependência de fluxo de trabalho, os fluxos de trabalho migrados poderão fazer referência a uma tag, e os arquivos de bloqueio poderão bloquear tags para uma SHA de commit. Caso contrário, exija que os fluxos de trabalho incluam SHAs de commit de comprimento completo para referências a ações externas. Consulte [Arquivos de bloqueio de dependências do fluxo de trabalho](../../concepts/security/workflow-dependency-lockfiles.md).
* **Permissões de token.** Exija permissões explícitas com o menor privilégio possível `GITHUB_TOKEN`, concedendo permissões adicionais apenas aos trabalhos que precisam delas.
* **Segredos e configuração.** Defina convenções de nomenclatura de segredo e de variável de configuração e acesso à organização, ao repositório e ao ambiente com escopo adequado. Mantenha os valores de credencial fora do código-fonte, dos prompts e dos relatórios.
* **Comportamento e validação.** Preservar o comportamento do fluxo de trabalho e os portões de aprovação de implantação, e exigir testes representativos contra o sistema de origem. Exigir um relatório que identifique explicitamente controles ausentes ou não convertidos.

Continue a refinar esses padrões após o piloto e cada onda de migração subsequente.

## Executar a migração

Com os padrões da sua organização em vigor, você está pronto para migrar pipelines, começando com sua onda piloto.

### 1. Identificar responsáveis pela migração

Identifique as equipes que serão responsáveis pela migração de pipelines e envie-lhes os recursos e instruções necessários. Como um bom ponto de partida, você pode enviar às pessoas o guia cookbook [Migrando fluxos de trabalho de CI/CD para GitHub Actions](https://docs.github.com/pt/enterprise-cloud@latest/copilot/tutorials/copilot-cookbook/refactor-code/migrate-cicd-workflows) Copilot. Este guia já inclui muitas das recomendações deste artigo, e você pode complementá-lo com os padrões da sua própria organização.

### 2. Consolidar em um código reutilizável

Examine cada onda de migração em busca de padrões que se repitam entre repositórios, como as mesmas etapas de build, teste ou implantação. Substitua esses padrões por um pequeno número de fluxos de trabalho reutilizáveis e adicione-os aos padrões de migração para a próxima onda.

### 3. Verificar a conversão antes da entrada em produção

Verifique cada fluxo de trabalho convertido antes da virada. Execute um linter como [actionlint](https://github.com/rhysd/actionlint) para detectar erros de sintaxe e, em seguida, execute fluxos de trabalho representativos e confirme se os resultados correspondem ao sistema de origem.

A conversão assistida por IA tende a falhar de maneiras previsíveis, portanto, examine também o que o agente fez. Procure qualquer coisa que o agente tenha inventado, como referências de ação ou SHAs de commit que não existem, riscos de segurança que ele carregou do sistema antigo e etapas de aprovação ou outros controles que ele removeu sem sinalizar erro. Verifique se os relatórios de migração contêm apenas nomes de segredos e rotacione qualquer credencial que possa ter sido exposta.

Como um padrão incorreto pode aparecer em todos os repositórios em uma onda, examine o piloto como um conjunto antes de expandir. Repita essa revisão para cada onda subsequente antes de converter a próxima. Para obter mais diretrizes sobre como proteger fluxos de trabalho, consulte [Referência de uso seguro](../../reference/security/secure-use.md).

## Execute ambos os sistemas lado a lado

Execute os pipelines antigos e novos em paralelo até ter certeza de que os novos fluxos de trabalho estão estáveis e que a experiência dos desenvolvedores não foi degradada.

* Se o sistema existente ler a configuração de pipeline do repositório, como um `Jenkinsfile` ou `.gitlab-ci.yml`, mantenha esse arquivo em vigor até a substituição. Removê-lo ou arquivá-lo durante a conversão interrompe o pipeline antigo antes que você possa comparar os resultados.
* Permitir que apenas um sistema implante de cada vez, para que uma versão não seja executada duas vezes.
* Se você precisar dos artefatos de compilação ou logs do sistema antigo, arquive-os antes de desativá-lo.
* Quando um repositório estiver estável, alterne as implantações para GitHub Actions e marque-o como migrado em seu inventário.

## Implantar em toda a empresa

Depois que o piloto for bem-sucedido, use o que você aprendeu para atualizar seu processo. Em seguida, migre os pipelines restantes em ondas, aplicando o que você aprende ao longo do caminho para minimizar a interrupção.

1. **Identificar fases.** Agrupe os repositórios restantes por sistema de CI/CD de origem e complexidade e migre um grupo de cada vez. Decida se uma equipe central migrará cada onda ou se as equipes migrarão seus próprios repositórios usando os padrões definidos durante o piloto. Repita as etapas neste guia para cada onda, desativando o sistema antigo somente quando a migração completa for concluída.
2. **Defina um prazo.** Defina uma data para desativar o sistema antigo, como o fim do contrato com seu provedor atual, e informe as equipes antecipadamente. Examine a cadência da sua empresa e a carga de trabalho de cada equipe individual e agende a migração de cada equipe em um momento que não afetará sua capacidade de entrega. Podem mostrar os sucessos de outras equipas para garantir que a migração é possível e desejável.

## Desativar o sistema antigo

Mantenha o sistema antigo disponível para repositórios fora do piloto que ainda dependem dele. Depois que cada repositório na migração completa for migrado, você poderá desativar completamente o sistema antigo.

1. Verifique a configuração do pipeline de origem em busca de segredos gravados diretamente nos arquivos. Altere qualquer um que encontrar, mesmo que eles não sejam mais usados.
2. Desabilite todos os pipelines restantes no sistema de CI/CD antigo e arquive ou remova a configuração do pipeline de origem de seus repositórios.
3. Revogar credenciais usadas somente pelo sistema antigo. Para credenciais compartilhadas, coordene com as outras equipes que as usam antes de rotacioná-las ou substituí-las.
4. Desligue o sistema antigo e certifique-se de que ninguém possa ativá-lo novamente.
5. Atualize seu inventário para registrar que a descontinuação está concluída.
