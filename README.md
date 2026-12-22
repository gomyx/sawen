# sawen

Log template miner CLI: sawen collapses millions of raw log lines into the handful of message shapes that produced them.

## Example

```sh
journalctl -u billing --since "1 hour ago" -o cat | sawen
```

```
 count  first     template
 48211  09:00:02  GET /api/invoice/<int> 200 <dur>
  1630  09:00:11  cache miss for tenant <hex>
    97  09:14:40  retrying payment <uuid> attempt <int>
     4  09:52:07  connection reset by peer <ip>:<port>
```

Read it from the bottom. The rare shapes are usually the reason you opened the logs.

## How lines become templates

Each line is split on spaces and punctuation that commonly separates fields. Tokens that are obviously variable (numbers, addresses, durations, UUIDs, long hexadecimal strings, quoted text) are replaced with a placeholder first. The remaining lines are then grouped by token count, and two lines in a group merge when at least six of every ten positions are identical. Positions that differ become `<*>`.

The threshold is adjustable with `--similarity`. Raise it when unrelated messages are being glued together, lower it when one message is scattered over many rows because it embeds usernames.

## Installing

sawen is written in Go and builds with `go build`. The binary runs on Linux and macOS. Memory grows with the number of distinct templates and stays level as line counts climb; a 4 GB file with two hundred shapes needs about 30 MB.

## Flags

| Flag | Default | Meaning |
|---|---|---|
| `--top N` | 40 | show only the N most frequent rows |
| `--rare N` | off | show only shapes seen N times or fewer |
| `--field msg` | whole line | read JSON lines and mine this key |
| `--mask REGEX` | none | treat matches as variable, may be repeated |
| `--save FILE` | none | write templates for later comparison |

## Spotting what changed

Save the shapes from a quiet period, then compare during an incident:

```sh
sawen --save calm.tpl < yesterday.log
sawen --novel calm.tpl < now.log
```

Only templates absent from the saved file are printed. This finds a new stack trace among a flood of routine noise much faster than scrolling, and it survives restarts that change process ids and port numbers because those were masked away before matching.

## Multiline records

Java and Python traces span many lines. With `--join '^\s'` any line beginning with whitespace is attached to the one above, so a whole traceback counts as one event. For Python, add `--join '^Traceback'` to keep the exception name with its frames.

## Caveats

Grouping is greedy and order dependent: the first line of a shape seeds its template, so feeding the same file backwards can yield slightly different placeholders. Counts are unaffected in practice. Binary junk is skipped with a tally on standard error. Lines longer than 16 KiB are cut, and the cut is noted beside the template so you know the tail was never compared.

## Privacy

Everything happens in memory on the machine where you run it. Saved template files hold only the masked shapes, so they can usually be pasted into a ticket without exposing customer addresses, though a quick skim first is still wise.
