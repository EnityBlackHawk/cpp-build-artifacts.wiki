# Debug Symbols / DWARF Info

### O que são

Os **debug symbols** (símbolos de depuração) são **metadados** embutidos no binário que mapeiam endereços de instruções para entidades do código-fonte:

- Nomes de funções, classes e variáveis;
- Nomes e caminhos de arquivos `.cpp`;
- Números de linha e coluna no código-fonte;
- Estrutura dos tipos e escopos (para depuradores como `gdb`).

Esses dados seguem um formato padronizado: **DWARF** (*Debugging With Attributed Record Formats*).

O DWARF é um conjunto de seções dentro do ELF, como:

- `.debug_info`
- `.debug_line`
- `.debug_abbrev`
- `.debug_str`

Essas seções são apenas **dados**, e o depurador interpreta para mostrar a relação entre endereço ↔ linha de código.

---

### Onde ficam

Quando você compila com:

```bash
g++ -g main.cpp -o app
```

Esses símbolos de debug são embutidos dentro do ELF.

Eles **não afetam a execução nem o desempenho** (pois não são carregados em tempo de execução), mas:

- **Aumentam bastante o tamanho** do binário (podem multiplicar por 5x ou 10x);
- **Não são desejáveis em produção** por motivos de espaço e segurança.

Por isso é comum usar:

```bash
strip app   # remove símbolos de debug
```

ou ainda:

```bash
objcopy --only-keep-debug app app.debug
strip --strip-debug app
```

→ Isso separa os símbolos em um arquivo `.debug` que pode ser usado offline pelo `gdb` ou `addr2line`.

---

### Reduzir o tamanho do DWARF

Podemos reduzir o tamanho removendo informações que não iremos utilizar:

```bash
g++ **-g1** -ffile-prefix-map=$PWD=. \
-fno-record-gcc-switches -fno-eliminate-unused-debug-types \
-O0 main.cpp -o app
```

A flag `-g` por padrão gera o nível de debug 2. Podemos reduzir para o nível 1 de debug com a flag `-g1`, reduzindo cerca de 80% do tamanho:

 

| Flag utilizada | binário | .debug |
| -------------- | :-----: | :----: |
| -g             |   19K   |  267K  |
| -g1            |   19K   |  32K   |

Opções disponíveis de compilações: https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html

---