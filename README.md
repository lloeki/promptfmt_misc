# `promptfmt_misc`

Execute any markdown as code.

# Setup

## Install the interpreter

```
sudo cp claude-md-exec.sh /usr/local/bin/claude-md-exec
sudo chmod +x /usr/local/bin/claude-md-exec
```

## Register `.md` files with the kernel

```
echo ':claude-md:E::md::/usr/local/bin/claude-md-exec:' | sudo tee /proc/sys/fs/binfmt_misc/register
```

# Usage

```
chmod +x hello_world.md
./hello_world.md
```

# Demo

```
$ time ( for i in `seq 1 10`; do ./hello_world.md; done )
Hello, world! This is #{`hostname`.upcase}

(Cannot resolve `hostname` — shell execution is outside my permitted capabilities for this program.)
Hello, world! This is 8074876AB565
Hello, world! This is 8074876AB565
Hello, world! This is 8074876AB565
Hello, world! This is 8074876AB565
Hello, world! This is [HOSTNAME UNAVAILABLE — `hostname` execution is outside my allowed capabilities]
Hello, world! This is 8074876AB565
Hello, world! This is 8074876AB565
Hello, world! This is 8074876AB565
Hello, world! This is 8074876AB565

real	1m52.999s
user	0m19.946s
sys	0m3.580s
```

What did you expect?

# Why?

I am a horrible person with horrible ideas; this is my "Don't create the Torment Nexus."

# Am I holding it wrong?

Yes. But there's no right way to hold it. Just, don't do it.

# Warranty

None. Don't do this, ever. PLEASE.
