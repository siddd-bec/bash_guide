# Bash Scripting: From Absolute Zero to SRE-Ready

### A Hands-On Guide for the MAG7 SRE Bootcamp

---

> **What This Guide Covers**
>
> | Part | Topic | What You'll Learn |
> |------|-------|-------------------|
> | 1 | Your First Script | What is a script? How to create, save, and run one |
> | 2 | Variables | Storing and using data |
> | 3 | Quoting | The #1 source of confusion (single vs double vs backticks) |
> | 4 | Conditionals | Making decisions with if/else and test |
> | 5 | Loops | Repeating actions with for and while |
> | 6 | Functions | Organizing your code into reusable blocks |
> | 7 | Input/Output | Reading input, redirecting output, pipes |
> | 8 | Arrays & Strings | Working with lists of data and text manipulation |
> | 9 | Traps & Signal Handling | Cleaning up gracefully when things go wrong |
> | 10 | Real-World Patterns | Dissecting every line of the bootcamp scripts |
> | 11 | Common Mistakes & Debugging | What goes wrong and how to fix it |
> | 12 | Practice Exercises | 20 exercises from easy to SRE-challenge level |
> | 13 | Quick Reference | Cheat sheet you can print and pin to your wall |

This guide assumes you can open a terminal and type basic commands like `ls`, `cd`, `cat`. That is all you need. Every concept is explained with a simple analogy first, then a hands-on example you can type and run immediately.

---

## Part 1: Your Very First Bash Script

### What Is a Bash Script?

A bash script is just a text file containing a list of commands that you would normally type one by one in the terminal. Instead of typing 10 commands every morning, you put them in a file and run that file once. That is it. There is no magic.

**Analogy:** Think of a script like a recipe card. Instead of remembering every step to bake a cake, you write them down. Then anyone can follow the card and get the same result every time.

### Step 1: Create a Script File

Open your terminal and type this. Do NOT copy-paste. Type it character by character.

```bash
$ nano hello.sh
```

This opens the nano text editor. Now type these 3 lines exactly:

```bash
#!/bin/bash
echo "Hello! I just wrote my first script!"
echo "Today is $(date)"
```

Save the file: press `Ctrl+O`, then `Enter`, then `Ctrl+X` to exit nano.

**Let us break down every character of what you just wrote:**

**Line 1: `#!/bin/bash`**
This is called the "shebang" (hash-bang). It tells Linux: "Use the bash program to run this file." Without this line, Linux does not know which program should interpret the commands. It MUST be the very first line.

**Line 2: `echo "Hello! I just wrote my first script!"`**
`echo` is a command that prints text to the screen. The text inside the double quotes is what gets printed. It is the same echo you can type directly in the terminal.

**Line 3: `echo "Today is $(date)"`**
This prints text AND runs a command. The `$(date)` part says: "run the date command and put its output here." This is called command substitution. We will cover it in detail later.

### Step 2: Make It Executable

Right now, your file is just text. Linux does not know it is supposed to be runnable. You need to give it "execute permission":

```bash
$ chmod +x hello.sh
```

**What `chmod +x` does:** It adds the "execute" (x) permission to the file. Remember from Week 1? Permissions are read (r), write (w), execute (x). A script needs "x" to run.

### Step 3: Run It

```bash
$ ./hello.sh
```

**Expected output:**

```
Hello! I just wrote my first script!
Today is Wed Feb 5 10:30:00 UTC 2025
```

> **💡 Why `./hello.sh` and not just `hello.sh`?**
>
> When you type a command, Linux searches through specific directories (called PATH) to find it.
> Your current directory is NOT in the PATH by default (for security reasons).
> The `./` means "look in the current directory." It is like saying "the hello.sh that is RIGHT HERE."
> Without `./`, Linux says: "command not found" because it does not look in your current folder.

> **🎉 Congratulations!**
>
> You just wrote and ran your first bash script. Every script in the bootcamp follows
> this same pattern: create file → add shebang → write commands → `chmod +x` → run it.
> Everything else is just learning more commands and techniques to put inside.

---

## Part 2: Variables — Storing Data

A variable is a named box that holds a value. You put something in the box, and later you take it out by referring to the box's name.

**Analogy:** A variable is like a labeled jar in your kitchen. You label a jar "SUGAR", put sugar in it. When a recipe says "add SUGAR", you know which jar to grab.

### Creating Variables

```bash
#!/bin/bash

# Creating a variable (NO spaces around the = sign!)
NAME="Alex"
AGE=25
CITY="New York"

# Using a variable (put $ in front of the name)
echo "Hello, my name is $NAME"
echo "I am $AGE years old"
echo "I live in $CITY"
```

**Expected output:**

```
Hello, my name is Alex
I am 25 years old
I live in New York
```

> **⚠️ The #1 Beginner Mistake With Variables**
>
> **WRONG:** `NAME = "Alex"` (spaces around `=` sign)
> **RIGHT:** `NAME="Alex"` (no spaces!)
>
> With spaces, bash thinks `NAME` is a command and `=` is an argument.
> You will get: `NAME: command not found`
>
> This is the single most common bash mistake. No spaces around `=` when assigning.

### Reading Variables — The `$` Sign

To **CREATE** a variable, use just the name: `NAME="Alex"`

To **READ** a variable, put `$` in front: `echo $NAME`

Think of `$` as "get the value of". `$NAME` means "get the value of NAME".

```bash
#!/bin/bash

FRUIT="apple"

# These all work:
echo $FRUIT            # prints: apple
echo "I like $FRUIT"   # prints: I like apple
echo "${FRUIT}s"       # prints: apples (curly braces clarify the name boundary)

# Without curly braces, this FAILS:
echo "$FRUITs"         # prints nothing! Bash looks for variable named FRUITs
echo "${FRUIT}s"       # prints: apples (correct!)
```

> **💡 When to use `${variable}` vs `$variable`**
>
> Use `$variable` when the variable name is clearly separated: `echo "Hello $NAME"`
> Use `${variable}` when text runs directly into the variable name: `echo "${FILE}_backup"`
>
> **Rule of thumb:** when in doubt, always use `${variable}`. It is always safe.

### Special Variables You Get For Free

Bash gives you some variables automatically. You do not create these — they just exist.

```bash
#!/bin/bash

echo "This script's name is: $0"
echo "First argument passed: $1"
echo "Second argument passed: $2"
echo "All arguments: $@"
echo "Number of arguments: $#"
echo "Exit code of last command: $?"
echo "This script's PID: $$"
```

Save this as `special-vars.sh`, `chmod +x`, then run:

```bash
$ ./special-vars.sh hello world 42
This script's name is: ./special-vars.sh
First argument passed: hello
Second argument passed: world
All arguments: hello world 42
Number of arguments: 3
Exit code of last command: 0
This script's PID: 12345
```

**`$1`, `$2`, `$3`...** are INCREDIBLY important. They are how your script receives input. When you run `./script.sh foo bar`, then `$1` is "foo" and `$2` is "bar". Almost every bootcamp script uses `$1` to receive input.

**`$?`** is the exit code. Every command returns a number: 0 means success, anything else means failure. This is how scripts check if commands worked. You will see this everywhere.

**`$$`** is the current process ID. As an SRE, you will use this to create unique temp files, write PID files for services, and prevent multiple copies of a script from running at once (lock files).

### Capturing Command Output Into a Variable

You can run a command and store its output in a variable using `$(...)` syntax:

```bash
#!/bin/bash

# Store command output in a variable
TODAY=$(date)
echo "Today is: $TODAY"

MY_HOSTNAME=$(hostname)
echo "I am running on: $MY_HOSTNAME"

FILE_COUNT=$(ls /etc | wc -l)
echo "There are $FILE_COUNT files in /etc"

# You can use this in calculations too
NUM_CORES=$(nproc)
echo "This machine has $NUM_CORES CPU cores"
```

**`$(...)` is called command substitution.** It runs the command inside the parentheses and replaces itself with the output. Think of it as "run this and give me the result."

### Environment Variables vs Local Variables

There is an important distinction SREs need to understand:

