#include <stdio.h>

int main()
{
    int r1, c1, r2, c2, i, j, k;

input:
    printf("Enter rows and columns of first matrix: ");
    scanf("%d %d", &r1, &c1);

    printf("Enter rows and columns of second matrix: ");
    scanf("%d %d", &r2, &c2);

    /* Multiplication is possible only if columns of A = rows of B */
    if (c1 != r2)
    {
        printf("\nMultiplication not possible!\n");
        printf("Issue: First matrix has %d column(s) but second matrix has %d row(s).\n", c1, r2);
        printf("Columns of first matrix must equal rows of second matrix.\n");
        printf("Please enter the sizes again.\n\n");
        goto input;
    }

    /* Variable Length Arrays: size decided at run time */
    int a[r1][c1], b[r2][c2], c[r1][c2];

    printf("\nEnter elements of first matrix:\n");
    for (i = 0; i < r1; i++)
        for (j = 0; j < c1; j++)
        {
            printf("a[%d][%d] = ", i, j);
            scanf("%d", &a[i][j]);
        }

    printf("\nEnter elements of second matrix:\n");
    for (i = 0; i < r2; i++)
        for (j = 0; j < c2; j++)
        {
            printf("b[%d][%d] = ", i, j);
            scanf("%d", &b[i][j]);
        }

    /* Multiply: c[i][j] = sum of a[i][k] * b[k][j] */
    for (i = 0; i < r1; i++)
    {
        for (j = 0; j < c2; j++)
        {
            c[i][j] = 0;
            for (k = 0; k < c1; k++)
            {
                c[i][j] = c[i][j] + a[i][k] * b[k][j];
            }
        }
    }

    printf("\nResultant Matrix (%d x %d):\n", r1, c2);
    for (i = 0; i < r1; i++)
    {
        for (j = 0; j < c2; j++)
            printf("%d\t", c[i][j]);
        printf("\n");
    }

    return 0;
}