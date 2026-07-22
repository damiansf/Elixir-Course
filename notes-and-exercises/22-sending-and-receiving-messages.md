# Sending and Receiving Messages

## Spawning the Request Handler

You might be wondering how in the previous module we were able to spawn the request-handling process without sending messages. As a refresher, here's what that code looks like:

```elixir
spawn(fn() -> serve(client_socket) end)
```

That works because the request-handling process has access to the `client_socket`. It reads the request from the socket and then writes the response back over that `client_socket`. There's no need to send a result to the parent process (the process that's runnning the web server) because the request-handling process sends the result directly back to the HTTP client via the socket.

## Processes, In a Nut

Here are some important characteristics of processes we've learned so far, in a nutshell:

- they are lightweight and fast to spawn

- they run concurrently, and even in parallel if you have multiple CPU cores

- they are isolated from other processes

- they don't share anything with other processes

- they have their own private mailbox

- they communicate with other processes only by sending and receiving messages

## The Scheduler Is Fair, and Smart

In an earlier video we described how the Erlang VM scheduler allocates a slice of CPU time to a process. And when that time is up, the scheduler pre-empts (suspends) the running process and allocates time to another process. In this way, the scheduler tries its best to be fair to all processes.

But suppose during its allocated time a process calls `receive` and has to wait for a message to arrive. The scheduler is smart: it knows that it would be a waste of precious CPU cycles to continue allocating time to that blocked process. So the scheduler pre-empts (suspends) the blocked process before its scheduled time is up. That way other processes that want to do actual work aren't held up by a process that's just waiting around.

The same is true for a process that calls `:timer.sleep` or runs an I/O operation such as `File.read`. No sense giving that process any more CPU time. The scheduler dutifully pre-empts the process and then resumes it when the process wakes back up or finishes the I/O operation.

Fair, and smart. Just how you like your schedulers.

## Tip: Flushing the Shell's Mailbox

Suppose you've spawned some processes that send a message back to the `iex` shell process, like so:

```elixir
iex> parent = self()

iex> spawn(fn -> send(parent, "Yes") end)
iex> spawn(fn -> send(parent, "No") end)
iex> spawn(fn -> send(parent, "Maybe") end)
```

Now the mailbox of the `iex` process contains three messages:

```elixir
iex> Process.info(parent, :messages)
{:messages, ["Yes", "No", "Maybe"]}
```

You know you could call `receive` three times to consume those messages. But often times in `iex` you simply want to flush all the messages out of the `iex` process' mailbox. That's exactly what the `flush` helper does:

```elixir
iex> flush
"Yes"
"No"
"Maybe"
:ok
```

It consumes all the messages in the `iex` process' mailbox and prints them out. As promised, the mailbox is now empty:

```elixir
iex> Process.info(self(), :messages)
{:messages, []}
```

Now if you call `flush` again, it just returns `:ok`:

```elixir
iex> flush()
:ok
```

Why mention this? Well, the `flush` helper often comes in really handy when you're playing around in the `iex` shell. Sometimes you don't want to go to the trouble of receiving all the messages. And sometimes you just want to clear all the messages out of the mailbox to get a clean slate. With just a single `flush()` you can list the mailbox's messages and consume them all. Whoosh!

## Exercise: Send and Receive a Message

For extra practice sending and receiving messages, create a new file named `power_napper.ex` outside of your project. Start the file by pasting the following anonymous function:

```elixir
power_nap = fn ->
  time = :rand.uniform(10_000)
  :timer.sleep(time)
  time
end
```

This function generates a random number between 0 and 10000, sleeps for that amount of time (0 to 10 seconds), and returns how long it slept. Consider it Elixir's version of a power nap where every millisecond is like a minute of our time.

Now spawn the `power_nap` function in its own process and send a message back to the parent of the form `{:slept, time}` where the `time` is the amount of time the process slept. Then receive that message and print "Slept 3542 ms", for example.

Answer:

```elixir
parent = self()

spawn(fn -> send(parent, {:slept, power_nap.()}) end)

receive do
  {:slept, time} -> IO.puts "Slept #{time} ms"
end
```

## Exercise: Send a Request to an API

In the video we _simulated_ sending a request to an API so we could focus on Elixir processes, and also because we didn't want to create a dependency on an external resource. (Added to which, we hope you aren't too disappointed to hear that a trail cam API doesn't actually exist.)

Now that you know how to spawn a simulated API request and send back the response as a message, you might be wondering how you'd actually, you know, send a request to an external API and parse the response. Turns out all you need is an Elixir library and some pattern matching. You could certainly do this on your own, but to save you time we'll walk you through the steps below.

