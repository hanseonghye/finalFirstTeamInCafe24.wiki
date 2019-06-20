## What is A/B Testing?

`A/B testing` 이란, 웹페이지나 앱의 두 가지 버전 중 더 나은 것을 판별하는 방법

보통 기존의 버전(A)와 새로운 버전(B)를 가지고 방문하는 사용자에게 랜덤하게 다른 버전으로 보여줘, 의도한결과가 높게 나오는 쪽이 어느 쪽인지를 검증해나가는 방법 -> 데이터를 기반으로 결정을 내림



**가설을 직관이 아닌 데이터로 증명할 수 있기 때문에 사용**

![1](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/1.PNG)

## Why You Should A/B Test

A/B 테스트는 개인, 팀, 회사는 결과에 대한 데이터를 수집하는 동안 신중하게 사용자 경험을 변경할 수 있다.





## Example

![2](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/2.PNG)

[참고사례]

<https://blog.optimizely.com/2010/11/29/how-obama-raised-60-million-by-running-a-simple-experiment/>

## A/B Testing Process

1. 데이터 수집 : 사이트 트래픽이 많은 지역부터 시작하여 데이터를 더 빨리 수집할 수 있다. 전환율이 낮거나 이탈률이 높은 페이지를 설정하면 좋다
   
   

2. 명확한 목표 설정 :  원본과 비교하여 효과가 있는지 측정하는 항목이 된다. 목표를 세울 때 중요한 점은 ' 우선순위' 관점에서 생각해야한다. 팀에서 가장 중요하게 생각하는 것을 합의하여서, 다른 목표를 희생할 수도 있다는 점에 모두가 동의해야 한다.

   ( 예를 들어, 가격비교 사이트라면 '소비자들이 가장 싼 가격에 좋은 물건을 사게 하는 것'이 목표가 된다)

   

3. 가설 설정 : 목표 설정 후, A/B test 아이디어 및 가설이 현재 버전보다 더 나을 것이라 생각되는, 가설을 설정한다. ( 아이디어 목록을 정하고, 예상되는 영향 및 구현 측면에서 어려운 것들을 우선 순위로 정한다)
   
   

4. 대안 만들기 : 웹 사이트의 요소를 원하는대로 변경한다.
   ( 버튼의 색상 변경, 페이지 요소의 순서 변경, 탐색 요소 숨기기 등이 될 수 있다)
   
   

5. 실험 실행 : 사이트가 무작위로 배정되고, 각 경험에 대한 상호작용을 측정한다
   
   

6.  결과 분석 : 실험 데이터를 제공, 통계적으로 확인이 가능하다





## EX. Google Analytics





![3](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/3.PNG)

![4](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/4.PNG)



![5](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/5.PNG)

![6](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/6.PNG)



![7](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/7.PNG)





![8](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/8.PNG)



이것의 단점은 원본과 테스트 페이지를 만들어 서버에 올려놓아야 한다는 점이다



이 외에도 구글 옵티마이즈가 있다.



## EX. Google Optimize



![9](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/9.PNG)

![10](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/10.PNG)



즉각 변경이 가능하다!



![11](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/11.PNG)

## ![12](https://github.com/hanseonghye/finalFirstTeamInCafe24/blob/master/img/ab_test/12.PNG)





## Benefits

1. 실제 상황에서 고객의 실제 행동을 측정할 수 있다.
2. 아주 작은 성능의 차이를 측정할 수 있다 (ex. 사이드바의 변화)
3. 비용이 저렴하다. 





## Limitation

A/B testing 은 완전히 새로운 기능을 추가하거나, 훨씬 높은 단계의 의사결정에 관해서는 효과적이지 않다.

예를들어, '현재 시작 페이지에 어떤 문제가 있는가?' 같은 질문에는 대답하기 어렵다.

**따라서, A/B testing 을 실행할때 아주 구체적이고 명확한 기능, 디자인을 대상으로 하는 것이 좋다**





## A/B Testing 을 할 때 알아야할 실험 윤리

1. 참가자에게 어떤 위험이 따르는가?
   일상샐활에서 겪는 위험을 최소 위험이라 한다. 이를 기준으로 더 큰 위험이 따르는 경우 참가자의 동의를 얻어야한다

2. 참가자들이 어떤 개인 정보가 수집되는지 알고있나?

   민감한 정보를 수집하는 경우가 있을 경우, 참가자의 동의를 받아야 한다

3. 개인 정보가 식별 가능한가?

   우리나라의 개인정보보호 가이드라인을 참고해야 한다

4. 데이터가 어떤 과정을 거쳐서 처리되는가?

   처리 과정에서 어떤 사람들이 접근 권한을 가지고 있으며, 원래 목적으로만 사용되도로고 보호하는 조치는 어떤 것이 있는지 미리 답변이 가능해야한다.







