---
title: "Lição 8 - Criar e mesclar a PR do recurso"
description: "Revise juntos a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Sua implementação de filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora é hora de revisá-los juntos e abrir uma pull request. Você mesclou a pull request (PR) de avaliações por estrelas pessoalmente; desta vez, você permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações das instruções, a atualização da skill e o agente de QA em algumas PRs distintas. Para simplificar o workshop, você manteve todo o fluxo de filtragem e qualidade em uma conversa e uma branch, e todo esse trabalho entrará nesta PR.

Nesta lição, você:

- aprenderá o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionará a alteração completa do recurso e as evidências de verificação;
- criará a PR de filtragem;
- habilitará o Agent Merge somente após a revisão e confirmará que a PR foi mesclada.

## Cenário

Durante todo o fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. A Tailspin Toys agora deseja automatizar o restante do trabalho da PR, mantendo a autorização de mesclagem sob o controle da pessoa desenvolvedora.

## Apresentando o Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir uma pull request. Quando habilitado, o Copilot resolve o que está bloqueando a PR — corrige falhas nas verificações de integração contínua (CI), responde a comentários de revisão e faz rebase quando necessário — e, em seguida, habilita a mesclagem automática do GitHub quando o repositório permitir.

Até agora, você selecionou **Merge pull request** pessoalmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e decida que ele está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar a PR

Com todo o código criado, vamos revisá-lo juntos, criar a PR e permitir que o Agent Merge gerencie o restante do processo.

1. Retorne ao seu Codespace.
2. Abra a caixa de diálogo do agente digitando `/agent`.
3. Selecione **Default** na lista de opções e pressione <kbd>Enter</kbd>.
4. Crie uma nova PR usando o comando `/pr create`.
5. Ative o Agent Merge usando `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua da PR. Quando tudo for concluído com sucesso, ele fará a mesclagem.
7. Confirme que você vê uma mensagem do Copilot semelhante a `"PR #14 was squash-merged successfully."`.

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de mesclagem, configurações do repositório ou permissões ausentes. Se ele estiver bloqueado, leia o motivo informado e conclua a mesclagem revisada manualmente quando o repositório permitir.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo geração de código, testes e validação e, agora, o processo de pull request. Nesta lição, você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionou a alteração completa do recurso e as evidências de verificação;
- criou a PR de filtragem;
- habilitou o Agent Merge somente após a revisão e confirmou que a PR foi mesclada.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
