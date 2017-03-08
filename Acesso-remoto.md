O cluster abacus pode ser acessado como `ibabacus.duckdns.org` ou através do IP 143.107.247.85. Se o seu nome de usuário é "foo", você pode se conectar com o comando

`ssh foo@143.107.247.85`

Você pode usar o seu password para se conectar, ou [[criar uma chave de acesso|http://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/]]

O acesso remoto do usuário root não é permitido, se você tem acesso a root se conecte usando seu usuário, e a seguir use **su** ou **sudo**. 

A primeira vez que o usuário se logar no master, será gerada uma chave de acesso para os nós, que fica guardada no arquivo ~/.ssh/id_rsa, portanto não será necessário digitar senhas para acessar os nós.

O upload de arquivos pode ser feito por protocolo **sftp**, por **rsync** ou **scp**, pela porta 22 (padrão).

**Importante:**
O cluster abacus é composto por um servidor ”master” denominado abacus e 24 nós numerados de abacus0000 a abacus0023. Não é possível para um usuário externo se conectar diretamente a um nó. É necessário se conectar ao master, e do master, se conectar nos nós. Lembre-se de que o código pesado deve ser executado nos nós, para não comprometer o acesso dos outros usuários!

## Trocando sua senha

Para alterar a senha com a qual você acessa o cluster, se logue no abacus (master) e use o comando **passwd**.

## Problemas de acesso

Nos primeiros minutos após a criação da sua conta, você pode ter problemas para acessar os nós. Por favor, aguarde cerca de 20 minutos para os nós sincronizarem as informações sobre o novo usuário criado.

## Modo gráfico

O servidor abacus permite acesso remoto ao modo gráfico, usando a opção "-X" no comando ssh. Portanto, se você executar
`ssh -X foo@143.107.247.85`

Você se conecta com acesso a aplicativos gráficos. Basta usar o comando para abrir o aplicativo no servidor:

`foo@abacus:~$ xclock`
