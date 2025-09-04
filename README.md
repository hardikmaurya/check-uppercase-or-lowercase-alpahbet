# check-uppercase-or-lowercase-alpahbet
#include <stdio.h>

int main() {
    char ch;

  printf("Enter an alphabet: ");
    scanf(" %c", &ch);

  if (ch >= 'A' && ch <= 'Z')
        printf("%c is an Uppercase alphabet.\n", ch);
    else if (ch >= 'a' && ch <= 'z')
        printf("%c is a Lowercase alphabet.\n", ch);
    else
        printf("Invalid input! Please enter an alphabet.\n");

  return 0;
}
