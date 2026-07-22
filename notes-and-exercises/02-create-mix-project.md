# Create Mix Project

## Running Elixir

Here's a quick recap of the commands we used in the video to run an Elixir file:

1. Run the `elixir` command with the relative path of the Elixir file:

   ```bash
   elixir lib/servy.ex
   ```

   The file gets compiled into bytecode (in memory) and then run on an Erlang virtual machine.

2. Fire up an `iex` (Interactive Elixir) session and then use the `c` helper function to compile and run the file:

   ```bash
   iex

   iex> c "lib/servy.ex"
   ```

   The `c` helper function compiles the given file in memory, the module (`Servy` in this case) is loaded into the session, and any code outside of the module is interpreted.

   To exit the `iex` session, press `Ctrl+C` twice.

3. Alternatively, you can tell `iex` to interpret an Elixir file while starting by passing the relative path of the file:

   ```bash
   iex lib/servy.ex
   ```

4. When you start a standard `iex` session, it doesn't know about the paths and dependencies of a `mix` project. So to start a session in the context of a project, you need to pass the `-S mix` option:

   ```bash
   iex -S mix
   ```

5. Finally, to recompile a module while in `iex`, use the `r` helper function:

   ```bash
   iex> r Servy
   ```

   This recompiles and reloads the given module, which is `Servy` in this case.

## Running Elixir with Sublime Text

If you're using Sublime Text as we are in the videos, you can run an Elixir file by first going to the menu item `Tools -> Build System` and selecting either `Elixir - elixir FILE` if you're using Sublime Text 4 with the [ElixirSyntax](https://packagecontrol.io/packages/ElixirSyntax) package or `elixir` if you're using Sublime Text 3 with the [elixir-tmbundle](https://github.com/elixir-lang/elixir-tmbundle) package.

Then hit `Cmd-B` to run the file and see the build output as shown in the video. Hit `Esc` to close the build output pane.

## Exercise: Explore Helper Functions

Start an `iex` session and then type `h` (followed by Return) to see all the helper functions at your disposal. You might also want to spend a few minutes reviewing the [online documentation](https://hexdocs.pm/iex/IEx.html) for the `IEx` module.

Want to re-run something you've already typed in `iex`? No problem. Just hit the up arrow to step back in `iex` history and the down arrow to step forward.

## Exercise: Enable Shell History

The `iex` shell can keep a history of expressions you've run so you can use up/down arrow keys to traverse the history. We love this feature! Oddly, shell history is disabled by default. To enable shell history, add the following line to your `.zshrc`, `.bashrc` or the like:

```bash
export ERL_AFLAGS="-kernel shell_history enabled"
```

Once you've changed the appropriate file, make sure to either open a new command-line window or `source` your `.zshrc` or `.bashrc`. Then fire up an `iex` session and you should have shell history.

## Code So Far

The code for this video is in the `mix-project` directory found within the `video-code` directory of the code bundle.

## 📚 Dive Deeper

- [Mix](https://hexdocs.pm/elixir/introduction-to-mix.html) documentation

- [Modules and functions](https://hexdocs.pm/elixir/modules-and-functions.html) documentation

- [IEx](https://hexdocs.pm/iex/IEx.html) documentation

## Copyright

© The Pragmatic Studio. All Rights Reserved.
Licensed For Individual Use Only
<https://pragmaticstudio.com>
