# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Lista de permissões](#lista-de-permissões)
3. [Páginas](#páginas)

   1. [Permissões](#permissões)
   2. [Permissão individual](#permissão-individual)
   3. [Visualizar permissão](#visualizar-permissão)
   4. [Editar permissão](#editar-permissão)

## Notas iniciais

As permissões são, em última análise, o que autoriza determinado usuário a acessar e/ou executar determinada ação na aplicação.

Elas não estão ligadas diretamente aos usuários, mas sim aos perfis. Os perfis, por sua vez, é que possuem vínculo com os usuários.

Exemplo: O usuário Fulano possui o perfil ***Gerente de Negócio***. Este perfil, por sua vez, possui a permissão ***Solicitar Processo***. Portanto, Fulano pode executar a ação ***Solicitar Processo***.

⬆️ [Voltar](#conteúdo)

## Lista de permissões

As permissões existentes são as seguintes, agrupadas pela funcionalidade em nível macro, que elas estão vinculadas:

| Funcionalidade | Permissão | Descrição |
| --- | --- | --- |
| Importação | Criar | Permissão para solicitar a importação forçada de dados |
| Log | Visualizar todos | Permissão para visualizar todos os arquivos de log da aplicação |
| Log | Visualizar | Permissão para visualizar em detalhes os arquivos de log da aplicação |
| Log | Excluir | Permissão para excluir os arquivos de log da aplicação |
| Atividade | Visualizar todas | Permissão para visualizar todos os registros de atividade e/ou uso da aplicação |
| Atividade | Visualizar | Permissão para visualizar em detalhes os registros de atividade e/ou uso da aplicação |
| Atividade | Excluir | Permissão para excluir os registros de atividade e/ou uso da aplicação |
| Permissão | Visualizar todas | Permissão para visualizar todas as permissões cadastradas |
| Permissão | Visualizar | Permissão para visualizar em detalhes as permissões cadastradas |
| Permissão | Atualizar | Permissão para atualizar as permissões cadastradas |
| Perfil | Visualizar todos | Permissão para visualizar todos os perfis cadastrados |
| Perfil | Visualizar | Permissão para visualizar em detalhes os perfis cadastrados |
| Perfil | Criar | Permissão para criar os perfis |
| Perfil | Atualizar | Permissão para atualizar os perfis cadastrados |
| Perfil | Excluir | Permissão para excluir os perfis cadastradas |
| Usuário | Visualizar todos | Permissão para visualizar todos os usuários cadastrados |
| Usuário | Visualizar | Permissão para visualizar em detalhes os usuários cadastrados |
| Usuário | Atualizar | Permissão para atualizar os usuários cadastrados |
| Lotação | Visualizar todas | Permissão para visualizar todas as lotações cadastradas |
| Lotação | Atualizar | Permissão para atualizar as lotações cadastradas |
| Localidade | Visualizar todas | Permissão para visualizar todas as localidades cadastradas |
| Localidade | Visualizar | Permissão para visualizar em detalhes as localidades cadastradas |
| Localidade | Criar | Permissão para criar as localidades |
| Localidade | Atualizar | Permissão para atualizar as localidades cadastradas |
| Localidade | Excluir | Permissão para excluir as localidades cadastradas |
| Prédio | Visualizar todos | Permissão para visualizar todos os prédios cadastrados |
| Prédio | Visualizar | Permissão para visualizar em detalhes os prédios cadastrados |
| Prédio | Criar | Permissão para criar os prédios |
| Prédio | Atualizar | Permissão para atualizar os prédios cadastrados |
| Prédio | Excluir | Permissão para excluir os prédios cadastrados |
| Andar | Visualizar todos | Permissão para visualizar todos os andares cadastrados |
| Andar | Visualizar | Permissão para visualizar em detalhes os andares cadastrados |
| Andar | Criar | Permissão para criar os andares |
| Andar | Atualizar | Permissão para atualizar os andares cadastrados |
| Andar | Excluir | Permissão para excluir os andares cadastrados |
| Sala | Visualizar todas | Permissão para visualizar todas as salas cadastradas |
| Sala | Visualizar | Permissão para visualizar em detalhes as salas cadastradas |
| Sala | Criar | Permissão para criar as salas |
| Sala | Atualizar | Permissão para atualizar as salas cadastradas |
| Sala | Excluir | Permissão para excluir as salas cadastradas |
| Estante | Visualizar todas | Permissão para visualizar todas as estantes cadastradas |
| Estante | Visualizar | Permissão para visualizar em detalhes as estantes cadastradas |
| Estante | Criar | Permissão para criar as estantes |
| Estante | Atualizar | Permissão para atualizar as estantes cadastradas |
| Estante | Excluir | Permissão para excluir as estantes cadastradas |
| Prateleira | Visualizar todas | Permissão para visualizar todas as prateleiras cadastradas |
| Prateleira | Visualizar | Permissão para visualizar em detalhes as prateleiras cadastradas |
| Prateleira | Criar | Permissão para criar as prateleiras |
| Prateleira | Atualizar | Permissão para atualizar as prateleiras cadastradas |
| Prateleira | Excluir | Permissão para excluir as prateleiras cadastradas |
| Caixa | Visualizar todas | Permissão para visualizar todas as caixas cadastradas |
| Caixa | Visualizar | Permissão para visualizar as caixas cadastradas |
| Caixa | Criar | Permissão para criar as caixas |
| Caixa | Atualizar | Permissão para atualizar as caixas cadastradas |
| Caixa | Excluir | Permissão para excluir as caixas cadastradas |
| Volume da caixa | Visualizar todos | Permissão para visualizar todos os volumes cadastrados da caixa |
| Volume da caixa | Visualizar | Permissão para visualizar em detalhes os volumes cadastrados da caixa |
| Volume da caixa | Criar | Permissão para criar volumes da caixa |
| Volume da caixa | Atualizar | Permissão para atualizar os volumes cadastrados da caixa |
| Volume da caixa | Excluir | Permissão para excluir os volumes cadastrados da caixa |
| Processo | Visualizar todos | Permissão para visualizar todos os processos cadastrados |
| Processo | Visualizar | Permissão para visualizar em detalhes os processos cadastrados |
| Processo | Criar | Permissão para criar os processos |
| Processo | Atualizar | Permissão para atualizar os processos cadastrados |
| Processo | Excluir | Permissão para excluir os processos cadastrados |
| Mover Processo | Criar | Permissão para movimentar processos entre as caixas/volumes |
| Solicitação | Usuário do arquivo visualizar todas | Permissão para visualizar todas as solicitações cadastradas sob o prisma do usuário do arquivo |
| Solicitação | Usuário do arquivo criar | Permissão para criar as solicitações sob o prisma do usuário do arquivo |
| Solicitação | Usuário do arquivo atualizar | Permissão para atualizar as solicitações cadastradas sob o prisma do usuário do arquivo |
| Solicitação | Usuário do arquivo excluir | Permissão para excluir as solicitações cadastrados e ainda não entregues sob o prisma do usuário do arquivo |
| Solicitação | Usuário externo visualizar todas | Permissão para o usuário externo ao arquivo visualizar todas as solicitações cadastradas para a sua lotação |
| Solicitação | Usuário externo criar | Permissão para o usuário externo ao arquivo criar as solicitações destinadas à sua lotação |
| Solicitação | Usuário externo excluir | Permissão para o usuário externo excluir as solicitações cadastrados e ainda não recebidas de sua lotação |
| Guia de remessa | Visualizar todas | Permissão para visualizar todas as guias de remessa cadastradas |
| Guia de remessa | Visualizar | Permissão para visualizar em detalhes as guias de remessa cadastradas |

⬆️ [Voltar](#conteúdo)

## Páginas

### Permissões

⚓ Menu: Administração > Permissões

✅ **Permissão necessária**: Permissao: Visualizar todas

Nesta página são listadas todas as permissões, de forma paginada, presentes na aplicação.

Nela é possível:

1. Pesquisar pelo nome da Permissão ou seu Slug;
2. Ordenar o resultado pelas colunas ordenáveis;
3. Exibir/Ocultar colunas;
4. Alterar a quantidade de registros por página.

Por fim, caso o usuário possua permissão para visualizar ou atualizar uma permissão, será possível detalhar a permissão escolhida.

⬆️ [Voltar](#conteúdo)

### Permissão individual

⚓ Menu: Administração > Permissões > Permissão

✅ **Permissão necessária**: Permissao: Visualizar ou atualizar

Nesta página pode-se visualizar, com maior nível de detalhes, uma permissão individualmente, bem como a quais perfis ela está vinculada.

Nela é possível:

1. Ordenar os perfis pelas colunas ordenáveis;
2. Exibir/Ocultar colunas;
3. Alterar a quantidade de registros por página;

Caso o usuário possua permissão para atualizar uma permissão, será possível a edição dos seus atributos.

Para a atualização da permissão são exibidos os seguintes campos:

- Permissão (Obrigatório): Nome da permissão
- Slug (Imutável): Código interno da permissão
- Descrição (Opcional): Descrição da permissão

Por fim, se possuir permissão de visualizar ou atualizar um perfil, será possível (des)vincular o perfil ou visualizá-lo em detalhes.

⬆️ [Voltar](#conteúdo)
