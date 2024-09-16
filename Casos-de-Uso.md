## Casos de Uso

<table>
        <tr>
            <th>UC</th>
            <th>Requisitos</th>
        </tr>
        <tr>
            <td>UC01 - Cadastrar usuário</td>
            <td>
                RF01 - O sistema deve permitir o cadastro de novos usuários <br>
                RF03 - O sistema deve bloquear o acesso do usuário após um número definido de tentativas de login sem
                sucesso. <br>
                RF04 - Permitir a liberação do cadastro do usuário após a conferência da documentação
            </td>
        </tr>
        <tr>
            <td>UC02 - Autenticar usuário</td>
            <td>
                RF02 - O sistema deve permitir que os usuários façam login <br>
                RF05 - O sistema deve permitir que o usuário recupere a senha por e-mail após a identificação
                RF46 - Enviar um alerta por SMS ou e-mail quando o acesso for bloqueado por excesso de tentativas <br>
                RF47 - Exibir a data e hora do último login do usuário
            </td>
        </tr>
        <tr>
            <td>UC03 - Atualizar cadastro</td>
            <td>
                RF07 - O sistema deve permitir que o usuário modifique seu cadastro
                RF06 - O sistema deve permitir que o usuário altere sua senha, seja pelo próprio usuário ou pela área de
                suporte
            </td>
        </tr>
        <tr>
            <td>UC04 - Visualizar Ordens de Compra por ação</td>
            <td>
                RF08 - O sistema deve permitir o envio de ordens de compra <br>
                RF09 - O sistema deve permitir o cancelamento de ordens de compra
                RF11 - O sistema deve permitir a modificação de ordens de compra
                RF12 - O sistema deve permitir a consulta do status das ordens de compra
                RF13 - O envio de ordens de compra por quantidade de ações ou por valor financeiro <br>
                RF14 - O sistema deve permitir a consulta do histórico de ordens de compra
                RF15 - O envio de ordens de compra a mercado <br>
                RF16 - O sistema deve permitir a visualização de ordens de compra relacionadas a uma ação selecionada
                RF17 - O envio de ordens de compra com gatilho
            </td>
        </tr>
        <tr>
            <td>UC05 - Visualizar Ordens de Venda por ação</td>
            <td>
                RF18 - O sistema deve permitir o envio de ordens de venda <br>
                RF19 - O sistema deve permitir o cancelamento de ordens de venda
                RF20 - O sistema deve permitir a modificação de ordens de venda
                RF21 - O sistema deve permitir a consulta do status das ordens de venda
                RF22 - O envio de ordens de venda por quantidade de ações ou por valor financeiro <br>
                RF23 - O sistema deve permitir a consulta do histórico de ordens de venda
                RF24 - O envio de ordens de venda a mercado <br>
                RF25 - O sistema deve permitir a visualização de ordens de venda relacionadas a uma ação selecionada
                RF26 - O envio de ordens de venda com gatilho
            </td>
        </tr>
        <tr>
            <td>UC06 - Visualizar carteira de ações</td>
            <td>
                RF27 - O sistema deve permitir a visualização da carteira de ações do usuário <br>
                RF28 - O envio de ordens de compra e venda através da tela de carteira do cliente <br>
                RF30 - A criação de grupos de ações
            </td>
        </tr>
        <tr>
            <td>UC07 - Comprar ações automaticamente</td>
            <td>
                RF31 - O sistema deve permitir a compra automática de ações fracionadas ou em lote
            </td>
        </tr>
        <tr>
            <td>UC08 - Vender ações automaticamente</td>
            <td>
                RF32 - O sistema deve permitir a venda automática de ações fracionadas ou em lote
            </td>
        </tr>
        <tr>
            <td>UC09 - Visualizar extrato de ações</td>
            <td>
                RF34 - O sistema deve permitir a visualização de um extrato das ações com todos os negócios realizados
                em um determinado período
            </td>
        </tr>
        <tr>
            <td>UC10 - Negociar rapidamente</td>
            <td>
                RF37 - O sistema deve incluir um botão de "negócio rápido" para ações que estão na carteira do usuário
                <br>
                RF39 - Incluir um botão de "negócio rápido" para ações com as maiores altas ou baixas
            </td>
        </tr>
        <tr>
            <td>UC11 - Visualizar ações com maiores altas e baixas</td>
            <td>
                RF38 - O sistema deve exibir as ações com as maiores altas e baixas do dia
            </td>
        </tr>
        <tr>
            <td>UC12 - Receber sugestões personalizadas</td>
            <td>
                RF40 - O sistema deve desenvolver sugestões de compra e venda personalizadas para o usuário
            </td>
        </tr>
        <tr>
            <td>UC13 - Configurar alertas de cotação</td>
            <td>
                RF41 - O sistema deve permitir a configuração de alertas de cotação por e-mail ou SMS
            </td>
        </tr>
        <tr>
            <td>UC14 - Visualizar ações</td>
            <td>
                RF44 - O sistema deve apresentar gráficos intraday e históricos das ações
            </td>
        </tr>
        <tr>
            <td>UC15 - Acessar guia do iniciante</td>
            <td>
                RF42 - O sistema deve incluir um "guia do iniciante" para novos usuários
            </td>
        </tr>
        <tr>
            <td>UC16 - Simular negócios</td>
            <td>
                RF43 - O sistema deve permitir a simulação de opções de negócios, como compra e venda
            </td>
        </tr>
        <tr>
            <td>UC17 - Agrupar ações na carteira</td>
            <td>
                RF29 - O sistema deve permitir o agrupamento de ações na carteira
            </td>
        </tr>
    </table>

