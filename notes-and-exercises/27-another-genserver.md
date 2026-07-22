# Another GenServer

## Handling Unexpected Messages

In the video we defined the following `handle_info` function clause:

```elixir
def handle_info(:refresh, _state) do
  IO.puts "Refreshing the cache..."
  new_state = run_tasks_to_get_sensor_data()
  schedule_refresh()
  {:noreply, new_state}
end
```

You'll recall from the previous section that `use GenServer` injects a default `handle_info` implementation that logs unexpected messages. But it's important to note that once you define a `handle_info` function for a specific message such as `:refresh`, the default implementation is over-written.

So if you also want to handle unexpected messages, then you'll need to add a function clause that matches all unexpected messages:

```elixir
def handle_info(unexpected, state) do
  IO.puts "Can't touch this! #{inspect unexpected}"
  {:noreply, state}
end
```

Make sure to put it _below_ all the other `handle_info` functions!

## Exercise: Dynamically Change the Refresh Interval

In the video we used a module attribute to set the refresh interval as a constant. But suppose you want to be able to change that interval while the server is running. For example, given a `set_refresh_interval/1` client interface function, the refresh interval could be changed to 5 minutes like so:

```elixir
Servy.SensorServer.set_refresh_interval(:timer.minutes(5))
```

And then at some point later the interval could be throttled back to something like 2 hours:

```elixir
Servy.SensorServer.set_refresh_interval(:timer.hours(2))
```

Sounds like a useful feature, right? Make it so by changing the `SensorServer` to include a `set_refresh_interval/1` function that dynamically changes the refresh interval. To do that, you'll need to keep the refresh interval in the state of the process. Currently the state consists of a map of sensor data. So you might find it handy to define a `State` struct with two fields—one for the sensor data and one for the refresh interval—with each having default values. For example:

```elixir
defmodule State do
  defstruct sensor_data: %{},
            refresh_interval: :timer.minutes(60)
end
```

Answer:

```elixir
defmodule Servy.SensorServer do

  @name :sensor_server

  use GenServer

  defmodule State do
    defstruct sensor_data: %{},
              refresh_interval: :timer.minutes(60)
  end

  # Client Interface

  def start do
    IO.puts "Starting the sensor server..."
    GenServer.start(__MODULE__, %State{}, name: @name)
  end

  def get_sensor_data do
    GenServer.call @name, :get_sensor_data
  end

  def set_refresh_interval(time_in_ms) do
    GenServer.cast @name, {:set_refresh_interval, time_in_ms}
  end

  # Server Callbacks

  def init(state) do
    sensor_data = run_tasks_to_get_sensor_data()
    initial_state = %{state | sensor_data: sensor_data}
    schedule_refresh(state.refresh_interval)
    {:ok, initial_state}
  end

  def handle_cast({:set_refresh_interval, time_in_ms}, state) do
    new_state = %{ state | refresh_interval: time_in_ms }
    {:noreply, new_state}
  end

  def handle_info(:refresh, state) do
    IO.puts "Refreshing the cache..."
    sensor_data = run_tasks_to_get_sensor_data()
    new_state = %{ state | sensor_data: sensor_data}
    schedule_refresh(state.refresh_interval)
    {:noreply, new_state}
  end

  defp schedule_refresh(time_in_ms) do
    Process.send_after(self(), :refresh, time_in_ms)
  end

  def handle_call(:get_sensor_data, _from, state) do
    {:reply, state.sensor_data, state}
  end

  defp run_tasks_to_get_sensor_data do
    IO.puts "Running tasks to get sensor data..."

    task = Task.async(fn -> Servy.Tracker.get_location("bigfoot") end)

    snapshots =
      ["cam-1", "cam-2", "cam-3"]
      |> Enum.map(&Task.async(fn -> Servy.VideoCam.get_snapshot(&1) end))
      |> Enum.map(&Task.await/1)

    where_is_bigfoot = Task.await(task)

    %{snapshots: snapshots, location: where_is_bigfoot}
  end
end
```

## Exercise: Background Jobs On Your Project?

Do you have scheduled background jobs on your project that perhaps you could encapsulate within a GenServer? For example, maybe you need to poll a filesystem directory for new files, parse the file data when it arrives, and report on the success or failure. Or perhaps you need to send a "heartbeat" at periodic intervals or even ping other services periodically. Give it some thought.

## Code So Far

The code for this video is in the `another-genserver` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Process.send\_after/4](https://hexdocs.pm/elixir/Process.html#send_after/4) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
