## Dynamic Programming VS Memoization

> **Dynamic Programming VS Memoization**

http://stackoverflow.com/questions/6184869/what-is-difference-between-memoization-and-dynamic-programming

> **Memoization (my example)**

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