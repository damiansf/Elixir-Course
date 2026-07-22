# Advanced Pattern Matching

## Exercise: Implement DELETE

How would you define a route that handles a `DELETE` request? Here's an example:

```elixir
request = """
DELETE /bears/1 HTTP/1.1
Host: example.com
User-Agent: ExampleBrowser/1.0
Accept: */*

"""
```

Answer:

```elixir
def route(conv, "DELETE", "/bears/" <> _id) do
  %{ conv | status: 403, resp_body: "Deleting a bear is forbidden!"}
end
```

## Alternate Syntax

In the video we pasted the following `status_reason` function:

```elixir
defp status_reason(code) do
  %{
    200 => "OK",
    201 => "Created",
    401 => "Unauthorized",
    403 => "Forbidden",
    404 => "Not Found",
    500 => "Internal Server Error"
  }[code]
end
```

The keys are numbers, not atoms, so we need to use the square-bracket syntax to access the reason associated with the `code`.

Alternatively, you could use a temporary variable for the map, like so:

```elixir
defp status_reason(code) do
  codes = %{
    200 => "OK",
    201 => "Created",
    401 => "Unauthorized",
    403 => "Forbidden",
    404 => "Not Found",
    500 => "Internal Server Error"
  }
  codes[code]
end
```

## Code So Far

The code for this video is in the `params-status` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Pattern matching](https://hexdocs.pm/elixir/pattern-matching.html) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
