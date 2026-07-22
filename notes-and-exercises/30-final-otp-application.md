# Final OTP Application

## Changing the Port at Runtime

In the video we ran the application with its default environment like so:

```bash
mix run --no-halt
```

But what if you wanted to override the default port value so that the web server runs on port 5000, for example. Here's how to do that:

```bash
elixir --erl "-servy port 5000" -S mix run --no-halt
```

The `--erl` option is the way you pass flags (switches) to the Erlang VM. Using `-servy port 5000` tells the VM to set the `port` environment parameter to the value `5000` for the `servy` application. Using this same form, you can set environment parameters for any application running in the VM.

It's also worth mentioning that you can also programmatically override any application environment parameter using the `Application.put_env/3` function. For example:

```elixir
Application.put_env(:servy, :port, 5000)
```

## Application Callback Module

In the video we used the top-level `Servy` module (in `lib/servy.ex`) as the callback module for the `Application` behavior:

```elixir
defmodule Servy do
  use Application

  def start(_type, _args) do
    IO.puts "Starting the application..."
    Servy.Supervisor.start_link()
  end
end
```

As we mentioned, the callback module can be any module that uses the `Application` behavior. In fact, as you look around other Elixir projects you may see a file named `application.ex` that defines an `Application` callback module. For example, we could have created a `lib/servy/application.ex` file with the following:

```elixir
defmodule Servy.Application do
  use Application

  def start(_type, _args) do
    IO.puts "Starting the application..."
    Servy.Supervisor.start_link()
  end
end
```

Then in `mix.exs` you would need to change the `mod` option to reference `Servy.Application` rather than `Servy`:

```elixir
def application do
  [
    # ...
    mod: {Servy.Application, []}
  ]
end
```

## Tip: Creating a Project with a Supervisor

When you create a new project using `mix new` you can pass it the `--sup` option and Mix will generate an `Application` callback module that starts a supervisor.

For example, if you created a new `slurpie` project like so

```bash
mix new slurpie --sup
```

It would then generate the following application callback module in the `lib/slurpie/application.ex` file:

```elixir
defmodule Slurpie.Application do

  use Application

  def start(_type, _args) do
    children = [
      # Starts a worker by calling: Slurpie.Worker.start_link(arg)
      # {Slurpie.Worker, arg},
    ]

    opts = [strategy: :one_for_one, name: Slurpie.Supervisor]
    Supervisor.start_link(children, opts)
  end
end
```

Notice it creates a module-less supervisor as described earlier.

The `--sup` option also generates a `mix.exs` file that uses the generated callback module:

```elixir
def application do
  [
    # ...
    mod: {Slurpie.Application, []}
  ]
end
```

It makes sense now that you understand how supervisors and applications work! So the next time you create an Elixir project, you might consider using this shortcut as a starting point.

## Code So Far

The code for this video is in the `application` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Application](https://hexdocs.pm/elixir/Application.html) documentation

- [The application callback](https://hexdocs.pm/elixir/supervisor-and-application.html#the-application-callback) documentation

- [Observer](https://hexdocs.pm/elixir/debugging.html#observer) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
