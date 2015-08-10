## Dynamic Programming 용어
에서 Programming이란 의미는 "테이블을 채우다"라는 의미라고 함.

## Dynamic Programming VS Memoization

> DP와 Memoization의 관계 설명 예시

* DP = Memoization
* Memoization is subset of DP or DP is subset of Memoization.
* DP = Bottom-up, Memoization = Top-down

> What's difference between them? (from stackoverflow)

http://stackoverflow.com/questions/6184869/what-is-difference-between-memoization-and-dynamic-programming

> Fibonacci sequence.

    def fibo(n):
        if n == 1 or n == 2:
            return n

        return fibo(n - 1) + fibo(n - 2)

> Fibonacci with memoization

    memo = [0] * 1001
    def fibo_with_memo(n):
        if n == 1 or n == 2:
            return 1

        if memo[n] != 0:
            return memo[n]

        memo[n] = fibo_with_memo(n - 1) + fibo_with_memo(n - 2)
        return memo[n]

> Fibonacci with DP

    table = [0] * 1001
    table[0] = 0
    table[1] = 1
    def fibo_with_dp(n):
        if n == 1:
            return table[n]

        for i in range(2, n + 1):
            table[i] = table[i - 1] + table[i - 2]
        return table[n]

> My use-case of memoization without DP.

    class_store = {}
    def get_or_create(cl_number):
        class_name = 'trybot%s' % cl_number
        if class_name in class_store:
            return class_store[class_name]

        class defined_class(object):
            def __init__(self, name):
                self.name = name

            @property
            def class_name(self):
                return class_name

        class_store[class_name] = defined_class
        return class_store[class_name]

## 최적성의 원리(Principle of optimality)

> 님.. 이게 멍게소리인지..?

http://terms.naver.com/entry.nhn?docId=759993&cid=50324&categoryId=50324

> DP를 적용하기 위해서는?

* Overlapping subproblems
    - http://www.geeksforgeeks.org/dynamic-programming-set-1/
* Optimal substructure.
    - http://www.geeksforgeeks.org/dynamic-programming-set-2-optimal-substructure-property/
* More..
    - http://20bits.com/article/introduction-to-dynamic-programming#subproblems

> Greedy VS DP

http://cky5122.blog.me/80195173113

> 그렇다면 이러한 것들을 실제로 '잘'하려면? DP문제를 잘하려면?

* 주구장창 문제를 풀어보는 수 밖에 없다. (퍼즐 문제 풀기 느낌?)
* 직관적 사고 능력을 요함. (+ 수학적 베이스가 튼튼하면 좋음, 점화식 잘세우기ㅎㅎ)