# Asynchronous Tasks

## Another Way With MFA

In the video we passed an anonymous function to `Task.async`, like so:

```elixir
task = Task.async(fn -> Servy.Tracker.get_location("bigfoot") end)
```

It should come as no surprise that instead of an anonymous function you can pass a module name, function name, and the function's arguments (MFA):

```elixir
task = Task.async(Servy.Tracker, :get_location, ["bigfoot"])
```

## Tip: Using an After Clause

It's worth considering what happens if an asynchronous task takes a really long time, or if the spawned process crashes before it sends the message back to the parent process. For example, suppose we use the `Fetcher` module we wrote to fire off a task that sends an API request and then we wait for the result:

```elixir
iex> pid = Fetcher.async(fn -> Servy.Tracker.get_location("bigfoot") end)

iex> Fetcher.get_result(pid)
```

But imagine Bigfoot is _really_ difficult to locate, so the API request ends up taking, say, 10 seconds before it locates our hairy friend. In the meantime, the call to `Fetcher.get_result` hangs because remember how it's implemented:

```elixir
def get_result(pid) do
  receive do {^pid, :result, value} -> value
end
```

The `receive` will wait indefinitely for a matching message to arrive. If the API is just slow, then eventually a message will arrive. But if for some reason the spawned process crashes before sending a message, then a message will _never_ arrive.

Rather than waiting indefinitely, we can add a timeout clause to `receive`, like so:

```elixir
def get_result(pid) do
  receive do
    {^pid, :result, value} -> value
  after 2000 ->
    raise "Timed out!"
  end
end
```

Now if a matching message doesn't arrive within 2 seconds (2000 milliseconds) of `get_result` being called then the `after` block is run. In this case we raise an exception, but you can do whatever is appropriate for your app in the `after` block.

You can try this out by running a function that takes longer than the timeout value:

```elixir
iex> pid = Servy.Fetcher.async(fn -> :timer.sleep(4000) end)

iex> Servy.Fetcher.get_result(pid)
** (RuntimeError) Timed out!
```

## Task Timeout

By default, `Task.await` has a built-in timeout of 5 seconds. If the task doesn't complete within that time, an exception is raised. Try this to see it in action:

```elixir
iex> task = Task.async(fn -> :timer.sleep(7000); "Done!" end)

iex> Task.await(task)
** (exit) exited in: Task.await(%Task{owner: #PID<0.163.0>, pid: #PID<0.200.0>, ref: #Reference<0.1371140241.2411724801.162602>}, 5000)
    ** (EXIT) time out
```

You can override the default timeout by passing a specific timeout value (in milliseconds) as the second argument to `Task.await`:

```elixir
iex> task = Task.async(fn -> :timer.sleep(7000); "Done!" end)

iex> Task.await(task, 7000)
"Done!"
```

And if you want to wait indefinitely for a result, use `:infinity` as the timeout value:

```elixir
iex> task = Task.async(fn -> :timer.sleep(20000); "Done!" end)

iex> Task.await(task, :infinity)
"Done!"
```

## Running a Task with a Cut-Off Time

Because `Task.await` waits for a message to arrive, you can only call `Task.await` once for any given task. In certain situations you may want to be able to check if a long-running task has finished. There's where `Task.yield` comes in really handy:

```elixir
iex> task = Task.async(fn -> :timer.sleep(8000); "Done!" end)

iex> Task.yield(task, 5000)
nil

iex> Task.yield(task, 5000)
{:ok, "Done!"}
```

The first time we call `Task.yield` it starts waiting for 5 seconds and, because a message doesn't arrive by that cut-off time, `nil` is returned. Then we call `Task.yield` again which starts waiting for 5 seconds and, because a message arrives during that time, the tuple `{:ok, "Done"}` is returned.

In this way, you can check if a long-running task has finished or not and act accordingly. For example:

```elixir
case Task.yield(task, 5000)
  {:ok, result} ->
    result
  nil ->
    Logger.warn "Timed out!"
    Task.shutdown(task)
end
```

In this example, if a message doesn't arrive within the 5 second cut-off then we shut down the task by calling `Task.shutdown`. If a message arrives while shutting down the task, then `Task.shutdown` returns `{:ok, result}`. Otherwise it returns `nil`.

## Tip: Converting Milliseconds to Human-Friendly Units

