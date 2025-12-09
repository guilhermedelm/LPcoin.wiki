# Legibilidade
Rust foi criado com a ideia de que o código deve ser claro, previsível e fácil de entender. Mesmo sendo uma linguagem moderna e poderosa, ela faz um esforço consciente para evitar ambiguidade e deixar explícito o que acontece na memória e no fluxo de execução.

## Simplicidade Global
A linguagem gira em torno de alguns conceitos centrais — ownership, borrowing, lifetimes, traits, enums e pattern matching. Como esses mecanismos são bem integrados, não existem muitas formas diferentes de resolver o mesmo problema, o que facilita entender o código.

## Ortogonalidade
Em Rust, os recursos da linguagem funcionam muito bem juntos, sem precisar de regras especiais ou “atalhos” diferentes. 
Por exemplo: 
- **Traits** podem ser usados diretamente com **generics**, sem sintaxes extras. 
- **Enums** funcionam perfeitamente com o **match**, que já foi criado exatamente para lidar com esse tipo de dado. 
- **Iterators** combinam naturalmente com **closures**, deixando operações como mapear e filtrar dados muito mais claras. 

Essa integração entre os recursos torna o comportamento do código mais previsível e facilita tanto a escrita quanto a leitura.

## Tipos e Estruturas de Dados
Rust incentiva representar estados de maneira clara. Tipos como `Option`, `Result`, enums com variantes descritivas e structs bem definidas ajudam a evitar valores inválidos e tornam a intenção do código mais evidente.

## Sintaxe e Pattern Matching
A sintaxe de Rust lembra linguagens de sistemas como C, mas é mais organizada e segura. Delimitadores claros, palavras-chave específicas e uma inferência de tipos confiável tornam a leitura mais agradável.  
O pattern matching também contribui para a clareza, permitindo expressar diferentes caminhos de execução de forma compacta e intuitiva.

---

# Capacidade de Escrita
Rust facilita a escrita de programas corretos. Apesar de exigir um pouco mais de atenção no início, a linguagem recompensa esse esforço com um código mais limpo, seguro e consistente.

## Estrutura e Consistência
O borrow checker mantém regras claras para o uso de referências e evita acessos inseguros, ajudando o desenvolvedor a seguir boas práticas naturalmente.

## Abstrações
Rust oferece boas formas de criar abstrações para processos (funções, closures e iterators) e para dados (structs, enums, traits e generics). Essas abstrações geralmente não têm custo adicional na execução, permitindo escrever código expressivo sem perder desempenho.

## Expressividade
A linguagem permite expressar intenções de maneira clara usando pattern matching, iterators, closures, traits, generics e os tipos `Result` e `Option`.  
Como Rust evita conversões implícitas perigosas e sobrecargas confusas, quando o código compila, ele tende a estar muito próximo do comportamento correto.

---

# Confiabilidade
Rust ganhou destaque por oferecer alta confiabilidade em sistemas onde falhas podem ser críticas.

## Sistema de Tipos e Erros
Com tipagem estática e rigorosa, muitos erros são detectados ainda na compilação.  
O tratamento de erros é explícito com `Result` e `Option`, evitando exceções silenciosas e garantindo que cenários inesperados sejam considerados.

## Segurança de Memória
O borrow checker impede acessos mutáveis e compartilhados ao mesmo tempo, evitando erros difíceis de rastrear.  
Rust também previne, por padrão:

- ponteiros nulos ou inválidos,
- uso de memória após liberação,
- estouros de buffer,
- data races em código seguro.

Além de não depender de um garbage collector.

---

# Custo
Rust apresenta custos e benefícios relacionados à aprendizagem, escrita, compilação e execução.

## Treinamento
A curva de aprendizado é maior por envolver ownership, borrowing e lifetimes. Porém, a documentação oficial e ferramentas como Rustlings ajudam bastante nesse processo.

## Escrita e Manutenção
Escrever código pode levar mais tempo no início, mas:

- reduz erros sérios,
- diminui retrabalho,
- traz mais estabilidade para projetos grandes.

## Compilação e Execução
A compilação tende a ser mais lenta devido às verificações e otimizações do LLVM.  
Por outro lado, a execução é extremamente eficiente, muitas vezes comparável a C/C++, sem pausas de garbage collector.
