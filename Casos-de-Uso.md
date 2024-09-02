## Casos de Uso

UC | Requisitos
-- | --
UC01 - Cadastrar Usuário | RF01 - O sistema deve permitir o cadastro de novos usuários <br> RF03 - O sistema deve bloquear o acesso do usuário após um número definido de tentativas de login sem sucesso. <br> RF04 - Permitir a liberação do cadastro do usuário após a conferência da documentação
UC02 - Autenticar Usuário | RF02 - O sistema deve permitir que os usuários façam login <br> RF46 - Enviar um alerta por SMS ou e-mail quando o acesso for bloqueado por excesso de tentativas <br> RF47 - Exibir a data e hora do último login do usuário <br>
UC03 - Recuperar Senha | RF05 - O sistema deve permitir que o usuário recupere a senha por e-mail após a identificação
UC04 - Alterar Senha | RF06 - O sistema deve permitir que o usuário altere sua senha, seja pelo próprio usuário ou pela área de suporte
UC05 - Atualizar Cadastro | RF07 - O sistema deve permitir que o usuário modifique seu cadastro
UC06 - Enviar Ordem de Compra | RF08 - O sistema deve permitir o envio de ordens de compra <br>, o envio de ordens de compra por quantidade de ações ou por valor financeiro (RF13)<br>, o envio de ordens de compra a mercado (RF15)<br> e o envio de ordens de compra com gatilho (RF17)
UC07 - Cancelar Ordem de Compra | O sistema deve permitir o cancelamento de ordens de compra (RF09)
UC08 - Modificar Ordem de Compra | O sistema deve permitir a modificação de ordens de compra (RF11)
UC09 - Consultar Status de Ordem de Compra | O sistema deve permitir a consulta do status das ordens de compra (RF12)
UC10 - Consultar Histórico de Ordens de Compra | O sistema deve permitir a consulta do histórico de ordens de compra (RF14)
UC11 - Visualizar Ordens de Compra por Ação | O sistema deve permitir a visualização de ordens de compra relacionadas a uma ação selecionada (RF16)
UC12 - Enviar Ordem de Venda | O sistema deve permitir o envio de ordens de venda (RF18), o envio de ordens de venda por quantidade de ações ou por valor financeiro (RF22), o envio de ordens de venda a mercado (RF24) e o envio de ordens de venda com gatilho (RF26)
UC13 - Cancelar Ordem de Venda | O sistema deve permitir o cancelamento de ordens de venda (RF19)
UC14 - Modificar Ordem de Venda | O sistema deve permitir a modificação de ordens de venda (RF20)
UC15 - Consultar Status de Ordem de Venda | O sistema deve permitir a consulta do status das ordens de venda (RF21)
UC16 - Consultar Histórico de Ordens de Venda | O sistema deve permitir a consulta do histórico de ordens de venda (RF23)
UC17 - Visualizar Ordens de Venda por Ação | O sistema deve permitir a visualização de ordens de venda relacionadas a uma ação selecionada (RF25)
UC18 - Visualizar Carteira de Ações | O sistema deve permitir a visualização da carteira de ações do usuário (RF27), o envio de ordens de compra e venda através da tela de carteira do cliente (RF28), o agrupamento de ações na carteira (RF29) e a criação de grupos de ações (RF30)
UC19 - Comprar Ações Automaticamente | O sistema deve permitir a compra automática de ações fracionadas ou em lote (RF31)
UC20 - Vender Ações Automaticamente | O sistema deve permitir a venda automática de ações fracionadas ou em lote (RF32)
UC21 - Visualizar Extrato de Ações | O sistema deve permitir a visualização de um extrato das ações com todos os negócios realizados em um determinado período (RF34)
UC22 - Exibir Cotações das Ações | O sistema deve exibir a cotação das ações que estão na carteira do usuário (RF35) e permitir a personalização da visualização de cotações pelo usuário (RF36)
UC23 - Negociar Rapidamente | O sistema deve incluir um botão de "negócio rápido" para ações que estão na carteira do usuário (RF37) e incluir um botão de "negócio rápido" para ações com as maiores altas ou baixas (RF39)
UC24 - Visualizar Ações com Maiores Altas e Baixas | O sistema deve exibir as ações com as maiores altas e baixas do dia (RF38)
UC25 - Receber Sugestões Personalizadas | O sistema deve desenvolver sugestões de compra e venda personalizadas para o usuário (RF40)
UC26 - Configurar Alertas de Cotação | O sistema deve permitir a configuração de alertas de cotação por e-mail ou SMS (RF41)
UC27 - Visualizar Gráficos das Ações | O sistema deve apresentar gráficos intraday e históricos das ações (RF44)
UC28 - Exibir Informações Detalhadas da Ação | O sistema deve apresentar informações detalhadas da ação, como valor atual, abertura, fechamento anterior, máximo e mínimo (RF45)
UC29 - Acessar Guia do Iniciante | O sistema deve incluir um "guia do iniciante" para novos usuários (RF42)
UC30 - Simular Negócios | O sistema deve permitir a simulação de opções de negócios, como compra e venda (RF43)
UC31 - Emitir Aviso de Mercado Fracionário | O sistema deve emitir um aviso caso o cliente esteja negociando no mercado fracionário (RF33)

## Especificação dos casos de uso