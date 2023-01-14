# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Lista de perfis](#lista-de-perfis)
3. [Páginas](#páginas)

   1. [Perfis](#perfis)
   2. [Criar perfil](#criar-perfil)
   3. [Perfil individual](#perfil-individual)

## Notas iniciais

Cada usuário da aplicação possui um determinado perfil. O perfil, por sua vez, tem o propósito de agrupar um conjunto de permissões. Portanto, cada usuário estará autorizado à executar o conjunto de permissões que o perfil a ele vinculado permitir.

Deve-se notar que as permissões de cada perfil não são estáticas, mas apenas iniciais, visto que as permissões podem ser (des)vinculadas a qualquer momento por usuários autorizados.

⬆️ [Voltar](#conteúdo)

## Lista de perfis

Os perfis originalmente implantados são os seguintes, ordenados hierarquicamente do maior para o menor poder e com a descrição planejada para o perfil:

| Perfil | Poder | Descrição |
| --- | --- | --- |
| Administrador | 9999 | Perfil com acesso a todas as operações da aplicação |
| Gerente de Negócio | 9900 | Perfil com acesso a todas as funções de negócio da aplicação. Não possui acesso às funções de administração |
| Operador | 9800 | Perfil com acesso a funções de negócio não críticas |
| Observador | 9700 | Perfil com acesso de visualização em todas as funções de negócio da aplicação. Não possui acesso as funções de administração |
| Padrão | 1000 | Perfil com acesso apenas às funções mínimas |

⬆️ [Voltar](#conteúdo)

## Páginas

### Perfis

⚓ Menu: Administração > Perfis

👮 **Permissão necessária**: Permissao: Visualizar todos

Nesta página são listadas todos os perfis, de forma paginada, presentes na aplicação.

Nela é possível:

1. Pesquisar pelo nome do Perfil, seu Slug ou Poder;
2. Ordenar o resultado pelas colunas ordenáveis;
3. Exibir/Ocultar colunas;
4. Alterar a quantidade de registros por página.

Caso o usuário possua permissão para visualizar ou atualizar um perfil, será possível detalhar o perfil escolhido.

Se possuir permissão para criar ou excluir determinado perfil, também será possível fazê-lo.

Em relação à exclusão, deve-se observar que os perfis originais ou com usuários associados não podem ser excluídos.

⬆️ [Voltar](#conteúdo)

### Criar perfil

⚓ Menu: Administração > Perfis > Novo perfil

👮 **Permissão necessária**: Perfil: Criar

Nesta página pode-se criar um novo perfil.

Para a criação são exibidos os seguintes campos:

- Perfil (Obrigatório): Nome do perfil
- Poder (Obrigatório): Poder do perfil
- Descrição (Opcional): Descrição do perfil

O poder de um determinado perfil deve ser obrigatoriamente entre 8999 e 1001. Isso porque os perfis criados são, obrigatoriamente, superiores ao perfil Padrão e inferiores ao demais perfis originais.

Por fim, o último perfil cadastrado é exibido como link, se o usuário possuir permissão para visualizar ou atualizá-lo, ou como um texto caso contrário.

⬆️ [Voltar](#conteúdo)

### Perfil individual

⚓ Menu: Administração > Perfis > Perfil

👮 **Permissão necessária**: Perfil: Visualizar ou atualizar

Nesta página pode-se visualizar, com maior nível de detalhes, um perfil individualmente, bem como a quais permissões ele está vinculado.

Nela é possível:

1. Ordenar as permissões pelas colunas ordenáveis;
2. Exibir/Ocultar colunas;
3. Alterar a quantidade de registros por página;

Caso o usuário possua permissão para atualizar um perfil, será possível a edição dos seus atributos.

Para a atualização do perfil são exibidos os seguintes campos:

- Permissão (Obrigatório): Nome do perfil
- Slug (Gerado automaticamente): Código interno do perfil
- Poder (Obrigatório): Hierarquia entre os perfis
- Descrição (Opcional): Descrição do perfil

Por fim, se possuir permissão de visualizar ou atualizar uma permissão, será possível (des)vincular a permissão ou visualizá-la em detalhes.

⬆️ [Voltar](#conteúdo)
