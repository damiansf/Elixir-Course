# Rendering JSON

## Silencing poison Warnings

To silence any warnings you might see related to the [poison](https://hex.pm/packages/poison) library, update the version to 6.0. To do that, first change the version in the `mix.exs` file:

```elixir
defp deps do
  [{:poison, "~> 6.0"}]
end
```

And then install it:

```bash
mix deps.get
```

## Organizing Code

In the video we created the `api` directory as a sub-directory of the `lib` directory. You can organize code however you like in arbitrary directories under `lib`. For example, you could create a `lib/controllers` directory where all the controller files live.

## Tip: Dependency Version Format

As an example of how to specify multiple application dependencies in the `mix.exs` file, here's how to also add a dependency on the [faker](https://hex.pm/packages/faker) library:

```elixir
defp deps do
  [{:poison, "~> 6.0"}, {:faker, "~> 0.8.0"}]
end
```

Notice it's a list of tuples with each tuple having two elements: a package name (an atom) and the version.

So how do you remember what the version format means? If you're ever in doubt, type `h Version` in an `iex` session to see a list of examples and explanations.

## Exercise: Support Multiple Response Headers

In the video, to support different content types we first added a `resp_content_type` field to the `Conv` struct. It defaults to a value of `"text/html"`:

```elixir
defmodule Servy.Conv do
  defstruct method: "",
            path: "",
            params: %{},
            headers: %{},
            resp_content_type: "text/html",
            resp_body: "",
            status: nil
end
```

We then changed the `Handler.format_response` function to interpolate the content type:

```bash
Content-Type: #{conv.resp_content_type}\r
```

That allowed us to set the content type to `"application/json"` (overriding the default) when generating a JSON response:

```elixir
%{ conv | status: 200, resp_content_type: "application/json", resp_body: json }
```

We mentioned that as an exercise you could instead store the response headers in a map, similar to how request headers are stored in a map. For example, you could rename the `resp_content_type` field to `resp_headers` and initialize it with a default map like so:

```elixir
resp_headers: %{"Content-Type" => "text/html"},
```

Using a map gives you the flexibility to also store other HTTP response headers. For example, `Content-Length` is another response header and servers typically tack on other headers depending on the situation.

If you're keen to try this approach, give it a whirl!

First, change the `Handler.format_response` function to interpolate the `Content-Type` value stored in the `resp_headers` map.

Answer:

```bash
Content-Type: #{conv.resp_headers["Content-Type"]}\r
```

Then change the `index` function of the `Servy.Api.BearController` to set the `Content-Type` to `"application/json"` by updating the `resp_headers` map. Hint: You'll need to use `Map.put` to do that.

Answer:

```elixir
def index(conv) do
  json =
    Servy.Wildthings.list_bears()
    |> Poison.encode!

  new_headers = Map.put(conv.resp_headers, "Content-Type", "application/json")

  %{ conv | status: 200, resp_headers: new_headers, resp_body: json }
end
```

Then for style points, define a `put_resp_content_type/2` function that neatly encapsulates setting the content type. It will take two arguments: a `Conv` map and an arbitrary content type (a string). The function will return an updated `Conv` with the `resp_headers` map update to include a `Content-Type` set to the given content type. Your goal is to be able to call `put_resp_content_type/2` like so:

```elixir
def index(conv) do
  json =
    Servy.Wildthings.list_bears()
    |> Poison.encode!

  conv = put_resp_content_type(conv, "application/json")

  %{ conv | status: 200, resp_body: json }
end
```

Again, it simply encapsulates setting the content type. Notice you don't have to update `resp_headers` on the last line because `put_resp_content_type` does that for you.

Answer:

```elixir
def put_resp_content_type(conv, type) do
  headers = Map.put(conv.resp_headers, "Content-Type", type)
  %{ conv | resp_headers: headers }
end
```

Now that you have a map of response headers, you can take this a step further by storing the `Content-Length` in the `resp_headers` as well. Currently we're calculating the content length in the `Handler.format_response` function like so:

```bash
Content-Length: #{String.length(conv.resp_body)}\r
```

Instead you can store the calculated content length in the `resp_headers` map. To do that, define a `put_content_length/1` function that takes a `Conv` map and returns an updated `Conv` map with the `Content-Length` set to the length of the current response body. Your goal is to be able to call `put_content_length/1` in the `Handler.handle` pipeline, right before the `format_response` step, like so:

```elixir
def handle(request) do
  request
  |> parse
  |> rewrite_path
  |> log
  |> route
  |> track
  |> put_content_length
  |> format_response
end
```

Answer:

```elixir
def put_content_length(conv) do
  headers = Map.put(conv.resp_headers, "Content-Length", String.length(conv.resp_body))
  %{ conv | resp_headers: headers }
end
```

Then you can change the `Handler.format_response` function to simply interpolate the content length in the `resp_headers` map rather than computing it.

Answer:

```bash
Content-Length: #{conv.resp_headers["Content-Length"]}\r
```

If you want to try something a bit more advanced, imagine you have an arbitrary number of response headers and you want to _dynamically_ generate a multi-line string of all the response header keys and values. You could then interpolate that string in the `Handler.format_response` function, like so

```elixir
def format_response(%Conv{} = conv) do
  """
  HTTP/1.1 #{Conv.full_status(conv)}\r
  #{format_response_headers(conv)}
  \r
  #{conv.resp_body}
  """
end
```

Define a `format_response_headers/1` function that fits the bill. There are at least two ways to do it: using `Enum.map` or using a comprehension. Since the `resp_headers` map is unordered, to keep your tests passing you'll need to sort the response headers in the expected order.

Answer:

```elixir
# using Enum.map:

defp format_response_headers(conv) do
  Enum.map(conv.resp_headers, fn {key, value} ->
    "#{key}: #{value}\r"
  end) |> Enum.sort |> Enum.reverse |> Enum.join("\n")
end

# or using a comprehension:

defp format_response_headers(conv) do
  for {key, value} <- conv.resp_headers do
    "#{key}: #{value}\r"
  end |> Enum.sort |> Enum.reverse |> Enum.join("\n")
end
```

## Exercise: Handle POSTed JSON Data

In the video we used the [poison](https://github.com/devinus/poison) library to encode Elixir as JSON. You can also use the library to parse a JSON string into an Elixir map. For example, suppose you have the following JSON string:

```elixir
iex> json = ~s({"name": "Breezly", "type": "Polar"})
"{"name": "Breezly", "type": "Polar"}"
```

_We used the `~s` sigil to generate the double-quoted string so we didn't have to escape the double quotes contained in the string._

You can then call the `Poison.Parser.parse!` function to parse the JSON string into an Elixir map:

```elixir
iex> Poison.Parser.parse!(json, %{})
%{"name" => "Breezly", "type" => "Polar"}
```

When might you want to do that? Well, suppose we want our API to accept JSON as the data of a POST request to create a new bear. Here's a test that expresses how that should work:

```elixir
test "POST /api/bears" do
  request = """
  POST /api/bears HTTP/1.1\r
  Host: example.com\r
  User-Agent: ExampleBrowser/1.0\r
  Accept: */*\r
  Content-Type: application/json\r
  Content-Length: 21\r
  \r
  {"name": "Breezly", "type": "Polar"}
  """

  response = handle(request)

  assert response == """
  HTTP/1.1 201 Created\r
  Content-Type: text/html\r
  Content-Length: 35\r
  \r
  Created a Polar bear named Breezly!
  """
end
```

In this case the request is a `POST` to the API endpoint `/api/bears` whereas in the video we implemented a `GET` request to the same endpoint. Notice that the `Content-Type` is `application/json` which tells the server that the body of the request (the last line) is JSON. Then, as promised, the last line of the request is a JSON string representing the bear that we want to create.

**Your exercise, if you choose to accept it, is to write the code that makes the test pass!**

Give it an honest try on your own, and then check your work in the steps below:

1. In `api/bear_controller.ex`, define a `create` action that responds with the status code and body expected by the test.

   Answer:

   ```elixir
   def create(conv, %{"name" => name, "type" => type}) do
     %{ conv | status: 201, resp_body: "Created a #{type} bear named #{name}!" }
   end
   ```

2. In `handler.ex`, add a route that matches a `POST` request for the path `/api/bears`. Delegate it to the `create` action you defined in the previous step.

   Answer:

   ```elixir
   def route(%Conv{method: "POST", path: "/api/bears"} = conv) do
     Servy.Api.BearController.create(conv, conv.params)
   end
   ```

3. The `Parser` module in `parser.ex` currently only supports POSTed data that has a `Content-Type` of `application/x-www-form-urlencoded`. To accept data POSTed as `application/json`, add a `parse_params` function clause that matches that content type and parses the POSTed JSON string into an Elixir map.

   Answer:

   ```elixir
   def parse_params("application/json", params_string) do
     Poison.Parser.parse!(params_string, %{})
   end
   ```

## Exercise: Read Bears from a JSON File

If you want more practice with the [poison](https://github.com/devinus/poison) library (and Elixir in general), suppose rather than hard-coding the list of bears in the `Wildthings` module you instead wanted to read the bears from a local JSON file.

As a starting point, create a new directory named `db` and copy/paste the following JSON into a file named `bears.json` inside the `db` directory:

```elixir
{
  "bears": [
    {
      "id": 1,
      "name": "Teddy",
      "type": "Brown",
      "hibernating": true
    },
    {
      "id": 2,
      "name": "Smokey",
      "type": "Black"
    },
    {
      "id": 3,
      "name": "Paddington",
      "type": "Brown"
    },
    {
      "id": 4,
      "name": "Scarface",
      "type": "Grizzly",
      "hibernating": true
    },
    {
      "id": 5,
      "name": "Snow",
      "type": "Polar"
    },
    {
      "id": 6,
      "name": "Brutus",
      "type": "Grizzly"
    },
    {
      "id": 7,
      "name": "Rosie",
      "type": "Black",
      "hibernating": true
    },
    {
      "id": 8,
      "name": "Roscoe",
      "type": "Panda"
    },
    {
      "id": 9,
      "name": "Iceman",
      "type": "Polar",
      "hibernating": true
    },
    {
      "id": 10,
      "name": "Kenai",
      "type": "Grizzly"
    }
  ]
}
```

Then change the `Wildthings.list_bears` function so that it reads the JSON file and decodes it into a list of `Bear` structs. You can then remove the hard-coded list of bears.

The `Poison.Parser.parse!` function you used in the previous exercise won't work because it returns an Elixir map and you want a list of `Bear` structs. That's where the `Poison.decode!` function comes in. The syntax is a little funky, so here's the incantation you want:

```elixir
Poison.decode!(json, as: %{"bears" => [%Bear{}]})
```

It decodes the JSON string into a map with a key named `bears` and a value that's a list of `Bear` structs.

Answer:

```elixir
def list_bears do
  Path.expand("../../db", __DIR__)
  |> Path.join("bears.json")
  |> read_json
  |> Poison.decode!(as: %{"bears" => [%Bear{}]})
  |> Map.get("bears")
end

defp read_json(source) do
  case File.read(source) do
    {:ok, contents} ->
      contents
    {:error, reason} ->
      IO.inspect "Error reading #{source}: #{reason}"
      "[]"
  end
end
```

## Exercise: Serve Markdown Pages

If you want more practice using external libraries, suppose you wanted to support static pages written in Markdown. For example, when you get a request for `/pages/faq` you want to read the file named `faq.md` in the `pages` directory and convert it from Markdown to HTML. Here's an example Markdown file you can copy/paste:

```text
# Frequently Asked Questions

- **Have you really seen Bigfoot?**

  Yes! In this [totally believable video](https://www.youtube.com/watch?v=ZMBeN4Kr4LE)!

- **No, I mean seen Bigfoot *on the refuge*?**

  Oh! Not yet, but we're *still looking*...

- **Can you just show me some code?**

  Sure! Here's some Elixir:

  ~~~elixir
  ["Bigfoot", "Yeti", "Sasquatch"] |> Enum.random()
  ~~~
```

Search for a Markdown library of your choosing on [https://hex.pm](https://hex.pm), add it as a dependency, download it, and use it. Give it a try on your own first and then check the steps below if you need help:

- Add the dependency to the `mix.exs` file.

  Answer:

  ```elixir
  # We chose the Earmark library:
  defp deps do
    [{:poison, "~> 6.0"}, {:earmark, "~> 1.4"}]
  end
  ```

- Download the dependency.

  Answer:

  ```elixir
  mix deps.get
  ```

- Define a route that matches `GET` requests for names of pages. Read the corresponding Markdown file and convert it to HTML if the file was successfully read.

  Answer:

  ```elixir
  def route(%Conv{method: "GET", path: "/pages/" <> name} = conv) do
    @pages_path
    |> Path.join("#{name}.md")
    |> File.read
    |> handle_file(conv)
    |> markdown_to_html
  end

  def markdown_to_html(%Conv{status: 200} = conv) do
    %{ conv | resp_body: Earmark.as_html!(conv.resp_body) }
  end

  def markdown_to_html(%Conv{} = conv), do: conv
  ```

## Code So Far

The code for this video is in the `external-library` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Hex](https://hex.pm) package manager

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
