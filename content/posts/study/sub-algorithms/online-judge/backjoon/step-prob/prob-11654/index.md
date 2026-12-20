---
title: Problem.11654
date: 2018-05-18T08:12:43+05:00
description:
menu:
  sidebar:
    name: Problem.11654
    identifier: backjoon-11654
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
> [모든 내용은 Git Hub에도있습니다.](https://github.com/ehdwn1991/Coding-Interview/blob/master/Code_Interview_Prep_Platform/backjoon/Level_7/11654.c)


## Level7


## [Problem.11654](https://www.acmicpc.net/problem/11654)
`아스키 코드`
```c
#include <stdio.h>
int main(){
	char a;
	while((a=getchar())!=EOF){
		if(a!=10)
			printf("%d\n",a);
	}
}
```