## Especificação dos casos de uso

<table>
        <tr>
            <th colspan="2">UC01 - Cadastrar usuário</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC01 - Cadastrar usuário</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir o cadastro de novo usuário</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário não cadastrado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário cadastrado e encaminhado para a tela de login</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>Usuário seleciona a opção de criar conta</li>
                    <li>O sistema disponibiliza a página com o formulário de cadastro</li>
                    <li>O usuário preenche as informações do formulário</li>
                    <li>O sistema verifica se o usuário não está cadastrado e valida as informações</li>
                    <li>O sistema envia a solicitação de cadastro para aprovação dos documentos</li>
                    <li>O sistema notifica o usuário que o cadastro foi realizado com sucesso</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>Não há</td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                4e1.1 - O usuário já está cadastrado no sistema.<br>
                4e1.2 - O sistema exibe uma mensagem de erro informando que o
                usuário já está cadastrado, possibilitando que o usuário seja redirecionado para a tela de recuperação
                de senha.
            </td>
        </tr>
    </table>
<table>
        <tr>
            <th colspan="2">UC02 - Autenticar usuário</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC02 - Autenticar usuário</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário faça a autenticação no sistema</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário previamente cadastrado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário autenticado no sistema e redirecionado para a tela inicial</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>Usuário seleciona a opção de entrar na conta</li>
                    <li>O sistema disponibiliza os campos de login</li>
                    <li>Usuário preenche as informações de login</li>
                    <li>O sistema valida as informações</li>
                    <li>O sistema grava a data e a hora da autenticação</li>
                    <li>O sistema autentica o usuário no sistema, redirecionando para a tela de login</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                2a1.1 - O usuário seleciona a opção "Esqueci minha senha" na tela de login<br>
                2a1.2 - O sistema solicita o email que o usuário cadastro no sistema<br>
                2a1.3 - O sistema valida o email inserido<br>
                2a1.4 - Caso o email não esteja cadastrado, o sistema exibe uma mensagem informando o usuário que não
                existe nenhum cadastro realizado com esse email<br>
                2a1.5 - Caso o email esteja cadastrado, é enviada uma notificação por email para o usuário redefinir sua
                senha<br>
                2a1.6 - Caso o email não esteja cadastrado, o sistema exibe uma mensagem para o usuário informando que o email de redefinição de senha foi
                enviado para o endereço inserido<br>
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                3e1.1 - O usuário não está cadastrado no sistema.<br>
                3e1.2 - O sistema exibe uma mensagem de erro informando que o usuário não está cadatrado, possibilitando
                que o usuário seja redirecionado para a tela de cadastro<br>
                3e1.3 - O usuário seleciona a opção de voltar para a tela inicial ou para a tela de realizar o
                cadastro<br>
                3e2.1 - O usuário insere a senha incorretamente<br>
                3e2.2 - O sistema informa que a senha foi inserida incorretamente e que após 3 tentativas a conta será
                bloqueada e solicita que o usuário corrija a senha<br>
                3e2.3 - O sistema retorna para a etapa 4 do fluxo principal<br>
                4e1.1 - O usuário informa a senha incorreta 3 vezes<br>
                4e1.2 - O sistema informa que a conta do usuário está bloqueada por 24 horas
            </td>
        </tr>
    </table>

