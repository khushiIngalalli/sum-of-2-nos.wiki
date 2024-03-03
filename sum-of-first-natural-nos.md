#include<stdio.h>
main()
{
    int n,s;
    int sum_nat(int n);
    printf("enter no\n");
    scanf("%d",&n);
    s=sum_nat(n);
    printf("sum=%d\n",s);
}
int sum_nat(int n)
{
    int i,sum=0;
    for(i=1;i<=n;i++)
    {
        sum=sum+i;
    }
    return(sum);
}