We've seen a number of functions that take a time expressed in milliseconds. But our brains aren't really attuned to thinking of time this way. If you're like us, you'll appreciate that the Erlang `timer` module has handy conversion functions:

```elixir
iex> :timer.seconds(5)
5000

iex> :timer.minutes(5)
300000

iex> :timer.hours(5)
18000000
```

Using these functions tends to make your application code more expressive. For example:

```elixir
iex> Task.await(task, :timer.seconds(7))
```

## Exercise: Change HttpServerTest to Use Tasks

In an [earlier exercise](/courses/elixir/steps/46) you changed `HttpServerTest` to send 5 requests concurrently using `send` and `receive`. Now that you know about `Task`, change the test to use it.

Answer:

```elixir
defmodule HttpServerTest do
  use ExUnit.Case

  alias Servy.HttpServer

  test "accepts a request on a socket and sends back a response" do
    spawn(HttpServer, :start, [4000])

    url = "http://localhost:4000/wildthings"

    1..5
    |> Enum.map(fn(_) -> Task.async(fn -> HTTPoison.get(url) end) end)
    |> Enum.map(&Task.await/1)
    |> Enum.map(&assert_successful_response/1)
  end

  defp assert_successful_response({:ok, response}) do
    assert response.status_code == 200
    assert response.body == "Bears, Lions, Tigers"
  end
end
```

## Exercise: Change HttpServerTest to Check Multiple URLs

Once you've completed the previous exercise, can you see a way to change the `HttpServerTest` to send a request for a different URL in each spawned process and assert that they all respond with a 200 status code? You know, to quickly run a sanity check of multiple pages on your site.

Answer:

```elixir
defmodule HttpServerTest do
  use ExUnit.Case

  alias Servy.HttpServer

  test "accepts a request on a socket and sends back a response" do
    spawn(HttpServer, :start, [4000])

    urls = [
      "http://localhost:4000/wildthings",
      "http://localhost:4000/bears",
      "http://localhost:4000/bears/1",
      "http://localhost:4000/wildlife",
      "http://localhost:4000/api/bears"
    ]

    urls
    |> Enum.map(&Task.async(fn -> HTTPoison.get(&1) end))
    |> Enum.map(&Task.await/1)
    |> Enum.map(&assert_successful_response/1)
  end

  defp assert_successful_response({:ok, response}) do
    assert response.status_code == 200
  end
end
```

## Exercise: Render the Results

In the video we didn't worry about how the snapshot images and GPS locations would get rendered on a page since you already know how to render template files. Want some practice doing that? As they say: Practice makes permanent!

You'll recall that we simply put the results in a tuple and inspected it, which became the response body:

```elixir
%{ conv | status: 200,
          resp_body: inspect {snapshots, where_is_bigfoot} }
```

Now, rather than simply inspecting a map, you instead want to render the values of `snapshots` and `where_is_bigfoot` using a template file.

Give it a try on your own first before following the steps below.

In an [earlier exercise](/courses/elixir/steps/33) you moved the `render/3` function into the `View` module. First you'll need to import that function into the `Handler` module.

Answer:

```elixir
import Servy.View, only: [render: 3]
```

Then use it to render a template named `sensors.eex`, for example, and supply the values of `snapshots` and `where_is_bigfoot` as a keyword list.

Answer:

```elixir
render(conv, "sensors.eex", snapshots: snapshots, location: where_is_bigfoot)
```

Finally, in the `templates` directory create a `sensors.eex` template file that renders the snapshots and GPS location.

Answer:

```erb
<h1>Sensors</h1>

<h2>Snapshots</h2>
<ul>
  <%= for snapshot <- snapshots do %>
    <li><img src="<%= snapshot %>" alt="snapshot"></li>
  <% end %>
</ul>

<h2>Where Is Bigfoot?</h2>
<%= inspect location %>
```

## Code So Far

The code for this video is in the `tasks` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Task.async/1](https://hexdocs.pm/elixir/Task.html#async/1) documentation

- [Task.await/2](https://hexdocs.pm/elixir/Task.html#await/2) documentation

- [Task module](https://hexdocs.pm/elixir/Task.html) documentation

- [Pin operator](https://hexdocs.pm/elixir/pattern-matching.html#the-pin-operator) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
