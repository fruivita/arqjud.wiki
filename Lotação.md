# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Páginas](#páginas)

   1. [Lotações](#lotações)

## Notas iniciais

As lotações surgem na aplicação, exclusivamente, por meio da importação do arquivo corporativo. Seus atributos, portanto, só podem ser alterados como consequência do processo diário de importação.

As lotações são importantes em 03 aspectos:

1. Usuário

   Todo usuário deve, obrigatoriamente, pertencer a uma lotação, caso contrário as funcionalidades relativas à solicitação do processo estarão indisponíveis para ele.

   A vinculação do usuário à lotação é feita de maneira automática pelo processo de importação. Caso a vinculação seja urgente, pode-se executar a importação forçada de dados. Se não for o caso, deve-se aguardar a rotina diária de importação.

2. Perfil

   Somente é possível redefinir o perfil de determinado usuário se ele pertencer a uma lotação administrável.

3. Destino

   A lotação é o destino de um processo quando solicitado por um usuário. O processo, portanto, quando deixa o arquivo, o faz destinado obrigatoriamente à uma determinada lotação.

⬆️ [Voltar](#conteúdo)

## Páginas

### Lotações

⚓ Menu: Administração > Lotações

👮 **Permissão necessária**: Lotação Visualizar todas

Nesta página são listadas todas as lotações, de forma paginada, presentes na aplicação.

Nela é possível:

1. Pesquisar;
2. Ordenar o resultado pelas colunas ordenáveis;
3. Exibir/Ocultar colunas;
4. Alterar a quantidade de registros por página.

Caso o usuário possua permissão para atualizar uma lotação, será possível tornar uma lotação administrável ou não.

- Tornando uma lotação **não administrável**, todos os usuários lotados nela terão seus perfis redefinidos para o perfil Padrão, exceto os de perfil Administrador.

- Tornando uma lotação **administrável**, todos os perfis serão mantidos.

⬆️ [Voltar](#conteúdo)
