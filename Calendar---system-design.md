# Frontend

# REST API

## For admin

    /login

    /schedule

    /schedule?admin_id=123&filter="status=free"

    /schedule?admin_id=123&filter="status=booked"

Returns:
    { “intervals”: [{ “start”:123, “end”:345, “booking”: { “name”: “dfs”, … } }....]

    /schedule?admin_id=12&week=2021-01-01

    /schedule?admin_id=12&operation=add_interval&start=2021-02-02T10:00&end=2021-02-02T14:00

## for Guest:

/bookings/
POST {"name": "bob", slots: [list of slots], link_id: "link_id"}
Returns {"booking_id": 123, "status": "ok"}



GET -> /calendars/{link_id}
returns 
    {
        "intervals": [
            {start: 2021}, {start: 2022}
        ]
    }
