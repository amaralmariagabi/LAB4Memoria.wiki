Maria Gabriela 10409037
Giulia Araki 10408954
Raphaela Polonis 10408843

Segue Codigo 

#include <stdio.h>
#include <stdlib.h>

struct reg {
    int conteudo;
    struct reg *prox;
};
typedef struct reg celula;

// Função para criar uma lista encadeada com três nós
celula *cria_lista() {
    celula *head = malloc(sizeof(celula));
    celula *second = malloc(sizeof(celula));
    celula *third = malloc(sizeof(celula));

    head->conteudo = 1;
    head->prox = second;

    second->conteudo = 2;
    second->prox = third;

    third->conteudo = 3;
    third->prox = NULL;

    return head;
}

// Função para imprimir todos os valores da lista
void imprime_lista(celula *head) {
    celula *p = head;
    while (p != NULL) {
        printf("%d\n", p->conteudo);
        p = p->prox;
    }
}

// Função para liberar a memória utilizada pela lista
void libera_lista(celula *head) {
    celula *p = head;
    while (p != NULL) {
        celula *temp = p;
        p = p->prox;
        free(temp);
    }
}

int main() {
    // Criar a lista encadeada
    celula *minha_lista = cria_lista();
    
    // Imprimir os valores da lista
    printf("Valores da lista encadeada:\n");
    imprime_lista(minha_lista);
    
    // Calcular a memória usada por cada célula
    printf("Memória usada por cada célula: %lu bytes\n", sizeof(celula));

    // Liberar a lista
    libera_lista(minha_lista);

    // Cálculo teórico do máximo de elementos possíveis (assumindo 8GB disponíveis)
    // Atenção: Esse valor é puramente ilustrativo e não deve ser usado em produção
    unsigned long max_elementos = 8UL * 1024 * 1024 * 1024 / sizeof(celula);
    printf("Máximo teórico de elementos em um sistema com 8GB de RAM: %lu\n", max_elementos);

    return 0;
}
