# Conteúdo

1. [Notas iniciais](#notas-iniciais)
2. [Pré-requisitos](#pré-requisitos)
3. [Páginas](#páginas)

   1. [Importação forçada de dados](#importação-forçada-de-dados)

4. [Templates](#templates)

## Notas iniciais

O ArqJud importa os dados corporativos (Recursos Humanos) de uma única fonte:

- Arquivo em formato ```XML``` com a estrutura corporativa do órgão

A aplicação, portanto, não acessa diretamente os dados em sua fonte geradora. Cabe ao órgão fornecê-los no formato apropriado.

O arquivo com a estrutura corporativa é utilizado para refazer permissionamentos de maneira automatizada, bem como manter atualizada a base de usuários, visto que não é possível cadastrá-los diretamente na aplicação.

Para propósitos bem específicos, por meio da importação forçada de dados, é possível forçar a importação do arquivo com a estrutura corporativa.

⬆️ [Voltar](#conteúdo)

## Pré-requisitos

1. Estrutura Corporativa

    Para o pleno funcionamento deste processo, cabe ao órgão as seguintes atividades:

    - Informar o caminho do arquivo corporativo
    - Dar à aplicação permissão de **leitura** no caminho informado
    - Gerar, diariamente, o arquivo no formado exigido para que as alterações sofridas na estrutura sejam persistidas

⬆️ [Voltar](#conteúdo)

## Páginas

### Importação forçada de dados

⚓ Menu: Administração > Importar dados

👮 **Permissão necessária**: Importação criar

Inicialmente cumpre destacar que a importação forçada de dados é desnecessária na maioria esmagadora dos casos, visto que os dados são importados diariamente. Contudo, para atender necessidades específicas, a funcionalidade está disponível para ser utilizada com prudência.

Deve observar ainda que por se tratar de operação custosa, a importação não é executada imediatamente, mas sim agendada para execução futura. Portanto, os dados podem levar alguns minutos para serem atualizados.

⬆️ [Voltar](#conteúdo)

## Templates

1. Estrutura Corporativa

    O arquivo com a estrutura corporativa deve ser em formato ```XML``` e estruturado da seguinte forma:

    ```xml
    <?xml version='1.0' encoding='UTF-8'?>
    <base>
        <cargos>
            <!-- Cargos:
                id: integer, obrigatório e maior que 1
                nome: string, obrigatório e tamanho entre 1 e 255
                -->
            <cargo id="1" nome="Cargo 1"/>
            <cargo id="2" nome="Cargo 2"/>
        </cargos>
        <funcoes>
            <!-- Funções de confiança:
                id: integer, obrigatório e maior que 1
                nome: string, obrigatório e tamanho entre 1 e 255
                -->
            <funcao id="1" nome="Função 1"/>
            <funcao id="2" nome="Função 2"/>
        </funcoes>
        <lotacoes>
            <!-- Lotações:
                id: integer, obrigatório e maior que 1
                nome: string, obrigatório e tamanho entre 1 e 255
                sigla: string, obrigatório e tamanho entre 1 e 50
                idPai: integer, opcional, id de uma lotação existente
                -->
            <lotacao id="1" nome="Lotação 1" sigla="Sigla 1"/>
            <lotacao id="2" nome="Lotação 2" sigla="Sigla 2" idPai=""/>
            <lotacao id="3" nome="Lotação 3" sigla="Sigla 3" idPai="1"/>
        </lotacoes>
        <pessoas>
            <!-- Pessoas:
                nome: string, obrigatório e tamanho entre 1 e 255
                matricula: string, obrigatório, único e tamanho máximo de 20
                email: string, obrigatório e tamanho entre 1 e 255
                cargo: integer, obrigatório, id de um dos cargos informados
                lotacao: integer, obrigatório, id de uma das lotações informadas
                funcaoConfianca: integer, opcional, id de uma das funções confiança informadas
                -->
            <pessoa nome="Pessoa 1" matricula="11111" email="p1@p1.com" cargo="1" lotacao="2" funcaoConfianca=""/>
            <pessoa nome="Pessoa 2" matricula="22222" email="p2@p2.com" cargo="1" lotacao="2" funcaoConfianca="2"/>
        </pessoas>
    </base>
    ```

⬆️ [Voltar](#conteúdo)
