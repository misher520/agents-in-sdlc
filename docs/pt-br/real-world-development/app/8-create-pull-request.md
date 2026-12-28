---
title: "Lição 8 - Crie e faça merge do PR do recurso"
description: "Revise em conjunto a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações das instruções e da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora, você revisará tudo em conjunto e abrirá um pull request. Você fez merge manualmente do PR de avaliações por estrelas; desta vez, deixará que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos o recurso, as atualizações das instruções e da skill e o agente de QA em alguns PRs separados. Para simplificar o workshop, você manteve todo o fluxo de filtragem e qualidade em uma única sessão e branch, e incluirá todo esse trabalho neste PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de merge.
- inspecionar o PR completo do recurso e as evidências de verificação.
- autorizar o Agent Merge somente depois da revisão e confirmar que o PR foi mesclado.

## Cenário

Durante o fluxo de trabalho de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora, a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização do merge sob o controle do desenvolvedor.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir um pull request no aplicativo GitHub Copilot. Quando habilitado, a sessão do aplicativo lê o pull request e resolve os bloqueios — corrige verificações de integração contínua (CI) com falha, responde a comentários de revisão e faz rebase quando necessário — e faz o merge assim que o GitHub permite. O processo é executado em segundo plano, continua após reinicializações do aplicativo e é desativado automaticamente quando o pull request é mesclado.

Até agora, você selecionou **Merge pull request**. O Agent Merge pode assumir essa responsabilidade, mas a edição de código e o merge ainda exigem sua autorização explícita. Revise as ações permitidas e o trabalho antes de conceder permissão para fazer merge.

## Use o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo do PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione o menu suspenso ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. A escolha da opção no menu suspenso, por si só, não o inicia.

O processo do Agent Merge começará. Ele vai:

- Criar o pull request com um título e uma descrição.
- Se a sessão tiver sido iniciada a partir de uma issue, incluir uma referência à issue relacionada no corpo da descrição.
- Fazer rebase ou resolver possíveis conflitos de merge com a branch de destino.
- Acompanhar o processo de CI para garantir que todas as verificações sejam aprovadas.
- Acompanhar o PR em busca de comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e fazer atualizações para resolver esses comentários.
- Opcionalmente, fazer merge automático do PR quando tudo for concluído com sucesso.

Vamos permitir que o Agent Merge também faça o merge do PR depois da aprovação de todas as verificações.

5. Revise o diff do PR e as evidências de verificação antes de conceder permissão para fazer merge.
6. Selecione o menu suspenso ao lado de **Agent Merge**.
7. Confirme que há uma marca de seleção ao lado de **Merge pull request**.
8. Peça explicitamente ao agente que faça o merge:

    ```plaintext
    Faça merge do PR quando todas as verificações e aprovações obrigatórias forem concluídas. Não ignore as proteções do repositório.
    ```

9. Acompanhe o progresso e resolva eventuais bloqueios. Confirme que o status do PR é **Merged** antes de continuar. A permissão de merge habilitada ou um agente em execução não confirma que o merge foi concluído.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem as permissões ausentes. Resolva esses bloqueios antes de continuar.

## Resumo e próximas etapas

Você automatizou várias etapas do processo de desenvolvimento, incluindo a geração, os testes e a validação do código, além do processo de pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de merge.
- inspecionou o PR completo do recurso e as evidências de verificação.
- autorizou o Agent Merge somente após a revisão e confirmou que o PR foi mesclado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma forma mais completa de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
