# OTP GenServer

## Task, Agent, or GenServer?

The good news is that your decision doesn't have to be permanent! You can start with one abstraction and then migrate to another with relative ease.

Here are a few heuristics to help you get started on the right foot:

- Use a `Task` if you want to perform a **one-off computation or query** asynchronously.

- Use an `Agent` if you just need a **simple process to hold state**.

- Use a `GenServer` if you need a long-running server process that **stores state _and_ performs work concurrently**.

- Use a dedicated `GenServer` process if you need to **serialize access to a shared resource or service** used by multiple concurrent processes.

- Use a `GenServer` process if you need to **schedule background work to be performed on a periodic interval**.

Don't spend too much time fretting over the decision. You can start with an `Agent`, for example, and then migrate it to a `GenServer` if the process needs to do more than simply store state.

## GenServer Callback Functions

Erlang's `gen_server` behavior expects the callback module to implement six callback functions. Elixir's `GenServer` module conveniently provides default implementations of all six callback functions. When you add `use GenServer` to a module, the default callbacks are injected into the module. You then add application-specific behavior by overriding any of the default implementations.

Here's a quick break-down of the callback functions:

- `handle_call(message, from, state)`

  Invoked to handle **synchronous** requests sent by the client using `GenServer.call(pid, message)`. The `message` argument is the message sent by `call`. The `from` argument is typically ignored: it's a tuple in the form `{pid, tag}` where `pid` is the caller's PID and `tag` uniquely identifies the call. And the `state` argument is the server's current state.

  Typically you'll return `{:reply, reply, new_state}` which sends the response `reply` to the client and recursively loops with the `new_state`. If you need to stop the server, you can return `{:stop, reason, new_state}` which will cause the process to exit with `reason`.

  The default implementation returns `{:stop, {:bad_call, msg}, state}` and stops the server. Therefore, you must implement one `handle_call` function clause for every `message` your server can handle.

- `handle_cast(message, state)`

  Invoked to handle **asynchronous** requests sent by the client using `GenServer.cast(pid, message)`. The `message` argument is the message sent by `cast`. The `state` argument is the server's current state.

  Typically you'll return `{:noreply, new_state}` which recursively loops with the `new_state`. If you need to stop the server, you can return `{:stop, reason, new_state}` which will cause the process to exit with `reason`.

  The default implementation returns `{:stop, {:bad_cast, msg}, state}` and stops the server. Therefore, you must implement one `handle_cast` function clause for every `message` your server can handle.

- `handle_info(message, state)`

  Invoked to handle **all other** requests sent by the client that are not call or cast requests. The `message` argument is the message sent by the client. The `state` argument is the server's current state.

  The default implementation logs the message and returns `{:noreply, state}`.

- `init(args)`

  Invoked when the server is started. For example, when you start a server like so

  ```elixir
  GenServer.start(__MODULE__, [], name: @name)
  ```

  then `init` is automatically called and passed the second argument of `start` which is `[]` in this case.

  Here's the default implementation:

  ```elixir
  def init(args) do
    {:ok, args}
  end
  ```

  Typically you'll return `{:ok, state}` to indicate that initialization was successful, which will cause `start` to return `{:ok, pid}`. Otherwise, if initialization failed for some reason, you can return `{:stop, reason}` which will cause `start` to return `{:error, reason}` and the process will exit with `reason`.

  It's important to note that `start` will block until `init` returns. The server process can't be used until it has been successfully initialized.

- `terminate(reason, state)`

  Invoked when the server is about to terminate. A server can terminate for a variety of reasons. For example, a `handle_call` or `handle_cast` function might return `{:stop, reason, new_state}`. The `reason` argument is the reason the process is exiting (which is the same reason included in the stop tuple) and the `state` argument is the current state.

  The intent of this callback is to allow you to do any necessary cleanup. For example, you could close a resource that was being used by the process. You could even store the `state` to disk or send it in a message to another process so that state isn't lost forever.

  However, there are situations when `terminate` won't get called, so it's not a reliable way to clean up after a process. A more reliable approach is to use a Supervisor which we'll explore a bit later in the course.

  Here's the default implementation:

  ```elixir
  def terminate(_reason, _state) do
    :ok
  end
  ```

- `code_change(old_version, state, extra)`

  The Erlang VM supports hot code-swapping. When a new version of a module is loaded while the server is running, you may need to migrate the structure of the old process state to a new structure. This callback is invoked to allow for state migration.

  Typically you won't need to implement this callback. The default implementation simply returns the current state:

  ```elixir
  def code_change(_old_version, state, _extra) do
    {:ok, state}
  end
  ```

  To change the state you'd override the default implementation to return

  `{:ok, new_state}`

  .

