The `irontrail_changes` table has a column named `metadata` of type JSONB which can store any sort of data.

Metadata on the Ruby side is stored in `IronTrail::Current#metadata` hashmap and it's serialized to JSON before being sent to Postgres.

You can use any key name you like, but a few names are processed in a special way by IronTrail, as listed below. Also, avoid using key names prefixed by an underscore (`_`).
