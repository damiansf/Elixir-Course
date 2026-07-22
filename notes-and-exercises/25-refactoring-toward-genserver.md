# Refactoring Toward GenServer

## Exercise: Refactor the FourOhFourCounter

In the previous exercise you built a `FourOhFourCounter` that keeps track of the number of times a particular path has resulted in a 404. If you want some extra practice leading up to a `GenServer`, refactor your `FourOhFourCounter` so that it has a generic listen loop like we did in the video.

Try doing it from memory before looking at the answer for guidance. Work through any errors you get... and learn from them! Once you get it working, color outside the lines—introduce a new message, try a different style, or even break something—and use the feedback to learn even more. **Understanding how this generic server works will put you in a better position to understand GenServers in the next section of the course.**

For bonus points, you can also implement the `call` and `cast` helper functions. As a simple example of a `cast` message, introduce a message that resets the state.

Start by changing the existing `listen_loop` function in the `FourOhFourCounter` so that all the generic and application-specific code lives in that one module.

Answer:

```elixir
defmodule Servy.FourOhFourCounter do

  @name :four_oh_four_counter

  # Client Interface

  def start do
    IO.puts "Starting the 404 counter..."
    pid = spawn(__MODULE__, :listen_loop, [%{}])
    Process.register(pid, @name)
    pid
  end

  def bump_count(path) do
    call @name, {:bump_count, path}
  end

  def get_counts do
    call @name, :get_counts
  end

  def get_count(path) do
    call @name, {:get_count, path}
  end

  def reset do
    cast @name, :reset
  end

  # Helper Functions

  def call(pid, message) do
    send pid, {:call, self(), message}

    receive do {:response, response} -> response end
  end

  def cast(pid, message) do
    send pid, {:cast, message}
  end

  # Server

  def listen_loop(state) do
    receive do
      {:call, sender, message} when is_pid(sender) ->
        {response, new_state} = handle_call(message, state)
        send sender, {:response, response}
        listen_loop(new_state)
      {:cast, message} ->
        new_state = handle_cast(message, state)
        listen_loop(new_state)
      unexpected ->
        IO.puts "Unexpected messaged: #{inspect unexpected}"
        listen_loop(state)
    end
  end

  def handle_call({:bump_count, path}, state) do
    new_state = Map.update(state, path, 1, &(&1 + 1))
    {:ok, new_state}
  end

  def handle_call(:get_counts, state) do
    {state, state}
  end

  def handle_call({:get_count, path}, state) do
    count = Map.get(state, path, 0)
    {count, state}
  end

  def handle_cast(:reset, _state) do
    %{}
  end
end
```

Then move the `listen_loop` and the other generic code to a `GenericServer` module.

Answer:

```elixir
defmodule Servy.GenericServer do
  def start(callback_module, initial_state, name) do
    pid = spawn(__MODULE__, :listen_loop, [initial_state, callback_module])
    Process.register(pid, name)
    pid
  end

  def call(pid, message) do
    send pid, {:call, self(), message}

    receive do {:response, response} -> response end
  end

  def cast(pid, message) do
    send pid, {:cast, message}
  end

  def listen_loop(state, callback_module) do
    receive do
      {:call, sender, message} when is_pid(sender) ->
        {response, new_state} = callback_module.handle_call(message, state)
        send sender, {:response, response}
        listen_loop(new_state, callback_module)
      {:cast, message} ->
        new_state = callback_module.handle_cast(message, state)
        listen_loop(new_state, callback_module)
      unexpected ->
        IO.puts "Unexpected messaged: #{inspect unexpected}"
        listen_loop(state, callback_module)
    end
  end
end

defmodule Servy.FourOhFourCounter do

  @name :four_oh_four_counter

  alias Servy.GenericServer

  # Client Interface

  def start do
    IO.puts "Starting the 404 counter..."
    GenericServer.start(__MODULE__, %{}, @name)
  end

  def bump_count(path) do
    GenericServer.call @name, {:bump_count, path}
  end

  def get_counts do
    GenericServer.call @name, :get_counts
  end

  def get_count(path) do
    GenericServer.call @name, {:get_count, path}
  end

  def reset do
    GenericServer.cast @name, :reset
  end

  # Server Callbacks

  def handle_call({:bump_count, path}, state) do
    new_state = Map.update(state, path, 1, &(&1 + 1))
    {:ok, new_state}
  end

  def handle_call(:get_counts, state) do
    {state, state}
  end

  def handle_call({:get_count, path}, state) do
    count = Map.get(state, path, 0)
    {count, state}
  end

  def handle_cast(:reset, _state) do
    %{}
  end
end
```

## Code So Far

The code for this video is in the `refactor-server` directory found within the `video-code` directory of the code bundle.

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
