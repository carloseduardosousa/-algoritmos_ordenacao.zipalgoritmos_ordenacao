#include <stdio.h>
#include <stdlib.h>
#include <time.h>

// Função para preencher o vetor em ordem decrescente (Pior Caso)
void preencherVetorDecrescente(int vetor[], int tamanho) {
    for (int i = 0; i < tamanho; i++) {
        vetor[i] = tamanho - i;
    }
}

// Algoritmo Bubble Sort com contadores
void bubbleSort(int vetor[], int tamanho, double *tempo_ms, long long *comparacoes, long long *movimentacoes) {
    clock_t inicio, fim;
    int temp;
    *comparacoes = 0;
    *movimentacoes = 0;

    inicio = clock();
    
    for (int i = 0; i < tamanho - 1; i++) {
        for (int j = 0; j < tamanho - i - 1; j++) {
            (*comparacoes)++;
            if (vetor[j] > vetor[j + 1]) {
                temp = vetor[j];
                vetor[j] = vetor[j + 1];
                vetor[j + 1] = temp;
                (*movimentacoes)++;
            }
        }
    }

    fim = clock();
    *tempo_ms = (double)(fim - inicio) * 1000.0 / CLOCKS_PER_SEC;
}

// Algoritmo Selection Sort com contadores
void selectionSort(int vetor[], int tamanho, double *tempo_ms, long long *comparacoes, long long *movimentacoes) {
    clock_t inicio, fim;
    int min_idx, temp;
    *comparacoes = 0;
    *movimentacoes = 0;

    inicio = clock();

    for (int i = 0; i < tamanho - 1; i++) {
        min_idx = i;
        for (int j = i + 1; j < tamanho; j++) {
            (*comparacoes)++;
            if (vetor[j] < vetor[min_idx]) {
                min_idx = j;
            }
        }
        if (min_idx != i) {
            temp = vetor[i];
            vetor[i] = vetor[min_idx];
            vetor[min_idx] = temp;
            (*movimentacoes)++;
        }
    }

    fim = clock();
    *tempo_ms = (double)(fim - inicio) * 1000.0 / CLOCKS_PER_SEC;
}

// Função auxiliar para executar os testes e manter o main limpo
void executarTeste(const char* nomeAlgoritmo, int tamanho, int tipoAlgoritmo) {
    int *vetor = (int *)malloc(tamanho * sizeof(int));
    double tempo_ms;
    long long comparacoes, movimentacoes;

    // Recria o vetor sempre, garantindo que o algoritmo pegue o pior caso
    preencherVetorDecrescente(vetor, tamanho);

    // tipoAlgoritmo: 1 para Bubble, 2 para Selection
    if (tipoAlgoritmo == 1) {
        bubbleSort(vetor, tamanho, &tempo_ms, &comparacoes, &movimentacoes);
    } else {
        selectionSort(vetor, tamanho, &tempo_ms, &comparacoes, &movimentacoes);
    }

    // Imprime a linha da tabela
    printf("%-18s %-10d %-15.3f %-15lld %-15lld\n", nomeAlgoritmo, tamanho, tempo_ms, comparacoes, movimentacoes);

    free(vetor);
}

int main() {
    int tamanhos[] = {100, 1000, 10000};
    int qtd_tamanhos = 3;

    // Cabeçalho da tabela
    printf("%-18s %-10s %-15s %-15s %-15s\n", "Algoritmo", "Tamanho", "Tempo (ms)", "Comparacoes", "Movimentacoes");
    printf("------------------------------------------------------------------------------------------\n");

    // Bateria de testes para o Bubble Sort
    for (int i = 0; i < qtd_tamanhos; i++) {
        executarTeste("Bubble Sort", tamanhos[i], 1);
    }

    // Bateria de testes para o Selection Sort
    for (int i = 0; i < qtd_tamanhos; i++) {
        executarTeste("Selection Sort", tamanhos[i], 2);
    }

    return 0;
}
