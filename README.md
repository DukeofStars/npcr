# NPCR: Nu Project Command Runner
A set of template files to set up your own just/Make like system with only Nushell

## Why NPCR?
NPCR works using only nushell, and requires no other program. The entire code is just a few simple lines of nushell script + 2 lines to your nushell configuration. Unlike other command runners such as just and Make, commands can be run directly from the root of your terminal, without requiring a `just ` or `make ` prefix. It also lets you use a more ergonomic and powerful scripting language, nushell, to define your custom commands with. For example, nushell has a powerful jobs api to run code and commands asynchronously, which in just requires creating a bunch of extra boilerplate commands to get similar functionality, as the `[parallel]` tag is not very configurable or adaptable

However, NPCR only works in a nushell context, so for projects with multiple contributors that aren't all using nushell, it won't work. In that case, a full external program such as just or make would be better.

## Setting it up
Firstly, create two files in the same folder as your nushell configuration files (should be at `$nu.default-config-dir`), called `npcr-core.nu` and `npcr-local.nu` (you can call these whatever you want).

Leave `npcr-local.nu` empty, and in `npcr-core.nu` paste the following code:
```nu
def enter [] {
    let local_file = ($env.PWD | path join "npcr.nu")
    let global_file = ($nu.default-config-dir | path join "npcr-local.nu")
    if ($local_file | path exists) {
        cp $local_file $global_file
    } else {
        "" | save $global_file -f
    }
    exec nu -e $"$env.NPCR_LOADED = true"  # restart nushell, re-parsing config with the new file
}
```
What does this code do? Well, it defines a function called `enter`, which checks if a npcr.nu file exists in the current directory, and if it does, then it copies it's contents to the `npcr-local.nu` file we created earlier. Then it runs `exec nu`, which replaces the current nushell process with a newly created one. This is all because nushell doesn't allow sourcing nushell files from runtime, so we have to start a new nushell to get it to reload the configuration. It also sets the environment variable NPCR_LOADED to true in the new process, which is necessary for automatic entering that is shown later on.

Now, we just have to add these files to the nushell configuration so they actually get loaded:
```nu
# config.nu
source ($nu.default-config-dir | path join "npcr-core.nu")
source ($nu.default-config-dir | path join "npcr-local.nu")
```

Because the shell process is being updated every time `enter` is run, it is recommended to enable the `$env.config.history.sync_on_enter` configuration option, to keep shell history continuous.

## Usage
To use, simply navigate to a directory containing a npcr.nu file, then run `enter`. Every function defined in that npcr.nu file will now be available. For example, here is a `build` command in just:
```just
build:
    cargo build
```
`just build`

Here is what it would look like in npcr:
```nu
def build [] {
    cargo build
}
```
`enter` once then `build`

However, we can make this even more simple, as our `build` command only runs one command, using nushell aliases.
```nu
alias build = cargo build
```
This gives us the added benefit of passing through all command line arguments to `cargo` automatically

Note that commands that are added to the shell will stay in the shell even after leaving the directory with npcr.nu. To reset them, simpy run `enter` again.

As an added benefit, `enter` can be used to quickly iterate on nushell configuration, as that is also reloaded every time it's called.

Where NPCR really shines is with complicated flags and asynchronous workloads, which nu scales to handle ergonomically, while simple command runners like just/make don't. For example, building a project, then running a server and a dev database asynchronously.

Here is what it looks like in just
```just
run-dev: build _run-dev

build:
    # build project

[parallel]
_run-dev: _run-db _run-server

_run-db:
    # run database
_run-server:
    # build and run server
```

And in nu:
```nu
def "run dev" [] {
    # build project
    job spawn {
        # run database
    }
    # run server
}
```
Personally, I find the nushell syntax just looks way more intuitive and is easier to understand and write quickly. It's also far more concise.

## Automatic `enter`
If you don't want to call `enter` at all, it is possible to have this be done automatically. In `config.nu` create an `env_change.PWD` hook like so
```nu
$env.NPCR_LOADED = false # make sure NPCR_LOADED is defined

$env.config = {
    # rest of your config

    hooks: {
        env_change: {
            PWD: [{|before, after|
                if $before != null or $env.NPCR_LOADED == false {
                    enter
                }
            }]
        }
    }
}
```
This will run `enter` for you every time the directory is changed. This works well, however if the npcr.nu is changed while you are still in the same directory, you will still have to run `enter` yourself. It is important that the hooks and $env.config is defined *after* importing `npcr-core.nu`, as otherwise `enter` is not defined when nu is parsing the hook.

You might be wondering what the if is for, this is necessary as nushell emits an environment change every time as it loads up, obviously leading to an infinite loop with `exec nu`. This is fixed by checking if `$before` is null, as that indicates nushell is opening up rather than switching directory. However, this is overridden by $NPCR_LOADED, as we want the NPCR to be loaded for the very first opening of nushell, by the user, such as if your terminal opens directly in a folder containing an `npcr.nu` file.

## Using a prefix
What if you like having the prefix like `just ` or `make ` in front of your commands? No worry, NPCR can do that too. Simply rename `npcr-local.nu` to whatever prefix you would like `.nu`, e.g. `just.nu`. Then update the `config.nu` to say `use` instead of `source` for just that one (not `npcr-core.nu`). Don't forget to update the path:
```nu
use ($nu.default-config-dir | path join "just.nu")
```
And in `npcr-core.nu` as well:
```nu
let global_file = ($nu.default-config-dir | path join "just.nu")
```