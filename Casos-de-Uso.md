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

![image](https://github.com/user-attachments/assets/d620ed3b-0168-4957-b152-1d7a07d175f3)

![image](https://github.com/user-attachments/assets/90edc26b-c5d5-4656-a9aa-b9e048821c16)

![image](https://github.com/user-attachments/assets/14d99a7a-5f51-49cc-b63c-ed434cd8daeb)

![image](https://github.com/user-attachments/assets/fa44883b-5c1e-4aab-8cbc-e8759d083756)

![image](https://github.com/user-attachments/assets/da1624ef-6a69-401e-ba5c-9230a4d7982a)

![image](https://github.com/user-attachments/assets/f0a8077b-c837-49f7-9b6a-5541abcf0d48)

![image](https://github.com/user-attachments/assets/3bd60893-4592-4d91-9936-6e2b68e286d2)

![image](https://github.com/user-attachments/assets/c0575439-ce55-4c28-a3d2-41e223471bfe)

![image](https://github.com/user-attachments/assets/14e01c55-cd12-462d-a565-155403290c08)

![image](https://github.com/user-attachments/assets/35c66498-8c77-4579-aaa0-dc9286eebf85)

![image](https://github.com/user-attachments/assets/18d318ec-6981-4c0a-929c-2211be2c1416)

![image](https://github.com/user-attachments/assets/d0752c58-b606-4150-9c62-5741861c7a0f)

![image](https://github.com/user-attachments/assets/3f47bd37-b795-4bd6-b42e-7003c524591e)

![image](https://github.com/user-attachments/assets/51b59f9f-7413-4a03-9340-33da07ba2536)

![image](https://github.com/user-attachments/assets/e0bb086c-2ec2-4177-a9a6-fc65e1f1abf2)

![image](https://github.com/user-attachments/assets/e4a72cfa-e797-4314-9a78-5bccaf30d768)

![image](https://github.com/user-attachments/assets/04d7f492-e7e8-44e2-9bce-cea5522c23a4)

![image](https://github.com/user-attachments/assets/b168ddcb-434a-417b-8c49-0d5eab7c3dde)

![image](https://github.com/user-attachments/assets/2b0b777c-b0b6-47db-ab20-dec5c241b718)

![image](https://github.com/user-attachments/assets/cdc1f050-c8e9-4477-a5a0-2daa7a549859)

![image](https://github.com/user-attachments/assets/0775a8c3-8dff-4f82-b5ca-5f3dc0e1c957)

![image](https://github.com/user-attachments/assets/acd6dc46-9bcf-4c9e-8383-6468526ffb54)

![image](https://github.com/user-attachments/assets/88fd3262-cad1-4496-b3b4-a100487ea614)

![image](https://github.com/user-attachments/assets/c4710a15-e1a0-42b6-be18-f372ac729bdb)

![image](https://github.com/user-attachments/assets/9be37c6e-4af0-4ba5-a15f-86d9f7dce51c)

![image](https://github.com/user-attachments/assets/e544ea41-547f-4fb1-a1d9-732fe8289450)

## Diagrama de casos de uso
![Projeto_modelagem drawio](https://github.com/user-attachments/assets/133df57b-d623-4772-9f9c-d46eeeb03755)