<table>
        <tr>
            <th colspan="2">UC03 - Atualizar cadastro</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC03 - Atualizar cadastro</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário atualize seus dados cadastrais</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Informações do cadastro do usuário atualizadas</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>Usuário seleciona a opção alterar dados cadastrais no menu de opções do perfil do usuário</li>
                    <li>O sistema disponibiliza a página com o formulário de atualização de cadastro, já com os campos
                        preenchidos com as atuais informações cadastradas</li>
                    <li>O usuário preenche as informações do formulário</li>
                    <li>O sistema valida as informações inseridas</li>
                    <li>O usuário clica no botão "Salvar alterações"</li>
                    <li>O sistema notifica o usuário que a atualização foi realizada com sucesso</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                2a1.1 - O usuário seleciona o botão "Atualizar minha senha"<br>
                2a1.2 - O sistema exibe um modal com os campos "Senha atual", "Nova senha", "Confirmação da nova senha"<br>
                2a1.3 - O usuário insere as informações<br>
                2a1.4 - O usuário clica no botão de salvar alteração de senha<br>
                2a1.5 - O sistema valida as informações<br>
                2a1.6 - Caso a senha atual esteja incorreta, o sistema exibe uma mensagem de erro informando que a senha
                atual está incorreta<br>
                2a1.7 - Caso a senha atual esteja correta, o sistema irá validar se a confirmação da senha está igual a
                nova senha inserida<br>
                2a1.8 - Caso a nova senha e a confirmação estejam divergentes, o sistema exibe uma mensagem de erro
                informando que a confirmação diverge da nova senha inserida, solicitando que o usuário deixe a
                confirmação igual a nova senha<br>
                2a1.9 - Caso a nova senha e a confirmação estejam iguais, o sistema atualiza a senha do usuário e exibe
                uma mensagem informando que a atualização foi feita com sucesso<br>
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                3e1.1 - O usuário uma ou mais informações inválidas<br>
                3e1.2 - O sistema informa o usuário quais informações estão inválidas<br>
                3e1.3 - O usuário corrige as informações inválidas<br>
                3e1.4 - O sistema retorna para a etapa 4 do fluxo principal<br>
            </td>
        </tr>
    </table>

