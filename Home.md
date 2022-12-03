`#include<stdio.h>
#include<string.h> 
int main()
{
	struct candidate
	{
		char name[10];
		int number;
	}candidate[3]={"zhang",0,"li",0,"wang",0};
	int fei;
	char inputname[10];
	for(int i=0;i<10;i++)
	{
		scanf("%s",inputname);
		for(int j=0;j<3;j++)
		{
			if(strcmp(candidate[j].name,inputname)==0)
			candidate[j].number++;
		}
	}
	printf("zhang：%d\n",candidate[0].number);
	printf("li：%d\n",candidate[1].number);
	printf("wang：%d\n",candidate[2].number);
	printf("其他：%d",10-(candidate[0].number+candidate[1].number+candidate[2].number));
}`