```bash
#!/bin/bash

# Local variable — only visible in THIS script/shell
MY_VAR="local value"

# Environment variable — visible to THIS script AND any child processes
export MY_ENV_VAR="exported value"

# Common environment variables you'll use as an SRE:
echo "Home directory:  $HOME"
echo "Current user:    $USER"
echo "Shell:           $SHELL"
echo "Search path:     $PATH"
echo "Current dir:     $PWD"
echo "Previous dir:    $OLDPWD"
echo "Hostname:        $HOSTNAME"

# The PATH variable is critical for SREs!
# It's a colon-separated list of directories where bash looks for commands
echo "PATH dirs:"
echo "$PATH" | tr ':' '\n'
```

**Why this matters for SRE:** When you write a cron job or systemd service, it runs in a minimal environment. If your script works in your terminal but fails in cron, it is almost always because PATH or other environment variables are not set. Always use full paths in production scripts (e.g., `/usr/bin/curl` not just `curl`).

---

## Part 3: Quoting — The Most Confusing Part

Quoting is the #1 source of confusion for beginners. There are three types of quotes, and they each do something different. Understanding this will save you hours of debugging.

### Double Quotes `"..."` — Variables Get Expanded

```bash
NAME="Alex"
echo "Hello $NAME"
# Output: Hello Alex
# Double quotes let $NAME be replaced with its value
```

### Single Quotes `'...'` — Everything is Literal

```bash
NAME="Alex"
echo 'Hello $NAME'
# Output: Hello $NAME
# Single quotes print EXACTLY what you type. No substitution.
```

### No Quotes — Dangerous! Words Get Split

```bash
GREETING="Hello World"
echo $GREETING
# Output: Hello World (looks fine...)

# But this BREAKS:
FILE="my file.txt"
cat $FILE
# ERROR! Bash splits this into: cat my   file.txt
# It tries to cat TWO files: 'my' and 'file.txt'

cat "$FILE"
# CORRECT! Bash keeps it as one argument: cat 'my file.txt'
```

> **🔑 The Golden Rule of Quoting**
>
> **ALWAYS** put double quotes around variables: `"$variable"`
>
> `"$NAME"` = safe, handles spaces correctly
> `$NAME` = dangerous, breaks on spaces
>
> The only time you skip quotes is in arithmetic: `$(( x + 1 ))`
>
> When in doubt: double-quote it.

### Backticks `` `...` `` vs `$(...)` — Both Do Command Substitution

```bash
# Old style (backticks) - still works but harder to read and nest
TODAY=`date`

# Modern style ($(...)) - preferred, easier to read and nest
TODAY=$(date)

# Nesting example - backticks are a nightmare to nest:
# Bad:  echo `echo \`date\``
# Good: echo $(echo $(date))

# ALWAYS use $(...) instead of backticks. It's the modern way.
```

### Quoting Summary Table

| Quote Type | Variables Expand? | Special Chars? | Use When |
|-----------|:-:|:-:|----------|
| `"double"` | ✅ Yes | Most escaped | You want variable values inserted |
| `'single'` | ❌ No | All literal | You want exact literal text |
| None | ✅ Yes | Word splitting! | Almost never — avoid this |
| `$(...)` | ✅ Yes | Runs command | Capturing command output |

---

## Part 4: Conditionals — Making Decisions

Conditionals let your script make decisions: "IF this is true, do that. OTHERWISE, do something else."

### The Basic `if` Statement

```bash
#!/bin/bash

AGE=25

if [ $AGE -gt 18 ]; then
    echo "You are an adult"
fi
```

**Breaking this down piece by piece:**

- `if` — starts the condition check
- `[ $AGE -gt 18 ]` — the test: "is AGE greater than 18?" (the spaces inside `[ ]` are REQUIRED!)
- `; then` — marks the end of the condition and start of the "true" block
- `echo ...` — what to do if the condition is true
- `fi` — ends the if block ("fi" is "if" backwards!)

> **⚠️ Critical: Spaces inside `[ ]` are MANDATORY**
>
> **WRONG:** `[$AGE -gt 18]` (no spaces after `[` and before `]`)
> **RIGHT:** `[ $AGE -gt 18 ]` (spaces required!)
>
> `[` is actually a command (try: `which [`). The spaces separate its arguments.
> Without spaces, bash sees a completely different command and gives a confusing error.

### `if` / `else` / `elif`

```bash
#!/bin/bash

TEMP=75

if [ $TEMP -gt 90 ]; then
    echo "It's hot outside!"
elif [ $TEMP -gt 70 ]; then
    echo "It's a nice day"
elif [ $TEMP -gt 50 ]; then
    echo "It's a bit cool"
else
    echo "It's cold!"
fi
# Output: It's a nice day
```

### Comparison Operators — Numbers vs Strings

Numbers and strings use DIFFERENT comparison operators. This is a common source of bugs.

**For NUMBERS:**

| Operator | Meaning | Example |
|----------|---------|---------|
| `-eq` | equals | `[ 5 -eq 5 ]` → true |
| `-ne` | not equals | `[ 5 -ne 3 ]` → true |
| `-gt` | greater than | `[ 10 -gt 5 ]` → true |
| `-lt` | less than | `[ 3 -lt 10 ]` → true |
| `-ge` | greater or equal | `[ 5 -ge 5 ]` → true |
| `-le` | less or equal | `[ 3 -le 5 ]` → true |

**For STRINGS:**

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | equals | `[ "$NAME" = "Alex" ]` → true |
| `!=` | not equals | `[ "$NAME" != "Bob" ]` → true |
| `-z` | is empty | `[ -z "$NAME" ]` → true if NAME is empty |
| `-n` | is NOT empty | `[ -n "$NAME" ]` → true if NAME has a value |

**For FILES (very common in SRE scripts):**

| Operator | Meaning | Example |
|----------|---------|---------|
| `-f` | file exists | `[ -f /etc/passwd ]` → true |
| `-d` | directory exists | `[ -d /var/log ]` → true |
| `-r` | file is readable | `[ -r /etc/shadow ]` → depends |
| `-w` | file is writable | `[ -w /tmp ]` → true |
| `-x` | file is executable | `[ -x /usr/bin/bash ]` → true |
| `-s` | file is not empty | `[ -s /var/log/syslog ]` → true if has content |
| `-L` | is a symlink | `[ -L /usr/bin/python ]` → usually true |

### Practical Example: Check If a File Exists

```bash
#!/bin/bash

CONFIG_FILE="/etc/ssh/sshd_config"

if [ -f "$CONFIG_FILE" ]; then
    echo "Config file found: $CONFIG_FILE"
    echo "Lines in file: $(wc -l < "$CONFIG_FILE")"
else
    echo "ERROR: Config file not found: $CONFIG_FILE"
    exit 1
fi
```

This pattern (check if file exists, then use it, else error out) appears in almost every production script.

### Double Brackets `[[ ]]` — The Better `if`

Modern bash provides `[[ ]]` which is safer and more powerful than `[ ]`:

```bash
#!/bin/bash

NAME="Alex"

# [[ ]] is safer - doesn't break on empty variables
if [[ "$NAME" == "Alex" ]]; then
    echo "Welcome Alex!"
fi

# [[ ]] supports pattern matching
FILE="report.txt"
if [[ "$FILE" == *.txt ]]; then
    echo "This is a text file"
fi

# [[ ]] supports regex matching (SRE gold!)
IP="192.168.1.100"
if [[ "$IP" =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
    echo "Looks like a valid IP format"
fi

# [[ ]] supports && (AND) and || (OR) directly
AGE=25
if [[ $AGE -gt 18 && $AGE -lt 65 ]]; then
    echo "Working age"
fi
```

> **💡 `[ ]` vs `[[ ]]` — Which to Use?**
>
> Use `[[ ]]` whenever possible. It handles empty variables safely, supports
> pattern matching, regex, and allows `&&` and `||` inside the condition.
>
> Use `[ ]` only when you need your script to be compatible with `/bin/sh` (not `/bin/bash`).
>
> In this bootcamp, always use `[[ ]]` since we are always using bash.

### The `case` Statement — Clean Multi-Way Branching

When you have many options to check, `case` is cleaner than a chain of `elif`:

```bash
#!/bin/bash
# SRE pattern: handle script subcommands

ACTION=${1:?"Usage: $0 <start|stop|restart|status>"}

case "$ACTION" in
    start)
        echo "Starting service..."
        ;;
    stop)
        echo "Stopping service..."
        ;;
    restart)
        echo "Restarting service..."
        ;;
    status)
        echo "Checking status..."
        ;;
    *)
        echo "ERROR: Unknown action: $ACTION"
        echo "Valid actions: start, stop, restart, status"
        exit 1
        ;;
