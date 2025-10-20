# Linker Map File

### O que é

Um **Linker Map File** (ou simplesmente *map file*) é um arquivo de texto que o *linker* (geralmente `ld` ou `lld`, invocado pelo `g++`) pode gerar para descrever **como o link final foi resolvido**.

Ele mostra, de forma detalhada:

- Todos os **símbolos** incluídos no binário final (funções, variáveis globais, etc.);
- O **endereço e tamanho** de cada símbolo na imagem final;
- Em qual **objeto (.o)** ou **biblioteca (.a/.so)** cada símbolo foi encontrado;
- A **organização das seções** (`.text`, `.data`, `.rodata`, etc.);
- O **layout de memória** completo do binário.

### Como gerar

Basta passar a flag:

```bash
g++ main.cpp -Xlinker -Map=output.map
```

Isso faz com que o *linker* gere um arquivo `output.map` contendo o mapa completo.

### Para que serve

Tradicionalmente usado para:

- **Diagnóstico de tamanho** (descobrir quem ocupa espaço);
- **Análise de linking** (saber de onde veio cada símbolo);
- **Embedded systems**, onde o layout de memória é crítico;
- **Ferramentas de pós-processamento** (p.ex. gerar tabelas de símbolos customizadas).

### Relevância no teu caso

👉 O *map file* é valioso porque ele contém a **associação entre endereços e nomes de funções** — o mesmo tipo de informação que você precisaria para converter um *backtrace* (endereços de retorno) em nomes de funções.

Então, você poderia:

- Gerar o `Map File` apenas no *build* (sem embutir símbolos no binário);
- Distribuir o binário limpo (sem DWARF, pequeno e rápido);
- Usar o *map file* em uma ferramenta offline que traduza endereços para nomes.

💡 Isso é exatamente o que ferramentas como `addr2line` ou `eu-addr2line` fazem — mas elas dependem de debug symbols. Com um *map file*, você pode criar algo equivalente e leve.

---

### Limitações

- Os arquivos map não contém o arquivo e linha onde as funções foram declaradas, apenas a assinatura dessas funções/métodos
- Com otimizações, principalmente funções “inlined” as funções não são exibidas no .map, sendo necessário uma estratégia mais elaborada para contornar