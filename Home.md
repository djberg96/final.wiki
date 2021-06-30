# Overview

This gem was largely created as a proof of concept in reaction to the belief, by some programmers, that Ruby's core classes should not be subclassed because of various OO principal violations and whatnot.

Other programming languages, such as Java, have the concept of a `final` class which prevents the class from being subclassed. You can declare a class to be final in Java like so:

```java
public final class MyFinalClass {...}
```

This gem implements similar behavior in that it will both prevent a class from being subclassed, and prevent existing methods from being redefined.

# Usage

In order to use this gem simply include the `Final` module into whatever class you want to make final, and it will prevent subclasses:

```ruby
require 'final'

class Alpha
  include Final

  def foo
    puts "Hello"
  end
end

# Error! You cannot subclass Alpha.
class Beta < Alpha; end

# Error! You cannot redefine an existing method.
class Alpha
  def foo
    puts "Hi"
  end
end

# Not an error. You can add new methods to an existing class.
class Alpha
  def bar
    puts "World"
  end
end
```

# Caveats

This gem only applies to classes and methods. It does not support final'ized variables, which you can already more or less achieve via the `freeze` method.

# Final Thoughts

For me this library was primarily a proof of concept. I have never actually used this gem in practice, nor do I particularly believe in the concept of `final` classes. If you think classes shouldn't be subclassed and/or reopened, you should probably switch to a programming language that more closely aligns with your philosophy.

But, if you find it useful then great!
