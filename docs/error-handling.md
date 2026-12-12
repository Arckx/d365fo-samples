# Batch error handling

A batch job that stops on the first bad row is a job that runs at 02:00 and fails at 02:01.

## Rules

1. **Wrap each unit of work on its own.** One record, one `ttsbegin` / `ttscommit`.
2. **Catch `Exception::Error` only.** A `Break` or `Info` is not a failure.
3. **Abort the open transaction before the next row.** An open transaction after a failed insert blocks the next write.
4. **Write enough to find the row again.** The key, the reason, and the batch job id.
5. **Report a summary at the end.** "120 written, 3 failed" is a good batch log.
6. **Do not swallow errors silently.** A `catch` with no log is worse than a crash.

## Template

```xpp
try
{
    ttsbegin;
    // work for one record
    ttscommit;
}
catch (Exception::Error)
{
    if (appl.ttsLevel() > 0)
    {
        ttsabort;
    }
    error(strFmt("Row %1 failed", key));
}
```

## What not to do

- Do not call `ttsbegin` around a whole file. One bad row then rolls back the good rows.
- Do not retry a failed batch task automatically unless the work is safe to repeat.
- Do not use `Global::error` to hide a bug. Log the call stack while you debug.
