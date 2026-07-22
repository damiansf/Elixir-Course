# Linking Processes

## Normal vs. Abnormal Process Termination

When a process terminates, whether normally (it finishes doing all its work) or abnormally (due to a crash), it notifies the linked process by sending it an _exit signal_.

In the case of a process terminating normally, the exit signal reason is always the atom `:normal`. And because the process exited normally, the linked process does not terminate.

In the case of a process terminating _abnormally_, the exit signal reason will be anything other than the atom `:normal`. For example, in the video we used the reason `:kaboom`. You could just as well use `:crash` or `:whoopsie`. By default, if the exit signal indicates that the process terminated abnormally, the linked process terminates with the same reason _unless_ the linked process is trapping exits. If it's trapping exits, then the linked process does not terminate. Instead, the exit signal is converted to a message that's sent to the mailbox of the linked process.

## Monitoring a Process

In the video we used a link to allow the `KickStarter` process to detect when the `HttpServer` process crashed. Because links are always bi-directional, if the `KickStarter` process itself crashes then it causes the `HttpServer` process to crash as well. That's a good thing: it means an `HttpServer` process isn't left dangling (orphaned) if the `KickStarter` process crashes.

But sometimes a process needs to monitor another process to detect if it crashes (or terminates normally), but you don't want their fates to be tied together. That's where using a _monitor_ can be handy. Whereas a link is bidirectional, a monitor is _unidirectional_.

For example, let's say we have a process chugging away:

```elixir
iex> pid = spawn(Servy.HttpServer, :start, [4000])
```

And we want the `iex` process to passively monitor that process without linking itself to it. To do that, use `Process.monitor/1` rather than `Process.link/1`, like so:

```elixir
iex> Process.monitor(pid)
#Reference<0.2181247014.667942918.240804>
```

It returns a unique reference which can be used to stop monitoring the process if necessary using `Process.demonitor/1`.

So now let's crash the `HttpServer` process being monitored:

```elixir
iex> Process.exit(pid, :kaboom)
```

Notice it didn't bring down the `iex` process because unlike a link, a monitor isn't bidirectional. The naming makes sense: When you _monitor_ a process you just want to be notified if it terminates. Whereas when you _link_ to a process, you both agree to notify the other if one of you terminates.

And as promised, the `iex` process received a notification message in its mailbox:

```elixir
iex> flush()
{:DOWN, #Reference<0.2181247014.667942918.240804>, :process, #PID<0.323.0>,
 :kaboom}
```

The message includes the atom `:DOWN`, the monitor reference we saw earlier, the PID of the process that terminated, and a reason that indicates why the process terminated.

You may not need to monitor a process very often (if ever), but it's useful to know that you have both links and monitors at your disposal.

## Linking Tasks

Earlier in the course we used `Task.async` to spawn a process that runs a function and then used `Task.await` to await the result. For example:

```elixir
iex> pid = Task.async(fn -> Servy.Tracker.get_location("bigfoot") end)

iex> Task.await(pid)
%{lat: "29.0469 N", lng: "98.8667 W"}
```

It's worth noting that the spawned process is automatically linked to the calling process. Thus, if the spawned process crashes, then the process that called `Task.async` will crash too.

To demonstrate that, we'll raise an exception in the spawned process:

```elixir
iex> pid = Task.async(fn -> raise "Kaboom!" end)
```

This in turn causes the `iex` process to crash:

```elixir
** (EXIT from #PID<0.368.0>) evaluator process exited with reason: an exception was raised:
    ** (RuntimeError) Kaboom!
```

And the reverse is also true: If the `iex` process crashes then it takes down the process spawned by `Task.async`.

That's generally what you want to have happen. The calling process needs to be able to detect if the spawned process crashes. And if the calling process itself crashes, then there's no point in the task sending its result back to that process.

## Exercise: Get the Server Process

In the video, when the `KickStarter` started an `HttpServer` process we registered that process under the name `:http_server`:

```elixir
defp start_server do
  IO.puts "Starting the HTTP server..."
  server_pid = spawn_link(Servy.HttpServer, :start, [4000])
  Process.register(server_pid, :http_server)
  server_pid
end
```

By registering it, we could then find the `HttpServer` process and manually crash it:

```elixir
iex> server_pid = Process.whereis(:http_server)

iex> Process.exit(server_pid, :kaboom)
```

Another way to get access to the current `HttpServer` process would be to provide a client interface function named `get_server`, for example, that returned the PID of the `HttpServer` process which is already stored in the state of the `KickStarter` process.

Here's an example of how that would work:

```elixir
iex> {:ok, kick_pid} = Servy.KickStarter.start()

iex> server_pid = Servy.KickStarter.get_server()
#PID<0.166.0>
```

For more practice with GenServer API design, change the `KickStarter` to support that client interface function.

Answer:

```elixir
defmodule Servy.KickStarter do

  use GenServer

  # Client Interface

  def start do
    IO.puts "Starting the kickstarter..."
    GenServer.start(__MODULE__, :ok, name: __MODULE__)
  end

  def get_server do
    GenServer.call __MODULE__, :get_server
  end

  # Server Callbacks

  def init(:ok) do
    Process.flag(:trap_exit, true)
    server_pid = start_server()
    {:ok, server_pid}
  end

  def handle_call(:get_server, _from, state) do
    {:reply, state, state}
  end

  def handle_info({:EXIT, _pid, reason}, _state) do
    IO.puts "HttpServer exited (#{inspect reason})"
    server_pid = start_server()
    {:noreply, server_pid}
  end

  defp start_server do
    IO.puts "Starting the HTTP server..."
    spawn_link(Servy.HttpServer, :start, [4000])
  end
end
```

## Code So Far

The code for this video is in the `linking-processes` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Links](https://hexdocs.pm/elixir/processes.html#links) documentation

- [Process.link/1](https://hexdocs.pm/elixir/Process.html#link/1) documentation

- [spawn\_link/1](https://hexdocs.pm/elixir/Kernel.html#spawn_link/1) documentation

- [Process.exit/2](https://hexdocs.pm/elixir/Process.html#exit/2) documentation

- [Process.flag/2](https://hexdocs.pm/elixir/Process.html#flag/2) documentation

- [Process.whereis/1](https://hexdocs.pm/elixir/Process.html#whereis/1) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
