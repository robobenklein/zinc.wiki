# P10K Wiki Home

Here you can find information about using and extending P10K.

If you're looking for a specific segment's documentation, you should check the in-repo docs.

## Getting Started / Installing

Installation should be very easy, using a plugin manager makes it even easier.

If you don't have a plugin manager, I'd recommend any of the following:

 - [Zplugin](https://github.com/zdharma/zplugin)
 - [Antigen](https://github.com/zsh-users/antigen) (or a fork)
 - [Zplug](https://github.com/zplug/zplug)

P10K does not depend on any other library, Oh-My-Zsh or Prezto are *not required*.

### Zplugin

```
zplugin ice nocompletions # p10k has no need for completion symlinking
zplugin load robobenklein/p10k
```

If you don't care for Zplugin's tracking and advanced heuristics, loading the plugin with `zplugin light robobenklein/p10k` may give better startup times.

If you're on a system with a very slow disk or network-mounted storage, P10K can be loaded with Zplugin's turbo mode:

```
PROMPT=" loading > "
zplugin ice nocompletions wait'!0' \
  atload'prompt_p10k_render_to_vars;zle .reset-prompt'
zplugin load robobenklein/p10k
```

This delays loading P10K until just after the rest of the shell starts up. If you're on a system with an SSD or P10K is in memory cache, you might not notice the difference.

### Antigen

```
antigen bundle https://gitlab.com/robobenklein/p10k
# OR
antigen bundle robobenklein/p10k
```

### Without a plugin manager

Clone the P10K repo somewhere locally and then source `p10k.zsh` in your `.zshrc`.

```
git clone https://gitlab.com/robobenklein/p10k ~/.p10k
echo "source ~/.p10k/p10k.zsh" >> ~/.zshrc
```