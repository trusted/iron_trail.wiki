A "change record" is a row in the `irontrail_changes` table.

It has a `created_at` column of type `timestamp` and there's some logic on how it is populated. This logic is implemented in the [irontrail_log_row_function.sql](https://github.com/trusted/iron_trail/blob/main/lib/iron_trail/irontrail_log_row_function.sql) source file and it goes as follows:

1. If the operation is an INSERT and the record being inserted has a column named `created_at`, then use that value for the change record's `created_at`.
2. If the operation is an UPDATE and the record being inserted has a column named `updated_at` AND the values of `updated_at` and `created_at` differ, then use the value of the `updated_at` column for the change record's `created_at`.
3. If at this point the `created_at` has not yet been determined, which happens when none of the conditions above are met, then the value of `SELECT STATEMENT_TIMESTAMP()` is used. That is a Postgres function documented [here](https://www.postgresql.org/docs/current/functions-datetime.html).

In order to always have current timestamp of the database of when the change record was created, the `STATEMENT_TIMESTAMP()` function is always called. If conditions no. 3 above is met, it'll then populate the value of the change record `created_at`. Otherwise, the value of `STATEMENT_TIMESTAMP()` will be populated in the `_db_created_at` key of the metadata object (this key if overwritten if present). Note that the value in the metadata will be a string, since JSON doens't have time/date types. This is a string format that can be passed to `Time#parse`.