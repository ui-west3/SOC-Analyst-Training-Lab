# SPL — HTTP login lab

Upload `artifacts/http-login.sample`, then run these against that source.
Swap `source=*http-login.sample` for `index=<your index>` if the file already lives in one.

## 1. What kinds of events are here?

```spl
source=*http-login.sample
| stats count by detail, result
```

Expect `bad_password` 15, `lockout_triggered` 1, `blocked_lockout` 2. The 15 failures split into 14 from `127.0.0.1` and 1 from `10.0.0.8`. Search 2 separates them.

## 2. Who failed a lot, and how fast?

```spl
source=*http-login.sample detail=bad_password
| stats count as fails, min(_time) as first, max(_time) as last by src_ip, user
| eval window_sec = last - first
| where fails > 5
| table src_ip, user, fails, window_sec
```

Expect one row: `127.0.0.1` / `labuser` / 14 fails. The single try from `10.0.0.8` stays out.

## 3. Did anyone get in after the noise?

```spl
source=*http-login.sample
| stats count(eval(detail="bad_password")) as fails,
        count(eval(result="success")) as successes
        by src_ip, user
```

Expect `successes=0` for both sources. No password reset in this case.

## 4. Did the control fire?

```spl
source=*http-login.sample detail=lockout_triggered OR detail=blocked_lockout
| stats count by detail, src_ip
```

Expect the lockout and the two blocked attempts on `127.0.0.1` only.
