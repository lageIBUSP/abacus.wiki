## Estrutura de Rede
O cluster abacus é composto por um servidor ”master” denominado abacus e 24 nós numerados de abacus0000 a abacus0023. A conexão entre os nós e o master é feita por um switch de velocidade 10/100.

Não é possível para um usuário externo se conectar diretamente a um nó. É necessário se conectar ao master, e do master, se conectar nos nós.

O diretório / de alguns nós está montado em um pen-drive de 5G a 8G. Assim, evite instalar programas pesados fora do /home para economizar espaço nos pendrives.
**Obs: em processo de atualização!**

O diretório /home está montado por [[NFS|https://en.wikipedia.org/wiki/Network_File_System]] no master. Em outras palavras, se você estiver logado no master ou em qualquer nó, você vai enxergar os mesmos arquivos no seu /home; e se você escrever um arquivo em qualquer nó (ou no master), ele vai estar acessível em todos os outros.

O controle de usuários nos nós é feito por [[NIS|https://en.wikipedia.org/wiki/Network_Information_Service]].

## Hardware

* O servidor master possui:
  * Processador Intel i7 com 8 cores @ 3.40 GHz
  * 16 Gb de memória RAM
  * Disco rígido interno de 60 Gb
  * Disco rígido interno de 1 Tb

* Os nós abacus0000 a abacus0007 possuem:
  * Processador Intel i7 com 8 cores @ 3.40 GHz
  * 16 Gb de memória RAM
  * Armazenamento em pen-drive de 5G (em atualização!)
  * Área de swap de 2.5G

* Os nós abacus0008 a abacus0023 possuem:
  * Processador Intel Core 2 Quad com 4 cores @ 2.83 GHz
  * 8 Gb de memória RAM
  * Armazenamento em pen-drive de 5G
  * Área de swap de 2.5G

## Sistema operacional e software

O sistema operacional rodando no master e em cada nó é Ubuntu 12.04.3 LTS 64 bits - **em atualização** para Ubuntu 16.04.01 LTS 64 bits.

O gerenciamento de programas e pacotes é feito por meio de apt-get somente pelo administrador do sistema. Qualquer programa instalado a partir do código fonte (com make install, por exemplo) deve ser explicitamente documentado aqui.

A instalação e atualização de pacotes deve ser feita de forma a deixar todos os nós com os mesmos pacotes instalados. Evite fazer instalações caso um nó esteja fora do ar.

A instalação de alguns pacotes e a atualização do kernel pode requerer a reinicialização das máquinas. Tenha certeza de que você ou outro administrador pode ir até a sala do cluster monitorar essa reinicialização antes de realizar a instalação.

### Aplicativos instaladados
Os seguintes aplicativos estão instalados:
* Estatística
  * R 3.0.1 com os pacotes “bbmle”, “vegan” e “untb” em update para R 3.3.2
Outros pacotes podem ser instalados por cada usuário no seu home, ou solicitados aos administradores.
* Alinhamento
  * mafft - instalado na imagem mas com problemas atualmente
  * muscle v3.8.31
* Inferência filogenética
  * POY 4.1.3 Development build
  * OY Black Sabbath Development build 5.0.1.alpha
  * Garli Version 2.0.1019
  * Garli_mpi Version 2.0.1019 - parallel implementation
  * PhyML version 20111216
  * MrBayes v3.1.2
  * raxmlHPC version 7.2.8