First we need an HTTP client for Elixir, and [HTTPoison](https://github.com/edgurgel/httpoison) is a popular choice. Add it as a dependency in `mix.exs`:

```elixir
defp deps do
  [...
   {:httpoison, "~> 2.0"}
  ]
end
```

Yes, this is sounding frightfully poisonous, but go ahead and download it:

```bash
mix deps.get
```

As an example JSON API you can experiment with, hit [https://jsonplaceholder.typicode.com/users/1](https://jsonplaceholder.typicode.com/users/1) with your browser and you should see the following JSON:

```json
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz",
  "address": {
    "street": "Kulas Light",
    "suite": "Apt. 556",
    "city": "Gwenborough",
    "zipcode": "92998-3874",
    "geo": {
      "lat": "-37.3159",
      "lng": "81.1496"
    }
  },
  "phone": "1-770-736-8031 x56442",
  "website": "hildegard.org",
  "company": {
    "name": "Romaguera-Crona",
    "catchPhrase": "Multi-layered client-server neural-net",
    "bs": "harness real-time e-markets"
  }
}
```

Again, this is just an example; your API will certainly return different JSON. But for demonstration purposes, suppose we want to send a request to this API and extract the value of the `city` field out of the response. The `city` field is nested in the `address` object which is representative of the type of nested structures commonly returned by JSON APIs.

OK, now fire up an `iex` session so we can get a feel for how HTTPoison works.

To send an HTTP GET request, just call `HTTPoison.get` with a URL:

```elixir
iex> HTTPoison.get "https://jsonplaceholder.typicode.com/users/1"
{:ok,
 %HTTPoison.Response{
  status_code: 200,
  body: "...",
  headers: [...],
  request_url: "https://jsonplaceholder.typicode.com/users/1"
 }
}
```

Success! Notice the return value is a tuple whose first element is the atom `:ok` and whose second element is an `HTTPoison.Response` struct.

Let's use a pattern on the left-hand side to bind that struct to a `response` variable:

```elixir
iex> {:ok, response} = HTTPoison.get "https://jsonplaceholder.typicode.com/users/1"
```

Now we can get the status and body by accessing the struct's members:

```elixir
iex> response.status_code
200

iex> response.body
"{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz",
  "address": {
    "street": "Kulas Light",
    "suite": "Apt. 556",
    "city": "Gwenborough",
    "zipcode": "92998-3874",
    "geo": {
      "lat": "-37.3159",
      "lng": "81.1496"
    }
  },
  "phone": "1-770-736-8031 x56442",
  "website": "hildegard.org",
  "company": {
    "name": "Romaguera-Crona",
    "catchPhrase": "Multi-layered client-server neural-net",
    "bs": "harness real-time e-markets"
  }
}"
```

We see that the body is a JSON string and we'd like to parse that string into an Elixir map so we can easily pluck out specific values. You may recall from an earlier exercise that we can call the `Poison.Parser.parse!` function to do exactly that:

```elixir
iex> body_map = Poison.Parser.parse!(response.body, %{})
%{
  "address" => %{
    "city" => "Gwenborough",
    "geo" => %{"lat" => "-37.3159", "lng" => "81.1496"},
    "street" => "Kulas Light",
    "suite" => "Apt. 556",
    "zipcode" => "92998-3874"
  },
  "company" => %{
    "bs" => "harness real-time e-markets",
    "catchPhrase" => "Multi-layered client-server neural-net",
    "name" => "Romaguera-Crona"
  },
  "email" => "Sincere@april.biz",
  "id" => 1,
  "name" => "Leanne Graham",
  "phone" => "1-770-736-8031 x56442",
  "username" => "Bret",
  "website" => "hildegard.org"
}
```

Cool, now we have a map of key/value pairs. Our aim is to extract the value of the `city` field which we can do by chaining a couple `Map.get` calls together:

```elixir
iex> city = body_map |> Map.get("address") |> Map.get("city")
"Gwenborough"
```

That works, but stepping through a nested structure one level at a time like this is tedious. A more direct approach is to use the [get\_in](https://hexdocs.pm/elixir/master/Kernel.html#get_in/2) function which is defined in the `Kernel` module. That function was designed to make it easy to get a value from a nested structure:

```elixir
iex> city = get_in(body_map, ["address", "city"])
"Gwenborough"
```

Nice! We pass it two arguments: the map and a list of keys (think of it like a path). The `get_in` function uses the path to drill down into the map and returns the respective value.

OK, so now you know the happy path for sending a request and parsing the response. How would you encapsulate this in a module that handled both success and failure cases?

To do that you'll need to match three patterns. First, if everything goes as planned, sending a request will return a response with a 200 status code:

```elixir
iex> HTTPoison.get "https://jsonplaceholder.typicode.com/users/1"
{:ok,
 %HTTPoison.Response{
  body: "...",
  headers: [...],
  request_url: "https://jsonplaceholder.typicode.com/users/1",
  status_code: 200
 }
}
```

So a successful request returns a result that matches the following pattern:

```elixir
{:ok, %HTTPoison.Response{status_code: 200, body: body}}
```

OK, but what if the status code isn't a 200? Errors happen. For example, the API could return a response with a 500 `status_code` and a `body` field with a JSON string that represents the error. So a request can return a result that has `:ok` as the first element of the tuple, but then has a status code that's not a 200. That's the second pattern you'll need to match:

```elixir
{:ok, %HTTPoison.Response{status_code: status, body: body}}
```

Finally, you need to handle the case where sending the request results in an error such as not being able to connect to the server. For example, look what happens if we drop the `.com` part of the domain:

```elixir
iex> HTTPoison.get "https://jsonplaceholder.typicode/users/1"
{:error, %HTTPoison.Error{id: nil, reason: :nxdomain}}
```

Ah, that returns an altogether different tuple. The first element is now `:error` rather than `:ok` and the second element is an `HTTPoison.Error` struct rather than an `HTTPoison.Response` struct. Conveniently, the reason for the error is indicated in the `reason` field.

That's the third pattern you'll need to match:

```elixir
{:error, %HTTPoison.Error{reason: reason}}
```

OK, now it's your turn. Create a module named `UserApi` that encapsulates all the sending and parsing details so you can get the city for a given user id or handle any errors like so:

```elixir
case UserApi.query("1") do
  {:ok, city} ->
    city
  {:error, error} ->
    "Whoops! #{error}"
end
```

Given that user id, it should send a request to [https://jsonplaceholder.typicode.com/users/1](https://jsonplaceholder.typicode.com/users/1).

To do that, you'll need three function clauses that match the three patterns we identified above. If the request is successful, return `{:ok, city}`. If the request has a non-200 status code, return `{:error, error}` where `error` is bound to the value of the `message` field of the JSON string in the response body. And for all real errors, return `{:error, error}` where `error` is bound to the reason.

Answer:

```elixir
defmodule UserApi do
  def query(id) do
    api_url(id)
    |> HTTPoison.get
    |> handle_response
  end

  defp api_url(id) do
    "https://jsonplaceholder.typicode.com/users/#{URI.encode(id)}"
  end

  defp handle_response({:ok, %{status_code: 200, body: body}}) do
    city =
      Poison.Parser.parse!(body, %{})
      |> get_in(["address", "city"])

    {:ok, city}
  end

  defp handle_response({:ok, %{status_code: _status, body: body}}) do
    message =
      Poison.Parser.parse!(body, %{})
      |> get_in(["message"])

    {:error, message}
  end

  defp handle_response({:error, %{reason: reason}}) do
    {:error, reason}
  end
end
```

When you're finished, if you stand back and squint at the module, you'll likely see how it can be tweaked to query virtually any API. The only thing specific to images is the API endpoint and the paths that are passed to the `get_in` function. So feel free to use this as a starting point to query your API!

## Exercise: Use HTTPoison In Your HttpServerTest

Since you now have [HTTPoison](https://github.com/edgurgel/httpoison) installed in your project, you can optionally use `HTTPoison` instead of your `HttpClient` to send requests to the `HttpServer` module in the `HttpServerTest` you wrote in an earlier exercise.

The advantage of using HTTPoison is don't have to worry about creating HTTP request and response strings. Instead, you can send an HTTP request simply by calling `HTTPoison.get` with a URL and then assert the contents of the `status_code` and `body` fields of the resulting `HTTPoison.Response` struct.

Answer:

```elixir
defmodule HttpServerTest do
  use ExUnit.Case

  alias Servy.HttpServer

  test "accepts a request on a socket and sends back a response" do
    spawn(HttpServer, :start, [4000])

    {:ok, response} = HTTPoison.get "http://localhost:4000/wildthings"

    assert response.status_code == 200
    assert response.body == "Bears, Lions, Tigers"
  end
end
```

## Exercise: Change HttpServerTest to Send Concurrent Requests

Change the test you wrote in the previous exercise to send 5 requests concurrently. To do that, you'll need to spawn functions that issue the request and send the response back to the parent process. The parent process needs to await _all_ messages from the spawned processes and assert the contents of their response.

Answer:

```elixir
test "accepts a request on a socket and sends back a response" do
  spawn(HttpServer, :start, [4000])

  parent = self()

  max_concurrent_requests = 5

  # Spawn the client processes
  for _ <- 1..max_concurrent_requests do
    spawn(fn ->
      # Send the request
      {:ok, response} = HTTPoison.get "http://localhost:4000/wildthings"

      # Send the response back to the parent
      send(parent, {:ok, response})
    end)
  end

  # Await all {:handled, response} messages from spawned processes.
  for _ <- 1..max_concurrent_requests do
    receive do
      {:ok, response} ->
        assert response.status_code == 200
        assert response.body == "Bears, Lions, Tigers"
    end
  end
end
```

## Exercise: Check Out _This_ Bear Cam

Take a well-deserved break while enjoying this humorous [2-minute BBC Planet Earth II video](https://www.youtube.com/watch?v=l6yuv_-I4Z0) of bears scratching on trees (and imagine they're on a wildlife refuge). 🐻 🌲

## Code So Far

The code for this video is in the `messages` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Sending and receiving messages](https://hexdocs.pm/elixir/processes.html#sending-and-receiving-messages) documentation

- [send/2](https://hexdocs.pm/elixir/Kernel.html#send/2) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
