## Feature

 As administrador do sistema
    I want gerenciar regras de solicitação

    Background:
        Given estou logado no sistema
        And acesso o menu 'Configurações de regras'
        And acesso a funcionalidade 'Solicitação'

    @visualizar_detalhes_regra_solicitacao
    Scenario: Visualizar detalhes da regra de solicitação
        When desejo visualizar os detalhes da regra de solicitação
        #clicar na linha da grid
        Then o sistema exibe o modal com todos os campos desabilitados para edição

    @excluir_regra_solicitacao
    Scenario: Excluir regra de solicitação
        When desejo excluir uma regra
        #através do ícone lixeira
        And confirmo a mensagem CONF0022 de exclusão
        Then a mensagem SUCES0020 é exibida
        And remove a regra da lista
    #Caso o usuário confirme a mensagem: excluir o item da lista.
    #Caso não: permanecer com o item na lista

    @alterar_regra_solicitacao
    Scenario: Alterar regra de solicitação
        And desejo alterar a regra
        #através do ícone editar
        And o sistema exibe o modal alteração com os campos habilitados para edição
        #todos os campos habilitados para edição
        And realizo a alteração de alguns campos
        When salvo a regra
        Then o sistema fecha o modal
        And a mensagem SUCES0005 é exibida

    @validar_campos_obrigatorios_alterar_regra_solicitacao
    Scenario: Validar campos obrigatórios ao alterar uma regra de solicitação
        And não preencho um dos campos obrigatórios
        #nome, selecionar o processo, ação,tipopo_solicitação,aplicação da regra
        When salvo a regra
        Then valido se o sistema destaca os campos obrigatórios
        And exibe a mensagem ALERTA0001

    @sair_sem_salvar
    Scenario: Não salvar as informações ao fechar o modal
        When fecho o modal
        Then a mensagem CONF0001 é exibida
        And confirmo que quero sair sem salvar
        And o sistema retorna para a tela anterior

    @sair_e_salvar
    Scenario: Salvar as informações ao fechar o modal
        When fecho o modal
        Then a mensagem CONF0001 é exibida
        And confirmo que não quero sair sem salvar
        And o sistema permanece com o modal aberto
    
    @validar_botao_voltar_visualizar_regra_solicitacao
    Scenario: Validar botão voltar da tela visualizar regra
        And  desejo visualizar a regra
        When desejo voltar para a tela de lista de regras
        Then o sistema deve retornar para a tela de lista de regras