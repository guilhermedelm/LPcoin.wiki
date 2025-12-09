# Sobre o Projeto

A LPcoin é uma simulação funcional de uma criptomoeda feita na linguagem Rust que visa aproveitar todas as características dessa linguagem de programação que permite a criação de blockchains de maneira clara, estruturada, fácil e segura.

Diante disso, resolvemos prosseguir com a temática de blockchain já que se trata de uma tecnologia relativamente nova quando abordada no cenário da computação, que vem demonstrando cada vez mais novas potenciais utilidades , além de ser responsável pela criação de um mercado nunca antes visto, o da criptomoeda. Além disso, trata-se de um dos domínios  de aplicação da linguagem de programação Rust, essa que foi a escolhida para desenvolvimento da nossa blockchain.

# Bibliotecas

Para o desenvolvimento do projeto escolhemos as bibliotecas

** secp256k1 ** : Biblioteca de encriptação, utilizamos nos processos geração de assinaturas digitais

** chrono ** : Biblioteca para cálculo de timestamp, utilizamos na parte de cálculo de timestamp dos blocos

** serde e serde_json ** , biblioteca de serialização, utilizado para análise serial da blockchain e integração

** sha2 ** : biblioteca de cálculo de hash, utilizamos para cálculo de hash dos blocos

** rand ** : biblioteca de cálculo de aleatórios, utilizado para geração de números aleatórios

** hex ** : biblioteca de cálculo de hexadecimais, utilizamos para trabalhar com números hecxadecimais dentro do bloco e para cálculo de hash

** bincode **:  biblioteca para serialização e desserialização binária de dados em Rust, utilizamos para serializar dados em binário

** ripmed **: biblioteca de hash, utilizamos para cálculo de hash

** base58 **: biblioteca de codificação dados binários em formato Base58, utilizamos para certos cálculos da blockchain que precisam estar em base 58


# Interface de usuário

A interface desenvolvida para o projeto LPCOIN foi construída inteiramente em modo de terminal, seguindo um modelo simples, direto e funcional. O objetivo foi permitir que o usuário interagisse com os principais componentes de uma blockchain — criação de transações, mineração de blocos, consulta de saldos e visualização da mempool — sem envolver interfaces gráficas complexas. Dessa forma, todo o fluxo do sistema pode ser acompanhado passo a passo pelo próprio console, facilitando o entendimento dos mecanismos internos da rede.

# Detalhes


O repositório “LPcoin / blockchain” representa a implementação de uma blockchain própria, escrita como parte do projeto. O módulo contém os artefatos necessários à construção de uma cadeia de blocos, com a lógica de registro de transações/blocos — funcionando como o núcleo da criptomoeda LPcoin. Trata-se de um experimento de aprendizado, com código aberto, que permite explorar profundamente os conceitos de criptomoeda: bloco, encadeamento, possível consenso e estrutura de dados associada. Apesar de sua interface pública estar em estágio inicial e sem documentação extensa, o projeto demonstra a viabilidade técnica de uma solução blockchain personalizada e serve como base para expansão, estudo e contribuição, reforçando o caráter educativo e experimental do trabalho.


# Como rodar

Para testar o projeto certifique-se de ter Rust instalado em sua máquina, caso o tenha, clowne o repsitório e rode com ** cargo run ** dentro do cd blockchain.

Com o projeto rodando basta seguir as instruções no prompt de comando  no bash em que o projeto está rodando