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