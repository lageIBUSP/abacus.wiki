# Introdução

Este documento é uma referência sobre o cluster _abacus_. A finalidade desse documento é informar usuários e administradores do sistema sobre as capacidades e serviços do cluster, e capacitá-los a tomar decisões consistentes para o bom funcionamento do ambiente.

Se você é um usuário interessado em rodar simulações, leia principalmente as seções [[Acesso remoto]] e [[Programação Paralela e Distribuída]] para execução de programas.

As máquinas do cluster ficam fisicamente localizadas na sala 117 do Departamento de Zoologia (Instituto de Biociências/USP). O acesso a essa sala é restrito por motivos de segurança.

## Equipe

A instalação do cluster foi feita por Tiago Sobreira e Fernando Portella de Luna Marques.

A administração do cluster é feita por:
* Andre Chalom (andrechalom@gmail.com)
* Fernando P.L. Marques (fernando@ib.usp.br)
* Paulo Inácio Knegt López de Prado (prado@ib.usp.br)

Com a colaboração de Renato Mendes e Mali Salles.

Acesso externo

O cluster abacus pode ser acessado através do IP 143.107.247.85. Não existe um nome em registros de DNS para ele. É possível tunelar uma conexão de X para usar aplicativos gráficos no master.

O acesso é feito por ssh pela porta padrão (22). A autenticação do usuário pode ser feita por password ou chave pública. O acesso remoto do usuário root não é permitido, se você tem acesso a root se conecte usando seu usuário, e a seguir use “su” ou “sudo”. A primeira vez que o usuário se logar no master, será gerada uma chave de acesso para os nós, que fica guardada no arquivo ~/.ssh/id_rsa, portanto não será necessário digitar senhas para acessar os nós.

O upload de arquivos pode ser feito por protocolo sftp ou por rsync e scp, pela porta 22.
Trocando sua senha

Para alterar a senha com a qual você acessa o cluster, se logue no abacus (master) e use o comando passwd.
Problemas de acesso

Nos primeiros minutos após a criação da sua conta, você pode ter problemas para acessar os nós. Por favor, aguarde cerca de 20 minutos para os nós sincronizarem as informações sobre o novo usuário criado.
Estrutura de Rede

O cluster abacus é composto por um servidor ”master” denominado abacus e 24 nós numerados de abacus0000 a abacus0023. A conexão entre os nós e o master é feita por um switch de velocidade 10/100.

Não é possível para um usuário externo se conectar diretamente a um nó. É necessário se conectar ao master, e do master, se conectar nos nós.

O diretório / de cada nó está montado em um pen-drive de 5G a 8G. Assim, evite instalar programas pesados fora do /home para economizar espaço nos pendrives.

O diretório /home está montado por NFS no master. Em outras palavras, se você estiver logado no master ou em qualquer nó, você vai enxergar os mesmos arquivos no seu /home; e se você escrever um arquivo em qualquer nó (ou no master), ele vai estar acessível em todos os outros.

O controle de usuários nos nós é feito por NIS. No momento, os nós abacus0000 até abacus0015 estão configurados para usar NIS.
Hardware

    O servidor master possui:
        Processador Intel i7 com 8 cores @ 3.40 GHz
        16 Gb de memória RAM
        Disco rígido interno de 60 Gb
        Disco rígido interno de 1 Tb

    Os nós abacus0000 a abacus0007 possuem:
        Processador Intel i7 com 8 cores @ 3.40 GHz
        16 Gb de memória RAM
        Armazenamento em pen-drive de 5G
        Área de swap de 2.5G

    Os nós abacus0008 a abacus0023 possuem:
        Processador Intel Core 2 Quad com 4 cores @ 2.83 GHz
        8 Gb de memória RAM
        Armazenamento em pen-drive de 5G
        Área de swap de 2.5G

Sistema operacional e software

O sistema operacional rodando no master e em cada nó é Ubuntu 12.04.3 LTS 64 bits.

O gerenciamento de programas e pacotes é feito por meio de apt-get somente pelo administrador do sistema. Qualquer programa instalado a partir do código fonte (com make install, por exemplo) deve ser explicitamente documentado aqui.

A instalação e atualização de pacotes deve ser feita de forma a deixar todos os nós com os mesmos pacotes instalados. Evite fazer instalações caso um nó esteja fora do ar.

A instalação de alguns pacotes e a atualização do kernel pode requerer a reinicialização das máquinas. Tenha certeza de que você ou outro administrador pode ir até a sala do cluster monitorar essa reinicialização antes de realizar a instalação.
Os seguintes aplicativos estão instalados:
Estatística

R 3.0.1 com os pacotes “bbmle”, “vegan” e “untb”

Outros pacotes podem ser instalados por cada usuário no seu home, ou solicitados aos administradores.
Alinhamento

mafft - instalado na imagem mas com problemas atualmente muscle v3.8.31
Inferência filogenética

POY 4.1.3 Development build
OY Black Sabbath Development build 5.0.1.alpha
Garli Version 2.0.1019
Garli_mpi Version 2.0.1019 - parallel implementation
PhyML version 20111216
MrBayes v3.1.2
raxmlHPC version 7.2.8
Programação paralela e distribuída

O uso básico do cluster envolve rodar simulações escritas em C/C++ ou R e o uso de outras ferramentas de simulação e análise de dados.

Uma forma eficiente de gerenciar execuções em vários nós é usando o padrão de Message Passing Interface (MPI), implementado pelo MPICH2 e utilizado em R pelos pacotes Rmpi e snow. Usar MPI tem as seguintes vantagens:
Padronização:

MPI é um padrão vastamente utilizado em computação de alta performance.
Portabilidade:

Códigos escritos para executar em MPI não precisam ser modificados para rodar em outras arquiteturas, ou se a arquitetura deste cluster foi alterada (os administradores precisam atualizar a configuração apenas uma vez).
Performance:

Um programa que aproveite as vantagens do MPI vai executar mais rápido do que distribuir o código em vários nós “na mão”.
Agendamento:

Embora o padrão MPI em si não permita o gerenciamento de recursos ENTRE jobs (apenas dentro de um mesmo processo), existem gerenciadores de recursos que podem ser usados para gerenciar o trabalho de vários usuários, disponibilizando recursos dos nós livres e monitorando a execução do trabalho. Não há nenhum agendador em execução no momento, mas em algum momento futuro eles serão instalados. SLURM e o Open Grid Scheduler são candidatos promissores.
Uso responsável de recursos

O cluster abacus, no momento, não possui cotas de uso de memória, cpu ou espaço em disco. No entanto, lembre-se sempre que ele é um recurso compartilhado por muitos usuários, portanto use sempre os recursos de forma responsável, e lembre-se de liberar os recursos de volta ao fim do trabalho. Isso envolve:
Encerrar sessões de MPI (usando mpiallexit)
Remover outputs de simulações do servidor
Verificar programas travados ou em loop

Ainda, lembre-se que um código eficiente ocupa menos recursos. Tente otimizar seu código antes de submetê-lo para execução no cluster. Se o seu código está em C/C++, um bom passo é fazer uma perfilhagem do código (profiling) para identificar quais funções demoram mais para executar. Um guia razoavelmente completo está em http://www.cs.utah.edu/dept/old/texinfo/as/gprof.html

O script cluster_stat mostra o estado de todos os nós do cluster, incluindo: (1) uso de CPU, (2) uso de memória e (3) usuários executando tarefas. Use esse script antes de iniciar suas simulações para identificar quais nós estão livres.
Programando em C/C++

Programas em C/C++/Fortran precisam ser escritos de forma a identificar o código que deve ser distribuído, e:

    Fazer as chamadas para inicializar o trabalho distribuído, como MPI_Init()
    Executar o código normal do programa, passando mensagens de um processo a outro se necessário
    Finalizar o trabalho distribuído e coletar o resultado do código distribuído - MPI_Finalize()

Cada processo distribuído recebe um rank que o identifica. Um código que executa várias simulações independentes pode usar esse rank para “fatiar” o conjunto de entradas que deve usar (rodando 100 entradas em 2 nós, o nó 0 fica com as entradas 0-49 e o nó 1 com as 50-99. já com 4 nós, o nó 0 fica com as entradas 0-25, etc,etc). Já um programa que dependa do que está acontecendo em outros processos pode enviar e receber mensagens de status em diferentes formas.

Veja um exemplo rudimentar no arquivo /usr/local/share/examples_mpi/hello.c.
Usando MPI para simulações em C/C++

Se o código do seu programa em C/C++ está escrito usando chamadas do MPI, a tarefa de compilar e executar o programa é bem simples. Verifique quais nós estão disponíveis para uso (usando o script cluster_stat), e edite um arquivo contendo quais máquinas você quer usar. Por exemplo,

user@abacus:~$ cat mpd.hosts
abacus0000:3
abacus0001:4
abacus0002:2
#abacus0003:8

Os números depois dos dois pontos indicam quantos processos serão iniciados em cada máquina. Assim, o total de processos que pode ser iniciado é 9. Se um servidor não estiver listado nesse arquivo, ou estiver comentado (com # antes do nome) ele não vai receber nenhum processo. NUNCA inclua o master (abacus) nesta lista!

Para compilar um programa no cluster, simplesmente use o “wrapper” mpicc ao invés do gcc:

user@abacus:~$ cp /usr/local/share/examples_mpi/hello.c hello.c
user@abacus:~$ mpicc hello.c -o hello

Para rodar um programa, primeiro inicie o mpd nas máquinas que você vai usar.

user@abacus:~$ mpdboot -n 4 -f mpd.hosts

O número usado na opção -n é o número de nós onde o mpd vai ser iniciado. Se você estiver rodando isso a partir de um nó que não vai ser usado pelo programa, inclua esse nó na conta. Neste exemplo, estamos ligando o mpd nos 3 nós (abacus0000 a abacus0002) que vamos usar, e no master; portanto, n vale 4.

Enfim, rode o programa usando mpirun:

user@abacus:~$ mpirun -machinefile mpd.hosts -np 9 ./hello
Process 0 on abacus0000 out of 9
Process 2 on abacus0000 out of 9
Process 1 on abacus0000 out of 9
Process 8 on abacus0002 out of 9
Process 5 on abacus0001 out of 9
Process 6 on abacus0001 out of 9
Process 4 on abacus0001 out of 9
Process 7 on abacus0002 out of 9
Process 3 on abacus0001 out of 9

O argumento -np aqui indica o número de processos que vai ser iniciado. Note que (1) o número de processos deve ser menor ou igual ao máximo disponível pelo arquivo mpd.hosts, (2) a configuração -machinefile deve aparecer na linha de comando antes de -np.

Por fim, depois de finalizar a simulação, não se esqueça de executar o comando para limpar os recursos compartilhados:

user@abacus:~$ mpdallexit

