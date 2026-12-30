# Linguagens de Programação

Este repositório reúne implementações e experimentos associados à disciplina de Linguagens de Programação. Os exemplos estão escritos em C e incluem dois testes de uso da memória, além de uma versão em C da máquina hipotética Simpletron.

## Conteúdo

- `Estouro de Heap/`: tentativa de consumir memória alocada dinamicamente até provocar esgotamento da heap;
- `Estouro de Pilha/`: programa recursivo usado para demonstrar o estouro da pilha;
- `Simpletron/`: implementação do simulador Simpletron com entrada por parâmetros, entrada automática ou arquivo.

## Simpletron

Os arquivos `SimpletronC.c`, `SimpletronH.h` e `SimpletronMain.c` implementam o loop de execução da máquina. O programa permite selecionar um dos modos definidos no menu:

1. instrução passada por parâmetros;
2. instrução definida automaticamente no executável;
3. leitura do código a partir de um arquivo de texto.

O diretório `output/input.txt` é utilizado pelo modo baseado em arquivo. O PDF incluído no repositório apresenta o modelo da máquina em inglês e português.

## Tecnologias

- C;
- alocação dinâmica com `malloc`;
- recursão;
- entrada e saída em terminal;
- arquivos texto;
- GCC ou outro compilador C compatível.

## Compilação

Para compilar o Simpletron em ambiente Linux ou macOS:

```bash
cd Simpletron
gcc SimpletronMain.c SimpletronC.c -o SimpletronMain
./SimpletronMain
```
