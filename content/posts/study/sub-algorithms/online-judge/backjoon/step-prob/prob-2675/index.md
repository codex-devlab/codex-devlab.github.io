---
title: Problem.2675
date: 2018-05-18T08:12:43+05:00
description:
menu:
  sidebar:
    name: Problem.2675
    identifier: backjoon-2675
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


> [백준 단계별 문제집 레벨 3](https://www.acmicpc.net/step/3)  
> [모든 내용은 Git Hub에도있습니다.](https://github.com/ehdwn1991/Coding-Interview/blob/master/Code_Interview_Prep_Platform/backjoon/Level_7/2675.c)


##[Problem.2675](https://www.acmicpc.net/problem/2675)
`문자열 반복`
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
void QR_code();
int main(){
	int N;
	char buf[24]={'\0',};
//	문자는 20글자 앞에 반복횟수 N  공백 까지 22에 마지막 엔터 23으로 되야 하는데 안되서 24로 잡음
	scanf("%d",&N);
	while(getchar()!=10);
	for(int i=0;i<N;i++){
		fgets(buf,sizeof(buf),stdin);
				QR_code(buf);
				puts("");
	memset(buf,'\0',strlen(buf));
}
}
void QR_code(char *q){		
	for(int i=2;i<strlen(q)-1;i++){
		for(int j=0;j<(*q)-48;j++){
			printf("%c",*(q+i));
		}			
}
}

```