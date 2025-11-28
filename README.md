**Atividade 1 – Soma: Fusão de Atributos de Personagens (Tamanho 5)**

#include <stdio.h>
#include<locale.h>

#define TAMANHO 5

int main() {
setlocale(LC_ALL, "portuguese");

int vetor_A[TAMANHO];
int vetor_B[TAMANHO];
int vetor_S[TAMANHO];

int i;

printf("Leitura dos Atributos Base (Vetor A)\\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Digite o valor para o Atributo Base [%d]: ", i + 1);
    scanf("%d", &vetor_A[i]);
}

printf("\\n");

 printf("Leitura dos Atributos do Equipamento (Vetor B)\\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Digite o valor para o Atributo do Equipamento [%d]: ", i + 1);
    scanf("%d", &vetor_B[i]);
}

printf("\nStatus Final do Personagem (Vetor S = A + B)\n");

char *nomes_atributos[] = {"Forca", "Destreza", "Vitalidade", "Magia", "Sorte"};
for (i = 0; i < TAMANHO; i++) {
     vetor_S[i] = vetor_A[i] + vetor_B[i];

    printf("%-10s: %d (Base) + %d (Equip.) = %d (Final)\\n",
           nomes_atributos[i], vetor_A[i], vetor_B[i], vetor_S[i]);
}

return 0;
}

**Atividade 2 – Subtração: Dano Efetivo em Batalha (Tamanho 6)**
#include <stdio.h>
#include<locale.h>
#define TAMANHO 6

int main() {
setlocale(LC_ALL, "portuguese");

int vetor_X[TAMANHO];
int vetor_Y[TAMANHO];
int vetor_D[TAMANHO];

int i;

printf("Leitura dos Pontos de Ataque (Vetor X)\\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Digite o valor de Ataque para a Unidade [%d]: ", i + 1);
    scanf("%d", &vetor_X[i]);
}

printf("\\n");

printf("Leitura dos Pontos de Defesa (Vetor Y) \\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Digite o valor de Defesa (Armadura) para a Unidade [%d]: ", i + 1);
    scanf("%d", &vetor_Y[i]);
}
printf("\\nDano Efetivo Causado (Vetor D = X - Y)\\n");

for (i = 0; i < TAMANHO; i++) {
    vetor_D[i] = vetor_X[i] - vetor_Y[i];

    if (vetor_D[i] < 0) {
        vetor_D[i] = 0;
    }

    printf("Dano Efetivo da Unidade [%d]: %d (Ataque) - %d (Defesa) = **%d**\\n",
           i + 1, vetor_X[i], vetor_Y[i], vetor_D[i]);
}

return 0;
}

**Atividade 3 – Multiplicação Elemento a Elemento: Bônus de Combo (Tamanho 4)**
#include <stdio.h>
#include<locale.h>
#define TAMANHO 4

int main() {
setlocale(LC_ALL, "portuguese");

int vetor_A[TAMANHO];
int vetor_B[TAMANHO];
int vetor_M[TAMANHO];

int i;

printf("Leitura dos Valores de Dano Base (Vetor A)\\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Digite o Dano Base para o Combo [%d]: ", i + 1);
    scanf("%d", &vetor_A[i]);
}

printf("\\n");

printf("Leitura dos Fatores de Bonus (Vetor B)\\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Digite o Fator de Bonus (Ex: 2 para 2x) para o Combo [%d]: ", i + 1);
    scanf("%d", &vetor_B[i]);
}

printf("\\nDano Multiplicado Final (Vetor M = A * B)\\n");

for (i = 0; i < TAMANHO; i++) {
    vetor_M[i] = vetor_A[i] * vetor_B[i];

    printf("Combo [%d]: %d (Dano Base) x %d (Bonus) = **%d** (Dano Final)\\n",
           i + 1, vetor_A[i], vetor_B[i], vetor_M[i]);
}

return 0;
}

**Atividade 5 – Comparação: Teste de Checagem (Tamanho 5)**
#include <stdio.h>
#include<locale.h>
#define TAMANHO 5

int main() {
setlocale(LC_ALL, "portuguese");

int vetor_A[TAMANHO];
int vetor_B[TAMANHO];
int sao_iguais = 1;

int i;


printf("Leitura das Posicoes do Replay (Vetor A)\\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Posicao do Objeto [%d] (Replay): ", i + 1);
    scanf("%d", &vetor_A[i]);
}

printf("\\n");


printf("Leitura das Posicoes do Save (Vetor B)\\n");
for (i = 0; i < TAMANHO; i++) {
    printf("Posicao do Objeto [%d] (Save): ", i + 1);
    scanf("%d", &vetor_B[i]);
}

for (i = 0; i < TAMANHO; i++) {
    if (vetor_A[i] != vetor_B[i]) {
        sao_iguais = 0;
        break;
    }
}
printf("\\nResultado do Teste de Checagem\\n");

if (sao_iguais == 1) {
    printf("Status: **REPLAY PERFEITO!** (Vetores Iguais)\\n");
} else {
    printf("Status: **DESINCRONIZADO!** (Vetores Diferentes)\\n");
}

return 0;
}