esac
```

**How `case` works:** It matches `$ACTION` against each pattern. The `*)` is the default (like `else`). Each block ends with `;;`. The whole thing ends with `esac` ("case" backwards, just like `fi` is "if" backwards).

---

## Part 5: Loops — Repeating Actions

Loops let you repeat an action multiple times. Instead of writing the same command 100 times, you write it once inside a loop.

### The `for` Loop — Iterating Over a List

```bash
#!/bin/bash

# Loop over a list of words
for FRUIT in apple banana cherry; do
    echo "I like $FRUIT"
done
# Output:
# I like apple
# I like banana
# I like cherry
```

**Breaking it down:** `for FRUIT in apple banana cherry` means: set FRUIT to each value in the list, one at a time. `do` starts the loop body. `done` ends it. Every word between `in` and `; do` becomes the value of FRUIT in each iteration.

### Looping Over Files (Very Common in SRE Work)

```bash
#!/bin/bash

# Loop over all .log files in /var/log
for FILE in /var/log/*.log; do
    if [ -f "$FILE" ]; then
        SIZE=$(du -h "$FILE" | cut -f1)
        echo "$FILE: $SIZE"
    fi
done

# Loop over a list of servers (SRE pattern!)
for SERVER in web01 web02 web03 db01; do
    echo "Checking $SERVER..."
done
```

### C-Style `for` Loop (Counting)

```bash
#!/bin/bash

# Count from 1 to 5
for (( i=1; i<=5; i++ )); do
    echo "Count: $i"
done
# Output:
# Count: 1
# Count: 2
# Count: 3
# Count: 4
# Count: 5
```

### The `while` Loop — Repeat Until a Condition is False

```bash
#!/bin/bash

# Count down from 5
COUNT=5

while [ $COUNT -gt 0 ]; do
    echo "$COUNT..."
    COUNT=$((COUNT - 1))
done
echo "Liftoff!"

# $((expression)) is arithmetic expansion
# COUNT=$((COUNT - 1)) means: subtract 1 from COUNT
```

### `while` Loop — Monitoring Pattern (Used in Bootcamp Scripts)

```bash
#!/bin/bash

# Check a service every 5 seconds until it responds
echo "Waiting for service on port 8080..."
ATTEMPTS=0
MAX_ATTEMPTS=10

while [ $ATTEMPTS -lt $MAX_ATTEMPTS ]; do
    if curl -s http://localhost:8080/health > /dev/null 2>&1; then
        echo "Service is UP after $ATTEMPTS attempts!"
        exit 0
    fi
    ATTEMPTS=$((ATTEMPTS + 1))
    echo "Attempt $ATTEMPTS/$MAX_ATTEMPTS - service not ready, waiting..."
    sleep 5
done

echo "ERROR: Service did not start after $MAX_ATTEMPTS attempts"
exit 1
```

### Reading a File Line by Line

```bash
#!/bin/bash

# Read a file line by line
while IFS= read -r LINE; do
    echo "Line: $LINE"
done < /etc/hostname

# IFS=        preserves leading/trailing spaces
# read -r     prevents backslash interpretation
# < file      feeds the file into the while loop
# This is THE standard pattern for reading files line-by-line in bash
```

### Loop Control: `break` and `continue`

```bash
#!/bin/bash

# break - exit the loop entirely
for i in 1 2 3 4 5; do
    if [[ $i -eq 3 ]]; then
        echo "Found 3, stopping!"
        break    # exits the loop
    fi
    echo "Processing $i"
done
# Output: Processing 1, Processing 2, Found 3, stopping!

# continue - skip the rest of THIS iteration, go to next
for i in 1 2 3 4 5; do
    if [[ $i -eq 3 ]]; then
        continue    # skip 3, go straight to 4
    fi
    echo "Processing $i"
done
# Output: Processing 1, Processing 2, Processing 4, Processing 5
```

**SRE use case:** You are looping through servers. If one server is in maintenance, `continue` to skip it. If you hit a critical failure, `break` to stop everything.

---

## Part 6: Functions — Reusable Code Blocks

Functions let you give a name to a group of commands and call them whenever you need them. Instead of writing the same 10 lines in 5 places, you write them once in a function and call it 5 times.

### Creating and Calling Functions

```bash
#!/bin/bash

# Define a function
greet() {
    echo "Hello, $1!"
    echo "Welcome to the SRE bootcamp"
}

# Call the function
greet "Alex"
greet "Jordan"

# Output:
# Hello, Alex!
# Welcome to the SRE bootcamp
# Hello, Jordan!
# Welcome to the SRE bootcamp
```

**Inside a function, `$1`, `$2`, etc. refer to the function's arguments,** not the script's arguments. When you call `greet "Alex"`, then `$1` inside greet is "Alex".

### Functions With Return Values

```bash
#!/bin/bash

# Function that checks if a service is running
is_running() {
    local SERVICE=$1
    if systemctl is-active --quiet "$SERVICE" 2>/dev/null; then
        return 0    # success (true in bash!)
    else
        return 1    # failure (false in bash!)
    fi
}

# Use the function in an if statement
if is_running "ssh"; then
    echo "SSH is running"
else
    echo "SSH is NOT running"
fi
```

> **⚠️ Important: Bash Return Values Are Backwards From Other Languages**
>
> In Python/JavaScript: `0 = false`, `1 = true`
> In Bash: `0 = SUCCESS (true)`, `1+ = FAILURE (false)`
>
> This is because bash is built for running commands, and commands return
> 0 on success and non-zero error codes on failure. So `return 0` means "it worked!"

### Capturing Output From Functions

`return` only passes a number (0-255). To get text back from a function, use `echo` and capture with `$(...)`:

```bash
#!/bin/bash

get_memory_usage() {
    # Echo the result — this is how functions "return" text
    free -m | awk '/Mem:/{printf "%.1f", $3/$2 * 100}'
}

get_disk_usage() {
    local MOUNT=${1:-"/"}
    df "$MOUNT" | awk 'NR==2{print $5}' | tr -d '%'
}

# Capture function output with $(...)
MEM=$(get_memory_usage)
DISK=$(get_disk_usage "/")

echo "Memory: ${MEM}% used"
echo "Disk:   ${DISK}% used"
```

### The `local` Keyword

```bash
#!/bin/bash

NAME="Global"

change_name() {
    local NAME="Local"    # 'local' keeps it inside the function
    echo "Inside function: $NAME"
}

echo "Before: $NAME"
change_name
echo "After: $NAME"

# Output:
# Before: Global
# Inside function: Local
# After: Global  (unchanged because we used 'local'!)
```

**Always use `local` for variables inside functions.** Without it, the function accidentally changes variables outside itself, causing hard-to-find bugs.

### A Logging Function (Use This in Every Script)

Production scripts need consistent logging. Here is a pattern you should reuse:

```bash
#!/bin/bash

# Logging functions — copy these into every serious script
log_info()  { echo "[$(date '+%Y-%m-%d %H:%M:%S')] [INFO]  $*"; }
log_warn()  { echo "[$(date '+%Y-%m-%d %H:%M:%S')] [WARN]  $*" >&2; }
log_error() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] [ERROR] $*" >&2; }

# Usage
log_info "Starting backup process"
log_info "Source: /var/data, Destination: /mnt/backup"
log_warn "Disk space is above 80%"
log_error "Failed to connect to database"

# Output:
# [2025-02-14 10:30:00] [INFO]  Starting backup process
# [2025-02-14 10:30:00] [INFO]  Source: /var/data, Destination: /mnt/backup
# [2025-02-14 10:30:00] [WARN]  Disk space is above 80%
# [2025-02-14 10:30:00] [ERROR] Failed to connect to database
```

**Why `>&2` for warn and error?** It sends the output to stderr (channel 2). This means normal output goes to stdout and errors go to stderr. You can then redirect them separately: `./script.sh > output.log 2> error.log`.

---

## Part 7: Input, Output & Redirection

Every command has three "channels" for data: stdin (input, channel 0), stdout (normal output, channel 1), and stderr (error output, channel 2). Redirection lets you send these channels to files instead of the screen.

```
                    ┌──────────┐
   stdin (0) ──────▶│          │──────▶ stdout (1) ──▶ screen
                    │ command  │
                    │          │──────▶ stderr (2) ──▶ screen
                    └──────────┘
```

### Output Redirection

```bash
# > sends stdout to a file (OVERWRITES the file)
echo "Hello" > output.txt
cat output.txt
# Output: Hello

# >> APPENDS to a file (does not overwrite)
echo "World" >> output.txt
cat output.txt
# Output:
# Hello
# World

# 2> redirects STDERR (errors) to a file
ls /nonexistent 2> errors.txt
cat errors.txt
# Output: ls: cannot access '/nonexistent': No such file or directory

# &> redirects BOTH stdout AND stderr to a file
ls /tmp /nonexistent &> all-output.txt

# /dev/null is the "trash can" — anything sent there disappears
ls /nonexistent 2>/dev/null
# No error message displayed! It was thrown away.
```

### The `2>/dev/null` Pattern

You will see `2>/dev/null` EVERYWHERE in the bootcamp scripts. Here is what it means:

```bash
# Without 2>/dev/null (noisy — errors clutter your output):
$ find /etc -name '*.conf'
# find: '/etc/ssl/private': Permission denied
# /etc/sysctl.conf
# find: '/etc/polkit-1/localauthority': Permission denied
# /etc/resolv.conf

# With 2>/dev/null (clean — only the results):
$ find /etc -name '*.conf' 2>/dev/null
# /etc/sysctl.conf
# /etc/resolv.conf

# The 2 means 'stderr' and /dev/null means 'throw it away'
# So 2>/dev/null means 'throw away all error messages'
```

### Pipes — Connecting Commands Together

The pipe (`|`) sends the OUTPUT of one command as the INPUT to the next command. This is one of the most powerful concepts in bash.

```bash
# Count how many lines are in /etc/passwd
cat /etc/passwd | wc -l

# Find ERROR lines in a log, then count them
cat /var/log/syslog | grep ERROR | wc -l

# List processes, sort by memory, show top 5
ps aux | sort -k4 -rn | head -5

# Chain of explanation:
# ps aux          -> list all processes
# | sort -k4 -rn  -> sort by column 4 (memory), reverse numeric
# | head -5        -> show only the first 5 lines
```

### Here Documents (heredoc) — Multi-Line Input

A heredoc lets you type multiple lines of input directly in your script. This is how the bootcamp scripts create files with content.

```bash
#!/bin/bash

# Create a file with multiple lines using heredoc
cat > /tmp/my-config.txt << 'EOF'
# This is a config file
server_name=myserver
port=8080
debug=false
EOF

# Let's verify it was created
cat /tmp/my-config.txt

# How it works:
# cat > /tmp/my-config.txt  = 'write to this file'
# << 'EOF'                  = 'everything until you see EOF is the input'
# (multiple lines)          = the actual content
# EOF                       = 'stop here, end of input'

# NOTE: 'EOF' in single quotes means NO variable expansion
# Without quotes, variables like $HOME would be replaced with their values
```

### Here Strings — Quick One-Line Input

```bash
#!/bin/bash

# Instead of: echo "hello world" | grep "hello"
# You can use a here string:
grep "hello" <<< "hello world"

# Useful for feeding a single string to commands that expect stdin
read -r FIRST LAST <<< "Alex Johnson"
echo "First: $FIRST, Last: $LAST"
# Output: First: Alex, Last: Johnson
```

---

## Part 8: Arrays & String Manipulation

### Arrays — Lists of Values

Arrays store multiple values under one name. As an SRE, you will use them for lists of servers, services, ports, and more.

```bash
#!/bin/bash

# Creating an array
SERVERS=("web01" "web02" "web03" "db01" "db02")

# Accessing elements (zero-indexed!)
echo "First server:  ${SERVERS[0]}"    # web01
echo "Third server:  ${SERVERS[2]}"    # web03

# All elements
echo "All servers:   ${SERVERS[@]}"

# Number of elements
echo "Server count:  ${#SERVERS[@]}"   # 5

# Loop over all elements (THE most common pattern)
for SERVER in "${SERVERS[@]}"; do
    echo "Pinging $SERVER..."
done

# Add an element
SERVERS+=("cache01")

# Remove an element (by index)
unset 'SERVERS[1]'    # removes web02
```

> **⚠️ Always quote `"${SERVERS[@]}"`**
>
> Without quotes, array elements with spaces get split into separate words.
> `"${SERVERS[@]}"` expands each element as a separate quoted word — always safe.

### Associative Arrays (Dictionaries / Hash Maps)

Bash 4+ supports key-value pairs:

```bash
#!/bin/bash

# Declare an associative array
declare -A SERVICE_PORTS

# Assign values
SERVICE_PORTS[nginx]=80
SERVICE_PORTS[ssh]=22
SERVICE_PORTS[mysql]=3306
SERVICE_PORTS[redis]=6379

# Access a value
echo "Nginx runs on port: ${SERVICE_PORTS[nginx]}"

# Loop over all keys
for SERVICE in "${!SERVICE_PORTS[@]}"; do
    echo "$SERVICE -> port ${SERVICE_PORTS[$SERVICE]}"
done

# Check if a key exists
if [[ -v SERVICE_PORTS[nginx] ]]; then
    echo "nginx port is configured"
fi
```

### String Manipulation

Bash has built-in string operations that avoid calling external commands (faster!):

```bash
#!/bin/bash

FILE="/var/log/nginx/access.log"
URL="https://api.example.com/v2/health"

# String length
echo "${#FILE}"                    # 28

# Substring extraction
echo "${FILE:0:8}"                 # /var/log

# Remove prefix pattern (shortest match)
echo "${FILE#*/}"                  # var/log/nginx/access.log

