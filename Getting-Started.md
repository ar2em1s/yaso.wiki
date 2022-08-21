This page covers basic concepts how to use this gem. If you need more complex examples check [Advanced usage](https://github.com/Ar2emis/yaso/wiki/Advanced-usage) page or [integration tests](https://github.com/Ar2emis/yaso/tree/master/spec/integration/classic) for more please.

To start using the gem install it. Add this line to your application's Gemfile:

```ruby
gem 'yaso'
```

And then execute:

    $ bundle install

Or install it yourself as:

    $ gem install yaso

Create a service class and inherit it from `Yaso::Service` (I will use controller `show` action as an example):

```ruby
module Users
  class Show < Yaso::Service
  end
end
```

Implement your business logic, e. g. "Find user":

```ruby
module Users
  class Show < Yaso::Service
    step :model

    def model(ctx, params:, **)
      ctx[:model] = User.find_by(id: params[:id])
    end
  end
end
```

Step declares what method to run and method contains your code that should be executed. When your step returns anything truthy (not nil or  false) step is treated as succeeded otherwise as failed. It's a base concept of flow manipulation. If step fails flow will execute the next failure step or stop execution and return failed context if there is no failure steps. If step succeeds the next step is executed or execution is stoped and succeeded context is returned if there is no more steps.


You can access things from the context in 2 ways:

Via context

```ruby
def model(ctx, **)
  id = ctx[:params][:id]
  ctx[:model] = User.find_by(id: id)
end
```

As a named parameter. Be aware while using this type because parameter should exist inside the context or you will get an error. Provide a default value or use the way above if you're not sure that value is inside the context.

```ruby
def model(ctx, params:, **)
  ctx[:model] = User.find_by(id: params[:id])
end
```

Now when you can execute your service:
```ruby
Users::Show.call(params: { id: 1 })
# => returns Yaso::Context instance with all the data that were added to `ctx` during invokation
```

And now you can check execution went successfully or not:
```ruby
# Succeeds if user was found
result = Users::Show.call(params: { id: 1 })
# => #<Yaso::Context:0x000000010d6441d8 @data={:model=>#<User:0x000000010d644250>}, @success=true>

result.success? # => true
result.failure? # => false

# Fails if user wasn't found
result = Users::Show.call(params: { id: 1 }) # =>
#<Yaso::Context:0x000000010d6441d8 @data={:model=>nil}, @success=false>

result.success? # => false
result.failure? # => true
```

And access data that were added to the context:

```ruby
result = Users::Show.call(params: { id: 1 })
# => #<Yaso::Context:0x000000010d6441d8 @data={:model=>#<User:0x000000010d644250>}, @success=true>

result[:model] # => #<User:0x000000010d644250>
```

Now lets add a failure step to handle the use-case when user wasn't found:

```ruby
module Users
  class Show < Yaso::Service
    step :model
    failure :not_found

    def model(ctx, params:, **)
      ctx[:model] = User.find_by(id: params[:id])
    end

    def not_found(ctx, params:, **)
      ctx[:error] = "User with id=#{params[:id]} does not exist"
    end
  end
end
```

And when you execute the service:

```ruby
# Succeeds if user was found
result = Users::Show.call(params: { id: 1 })
# => #<Yaso::Context:0x000000010d6441d8 @data={:model=>#<User:0x000000010d644250>}, @success=true>


# Fails if user wasn't found
result = Users::Show.call(params: { id: 1 })
# => #<Yaso::Context:0x000000010d6441d8 @data={:model=>nil, :error=>"User with id=1 does not exist"}, @success=false>
```

And that's it.