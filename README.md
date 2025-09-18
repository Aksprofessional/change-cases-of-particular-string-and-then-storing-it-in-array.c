# change-cases-of-particular-string-and-then-storing-it-in-array.c
//C program to change cases of particular string and then storing it in array.
#include <stdio.h>

int main() {
    int i;
    char a[20]="AmitKumar"; 
    
    for(i=0;a[i];++i)
     if(a[i]>=97 && a[i]<=122){
      a[i]=a[i]-32;
     }
     puts(a);
    return 0;
}
