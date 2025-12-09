# Critérios de Avaliação da Linguagem

# Legibilidade
Rust foi criado com a ideia de que o código deve ser claro, previsível e fácil de entender. Mesmo sendo uma linguagem moderna e poderosa, ela faz um esforço consciente para evitar ambiguidade e deixar explícito o que acontece na memória e no fluxo de execução.

## Simplicidade Global
Rust tem alguns conceitos principais — como ownership, borrowing, lifetimes, pattern matching, traits e enums — e a maior parte do código gira em torno deles.  
Por serem poucos e bem integrados, você não encontra “mil maneiras diferentes” de fazer a mesma coisa, o que facilita entender o que está acontecendo.

## Ortogonalidade

Em Rust, os recursos da linguagem funcionam muito bem juntos, sem precisar de regras especiais ou “atalhos” diferentes.  

Por exemplo:

- **Traits** podem ser usados diretamente com **generics**, sem sintaxes extras.
- **Enums** funcionam perfeitamente com o **match**, que já foi criado exatamente para lidar com esse tipo de dado.
- **Iterators** combinam naturalmente com **closures**, deixando operações como mapear e filtrar dados muito mais claras.

Essa integração entre os recursos torna o comportamento do código mais previsível e facilita tanto a escrita quanto a leitura.

## Tipos e Estruturas de Dados Adequados
Rust incentiva que você represente estados de forma clara.  
Tipos como `Option`, `Result`, enums com variantes descritivas e structs bem definidas ajudam a mostrar a intenção do código, evitando adivinhações sobre o que pode ou não acontecer.

## Aspectos de Sintaxe
A sintaxe de Rust lembra linguagens de sistemas como C, mas é mais organizada e segura.  
Delimitadores claros, palavras-chave específicas e uma inferência de tipos que funciona sem esconder decisões perigosas tornam a leitura do código mais tranquila.

## Uso de Pattern Matching
O pattern matching é um dos maiores responsáveis pela clareza em Rust. Ele faz possível a representação diferentes caminhos e casos de forma compacta e intuitiva, sem longas cadeias de condicionais.

---

# Capacidade de Escrita
Rust também facilita a escrita de programas corretos. Apesar da curva inicial ser um pouco maior, a linguagem recompensa esse esforço com um código mais limpo e sem surpresas desagradáveis.

## Simplicidade e Ortogonalidade
Mesmo com conceitos avançados, Rust evita excesso de recursos.  
As regras do borrow checker podem parecer rígidas no começo, mas elas mantêm a coerência do código e forçam boas práticas automaticamente.

## Suporte para Abstração
Rust oferece várias formas de criar boas abstrações:

* **Abstração de processo:** funções, closures e o sistema de iterators.
* **Abstração de dados:** structs, enums, traits e generics.


## Expressividade
A linguagem permite que você expresse a intenção do código de forma clara:

* pattern matching para lidar com casos complexos,
* closures e iterators para manipular coleções,
* traits e generics para criar componentes reutilizáveis,
* Result e Option para lidar com erros de forma explícita.

Isso torna a escrita mais fluida, sem exigir código longo ou repetitivo.

## Sintaxe e Restrições
Rust evita armadilhas: nada de conversões implícitas perigosas ou sobrecargas inesperadas.  
Isso significa que, quando o código compila, ele já está muito perto do comportamento esperado.

---

# Confiabilidade
Rust ganhou seu espaço no mercado principalmente por ser extremamente confiável. A linguagem protege o desenvolvedor de erros clássicos, especialmente em sistemas onde falhas podem ser críticas.

## Verificação de Tipos
Rust analisa rigorosamente o código em tempo de compilação.  
Isso evita que problemas de tipo apareçam apenas quando o programa já está rodando, aumentando muito a segurança.

## Tratamento de Erros
Não existem exceções silenciosas.  
Erros são representados explicitamente por meio de `Result` e `Option`, e isso obriga o desenvolvedor a lidar com eles conscientemente, reduzindo comportamentos inesperados.

## Prevenção de Aliasing Inseguro
O borrow checker impede que duas partes do código modifiquem o mesmo valor ao mesmo tempo de forma insegura.  
Isso elimina uma série de bugs difíceis de rastrear em outras linguagens.

## Segurança de Memória
Rust bloqueia, por padrão, erros que antes eram comuns:

* ponteiros nulos ou inválidos,
* uso de memória depois de liberada,
* estouros de buffer,
* condições de corrida em código seguro.

Além de não depender de um garbage collector.

## Legibilidade + Capacidade de Escrita
Como Rust exige clareza no uso da memória e no tratamento de erros, programas escritos na linguagem tendem naturalmente a ser mais corretos e mais fáceis de manter.

---

# Custo
Rust tem custos e benefícios que influenciam sua adoção, especialmente em relação ao tempo de aprendizagem e ao processo de compilação.

## Custo de Treinamento
A curva de aprendizado é maior por exigir que o programador entenda ownership, borrowing e lifetimes.  
Por outro lado, a documentação oficial é muito boa e ferramentas como Rustlings ajudam bastante no processo.

## Custo para Escrever Programas
Escrever código em Rust pode levar mais tempo no início, mas:

* reduz erros sérios,
* diminui retrabalho,
* cria bases de código mais estáveis.

## Compilação
A compilação costuma ser mais lenta do que em linguagens como C, porque Rust faz análises profundas e usa otimizações avançadas do LLVM (Low-Level Virtual Machine).

## Execução
O programa resultante é extremamente rápido e eficiente, muitas vezes comparável ao desempenho de C/C++.  
Rust não usa garbage collector, o que garante mais controle e menos pausas inesperadas.

## Manutenção
Por evitar bugs graves desde o começo, Rust reduz muito o custo de manutenção.  
O código tende a ser mais organizado, seguro e previsível, o que facilita evoluir o projeto com o tempo.

