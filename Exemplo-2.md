## Feature

Feature: Alterar agendamento

As a secretária ou médico
I want alterar um agendamento realizado

    Background:
        Given estou logado com perfil secretária ou médico
        And estou na tela de agenda

    @alterar_agendamento_agendado
    @automatizar
    Scenario: Alterar agendamento do paciente com status 'Agendado'
        And acesso um agendamento com status 'Agendado'
        And realizo alguma alteração 
        When realizo o reagendamento
        Then valido se o sistema altera as informações do agendamento

    @realizar_atendimento_paciente
    @automatizar
    Scenario: Realizar atendimento do paciente
        And acesso um agendamento com status 'Agendado'
        When realizo o atendimento
        Then valido se o sistema redireciona o usuário para a tela de recepção e identificação do paciente

    @alterar_agendamento_diferente_agendado
    @automatizar
    Scenario: Alterar agendamento do paciente com status diferente de 'Agendado'
        And acesso um agendamento com status diferente de 'Agendado'
        When realizo o reagendamento
        Then valido se o sistema exibe uma mensagem 'Não é possível alterar um agendamento com status diferente de 'Agendado'

    @validar_campos_desabilitados
    Scenario: Validar campos desabilitados na tela
        When acesso um agendamento com status 'Agendado'
        Then valido se o sistema desabilita os campos 'Pesquisa do paciente', 'Cadastro do paciente', Combobox 'Médico' e 'Repetir'