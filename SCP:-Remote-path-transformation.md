By default, **SSH.NET** applies a simple quoting mechanism for remote paths in **ScpClient**. More precisely, any remote path is enclosed in double quotes before it is passed to the **scp** command on the remote host. We'll refer to this as the double-quoting mechanism.

This mechanism does not work on all types of SCP server.

At a high level, we can distinguish the following groups of SCP servers:
* Shell-based servers
* Non-shell based server

Shell-based SCP servers typically run on Unix or Linux hosts and require that certain metacharacters - that would for example otherwise result in history expansion - be quoted or escaped to preserve their literal value. The actual characters that require escaping or quoting depend on the shell.

Non-shell based servers typically do not require escaping or quoting of characters, and - equally important - do not unescape or unquote the path that is passed to the **scp** command.

To perform SCP operations for a remote host, the path on which to perform action must be supplied to the **scp** command. This path should take into account the quoting requirements (or lack thereof) of the remote host.

The SCP protocol does not provide a mechanism to "encode" a path using the quoting mechanism of the remote host, nor does it allow you to discover the preferred quoting mechanism of the remote host or the list of characters that require encoding/quoting for the remote host.

Even though not all shell-based servers share the same quoting requirements, a single quoting mechanism can be applied that should meet the demand of all shell-based SCP servers.

Applying this same quoting mechanism to paths that are passed to non-shell based servers would actually result in IO requests that contain the literal value of the quote/escape characters.

**Example:**
> To pass an exclamation mark as literal value to an SCP server that is based on C shell, the exclamation mark must be escaped with a backslash ('!' -> '\\!').  To pass that same character to a non-shell based server escaping MUST NOT be applied. If - for a non-shell based server - the exclamation mark were to be escaped with a backslash, then the literal value of this backslash would be passed to the IO layer and you would end up having '\\!' in your file or directory path.

As of version 2016.1.0-beta3, the quoting mechanism that **ScpClient** applies to remote paths can be modified using a newly introduced **RemotePathTransformation** property:

```cs
using (var client = new ScpClient("HOST", 22, "USER", "PWD"))
{
    client.RemotePathTransformation = RemotePathTransformation.Escape;
    client.Connect();
    ...
}
```
**SSH.NET** comes with the following path transformations that are exposed through the **RemotePathTransformation** class (in **Renci.SshNet**):

  * DoubleQuote

    Encloses a path in double quotes, and escapes any embedded double quote with a backslash.

    **This is the default.**

  * ShellQuote

    Quotes a path in a way to be suitable to be used with a shell.

    If the path contains a single-quote, that character is embedded in quotation marks.
    Sequences of single-quotes are grouped in a single pair of quotation marks.
    
    An exclamation mark (!) is escaped with a backslash, because the C shell would otherwise
    interprete it as a meta-character for history substitution. It does this even if it's
    enclosed in single-quotes or quotation marks, unless escaped with a backslash (\).
    
    All other character are enclosed in single-quotes, and grouped in a single pair of
    single quotes where contiguous.
    
  * Escape

    Escapes [metacharacters](#Metacharacters) with a backslash.

  * None

# Solution

Personally, I see the following options here:

1. Do nothing, and stick with the current double-quoting mechanism.
1. Introduce a new quoting mechanism, and enable it by default.
1. Do not performing any quoting by default.
1. Force users to choose the quoting mechanism by adding a (required) **remotePathTransformation** argument to all **ScpClient** ctors.
1. Introduce new ctors that add an additional **remotePathTransformation** argument, and mark the existing ctors obsolete.

In case of options 1 to 3, we need to allow the user/developer to change the quoting mechanism (through something like the **[RemotePathTransformation](https://github.com/sshnet/SSH.NET/blob/7dde512a9ca662d245b90ad87f28d5a981de637f/src/Renci.SshNet/ScpClient.cs#L66)** property).

## Option 1

Always enclose the path in double quotes.

#### Advantages
- Works out-of-the-box for most paths on shell based SCP servers.

#### Disadvantages
* Does not preserve the literal value of all metacharacters.
* Fails on non-shell based SCP servers.

## Option 2

Change the default transformation for remote path from double quoting to either a non-agressive or agressive quoting mechanism.

### Non-agressive quoting

Only applt quoting when there are characters that need to be quoted.

#### Advantages
* Works out-of-the-box for all paths on shell based SCP servers.
* Works out-of-the-box for paths that do not contain metacharacters on non-shell based SCP servers.

#### Disadvantages
* We need an exhaustif list of metacharacters (across all shell-based SCP servers).
* Fails on non-shell based servers for paths containing characters that are deemed to require quoting.
* Such failures may only surface in very specific conditions (surely only in production, and definitely not when you expect it).

### Agressive quoting

Always apply (adaptive) quoting. A proposal of this mechanism is available [here](https://github.com/sshnet/SSH.NET/blob/7dde512a9ca662d245b90ad87f28d5a981de637f/src/Renci.SshNet/RemotePathQuoteTransformation.cs).

#### Advantages
* Works out-of-the-box for shell based servers.
* Fails consistenly or consistently produces files containing literal value of quoting characters on non-shell based servers for both "simple" paths, and paths containing metacharacters.

#### Disadvantages
* Produces files containing the literal value of quoting characters on non-shell based servers when quoting mechanism is not changed to **None**.

### Option 3

Do not apply any quoting at all.

#### Advantages
* Works out-of-the-box for non-shell based servers.

#### Disadvantages
* Fails on shell-based servers for paths containing metacharacters.
* Huge breaking change (runtime).

### Option 4

Have users/developers specify the (remote) path transformation to apply when creating a **ScpClient** instance.

#### Advantages
* Forces users/developers to select the transformation that applies to their SCP server.

#### Disadvantages
* Breaking change (compile-time).
* Not all users/developers know if or which quoting mechanism should be used.
  A bad choice may only surface as such when a file path containing metacharacters is encountered.

### Option 5

Introduce new ctors that add an additional **remotePathTransformation** argument, and mark the existing ctors obsolete.

#### Advantages
* Encourages users/developers to select the transformation that applies to their SCP server.

#### Disadvantages
* Either leaves existing ctors in pseudo-broken state (if we continue applying option 1 to these ctors), or still requires us to choose option 1, 2 or 3 for these ctors.
* The new ctors share a disadvantage with option 4: do we trust users/developers to (have enough knowledge of the remote host to) make a well-informed choice?

# Metacharacters

The following characters have a special meaning in Bourne and/or C shell:

    * \# (hash)
    * &amp; (ampersand)
    * \* (asterisk)
    * ? (question mark)
    * [ and ] (square brackets)
    * ( and ) (parentheses)
    * = (equals sign)
    * | (pipe)
    * ^ (circumflex)
    * ; (semicolon)
    * \< (less than sign)
    * \> (greater than sign)
    * ` (backtick)
    * $ (dollar sign)
    * " (double quote)
    * ' (single quote)
    * \ (backslash)
    * ! (exclamation mark)
    * { and } (curly brackets)
    * ~ (tilde)