<table>
        <tr>
            <th colspan="2">UC04 - Visualizar Ordens de compra por ação</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC04 - Visualizar Ordens de compra por ação</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário visualize de ordens de compra relacionadas a uma ação selecionada</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza a listagem de ordens de compra relacionadas a ação selecionada</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>Usuário seleciona a ação desejada</li>
                    <li>O sistema retorna as informações da ação com a listagem das ordens de compra da ação selecionada
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                <b>Consultar infomações de ordens de compra</b><br>
                2a1.1 - O usuário seleciona uma ordem de compra na listagem de ordens de compra da ação selecionada<br>
                2a1.2 - O sistema exibe a página da ordem de compra, onde o usuário poderá visualizar o histórico (OC's ativas ou inativas),
                status e outras informações da ordem de compra selecionada<br>
                <br><br>
                <b>Enviar ordem de compra</b><br>
                2a2.1 - O usuário seleciona o botão "Enviar nova ordem de compra" na listagem de ordens de compra da
                ação selecionada<br>
                2a2.2 - O sistema exibe um modal com as opções para a criação da ordem de compra (Por quantidade, por
                valor, a mercado ou com gatilho)<br>
                2a2.3 - O usuário seleciona a opção desejada e clica no botão "Confirmar ordem de compra"<br>
                2a2.4 - O sistema confirma a criação da ordem de compra e exibe na listagem de ordens de compra da ação
                relacionada
                <br><br>
                <b>Cancelar ordem de compra</b><br>
                2a3.1 - O usuário seleciona o botão com o ícone de cancelar ordem de compra, disponível nos itens da
                listagem das ordens de compra cuja a venda ainda não tenha sido efetuada<br>
                2a3.2 - O sistema exibe um modal de confirmação para que o usuário confirme o cancelamento da ordem de
                compra<br>
                2a3.3 - O usuário confirma o cancelamento (Caso o usuário deseje abortar o cancelamento, basta fechar o
                modal)<br>
                2a3.4 - O sistema remove a ordem de compra previamente criada
                <br><br>
                <b>Modificar ordem de compra</b><br>
                2a4.1 - O usuário seleciona o botão com o ícone de modificar ordem de compra, disponível nos itens da
                listagem das ordens de compra cuja a venda ainda não tenha sido efetuada<br>
                2a4.2 - O sistema exibe um modal de alteração para que o usuário altere as informações desejadas<br>
                2a4.3 - O usuário seleciona o botão "Salvar alterações" (Caso o usuário deseje abortar a modificação,
                basta fechar o modal)<br>
                2a4.4 - O sistema atualiza as informações da ordem de compra
                <br><br>
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>

<table>
        <tr>
            <th colspan="2">UC05 - Visualizar Ordens de venda por ação</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC05 - Visualizar Ordens de venda por ação</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário visualize de ordens de venda relacionadas a uma ação selecionada</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza a listagem de ordens de venda relacionadas a ação selecionada</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>Usuário seleciona a ação desejada</li>
                    <li>O sistema retorna as informações da ação com a listagem das ordens de venda da ação selecionada
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                <b>Consultar infomações de ordens de venda</b><br>
                2a1.1 - O usuário seleciona uma ordem de venda na listagem de ordens de venda da ação selecionada<br>
                2a1.2 - O sistema exibe a página da ordem de venda, onde o usuário poderá visualizar o histórico (OV's
                ativas ou inativas),
                status e outras informações da ordem de venda selecionada<br>
                <br><br>
                <b>Enviar ordem de venda</b><br>
                2a2.1 - O usuário seleciona o botão "Enviar nova ordem de venda" na listagem de ordens de venda da
                ação selecionada<br>
                2a2.2 - O sistema exibe um modal com as opções para a criação da ordem de venda (Por quantidade, por
                valor, a mercado ou com gatilho)<br>
                2a2.3 - O usuário seleciona a opção desejada e clica no botão "Confirmar ordem de venda"<br>
                2a2.4 - O sistema valida a ordem de venda<br>
                2a2.5 - Caso a quantidade de ações possuídas pelo usuário seja menor do que a quantidade informada no
                momenta da criação da ordem de venda, o sistema exibe uma mensagem de erro informando que o usuário não
                possuí ações suficientes para criar a ordem de venda
                2a2.6 - Caso a quantidade de ações possuídas pelo usuário seja maior ou igual a quantidade informada no
                momento da criação da ordem de venda, sistema confirma a criação da ordem de venda e exibe na listagem
                de ordens de venda da ação relacionada
                <br><br>
                <b>Cancelar ordem de venda</b><br>
                2a3.1 - O usuário seleciona o botão com o ícone de cancelar ordem de venda, disponível nos itens da
                listagem das ordens de venda cuja a compra ainda não tenha sido efetuada<br>
                2a3.2 - O sistema exibe um modal de confirmação para que o usuário confirme o cancelamento da ordem de
                venda<br>
                2a3.3 - O usuário confirma o cancelamento (Caso o usuário deseje abortar o cancelamento, basta fechar o
                modal)<br>
                2a3.4 - O sistema remove a ordem de venda previamente criada
                <br><br>
                <b>Modificar ordem de venda</b><br>
                2a4.1 - O usuário seleciona o botão com o ícone de modificar ordem de venda, disponível nos itens da
                listagem das ordens de venda cuja a venda ainda não tenha sido efetuada<br>
                2a4.2 - O sistema exibe um modal de alteração para que o usuário altere as informações desejadas<br>
                2a4.3 - O usuário seleciona o botão "Salvar alterações" (Caso o usuário deseje abortar a modificação,
                basta fechar o modal)<br>
                2a4.4 - O sistema valida as alterações da ordem de venda<br>
                2a4.5 - Caso a quantidade de ações possuídas pelo usuário seja menor do que a quantidade informada no
                momento da alteração da ordem de venda, o sistema exibe uma mensagem de erro informando que o usuário não
                possuí ações suficientes para efetuar a alteração da ordem de venda<br>
                2a4.6 - Caso a quantidade de ações possuídas pelo usuário seja maior ou igual a quantidade informada no
                momento da alteração da ordem de venda, sistema confirma a alteração da ordem de venda e exibe na listagem
                de ordens de venda da ação relacionada<br>
                2a4.7 - O sistema atualiza as informações da ordem de venda
                <br><br>
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>

<table>
        <tr>
            <th colspan="2">UC06 - Visualizar carteira de ações</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC06 - Visualizar carteira de ações</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário visualize sua carteira de ações</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza a listagem de ordens de venda relacionadas a ação selecionada</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona a carteira de ações no menu de opções</li>
                    <li>O sitema exibe a carteira de ações do usuário</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC07 - Comprar ações automaticamente</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC07 - Comprar ações automaticamente</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário configure uma compra automática de ações fracionadas ou em lote</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza a listagem de ordens de venda relacionadas a ação selecionada</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona uma ação</li>
                    <li>O sistema exibe ação</li>
                    <li>O usuário configura uma compra automática por fração ou lote</li>
                    <li>O sistema confirma a solicitação</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                3e1.1 - O usuário não possui saldo suficiente na carteira para fazer a compra<br>
                3e1.2 - O sistema exibe uma mensagem de erro informando que o usuário não possui saldo suficiente<br>
                3e1.3 - O sistema retorna para a etapa 3 do fluxo principal<br>
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC08 - Vender ações automaticamente</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC08 - Vender ações automaticamente</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário configure uma venda automática de ações fracionadas ou em lote</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema e usuário possuir uma ação na carteira</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza a listagem de ordens de venda relacionadas a ação selecionada</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário acessa sua carteira</li>
                    <li>O sitema exibe a carteira</li>
                    <li>O usuário configura uma venda automática por fração ou lote</li>
                    <li>O sistema confirma a solicitação</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>

<table>
        <tr>
            <th colspan="2">UC09 - Visualizar extrato de ações</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC09 - Visualizar extrato de ações</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário visualize o extrato de ações</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza o extrato de ações</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona o extrato de ações no menu de opções</li>
                    <li>O sistema exibe o extrato de ações do usuário</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>

<table>
        <tr>
            <th colspan="2">UC10 - Negociar rapidamente</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC09 - Visualizar extrato de ações</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário negocie de maneira rápida as ações que estão na carteira</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado no sistema e usuário possuir ações na carteira</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário coloca a ação para venda</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário acessa sua carteira de ações</li>
                    <li>O sistema exibe a lista de ações da carteira</li>
                    <li>O usuário seleciona o botão "Negócio rápido" de uma ação</li>
                    <li>O sistema abre o formulário de criação de ordem de venda</li>
                    <li>O usuário confirma a criação da ordem de venda</li>
                    <li>O sistema confirma e adiciona a ordem de venda para a ação</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                5e1.1 - Usuário possuí menos ações do que a quantidade informada no momento da criação da ordem de
                venda<br>
                5e1.2 - O sistema exibe uma mensagem de erro informando que o usuário não possuí ações suficientes para
                efetuar a criação da ordem de venda<br>
                5e1.3 - O usuário corrige a quantidade de ações da ordem de venda<br>
                5e1.4 - O sistema retorna ao passo 5 do fluxo principal<br>
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC11 - Visualizar ações com maiores altas e baixas</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC11 - Visualizar ações com maiores altas e baixar</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário visualize as ações com maiores altas e baixas do dia</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza as ações com maiores altas e baixas do dia</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona a página de tendências</li>
                    <li>O sistema retorna uma página exibindo as ações com maiores altas ou baixas do dia</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC12 - Receber sugestões personalizadas</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC12 - Receber sugestões personalizadas</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário visualize sugestões de compra e venda baseadas em seu perfil</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário sugestões de compra e venda baseadas em seu perfil</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário acessa a aba "Para você"</li>
                    <li>O sistema retorna uma página exibindo sugestões de ações para compra e venda baseado no perfil
                        do usuário</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC13 - Configurar alertas de cotação</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC13 - Configurar alertas de cotação</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário receba alertas de cotações</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Alerta configurado</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona uma ação</li>
                    <li>O sistema exibe a ação</li>
                    <li>O usuário seleciona a opção de criar um alerta</li>
                    <li>O sistema exibe o formulário de criar um alerta</li>
                    <li>O usuário preenche as informações do alerta</li>
                    <li>O usuário clica no botão "Salvar alerta"</li>
                    <li>O sistema cadastra o alerta e xibe uma mensagem de alerta cadastrado com sucesso</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC14 - Visualizar ações</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC14 - Visualizar ações</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que o usuário visualize ações</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário consegue visualizar uma ação</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona uma ação</li>
                    <li>O sistema exibe a ação</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC15 - Acessar guia do iniciante</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC15 - Acessar guia do iniciante</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que novos usuários consigam visualizar o "Guia do Iniciante"</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário visualiza o guia do iniciante</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona a opção "Guia do Iniciante"</li>
                    <li>O sistema exibe para o usuário o guia do iniciante</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC16 - Simular negócios</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC16 - Simular negócios</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que usuários consigam realizar a simulação de objetos de negócio</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário realiza a simulação de objetos de negócio</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário seleciona a opção de simulação</li>
                    <li>O sistema abre a página de simulação, com opções de simular compra ou venda</li>
                    <li>O usuário escolhe a opção desejada</li>
                    <li>O sistema retorna uma simulação da opção de negócio escolhido</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>
    <table>
        <tr>
            <th colspan="2">UC17 - Agrupamento de ações na carteira</th>
        </tr>
        <tr>
            <td>Identificação</td>
            <td>UC17 - Agrupamento de ações na carteira</td>
        </tr>
        <tr>
            <td>Descrição</td>
            <td>Permitir que usuários consigam agrupar ações na carteira de maneira personalizada</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condição</td>
            <td>Usuário cadastrado e autenticado e usuário possuir ações na carteira</td>
        </tr>
        <tr>
            <td>Pós-condição</td>
            <td>Usuário cria um agrupamento personalizado de ações</td>
        </tr>
        <tr>
            <td>Fluxo principal</td>
            <td>
                <ol>
                    <li>O usuário acessa a carteira de ações</li>
                    <li>O sistema exibe a carteira de ações</li>
                    <li>O usuário seleciona a opção de criar grupo de ações</li>
                    <li>O sistema retorna uma ferramenta para criar grupos</li>
                    <li>O usuário seleciona as ações que deseja agrupar</li>
                    <li> O usuário confirma a criação do grupo</li>
                    <li>O sistema salva o grupo criado pelo usuário</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Fluxo alternativo</td>
            <td>
                Não há
            </td>
        </tr>
        <tr>
            <td>Fluxo de exceção</td>
            <td>
                Não há
            </td>
        </tr>
    </table>

## Diagrama de casos de uso
![Projeto_modelagem drawio](https://github.com/user-attachments/assets/133df57b-d623-4772-9f9c-d46eeeb03755)
