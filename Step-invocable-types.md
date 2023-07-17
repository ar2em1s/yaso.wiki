Step invokable types consists on 4 possible ways to write a step. It won't affect logic flow and could be used to DRY, extract additional logic from the class or for other rational and irrational reasons. Types:

* [Method](https://github.com/Ar2emis/yaso/wiki/Step-invokable-types#method)
* [Inline](https://github.com/Ar2emis/yaso/wiki/Step-invokable-types#inline)
* [Callable](https://github.com/Ar2emis/yaso/wiki/Step-invokable-types#callable)
* [Yaso](https://github.com/Ar2emis/yaso/wiki/Step-invokable-types#yaso)

⚠️⚠️⚠️ Important Note ⚠️⚠️⚠️

All those types are supported by simple step logic types: `Step`, `Failure`, `Pass`. But `Switch` supports only the first 3 (and has one own) and `Wrap` supports only `Method` and `Callable` types.

## Method

The default invokable type when you are writing a step. In this way `step` will register your method as a step and execute it when needed. Whenever your method code returns anything except `nil` or `false` it's considered as a successful step otherwise step fails. Consider it as a method invocation in your pure code:

⚠️⚠️⚠️ Important Note ⚠️⚠️⚠️

Method must be public. How to use private methods is up to you. Gem is working only with public one.

```ruby
step :foo

def foo(ctx, **)
  # your code goes here
end
```

## Inline

Actually it's more syntax sugar than something exceptional. If you are a lazy one and don't want to write a method gem will do it for you.

```ruby
step(:foo) { |ctx| ctx[:foo] = :bar }

# or

step(:foo) do |ctx|
  # your code goes here
end
```

## Callable

This invocable type exists to wrap your auxiliary logic that is not related to actual business logic and could be reused to make code prototyping faster and DRYer. That's an analog of Trailblazer macros and Decouplio dobys/aides. It works the exact the same way and step will fails if `nil` or `false` is returned. Additional options for this invocable type can be passed to the callable object as named parameters, a a few names are reserved for logical and technical options. You can find information about logical and technical options on the [Step logical types page](https://github.com/Ar2emis/yaso/wiki/Step-logical-types).

```ruby
class Assign
  def self.call(ctx, key:, value:, **options)
    ctx[key] = value
  end
end

# Service code
step Assign, key: :foo, value: :bar
```

## Yaso

You can use your services as a step of another service. Context of current service will be shared with the nested one. If nested service fails step is considered as failed otherwise it succeeds.

```ruby
class NestedService < Yaso::Service
  step(:foo?) { |_, foo: nil, **| !foo.nil? }
end

class Service < Yaso::Service
  step(:set_foo) { |ctx| ctx[:foo] = :bar }
  step NestedService
end
```

