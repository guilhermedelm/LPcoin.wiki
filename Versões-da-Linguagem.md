# Versões do Rust — Histórico das Principais Releases

# Rust 1.0 (2015)

Primeira versão estável da linguagem. Estabeleceu o compromisso de estabilidade do Rust (Stability Without Stagnation), introduziu definitivamente o sistema de ownership e borrowing, o modelo de concorrência livre de data races e o Cargo como gerenciador de pacotes oficial. Marcou o início do ecossistema moderno da linguagem.

# Rust 1.1 – 1.5 (2015)

As primeiras versões pós-lançamento foram focadas em estabilização do compilador, padronização da biblioteca padrão e aumento de desempenho. Rust 1.3 e 1.4 trouxeram melhorias no borrow checker e no LLVM backend. Rust 1.5 introduziu o mecanismo de procedural macros (ainda experimental).

# Rust 1.6 – 1.9 (2016)

Essas versões consolidaram segurança e ergonomia da linguagem. Rust 1.6 estabilizou partes importantes da API padrão.
Rust 1.8 introduziu melhorias significativas no tempo de compilação.
Rust 1.9 trouxe otimizações no gerenciamento de memória e melhorias na integração com o sistema de módulos.

# Rust 1.10 (2016)

Versão que marcou amadurecimento do tooling: rustup passou a ser o instalador oficial e a ferramenta de gerenciamento de toolchains, permitindo alternar versões de Rust de forma prática.

# Rust 1.12 (2016)

O compilador passou a ser self-hosted — grande parte do rustc foi reescrita em Rust, substituindo o código legado em OCaml. Este marco consolidou o uso da própria linguagem em sua infraestrutura.

# Rust 1.13 – 1.15 (2016–2017)

Focaram em melhorias de performance, estabilidade do sistema de traits, lapidação da biblioteca padrão e reorganização do eco­sistema de crates. Rust 1.15 estabilizou parcialmente macros 1.1, aproximando o sistema de macros procedural das versões atuais.

# Rust 1.26 (2018)

Versão marcante: introduziu os tipos numéricos arbitrários no nível da linguagem, além do suporte a tipos “impl Trait”, possibilitando funções que retornam tipos anônimos implementando traits específicas. Tornou o código mais conciso e alinhado com ergonomia funcional.

# Rust 1.29 – 1.31 (2018)

Rust 1.29 trouxe clippy e rustfmt integrados ao ecossistema via rustup.

Rust 1.30 estabilizou macros em módulos arbitrários.

Rust 1.31 introduziu a Edição 2018, uma revisão completa envolvendo melhorias de ergonomia, sistema de módulos simplificado, nova sintaxe com use crate::, melhor resolução de caminhos e avanços no borrow checker.

# Rust 1.36 (2019)

Versão importante para a economia de execução: estabilizou Future e permitiu a base para programação assíncrona moderna.

# Rust 1.39 (2019)

Um dos maiores marcos desde o 1.0 — trouxe async/await como recurso estável da linguagem, revolucionando programação assíncrona em Rust.

# Rust 1.45 – 1.47 (2020)

Focaram em correções do compilador, melhoria do mecanismo de const fn e expansão do suporte a const evaluation, abrindo caminho para metaprogramação em tempo de compilação mais poderosa.

# Rust 1.49 – 1.51 (2021)

# Rust 1.49 adicionou suporte completo a ARM64 no Windows.

# Rust 1.50 trouxe novos limites para const generics.

# Rust 1.51 introduziu o MVP de Const Generics, permitindo tipos parametrizados com constantes numéricas.

# Rust 1.56 (2021) — Edição 2021

Uma das versões mais importantes. A Edição 2021 trouxe:

melhorias nas importações,

palavras-chave reservadas,

nova desambiguação de traits,

atributos revisados,

expansão do suporte ao async.

Foi também a versão que consolidou ainda mais o modelo de compatibilidade entre edições.

# Rust 1.60 – 1.65 (2022)

Focaram em melhorias de desempenho no compilador, otimizações no LLVM, expansão das capacidades de const fn, melhorias de mensageria de erros e suporte mais amplo ao ecos­sistema de plataformas (incluindo targets WASI). Rust 1.65 estabilizou o generics associated types (GATs), importante para abstrações complexas e sistemas async avançados.

# Rust 1.70 – 1.72 (2023)

Melhorias contínuas no compilador e no borrow checker Polonius (em implementação). Otimizações importantes no incremental compilation, melhorias nos diagnósticos do compilador e avanços no suporte ao WebAssembly e targets de sistemas embarcados.

# Rust 1.74 (2024)

Versão recente com foco em estabilidade, desempenho e expansão do const evaluation. Inclui melhorias no sistema de erros, avanços na compatibilidade de plataformas e lapidações no Cargo para dependências mais complexas. Consolida o Rust como linguagem madura para aplicações industriais.