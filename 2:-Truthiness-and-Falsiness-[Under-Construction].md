> What's true for you doesn't have to be true forever, and sometimes the truth isn't always for the better.

Philosophy tells us that some sentences are neither true nor false, such as this one. Fortunately, Python doesn't care what philosophers think.

## Booleans

Booleans start simple enough: they can either be `True` or `False`. In the same way that `1 + 1` equals `2`, `1 + 1 == 2` equals `True`. Python seems to respect mathematics more than philosophy, and there's a whole branch of algebra dedicated to combining `True` and `False` with the operators `and`, `or` and `not`. (An interesting coincidence: the mathematician who invented Boolean algebra, George Boole, was named after Booleans.)

`and`, `not` and `or` are pretty intuitive, though `or` is inclusive, meaning `True or True` is `True`.

It is almost never necessary to write `x == True` or `x == False`. `x` and `not x` are cleaner, which may or may not be a good thing. You should also be careful when returning Booleans in `if` statements:

```python
if x is True:
    return True
else:
    return False
```
You can simply write `return x`.  You probably don't need to be warned that `not not` is pointless.

### Weirder

Perhaps you've noticed that Booleans look a lot like bits in binary. `False` seems like `0` and `True` like `1`. In fact, before Booleans were added, Python used `0` and `1` instead. This isn't just history trivia: Python still treats Booleans as numbers for backwards compatibility. Yes, that means `True + 1` is `2`. You can use a `bool` object any time you need an `int` `0` or `1`. This means you can write `not x` as `1>x`, which is shorter and might cut out some whitespace around the expression.

## Truthiness

What happens when Python expects a Boolean, but you give it a small archipelago? Probably not an error.

Python treats everything, not just Booleans, as either 'truthy' or 'falsy' (sometimes 'falsey'). If you put something truthy in an `if` condition, it will run the block, but if it's falsy, the `else` block will run instead.

Obviously `True` is truthy, but every other object is also truthy by default. The exceptions are `None`, zero, empty collections and, unsurprisingly, `False`. The zeroes are `0`, `0.0` and `0j`. Empty collections include empty strings, empty lists, empty dictionaries, empty `frozenset`s, empty tuples... you get the idea.


```python
numbers = [1, 2, 3, 4, 5]
# loop until list is empty
while numbers: # truthy if numbers has elements, falsy otherwise
    print(numbers.pop())

n = 10
# loop until n is 0
while n:
    n -= 1

# the str version is no different
```

This makes conversion between Booleans and integers entirely implicit. You can use a XOR designed for integers on Booleans if you want: `a ^ b`.

`boolean<1` might seem like a short way to negate a Boolean, but if can be even shorter if you are prepared to do some setup first. The `~` operator converts `0` to `-1` and `-1` to `0`, among other things. `-1` is not zero, so it's truthy. That means if you negate your Boolean beforehand (`f = -f`, turning `True` to `-1` and `False` to `0`) then you can simply use `~f` instead of `not f`.

## Algebra

Knowing Boolean algebra won't do you any harm but only one part is essential: De Morgan's Law. `(not a) or (not b)` is always equal to `not (a or b)`. Likewise, `(not a) and (not b)` is `not (a and b)`. In other words, if you have a `not` outside an `and` or `or`, you can bring it inside by negating both operands `a` and `b`, then swapping `and` with `or`. Equivalently, you can negate both operands if you also negate the whole expression and swap the `and`/`or`. (Make sure you know where your brackets are, so you don't accidentally negate `a` rather than the whole expression.)

## Pragmatism
If you need to select an expression based on a Boolean, indexing `(a,b)[boolean]` is often shorter than an explicit ternary conditional `b if boolean else a`. The problem with the former is that it will always evaluate both `a` and `b`. For example, `(print("a"),print("b"))[boolean]` will always print both `a` and `b`, so should be converted to `print(("a","b")[boolean])`  or `print("ab"[boolean])` to print only one of the two. (Many other situations can be shortened using short-circuiting.)

If you need to convert a Boolean to lowercase text `"true"`/`"false"`, you can interleave the two strings and use a slice, saving on quote marks. `"ftarlusee"[boolean::2]` takes every second character, starting at either `0` or `1` depending, so will suffice. The trick works for any pair of strings that are the same length, or if there's one extra character for the `False` option.