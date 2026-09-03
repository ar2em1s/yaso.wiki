Yaso is based on the flow execution. Each flow resolves how to link steps to each other, where to start and where to end. At this moment yaso has 2 flows:
* [Classic](https://github.com/Ar2emis/yaso/wiki/Flows#classic)
* [Rollback](https://github.com/Ar2emis/yaso/wiki/Flows#rollback)

By default Classic flow is set but if you want to set another flow pass the flow name to `Yaso::Service.flow` and this will change flow globally:

```ruby
Yaso::Service.flow :rollback
```

Or apply a different flow to the specific service:

```ruby
class Service < Yaso::Service
  flow :rollback
end
```

## Classic

Classic flow works in the way Trailblazer or Decouplio works. Steps are executed from up to bottom. That's kinda "classic".

```ruby
class Service < Yaso::Service
  step :one      # will be invoked first
  failure :two   # will be invoked second if step "one" fails
  step :three    # will be invoked second if step "one" succeeds
  failure :four  # will be invoked third if steps "one" or "three" fail
end
```

## Rollback

Rollback flow works almost the same Classic flow does but failures are executed from bottom to top and work as kindd of rollbacks for steps.

```ruby
class Service < Yaso::Service
  failure :two   # will be invoked second if step "one" fails and fourth if step "three" fails
  step :one      # will be invoked first
  failure :four  # will be invoked third if step "three" fails
  step :three    # will be invoked second if step "one" succeeds
end
```