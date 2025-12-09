# Segurança sem custo
Rust foi criada com o objetivo de ser uma linguagem de baixo nível tão eficiente quanto C/C++, porém, sendo segura ao mesmo tempo, acabando com vulnerabilidades que C/C++ possuem sem afetar a eficiência da linguagem. Com isso, foi possível, sem perder velocidade, acabar com problemas como:

* uso de memória inválida

* ponteiros nulos

* data races

* double free

* buffer overflow


# Ownership
Considerada a principal premissa de Rust, o sistema de Ownership que traz a ideia de que valor possui um único dono, valores são movidos por padrão, a destruição do dono ao sair do escopo e borrowing a dados como string, contidos no heap da memória, o que permite gerenciamento automático sem uso de garbage collector, permitindo assim um gerenciamento de lixo na memória de forma simples e leve, eliminação de runtumie overhead e evitar vazamentos e acessos indevidos


# Produtividade
Rust possui uma ótima documentação, um compilador amigável com mensagens de erros úteis, e ferramental de primeira qualidade — uma ferramenta integrada de compilação e gerenciamento de pacotes, suporte inteligente para múltiplos editores com autocompleção e inspeções de tipos, um formatador automático, e muito mais.