# Bash Loops (with Python Equivalents)

> The most-used loops, from beginner to advanced, each shown next to the same thing in Python.
> Commands: [linux-commands.md](linux-commands.md)

## Contents

- [Beginner](#beginner)
  - [for Loop Over a List](#for-loop-over-a-list)
  - [for Loop Over Numbers](#for-loop-over-numbers)
  - [while Loop](#while-loop)
  - [One-liners](#one-liners)
- [Intermediate](#intermediate)
  - [Loop Over Files](#loop-over-files)
  - [Loop Over Lines of a File](#loop-over-lines-of-a-file)
  - [Loop Over Arrays](#loop-over-arrays)
  - [break and continue](#break-and-continue)
- [Advanced](#advanced)
  - [Loop Over Command Output](#loop-over-command-output)
  - [Wait Until Something Is Ready](#wait-until-something-is-ready)
  - [Retry Loop](#retry-loop)
  - [Real DevOps Examples](#real-devops-examples)
  - [Common Mistakes](#common-mistakes)
- [Cheat Table](#cheat-table)

---

# Beginner

## for Loop Over a List

```bash
# Bash
for name in alice bob carol; do
  echo "Hello $name"
done
```

```python
# Python
for name in ["alice", "bob", "carol"]:
    print(f"Hello {name}")
```

In Bash, list items are separated by spaces, and the loop ends with `done` (Python uses indentation instead).

## for Loop Over Numbers

```bash
# Bash
for i in {1..5}; do      # 1 2 3 4 5  (5 is included)
  echo "$i"
done
```

```python
# Python
for i in range(1, 6):    # 1 2 3 4 5  (6 is NOT included)
    print(i)
```

## while Loop

```bash
# Bash
count=1
while [ "$count" -le 5 ]; do
  echo "$count"
  count=$((count + 1))
done
```

```python
# Python
count = 1
while count <= 5:
    print(count)
    count += 1
```

How Bash writes comparisons: `-eq` (==), `-ne` (!=), `-lt` (<), `-le` (<=), `-gt` (>), `-ge` (>=)

## One-liners

Type the whole loop on one line by separating parts with `;`:

```bash
for i in {1..3}; do echo "Hi $i"; done
for h in web1 web2; do ssh "$h" uptime; done     # run on several servers
while true; do date; sleep 1; done               # forever, Ctrl+C to stop
```

---

# Intermediate

## Loop Over Files

```bash
# Bash
for file in *.log; do
  echo "Processing $file"
done
```

```python
# Python
from pathlib import Path

for file in Path(".").glob("*.log"):
    print(f"Processing {file}")
```

## Loop Over Lines of a File

```bash
# Bash
while read -r line; do
  echo "Server: $line"
done < servers.txt
```

```python
# Python
with open("servers.txt") as f:
    for line in f:
        print(f"Server: {line.strip()}")
```

> Don't write `for line in $(cat file)`, because it splits on every space, not on each line.

## Loop Over Arrays

```bash
# Bash
envs=("dev" "staging" "prod")

for env in "${envs[@]}"; do
  echo "Deploying to $env"
done
```

```python
# Python
envs = ["dev", "staging", "prod"]

for env in envs:
    print(f"Deploying to {env}")
```

With an index:

```bash
for i in "${!envs[@]}"; do echo "$i: ${envs[$i]}"; done
```

```python
for i, env in enumerate(envs):
    print(f"{i}: {env}")
```

## break and continue

These work the same way in both languages: `continue` skips to the next round, `break` stops the loop.

```bash
# Bash
for i in {1..10}; do
  if [ "$i" -eq 3 ]; then continue; fi   # skip 3
  if [ "$i" -eq 6 ]; then break; fi      # stop at 6
  echo "$i"
done
# 1 2 4 5
```

```python
# Python
for i in range(1, 11):
    if i == 3:
        continue
    if i == 6:
        break
    print(i)
```

---

# Advanced

## Loop Over Command Output

```bash
# Bash
docker ps --format '{{.Names}}' | while read -r name; do
  echo "Container: $name"
done
```

```python
# Python
import subprocess

out = subprocess.run(["docker", "ps", "--format", "{{.Names}}"],
                     capture_output=True, text=True).stdout
for name in out.splitlines():
    print(f"Container: {name}")
```

## Wait Until Something Is Ready

Use `until` to keep checking until the app responds.

```bash
# Bash
until curl -s http://localhost:3000/health > /dev/null; do
  echo "Waiting for app..."
  sleep 2
done
echo "App is up"
```

```python
# Python (no `until`, so use `while not`)
import time, urllib.request

def is_up():
    try:
        urllib.request.urlopen("http://localhost:3000/health")
        return True
    except Exception:
        return False

while not is_up():
    print("Waiting for app...")
    time.sleep(2)
print("App is up")
```

## Retry Loop

Try something up to 5 times before giving up.

```bash
# Bash
for attempt in {1..5}; do
  if docker pull myapp:latest; then
    echo "Success"
    break
  fi
  echo "Attempt $attempt failed, retrying..."
  sleep 5
done
```

```python
# Python
import subprocess, time

for attempt in range(1, 6):
    if subprocess.run(["docker", "pull", "myapp:latest"]).returncode == 0:
        print("Success")
        break
    print(f"Attempt {attempt} failed, retrying...")
    time.sleep(5)
```

## Real DevOps Examples

```bash
# Check several websites
for url in https://example.com https://google.com; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "$url")
  echo "$code  $url"
done

# Restart several services
for svc in nginx docker; do
  sudo systemctl restart "$svc"
done

# Rename all .txt files to .md
for f in *.txt; do
  mv "$f" "${f%.txt}.md"
done

# Stop all running containers
for id in $(docker ps -q); do
  docker stop "$id"
done
```

## Common Mistakes

| Wrong | Right | Why |
|-------|-------|-----|
| `rm $file` | `rm "$file"` | Always quote variables, or names with spaces break |
| `for f in $(ls)` | `for f in *` | `ls` output breaks on spaces |
| `for x in ${arr[@]}` | `for x in "${arr[@]}"` | Quotes keep each item whole |
| `[$x -lt 5]` | `[ "$x" -lt 5 ]` | `[` needs spaces around it |
| `for i in {1..$n}` | `for i in $(seq 1 "$n")` | `{1..N}` doesn't work with variables |

> Tip: `shellcheck script.sh` finds these mistakes for you (`sudo apt install shellcheck`).

---

# Cheat Table

| What | Bash | Python |
|------|------|--------|
| List | `for x in a b c; do ... done` | `for x in ["a", "b", "c"]:` |
| Numbers 1–5 | `for i in {1..5}` | `for i in range(1, 6):` |
| Array | `for x in "${arr[@]}"` | `for x in arr:` |
| Index + value | `for i in "${!arr[@]}"` | `for i, x in enumerate(arr):` |
| Files | `for f in *.log` | `for f in Path().glob("*.log"):` |
| Lines of a file | `while read -r l; do ... done < file` | `for l in open(file):` |
| While | `while [ "$x" -lt 5 ]; do` | `while x < 5:` |
| Until | `until cmd; do` | `while not cond:` |
| Forever | `while true; do` | `while True:` |
| Skip / stop | `continue` / `break` | `continue` / `break` |