For more detailed information on any of the callbacks, check out the [callback documentation](https://hexdocs.pm/elixir/GenServer.html#callbacks).

## Call Timeouts

Invoking `GenServer.call` is a synchronous call: it sends a message to the server and waits for a response. However, it won't wait forever! By default, if it doesn't receive a response within 5 seconds then a timeout error is raised.

You can override the default by passing a timeout value (in milliseconds) as the third argument to `call`. For example, the following call reduces the timeout to 2 seconds for better responsiveness:

```elixir
GenServer.call @name, :recent_pledges, 2000
```

## Debugging and Tracing

Back when we first started writing the `PledgeServer`, you might recall that we added the following line to print the current state to the screen:

```elixir
IO.puts "New state is #{inspect new_state}"
```

And then later on we removed that line...

Sometimes it's handy to be able to peek inside a GenServer for debugging purposes. Turns out Erlang has a `sys` module that's like a Swiss Army Knife for debugging processes.

For example, suppose we want to get the current state of a running `PledgeServer` process. First, crank up the process:

```elixir
iex> {:ok, pid} = Servy.PledgeServer.start()
```

Then, to get the current state of that process, use the `:sys.get_state` function like so:

```elixir
iex> :sys.get_state(pid)
%Servy.PledgeServer.State{cache_size: 3, pledges: [{"wilma", 15}, {"fred", 25}]}
```

Cool - it returns our `State` struct representing the current state!

Go ahead and change the state by creating a pledge:

```elixir
iex> Servy.PledgeServer.create_pledge("larry", 10)
```

Now when you call `:sys.get_state` you can see that the list of pledges has been updated with Larry's pledge:

```elixir
iex> :sys.get_state(pid)
%Servy.PledgeServer.State{cache_size: 3,
 pledges: [{"larry", 10}, {"wilma", 15}, {"fred", 25}]}
```

Here's another useful debugging strategy: Suppose you want to see what happens behind the scenes when a client sends a synchronous call request to the server process. The `:sys.trace` function is your backstage pass!

First, turn on tracing for the server process:

```elixir
iex> :sys.trace(pid, true)
:ok
```

Then send a message to the server. For example, we'll create another pledge:

```elixir
iex> Servy.PledgeServer.create_pledge("moe", 20)

*DBG* pledge_server got call {create_pledge,<<"moe">>,20} from <0.152.0>
*DBG* pledge_server sent <<"pledge-275">> to <0.152.0>, new state #{'__struct__'=>'Elixir.Servy.PledgeServer.State',cache_size=>3,pledges=>[{<<109,111,101>>,20},{<<108,97,114,114,121>>,10},{<<119,105,108,109,97>>,15}]}
```

Check out all that wonderful tracing information! We see the server received the message from the client PID and sent a response message back to the same client. When you enable tracing, all the _system events_ that are sent by the Erlang VM in the background are printed to standard output.

You probably already figured out how to turn off tracing, but just in case it wasn't obvious:

```elixir
iex> :sys.trace(pid, false)
:ok
```

You can also get the full status of a process using the `:sys.get_status` function:

```elixir
iex> :sys.get_status(pid)

{:status, #PID<0.169.0>, {:module, :gen_server},
 [["$initial_call": {Servy.PledgeServer, :init, 1},
   "$ancestors": [#PID<0.167.0>, #PID<0.63.0>]], :running, #PID<0.169.0>,
  [trace: true],
  [header: 'Status for generic server pledge_server',
   data: [{'Status', :running}, {'Parent', #PID<0.169.0>},
    {'Logged events', []}],
   data: [{'State',
     %Servy.PledgeServer.State{cache_size: 3,
      pledges: [{"wilma", 15}, {"fred", 25}]}}]]]}
```

The output includes an indication of whether the process is running or is suspended, the parent PID, and the current state.

We've hardly scratched the surface of what's possible with the `sys` module. You can imagine that after a few decades of Erlang being used in production, the `sys` module has evolved to include everything you'd need. For more details, check out the [documentation](http://erlang.org/doc/man/sys.html).

## Exercise: Send Requests Through the Web Server

After converting our hand-rolled `PledgeServer` to a `GenServer`, we didn't have to change the `PledgeController` because it uses the client interface and those functions haven't changed:

```elixir
defmodule Servy.PledgeController do
  def create(conv, %{"name" => name, "amount" => amount}) do
    Servy.PledgeServer.create_pledge(name, String.to_integer(amount))
    %{ conv | status: 201, resp_body: "#{name} pledged #{amount}!" }
  end

  def index(conv) do
    pledges = Servy.PledgeServer.recent_pledges()
    %{ conv | status: 200, resp_body: (inspect pledges) }
  end
end
```

So in the video we didn't bother to send any requests to the `PledgeController`, but feel free to give that a whirl on your own!

First, you'll need to start up the two processes:

```elixir
iex> Servy.PledgeServer.start()

iex> Servy.HttpServer.start(4000)
```

And then send requests just as you did before in the previous section. For example, here's how to send requests using the `curl` utility:

```bash
curl -XPOST http://localhost:4000/pledges -d 'name=larry&amount=100'
curl -XPOST http://localhost:4000/pledges -d 'name=moe&amount=200'
curl -XPOST http://localhost:4000/pledges -d 'name=curly&amount=300'
curl -XPOST http://localhost:4000/pledges -d 'name=daisy&amount=400'
curl -XPOST http://localhost:4000/pledges -d 'name=grace&amount=500'

curl http://localhost:4000/pledges
```

The response should be the following three pledges representing the cache:

```bash
[{"grace", 500}, {"daisy", 400}, {"curly", 300}]
```

## Exercise: How Does handle\_info Work?

In your hand-rolled `GenericServer` you're currently handling unexpected messages with this clause in `listen_loop`:

```elixir
unexpected ->
  IO.puts "Unexpected messaged: #{inspect unexpected}"
  listen_loop(state, callback_module)
```

But as we saw in the video, GenServer handles all unexpected messages by invoking the `handle_info` function in the callback module.

Just to get more comfortable with how `GenServer` works under the hood, change your `GenericServer` so that it handles unexpected messages the same way using a `handle_info` callback function.

Answer:

```elixir
def listen_loop(state, callback_module) do
  receive do
    {:call, sender, message} when is_pid(sender) ->
      {response, new_state} = callback_module.handle_call(message, state)
      send sender, {:response, response}
      listen_loop(new_state, callback_module)
    {:cast, message} ->
      new_state = callback_module.handle_cast(message, state)
      listen_loop(new_state, callback_module)
    other ->
      new_state = callback_module.handle_info(other, state)
      listen_loop(new_state, callback_module)
  end
end
```

Then in your `PledgeServerHandRolled` module, add a `handle_info` callback to handle unexpected messages.

Answer:

```elixir
def handle_info(other, state) do
  IO.puts "Unexpected message: #{inspect other}"
  state
end
```

## Exercise: Resizing the Cache

In the video, we handled the `{:set_cache_size, size}` message by updating the `cache_size` field of the `State` struct, like so:

```elixir
def handle_cast({:set_cache_size, size}, state) do
  new_state = %{state | cache_size: size}
  {:noreply, new_state}
end
```

A caveat to this approach is that if a client resizes the cache and then invokes the `recent_pledges` function, the results won't reflect the resized cache because the cache isn't actually resized until a pledge is created.

If you want to get fancy, change the code to resize the cache when the `{:set_cache_size, size}` message is handled.

Answer:

```elixir
def handle_cast({:set_cache_size, size}, state) do
  resized_cache = Enum.take(state.pledges, size)
  new_state = %{state | cache_size: size, pledges: resized_cache}
  {:noreply, new_state}
end
```

## Exercise: Convert FourOhFourCounter to GenServer

In previous exercises you incrementally hand-rolled a `FourOhFourCounter`. Now for the coups de grâce, convert it to use the `GenServer` behavior. When you're done, the `FourOhFourCounterTest` should still pass since the client interface will be the same.

Answer:

```elixir
defmodule Servy.FourOhFourCounter do

  @name :four_oh_four_counter

  use GenServer

  # Client Interface

  def start do
    IO.puts "Starting the 404 counter..."
    GenServer.start(__MODULE__, %{}, name: @name)
  end

  def bump_count(path) do
    GenServer.call @name, {:bump_count, path}
  end

  def get_counts do
    GenServer.call @name, :get_counts
  end

  def get_count(path) do
    GenServer.call @name, {:get_count, path}
  end

  def reset do
    GenServer.cast @name, :reset
  end

  # Server Callbacks

  def handle_call({:bump_count, path}, _from, state) do
    new_state = Map.update(state, path, 1, &(&1 + 1))
    {:reply, :ok, new_state}
  end

  def handle_call(:get_counts, _from, state) do
    {:reply, state, state}
  end

  def handle_call({:get_count, path}, _from, state) do
    count = Map.get(state, path, 0)
    {:reply, count, state}
  end

  def handle_cast(:reset, _state) do
    {:noreply, %{}}
  end
end
```

## Exercise: GenServers On Your Project?

As we near the end of the course, if you haven't already started thinking about how you'll use Elixir on your project, well now's the time! Think about your domain and the problems you need to solve. Where might a GenServer be beneficial within your system?

## Code So Far

The code for this video is in the `gen-server` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [GenServer](https://hexdocs.pm/elixir/GenServer.html) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