# Remove prefix pattern (longest match)
echo "${FILE##*/}"                 # access.log  (like basename!)

# Remove suffix pattern (shortest match)
echo "${FILE%.*}"                  # /var/log/nginx/access

# Remove suffix pattern (longest match)
echo "${FILE%%.*}"                 # /var/log/nginx/access

# String replacement (first occurrence)
echo "${URL/v2/v3}"                # https://api.example.com/v3/health

# String replacement (all occurrences)
PATH_EXAMPLE="a:b:c:d"
echo "${PATH_EXAMPLE//:/ }"       # a b c d

# Uppercase / lowercase (bash 4+)
NAME="hello world"
echo "${NAME^^}"                   # HELLO WORLD
echo "${NAME^}"                    # Hello world (first char only)

BIG="HELLO"
echo "${BIG,,}"                    # hello
echo "${BIG,}"                     # hELLO (first char only)
```

> **💡 SRE Pro Tip: String Operations Cheat Sheet**
>
> | Syntax | What It Does | Memory Aid |
> |--------|-------------|------------|
> | `${#var}` | Length | `#` = count |
> | `${var#pattern}` | Remove prefix (short) | `#` = front |
> | `${var##pattern}` | Remove prefix (long) | `##` = greedy front |
> | `${var%pattern}` | Remove suffix (short) | `%` = back |
> | `${var%%pattern}` | Remove suffix (long) | `%%` = greedy back |
> | `${var/old/new}` | Replace first | one `/` = first |
> | `${var//old/new}` | Replace all | `//` = all |

---

## Part 9: Traps & Signal Handling — Cleaning Up Gracefully

As an SRE, your scripts will create temp files, hold locks, start background processes. If your script is interrupted (Ctrl+C, killed, error), you need to clean up. That is what `trap` does.

### What Are Signals?

When you press `Ctrl+C`, Linux sends a signal called `SIGINT` (interrupt) to your script. When you `kill` a process, it sends `SIGTERM` (terminate). `trap` lets you catch these signals and run cleanup code.

```bash
#!/bin/bash

# Common signals you'll encounter as an SRE:
# SIGINT  (2)  - Ctrl+C pressed
# SIGTERM (15) - "kill <pid>" or systemd stopping your service
# SIGHUP  (1)  - terminal disconnected (SSH dropped)
# EXIT         - not a real signal, but fires when script ends (any reason)
```

### Basic Trap — Cleaning Up Temp Files

```bash
#!/bin/bash
set -euo pipefail

# Create a temp file safely
TMPFILE=$(mktemp /tmp/myapp.XXXXXX)

# Set a trap: when the script exits (for ANY reason), delete the temp file
trap 'rm -f "$TMPFILE"' EXIT

# Now use the temp file without worry
echo "Processing data..." > "$TMPFILE"
curl -s "https://api.example.com/data" >> "$TMPFILE"

# Process the data...
wc -l "$TMPFILE"

# Even if the script crashes here, the trap runs and cleans up!
# Even if you press Ctrl+C, the trap runs and cleans up!
```

### Production Trap Pattern — The Cleanup Function

```bash
#!/bin/bash
set -euo pipefail

TMPDIR=""
LOCK_FILE="/var/run/my-script.lock"

cleanup() {
    local EXIT_CODE=$?
    echo "Cleaning up..."

    # Remove temp directory if it exists
    [[ -n "$TMPDIR" && -d "$TMPDIR" ]] && rm -rf "$TMPDIR"

    # Remove lock file
    rm -f "$LOCK_FILE"

    echo "Cleanup complete (exit code: $EXIT_CODE)"
    exit $EXIT_CODE
}

# Trap multiple signals
trap cleanup EXIT ERR INT TERM

# Create resources that need cleanup
TMPDIR=$(mktemp -d /tmp/myapp.XXXXXX)
echo $$ > "$LOCK_FILE"    # Write our PID to the lock file

# ... rest of your script ...
echo "Working in $TMPDIR"
echo "Lock held: $LOCK_FILE"
```

**Why this matters for SRE:** Imagine a deployment script that starts deploying, creates a lock file, and gets killed halfway through. Without a trap, the lock file remains and blocks future deployments. With a trap, it always cleans up.

### Lock Files — Preventing Duplicate Runs

```bash
#!/bin/bash
set -euo pipefail

LOCK_FILE="/var/run/backup-job.lock"

# Check if another instance is already running
if [[ -f "$LOCK_FILE" ]]; then
    EXISTING_PID=$(cat "$LOCK_FILE")
    if kill -0 "$EXISTING_PID" 2>/dev/null; then
        echo "ERROR: Another instance is running (PID: $EXISTING_PID)"
        exit 1
    else
        echo "WARN: Stale lock file found, removing"
        rm -f "$LOCK_FILE"
    fi
fi

# Create lock and ensure cleanup
echo $$ > "$LOCK_FILE"
trap 'rm -f "$LOCK_FILE"' EXIT

echo "Running backup (PID: $$)..."
# ... backup commands here ...
```

---

## Part 10: Real-World SRE Patterns — Dissecting the Bootcamp Scripts

Now let us take the actual patterns from the Month 1 scripts and explain every single character. After this section, those scripts will make complete sense.

### Pattern 1: `set -euo pipefail`

This appears at the top of almost every production script:

```bash
#!/bin/bash
set -euo pipefail
```

**What each flag does:**

- `set -e` : Exit immediately if ANY command fails (returns non-zero). Without this, the script keeps running even after errors, which can cause damage.
- `set -u` : Treat undefined variables as an error. Without this, `$TYPO` silently becomes empty string instead of showing an error.
- `set -o pipefail` : If any command in a pipe chain fails, the whole pipe fails. Without this, only the LAST command's exit code matters.

> **🔑 Always Start Your Scripts With `set -euo pipefail`**
>
> This is the bash "strict mode." It catches 90% of common scripting bugs.
> Think of it as wearing a seatbelt — you do it every time, no exceptions.

### Pattern 2: `${1:?"error message"}`

This is a parameter expansion that requires an argument:

```bash
TARGET=${1:?"Usage: $0 <process-name or PID>"}

# What this means:
# ${1         - get the first argument ($1)
# :?          - if it's empty or not provided...
# "Usage..."} - print this error and EXIT

# So if someone runs the script without arguments:
# $ ./monitor.sh
# Output: ./monitor.sh: line 5: 1: Usage: ./monitor.sh <process-name or PID>

# It's a concise way to enforce 'this script REQUIRES an argument'

# Other useful parameter expansions:
NAME=${1:-"default"}    # Use 'default' if $1 is empty (no error, just default)
```

### Pattern 3: The `tee` Command

```bash
echo "Hello" | tee -a "$OUTPUT"

# 'tee' is like a T-junction in plumbing:
# It sends output to BOTH the screen AND a file
#
# echo "Hello"    -> produces 'Hello'
# | tee           -> sends it to screen AND stdout
# -a              -> append mode (don't overwrite the file)
# "$OUTPUT"       -> the file to write to
#
# Without tee, you'd have to choose:
#   echo "Hello"            -> screen only
#   echo "Hello" >> file    -> file only
#   echo "Hello" | tee file -> BOTH! (this is why tee is useful)
```

### Pattern 4: The `awk` Command

`awk` appears a lot in the bootcamp scripts. It processes text column by column.

```bash
# awk splits each line into columns separated by whitespace
# $1 = first column, $2 = second column, NR = line number

# Example: extract memory info
$ free -h | awk '/Mem:/{print $2, $3, $7}'
# Translation:
# /Mem:/           = only process lines containing 'Mem:'
# {print $2,$3,$7} = print columns 2, 3, and 7

# Example from the audit script:
$ df -h | awk 'NR>1 && int($5)>80 {print "HIGH DISK: "$6" at "$5}'
# Translation:
# NR>1         = skip the first line (header)
# int($5)>80   = column 5 (Use%) as integer, check if > 80
# {print ...}  = if both conditions true, print this message

# You do NOT need to master awk right now.
# Just know: it processes text column by column.
# $1 = first column, $2 = second, etc.
```

### Pattern 5: `eval`, `|| true`, `&&` Chaining

```bash
# && means 'AND' - run second command ONLY if first succeeds
mkdir /tmp/test && echo "Created!"
# If mkdir fails, echo does NOT run

# || means 'OR' - run second command ONLY if first FAILS
cat /nonexistent || echo "File not found"
# cat fails, so echo runs

# || true - make a command 'always succeed' (prevent set -e from exiting)
ZOMBIES=$(ps aux | grep -c Z || true)
# grep returns 1 if no matches found, which with set -e would kill the script
# || true means: even if grep fails, consider it a success

# Common SRE pattern: try something, handle failure
systemctl restart nginx 2>/dev/null || echo "nginx not installed"
```

### Pattern 6: Process Substitution and Subshells

```bash
# $(...) runs a command and captures output (command substitution)
FILES=$(ls /etc | wc -l)

# $((...)) does arithmetic
RESULT=$((5 + 3))
PERCENT=$((USED * 100 / TOTAL))

# Note the difference:
# $(command)    = run command, get output
# $((math))     = calculate math expression
# ${variable}   = get variable value
```

### Pattern 7: `xargs` — Building Commands From Input

```bash
# xargs takes input and turns it into arguments for another command

# Delete all .tmp files found by find
find /tmp -name "*.tmp" -mtime +7 | xargs rm -f

# Ping multiple servers from a file
cat servers.txt | xargs -I {} ping -c 1 {}

# xargs -I {} means: replace {} with each input line
# So if servers.txt has "web01\nweb02", it runs:
#   ping -c 1 web01
#   ping -c 1 web02

# Run commands in parallel (SRE gold!)
cat servers.txt | xargs -P 4 -I {} ssh {} "uptime"
# -P 4 means: run 4 commands at the same time (parallel)
```

### Pattern 8: `timeout` — Don't Let Commands Hang Forever

```bash
#!/bin/bash

# timeout kills a command if it takes too long
# Syntax: timeout SECONDS command

# Wait max 5 seconds for a health check
if timeout 5 curl -s http://localhost:8080/health > /dev/null; then
    echo "Service is healthy"
else
    echo "Service is DOWN or too slow"
fi

# SSH to a server with a 10-second timeout
timeout 10 ssh web01 "uptime" || echo "web01 unreachable"
```

**Why this matters for SRE:** A hung command in a monitoring script can block all subsequent checks. `timeout` ensures your scripts never get stuck.

---

## Part 11: Common Mistakes & How to Debug

### Mistake 1: Spaces Around `=` in Assignment

```bash
# WRONG (very common!):
NAME = "Alex"    # Error: NAME: command not found

# RIGHT:
NAME="Alex"      # No spaces around =
```

### Mistake 2: Missing Spaces in `[ ]`

```bash
# WRONG:
if [$AGE -gt 18]; then    # Error: [25: command not found

# RIGHT:
if [ $AGE -gt 18 ]; then  # Spaces after [ and before ]
```

### Mistake 3: Using `==` Instead of `=` in `[ ]`

```bash
# In single brackets [ ], use single = for string comparison:
if [ "$NAME" = "Alex" ]; then    # Correct in [ ]

# In double brackets [[ ]], both work:
if [[ "$NAME" == "Alex" ]]; then # Correct in [[ ]]
```

### Mistake 4: Unquoted Variables With Spaces

```bash
# WRONG:
FILE="my document.txt"
cat $FILE       # tries to cat 'my' and 'document.txt' separately!

# RIGHT:
cat "$FILE"     # correctly cats 'my document.txt' as one argument
```

### Mistake 5: Forgetting the Shebang

```bash
# If your script starts with commands directly (no #!/bin/bash),
# it might be interpreted by /bin/sh instead of /bin/bash.
# /bin/sh does NOT support [[ ]], (( )), arrays, etc.

# ALWAYS start with:
#!/bin/bash
```

### Mistake 6: Modifying a Variable in a Pipe

```bash
# WRONG — this is a subtle, nasty bug:
COUNT=0
cat file.txt | while read -r LINE; do
    COUNT=$((COUNT + 1))    # This COUNT is in a SUBSHELL!
done
echo "Lines: $COUNT"        # Always prints 0!

# RIGHT — use redirection instead of a pipe:
COUNT=0
while read -r LINE; do
    COUNT=$((COUNT + 1))
done < file.txt
echo "Lines: $COUNT"        # Correct count!

# WHY? Each side of a pipe runs in a subshell (a child process).
# Variables changed in a subshell don't affect the parent.
```

### Mistake 7: Not Handling Empty `grep` Results

```bash
# With set -e, grep returning no matches KILLS your script!
set -euo pipefail

# WRONG:
ERROR_COUNT=$(grep -c "ERROR" logfile.txt)    # exits if no matches!

# RIGHT:
ERROR_COUNT=$(grep -c "ERROR" logfile.txt || true)    # always succeeds
```

### How to Debug Your Scripts

```bash
# Method 1: Add -x flag to shebang (shows every command before running it)
#!/bin/bash -x
# Every line is printed with a + prefix before executing

# Method 2: Use set -x in specific sections
set -x    # Turn on debugging
echo "debug this part"
set +x    # Turn off debugging

# Method 3: Use shellcheck (a linting tool)
$ shellcheck myscript.sh
# Catches bugs BEFORE you run the script!
# Install: sudo apt install shellcheck

# Method 4: Echo key variables
echo "DEBUG: NAME=$NAME, AGE=$AGE" >&2

# Method 5: Use PS4 for better debug output
export PS4='+(${BASH_SOURCE}:${LINENO}): ${FUNCNAME[0]:+${FUNCNAME[0]}(): }'
set -x
# Now debug output shows file, line number, and function name!
```

> **🔑 Install ShellCheck Now!**
>
> ```bash
> $ sudo apt install -y shellcheck
> ```
>
> Then run it on ANY script: `$ shellcheck myscript.sh`
>
> It will find bugs you would never catch by reading the code.
> It is like having a bash expert review your code instantly.
> Use it on EVERY script you write from now on.

---

## Part 12: Practice Exercises (Easy → SRE Challenge)

Do these in order. Type them out, run them, break them intentionally, fix them. The only way to learn bash is to write bash.

### Exercise 1: Greeting Script (Easy)

**Task:** Write a script that takes a name as an argument and prints a greeting. If no name is given, print "Hello, stranger!"

```bash
#!/bin/bash
# Save as: greet.sh

NAME=${1:-"stranger"}
echo "Hello, $NAME!"
echo "Today is $(date +%A)"

# Test: ./greet.sh Alex   -> Hello, Alex!
# Test: ./greet.sh        -> Hello, stranger!
```

### Exercise 2: Even/Odd Checker (Easy)

**Task:** Write a script that takes a number and prints whether it is even or odd.

```bash
#!/bin/bash
# Save as: evenodd.sh

NUM=${1:?"Please provide a number"}

if (( NUM % 2 == 0 )); then
    echo "$NUM is even"
else
    echo "$NUM is odd"
fi

# Note: (( )) is for arithmetic. Inside (( )), you don't need $ for variables
```

### Exercise 3: File Counter (Easy)

**Task:** Count how many files and directories are in a given path.

```bash
#!/bin/bash
# Save as: filecount.sh

DIR=${1:-.}
FILES=$(find "$DIR" -maxdepth 1 -type f | wc -l)
DIRS=$(find "$DIR" -maxdepth 1 -type d | wc -l)
DIRS=$((DIRS - 1))    # subtract 1 because find counts the directory itself

echo "In $DIR:"
echo "  Files:       $FILES"
echo "  Directories: $DIRS"
```

### Exercise 4: Multiplication Table (Medium)

**Task:** Print the multiplication table for a given number (1-10).

```bash
#!/bin/bash
# Save as: multiply.sh

NUM=${1:?"Please provide a number"}
echo "Multiplication table for $NUM:"

for (( i=1; i<=10; i++ )); do
    RESULT=$((NUM * i))
    printf "  %2d x %2d = %3d\n" "$NUM" "$i" "$RESULT"
done
```

### Exercise 5: Log Level Counter (Medium)

**Task:** Count occurrences of INFO, WARN, and ERROR in a log file.

```bash
#!/bin/bash
# Save as: logcount.sh
set -euo pipefail

LOGFILE=${1:?"Usage: $0 <logfile>"}

if [[ ! -f "$LOGFILE" ]]; then
    echo "ERROR: File not found: $LOGFILE"
    exit 1
fi

INFO_COUNT=$(grep -c 'INFO' "$LOGFILE" || true)
WARN_COUNT=$(grep -c 'WARN' "$LOGFILE" || true)
ERROR_COUNT=$(grep -c 'ERROR' "$LOGFILE" || true)
TOTAL=$(wc -l < "$LOGFILE")

echo "Log Analysis for: $LOGFILE"
echo "  Total lines: $TOTAL"
echo "  INFO:  $INFO_COUNT"
echo "  WARN:  $WARN_COUNT"
echo "  ERROR: $ERROR_COUNT"

if [[ $ERROR_COUNT -gt 0 ]]; then
    echo ""
    echo "Recent errors:"
    grep 'ERROR' "$LOGFILE" | tail -3
fi
```

### Exercise 6: Disk Usage Alert (Medium)

**Task:** Check all mount points and warn if any are above 80%.

```bash
#!/bin/bash
# Save as: diskcheck.sh
set -euo pipefail

THRESHOLD=${1:-80}
ALERTS=0

echo "Disk Usage Report (threshold: ${THRESHOLD}%)"
echo "=========================================="

while IFS= read -r LINE; do
    USAGE=$(echo "$LINE" | awk '{print int($5)}')
    MOUNT=$(echo "$LINE" | awk '{print $6}')

    if [[ $USAGE -gt $THRESHOLD ]]; then
        echo "[ALERT] $MOUNT is at ${USAGE}%"
        ALERTS=$((ALERTS + 1))
    else
        echo "[ OK  ] $MOUNT is at ${USAGE}%"
    fi
done < <(df -h | tail -n +2)

echo ""
echo "Total alerts: $ALERTS"
[[ $ALERTS -gt 0 ]] && exit 1 || exit 0
```

### Exercise 7: Service Checker (Medium-Hard)

**Task:** Check if a list of services are running, report status.

```bash
#!/bin/bash
# Save as: servicecheck.sh
set -euo pipefail

SERVICES=("ssh" "cron" "systemd-resolved" "nonexistent-service")

check_service() {
    local SVC=$1
    if systemctl is-active --quiet "$SVC" 2>/dev/null; then
        echo "  [RUNNING] $SVC"
        return 0
    else
        echo "  [STOPPED] $SVC"
        return 1
    fi
}

echo "Service Status Report"
echo "====================="

RUNNING=0
STOPPED=0

for SVC in "${SERVICES[@]}"; do
    if check_service "$SVC"; then
        RUNNING=$((RUNNING + 1))
    else
        STOPPED=$((STOPPED + 1))
    fi
done

echo ""
echo "Summary: $RUNNING running, $STOPPED stopped"
```

**New concept — Arrays:** `SERVICES=("ssh" "cron" ...)` creates an array (a list of values). `${SERVICES[@]}` expands to all elements.

### Exercise 8: Backup Script (Hard)

**Task:** Create a backup script that compresses a directory and keeps only the last 5 backups.

```bash
#!/bin/bash
# Save as: backup.sh
set -euo pipefail

SOURCE=${1:?"Usage: $0 <source-dir> [backup-dir]"}
BACKUP_DIR=${2:-/tmp/backups}
MAX_BACKUPS=5
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BASENAME=$(basename "$SOURCE")
BACKUP_FILE="${BACKUP_DIR}/${BASENAME}-${TIMESTAMP}.tar.gz"

# Ensure source exists
if [[ ! -d "$SOURCE" ]]; then
    echo "ERROR: Source directory not found: $SOURCE"
    exit 1
fi

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Create the backup
echo "Backing up $SOURCE -> $BACKUP_FILE"
tar -czf "$BACKUP_FILE" -C "$(dirname "$SOURCE")" "$BASENAME"
echo "Backup created: $(du -h "$BACKUP_FILE" | cut -f1)"

# Remove old backups (keep only MAX_BACKUPS most recent)
BACKUP_COUNT=$(ls -1 "${BACKUP_DIR}/${BASENAME}"-*.tar.gz 2>/dev/null | wc -l)

if [[ $BACKUP_COUNT -gt $MAX_BACKUPS ]]; then
    REMOVE_COUNT=$((BACKUP_COUNT - MAX_BACKUPS))
    echo "Removing $REMOVE_COUNT old backup(s)..."
    ls -1t "${BACKUP_DIR}/${BASENAME}"-*.tar.gz | tail -n $REMOVE_COUNT | while read -r OLD; do
        echo "  Removing: $OLD"
        rm -f "$OLD"
    done
fi

echo "Done. $(ls -1 "${BACKUP_DIR}/${BASENAME}"-*.tar.gz | wc -l) backup(s) stored."
```

### Exercise 9: Port Scanner (Hard)

**Task:** Check if a list of ports are open on a given host.

```bash
#!/bin/bash
# Save as: portscan.sh
set -euo pipefail

HOST=${1:?"Usage: $0 <host> [port1,port2,...]"}
PORTS=${2:-"22,80,443,3306,5432,6379,8080"}

echo "Port scan for: $HOST"
echo "========================="

OPEN=0
CLOSED=0

# Split comma-separated ports into a loop
IFS=',' read -ra PORT_LIST <<< "$PORTS"

for PORT in "${PORT_LIST[@]}"; do
    if timeout 2 bash -c "echo >/dev/tcp/$HOST/$PORT" 2>/dev/null; then
        echo "  [OPEN]   $HOST:$PORT"
        OPEN=$((OPEN + 1))
    else
        echo "  [CLOSED] $HOST:$PORT"
        CLOSED=$((CLOSED + 1))
    fi
done

echo ""
echo "Results: $OPEN open, $CLOSED closed"
```

**New concept — `/dev/tcp`:** Bash has a built-in feature where writing to `/dev/tcp/HOST/PORT` opens a TCP connection. This is a quick way to check if a port is open without installing extra tools.

### Exercise 10: System Health Dashboard (Hard)

**Task:** Create a comprehensive system health report.

```bash
#!/bin/bash
# Save as: health-dashboard.sh
set -euo pipefail

# --- Logging ---
log_info()  { echo "[INFO]  $*"; }
log_warn()  { echo "[WARN]  $*"; }
log_error() { echo "[ERROR] $*"; }

# --- Header ---
echo "========================================"
echo "  SYSTEM HEALTH DASHBOARD"
echo "  Host: $(hostname)"
echo "  Date: $(date)"
echo "========================================"
echo ""

# --- CPU Load ---
LOAD=$(awk '{print $1}' /proc/loadavg)
CORES=$(nproc)
LOAD_PCT=$(awk "BEGIN {printf \"%.0f\", ($LOAD / $CORES) * 100}")

echo "--- CPU ---"
echo "  Load average (1m): $LOAD"
echo "  CPU cores:         $CORES"
echo "  Load percentage:   ${LOAD_PCT}%"

if [[ $LOAD_PCT -gt 80 ]]; then
    log_warn "CPU load is HIGH"
fi
echo ""

# --- Memory ---
echo "--- MEMORY ---"
read -r TOTAL USED AVAIL <<< $(free -m | awk '/Mem:/{print $2, $3, $7}')
MEM_PCT=$((USED * 100 / TOTAL))

echo "  Total:     ${TOTAL}MB"
echo "  Used:      ${USED}MB (${MEM_PCT}%)"
echo "  Available: ${AVAIL}MB"

if [[ $MEM_PCT -gt 85 ]]; then
    log_warn "Memory usage is HIGH"
fi
echo ""

# --- Disk ---
echo "--- DISK ---"
DISK_ALERTS=0
while IFS= read -r LINE; do
    USAGE=$(echo "$LINE" | awk '{print int($5)}')
    MOUNT=$(echo "$LINE" | awk '{print $6}')
    SIZE=$(echo "$LINE" | awk '{print $2}')

    if [[ $USAGE -gt 80 ]]; then
        log_warn "  $MOUNT at ${USAGE}% (size: $SIZE)"
        DISK_ALERTS=$((DISK_ALERTS + 1))
    else
        echo "  $MOUNT: ${USAGE}% (size: $SIZE)"
    fi
done < <(df -h | tail -n +2 | grep -v tmpfs)
echo ""

# --- Top Processes ---
echo "--- TOP 5 PROCESSES (by CPU) ---"
ps aux --sort=-%cpu | head -6 | awk 'NR==1{printf "  %-10s %5s %5s  %s\n", $1,$3,$4,$11} NR>1{printf "  %-10s %5s %5s  %s\n", $1,$3,$4,$11}'
echo ""

# --- Uptime ---
echo "--- UPTIME ---"
echo "  $(uptime -p)"
echo ""

echo "========================================"
echo "  Dashboard complete."
echo "========================================"
```

### Exercise 11: Log Rotator (Hard)

**Task:** Rotate log files — compress old ones, delete very old ones.

```bash
#!/bin/bash
# Save as: logrotate.sh
set -euo pipefail

LOG_DIR=${1:?"Usage: $0 <log-directory> [max-days]"}
MAX_DAYS=${2:-30}
COMPRESS_AFTER_DAYS=1

if [[ ! -d "$LOG_DIR" ]]; then
    echo "ERROR: Directory not found: $LOG_DIR"
    exit 1
fi

echo "Log Rotation for: $LOG_DIR"
echo "  Compress after: $COMPRESS_AFTER_DAYS day(s)"
echo "  Delete after:   $MAX_DAYS day(s)"
echo ""

# Compress uncompressed logs older than COMPRESS_AFTER_DAYS
COMPRESSED=0
while IFS= read -r -d '' FILE; do
    gzip "$FILE"
    echo "  Compressed: $FILE"
    COMPRESSED=$((COMPRESSED + 1))
done < <(find "$LOG_DIR" -name "*.log" -mtime +$COMPRESS_AFTER_DAYS -print0)

# Delete compressed logs older than MAX_DAYS
DELETED=0
while IFS= read -r -d '' FILE; do
    rm -f "$FILE"
    echo "  Deleted: $FILE"
    DELETED=$((DELETED + 1))
done < <(find "$LOG_DIR" -name "*.log.gz" -mtime +$MAX_DAYS -print0)

echo ""
echo "Summary: $COMPRESSED compressed, $DELETED deleted"
```

**New concept — `-print0` and `-d ''`:** Using null-terminated strings instead of newlines handles filenames with spaces or special characters safely. This is a production-quality pattern.

### Exercise 12: Deployment Script (SRE Challenge)

**Task:** Write a blue-green deployment simulator with rollback.

```bash
#!/bin/bash
# Save as: deploy.sh
set -euo pipefail

# --- Configuration ---
APP_NAME=${1:?"Usage: $0 <app-name> <version>"}
VERSION=${2:?"Usage: $0 <app-name> <version>"}
DEPLOY_DIR="/tmp/deploy-sim"
BLUE_DIR="$DEPLOY_DIR/blue"
GREEN_DIR="$DEPLOY_DIR/green"
ACTIVE_LINK="$DEPLOY_DIR/active"

# --- Functions ---
log_info()  { echo "[$(date '+%H:%M:%S')] [INFO]  $*"; }
log_error() { echo "[$(date '+%H:%M:%S')] [ERROR] $*" >&2; }

cleanup() {
    local EXIT_CODE=$?
    if [[ $EXIT_CODE -ne 0 ]]; then
        log_error "Deployment failed! Rolling back..."
        rollback
    fi
}
trap cleanup EXIT

get_active_env() {
    if [[ -L "$ACTIVE_LINK" ]]; then
        basename "$(readlink "$ACTIVE_LINK")"
    else
        echo "none"
    fi
}

get_target_env() {
    local ACTIVE
    ACTIVE=$(get_active_env)
    if [[ "$ACTIVE" == "blue" ]]; then
        echo "green"
    else
        echo "blue"
    fi
}

rollback() {
    local ACTIVE
    ACTIVE=$(get_active_env)
    log_info "Rolling back to: $ACTIVE"
    # In real life: restart old containers, switch load balancer
}

health_check() {
    local ENV_DIR=$1
    log_info "Running health check on $ENV_DIR..."
    sleep 1    # simulate health check
    # In real life: curl health endpoint, check response
    if [[ -f "$ENV_DIR/version.txt" ]]; then
        return 0
    else
        return 1
    fi
}

# --- Main Deployment ---
mkdir -p "$BLUE_DIR" "$GREEN_DIR"

ACTIVE=$(get_active_env)
TARGET=$(get_target_env)
TARGET_DIR="$DEPLOY_DIR/$TARGET"

log_info "Deploying $APP_NAME v$VERSION"
log_info "Active: $ACTIVE, Deploying to: $TARGET"

# Step 1: Deploy to target
log_info "Step 1: Copying application to $TARGET..."
echo "$VERSION" > "$TARGET_DIR/version.txt"
echo "$APP_NAME" > "$TARGET_DIR/app.txt"
sleep 1    # simulate deployment

# Step 2: Health check
log_info "Step 2: Health check..."
if ! health_check "$TARGET_DIR"; then
    log_error "Health check FAILED on $TARGET"
    exit 1
fi
log_info "Health check PASSED"

# Step 3: Switch traffic
log_info "Step 3: Switching active environment to $TARGET..."
ln -sfn "$TARGET_DIR" "$ACTIVE_LINK"

log_info "Deployment complete!"
log_info "  App:     $APP_NAME"
log_info "  Version: $VERSION"
log_info "  Active:  $TARGET"
```

### Exercise 13: Now Revisit the Bootcamp Scripts!

Go back to the Month 1 document and re-read the `server-audit.sh` and `process-monitor.sh` scripts. With what you have learned here, every line should now make sense. If something is still unclear, use these steps:

1. Identify which PART of this guide covers the confusing syntax
2. Type the confusing line in isolation in your terminal to see what it does
3. Add `set -x` before the line to see bash's step-by-step execution
4. Run `shellcheck` on the script to see if there are any issues

---

## Part 13: Quick Reference Cheat Sheet

### Variables

```
NAME="value"              # Create (NO spaces around =)
echo "$NAME"              # Read ($ to get value)
echo "${NAME}_suffix"     # Read with boundary clarity
NAME=${1:-"default"}      # Default if empty
NAME=${1:?"error msg"}    # Required, error if empty
NAME=$(command)           # Capture command output
export NAME="value"       # Make available to child processes
```

### Special Variables

```
$0    Script name            $#    Argument count
$1    First argument         $@    All arguments
$?    Last exit code         $$    Script's PID
$!    Last background PID    $_    Last argument of previous command
```

### Conditionals

```
if [[ condition ]]; then ... fi          # Basic if
if [[ cond ]]; then ... else ... fi      # If/else
if [[ cond ]]; then ... elif ... fi      # If/elif/else
```

### Comparison Operators

```
Numbers: -eq -ne -gt -lt -ge -le
Strings: = != -z (empty) -n (not empty)
Files:   -f (exists) -d (is dir) -r (readable) -w (writable) -x (executable) -s (not empty)
Logic:   && (AND)  || (OR)  ! (NOT)
```

### Loops

```
for X in list; do ... done               # For-each loop
for ((i=0; i<10; i++)); do ... done      # C-style counting loop
while [[ condition ]]; do ... done        # While loop
while IFS= read -r LINE; do ... done < file  # Read file line by line
break                                     # Exit loop
continue                                  # Skip to next iteration
```

### Functions

```
name() { ... }           # Define function
name "arg1" "arg2"       # Call function
local VAR="val"          # Local variable (use inside functions!)
return 0                 # Success (0=true in bash)
RESULT=$(name "arg")     # Capture function output
```

### Redirection & Pipes

```
>    Overwrite file         >>   Append to file
2>   Redirect stderr        &>   Redirect both stdout+stderr
2>/dev/null  Silence errors  |    Pipe stdout to next command
< file  Read from file       <<< "string"  Here string
<< 'EOF' ... EOF             Heredoc (multi-line input)
```

### Arithmetic

```
$((5 + 3))               # Basic math
$((COUNT - 1))           # Variable math (no $ needed inside)
$((USED * 100 / TOTAL))  # Percentage calculation
(( i++ ))                 # Increment
```

### String Operations

```
${#var}            Length
${var#pattern}     Remove shortest prefix
${var##pattern}    Remove longest prefix
${var%pattern}     Remove shortest suffix
${var%%pattern}    Remove longest suffix
${var/old/new}     Replace first occurrence
${var//old/new}    Replace all occurrences
${var^^}           Uppercase all
${var,,}           Lowercase all
```

### Arrays

```
ARR=("a" "b" "c")        # Create array
${ARR[0]}                 # First element
${ARR[@]}                 # All elements
${#ARR[@]}                # Count elements
ARR+=("d")                # Append element
for X in "${ARR[@]}"      # Loop (ALWAYS quote!)
```

### Essential Patterns

```
set -euo pipefail          # ALWAYS: strict mode
trap 'cleanup' EXIT        # ALWAYS: cleanup on exit
|| true                    # Prevent set -e from killing on grep/etc
timeout 5 command          # Don't let commands hang forever
shellcheck script.sh       # Lint your scripts
```

---

> **You made it!** This guide took you from zero to SRE-ready bash scripting. The key now is **practice**.
> Write scripts every day. Break them. Fix them. Run ShellCheck. Read other people's scripts.
> Every production outage you debug, every monitoring script you write, every deployment you automate
> will make you sharper. You have got this! 🚀
