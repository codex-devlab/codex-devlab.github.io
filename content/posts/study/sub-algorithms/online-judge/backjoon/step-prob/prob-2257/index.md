---
title: Problem.2257
date: 2018-05-18T08:12:43+05:00
description:
menu:
  sidebar:
    name: Problem.2257
    identifier: backjoon-2257
    parent: backjoon
    weight: 50
tags:
- C
- Backjoon
- Online-Judge
# 짧은 문제 풀이(코드 위주): 검색·사이트맵·광고에서 제외 (2026-12-11 글 품질 점검)
noindex: true
---

> 이 문제는 [백준 단계별로 풀어보기 정리](/posts/study/sub-algorithms/online-judge/backjoon/step-prob-summary/)에 풀이 설명과 함께 모아 두었습니다.

 
> [모든 내용은 Git Hub에도있습니다.](https://github.com/ehdwn1991/Coding-Interview/blob/master/Code_Interview_Prep_Platform/backjoon/Level_6/2257.c)


## [Problem.2257](https://www.acmicpc.net/problem/2577)
`2257번[숫자의 개수]`
```c
#include <stdio.h>
int main(){
	int a,b,c,multi;
	int count[10]={0,};
	scanf("%d",&a);
	scanf("%d",&b);
	scanf("%d",&c);
	multi=a*b*c;
	while(multi>0){
		count[multi%10]+=1;
		multi/=10;
	}
	for (int i = 0; i < 10; ++i)
	{
		printf("%d\n",count[i]);
	}
}
```

