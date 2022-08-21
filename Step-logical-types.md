Logic flow is based on different step logic types regardless of invocable type. All logic types share the same set of reserved logic options. And some of the logic types have their own set of technical options (e. g. `Switch`).

* [Basic features](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#basic-features)
  * [fast](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#fast)
  * [on_success](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#on_success)
  * [on_failure](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#on_failure)
  * [name](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#name)
* [Step](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#step)
* [Failure](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#failure)
* [Pass](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#pass)
* [Wrap](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#wrap)
* [Switch](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#switch)

## Basic features
Each of logic types has those options:
* `fast`
* `on_success`
* `on_failure`
* `name`

### `fast`
This option defines when flow execution should be finished immediately and return execution results. By default this options is unset but you can set it for any step to one of those values: `true`, `:success`, `:failure`

#### `fast: true`
If option is set to `true` regardless of step result flow execution will be finished. Result of the step will be used to determine service is succeeded or failed

Example:

```ruby
class Service < Yaso::Service
  step :one
  step :two, fast: true
  # Flow execution will be finished on step "two" and never reaches steps "three" and "four"
  step :three
  failure :four
end
```

#### `fast: :success`
If option is set to `:success` flow execution will be finished only if step succeeds so service will succeed too.

Example:

```ruby
class Service < Yaso::Service
  step :one
  step :two, fast: :success
  # Flow execution will be finished on step "two" if "two" succeeds
  # otherwise execution will be directed to failure "four"
  # so step "three" is unreachable in this case
  step :three
  failure :four
end
```

#### `fast: :failure`
If option is set to `:failure` flow execution will be finished only if step fails so service will fail too.

Example:

```ruby
class Service < Yaso::Service
  step :one
  step :two, fast: :failure
  # Flow execution will be finished on step "two" if "two" fails
  # otherwise execution will be directed to step "three"
  # but note that if step "one" fails execution will be directed to failure "four"
  step :three
  failure :four
end
```

### `on_success`
This option defines to which step flow execution should be directed if step succeeds. By default this options is unset and next step will be set by the flow automatically but you can set it for any step to any step name that your service have. Note that you can't direct execution to `Wrap` logic type inner step outside of `Wrap` instance and vice versa, more information in the [Wrap section](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#wrap). If you want to direct flow execution to the step with callable or yaso invocable type then you could use [logical name option](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#name)

Example:

```ruby
class Service < Yaso::Service
  step :one
  pass :two, on_success: :four
  # If step "two" succeeds flow execution will jump to step "four" skipping step "three"
  # but if step "two" fails flow execution will go by the default way (steps "three" -> "four")
  step :three
  step :four
end
```

### `on_failure`
This option defines to which step flow execution should be directed if step fails. By default this options is unset and next failure step will be set by the flow automatically but you can set it for any step to any step name that your service have. Note that you can't direct execution to `Wrap` logic type inner step outside of `Wrap` instance and vice versa, more information in the [Wrap section](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#wrap). If you want to direct flow execution to the step with callable or yaso invocable type then you could use [logical name option](https://github.com/Ar2emis/yaso/wiki/Step-logical-types#name)

Example:

```ruby
class Service < Yaso::Service
  step :one
  step :two, on_failure: :four
  # If step "two" fails flow execution will jump to step "four" skipping step "three"
  # but if step "two" succeeds flow execution will go by the default way (steps "three" -> "four")
  step :three
  step :four
end
```

### `name`
This option defines step name that could be referenced in other steps `on_success` and `on_failure` options. Note that this option could be applied only to callable and yaso invocable step types because for inline and method invocable types name is already defined in the step definition and custom name will be simply ignored.

```ruby
class Service < Yaso::Service
  step :one
  step :two, on_failure: :four
  # If step "two" fails flow execution will be directed to the step with name "four"
  step :three
  step CallableStep, name: :four
  # so it will be directed to this step
end
```

## Step
`Step` is a basic step logical type that invokes business logic and resolves step result by it. If invocable succeeds flow execution will be directed to next step and flow execution will be resolved as successful otherwise to the next failure and flow execution will be resolved as failed. Note that custom `on_success` and `on_failure` steps could point to any step logic type so if step fails and directs flow execution to the logic type `Step` context status will be reset to success.

Example:

```ruby
class Service < Yaso::Service
  step :one
  step :two, on_failure: :four
  # If step "two" fails flow execution will be directed to the step with name "four"
  # bypassing step "three" and flow execution will be successful
  step :three
  step :four
end
```

## Failure
`Failure` is a logical type that invokes business logic and sets flow execution status to failure. Regardless of invokable result flow execution will be directed to the next failure step. Note that custom `on_success` and `on_failure` steps could point to any step logic type so if step directs flow execution to the logic type `Failure` context status will be reset to failure regardless of previous status.

Example:

```ruby
class Service < Yaso::Service
  step :one
  failure :two
  # If step "one" fails flow execution will be directed to the failure with name "two"
  # and will skip steps "three" and "four"
  step :three
  step :four
end
```

When `on_success` points to failure

```ruby
class Service < Yaso::Service
  pass :one, on_success: :two
  failure :two
  # If step "one" succeeds flow execution will be directed to the failure with name "two",
  # fail and skip steps "three" and "four" otherwise will skip failure "two" and go by default flow
  step :three
  step :four
end
```

## Pass
`Pass` is a logical type that invokes business logic and sets flow execution status to success. Regardless of invokable result flow execution will be directed to the next step. Note that custom `on_success` and `on_failure` steps could point to any step logic type so if step directs flow execution to the logic type `Pass` context status will be reset to success regardless of previous status.

```ruby
class Service < Yaso::Service
  pass :one
  step :two
  # If step "one" fails flow execution will be directed to the step "two"
  # regardless of invocable result
  failure :three
  step :four
end
```

## Wrap
`Wrap` is a logical type that invokes nested business logic by wrapping it into anonymous yaso service. 

## Switch
TODO
