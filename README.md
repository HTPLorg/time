# time

Date formatting and arithmetic over the Phase 7 date builtins.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install time
htpl pm install time@0.1.1
```

## Usage

```html
<import src="gadgets/time/gadget.htpl" />
```

## API

- `format_short(d: string) -> string`
- `format_long(d: string) -> string`
- `add_days(d: string, n: number) -> string`
- `add_hours(d: string, n: number) -> string`
- `days_between(a: string, b: string) -> number`
- `is_before(a: string, b: string) -> bool`
- `is_after(a: string, b: string) -> bool`
- `human_ago(d: string) -> string`

## Notes from the source

time 0.1.1 - date helpers over the Phase 7 date builtins
      (SPEC §17.2). All dates are ISO-8601 strings, everything is
      UTC. Invalid dates are NOT swallowed: format_short, add_days
      and add_hours let date_format / date_add raise their
      `invalid date: <date>` errors, and the other functions
      normalise through date_format first, so they raise the same
      error for an unparseable date.
      Public API:
        format_short(date) -> string
          "2026-11-22" (YYYY-MM-DD).
        format_long(date) -> string
          "22 November 2026" (day without a leading zero, full
          English month name, year).
        add_days(date, n) -> string
          date_add(date, n, 'days'); n may be negative.
        add_hours(date, n) -> string
          date_add(date, n, 'hours'); n may be negative.
        days_between(a, b) -> number
          Integer days, b minus a (negative when b is before a).
          Pure arithmetic on the parsed ISO components (Julian day
          number) - no stepping loop. Time-of-day is ignored.
        is_before(a, b) -> bool
          True when a is strictly earlier than b (time-of-day
          counts, unlike days_between).
        is_after(a, b) -> bool
          True when a is strictly later than b.
        human_ago(date) -> string
          "just now" (< 60 s), "1 minute ago" / "N minutes ago"
          (< 1 h), "1 hour ago" / "N hours ago" (< 1 day),
          "1 day ago" / "N days ago" otherwise, computed against
          date_now(). A future date reads as "just now".
      Internal helpers (not public API): _jdn(y, m, d) is the
      Fliegel-Van Flandern Julian day number; _day_number(d) is
      the JDN of an ISO date; _epoch_seconds(d) is Unix seconds.

## License

MITNC-1.0. See [LICENSE](LICENSE).
