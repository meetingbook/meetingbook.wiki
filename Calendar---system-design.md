# Basic concepts

## Users
* Admin (owner of a calendar)
* Guests (who books a slot in the calendar)


## Static data (assets)
Images from the web interface

## Data
### Admin
* password
* admin's Email (== login) 
* avatar (low prio)

### Time slot

(or interval)

Each interval has:

* Start and end time (and a duration naturally, see [issue](https://github.com/meetingbook/meetingbook/issues/48) for more info)
* status (booked/available)
* booking ID (if booked)
* owner's ID (admin id)
* ID

Intervals of a given owner cannot intersect.

TODO: how do we define repeated intervals (13:00-14:00 every second Thursday)?

### Booking settings

#### Duration 
Admin defines allowed duration for the bookings. 

For example:
There is a free slot 13:00 - 14:00 and admin allows only 30 min or 60 min meetings. Then the guest cannot book 15 or 45 min meeting within that time slot.

#### Start time granularity

Admin defines allowed start time granularity for the bookings.

For example: Admin can set that the start of the meetings can be only at 15 and 45 minutes every hour. Then for a free time slot at 13:00-14:00 the guest can only book a meeting starting at 13:15 or 13:45.
 


### Booking information

Booking information for booked slots:
* Guest's Email 
* Name
* Subject (optional) 

### Generated link

Admin can share the link to his calendar with a Guest to allow booking.

Attributes of the link:
 
* link itself 
* expiration date 
* admin's Id



# Pages description

## Landing page 
Contains the description for the app. 

Maybe some screenshots about the booking process.

As a start we can also put there some manual about the open source project and deployment guidelines. 


* Admin’s login form (maybe as a modal window).
  * Email 
  * Password
  * Button “login”

* Registration form for admin (maybe as a modal window). We can implement registration a bit later and use a hardcoded password in the very beginning.


## Schedule page

Shows events for one week (one week ahead).

Functions: 
* add slots, 
* delete, 
* view according to a filter, 
* generate link,
* set booking settings 
* logout.

Modal windows:
* Modal window - deletion/cancellation confirmation
* Modal window with a generated link (like in doodle “share link”)
* Modal window/separate page/inline settings box where Admin can set booking start time granularity and allowed meeting durations.

## Guest calendar page (accessible by a link from admin)

Contains a calendar view for the available slots. The guest cannot see the slots booked by other guests.

The guest can select a free slot and book a sub-slot in it. The booked sub-slot must have a duration and start time according to the settings defined by admin. 

When the guest starts booking the BookingInfo modal window or page apprears.

## Booking Info - modal window (or page) 
* The guest enters information + “book” button
* success/failure modal window

## Admin’s settings page
* Options:
  * Avatar in the corner -> on click -> modal windows with 2 buttons (change password, change avatar) -> on click -> another modal window
  * Avatar in the corner -> click -> settings page or modal window -> avatar changing button + 3 fields for password change with a button
* Modal window for avatar preview / change confirmation


## Links management page 

contains a list of links and buttons for deletion. As an extension we can implement a deactivation/reactivation function.
* Modal window - deletion confirmation
* Alternatives:
  * Time-bound links
  * One-time links

  
## Easter egg with cats
tbd


# Q&A

Q: Where do we use admin’s avatar?
<br>
A: In the admin’s page. In the top right corner. It’s a button to access the settings page.


# REST API - DRAFT

This is just a draft. See [swagger definition](https://github.com/meetingbook/meetingbook/blob/main/backend/api/meetingbook.yaml) for the final API design.

## For Admin


|endpoint   |      method, comments      | 
|:----------|:-------------|
| `/login`     |    GET |  '"
| `/schedule?admin_id=123&filter="status=free"` | GET to get free slots.  <br> Returns: `{ “intervals”: [{ "id": "as23dsaf", "start":123, "end":345, “booking_id”: "Null" }....]`. <br> TODO: discuss interval id
| `/schedule?admin_id=123&"booking_id"="24"` | GET to get information about guest which booked slots
| `/schedule?admin_id=123&filter="status=booked"` | GET to get booked slots. <br> Returns: `{ “intervals”: [{ "id": "as23dsaf", "start":123, "end":345, “booking_id”: "24" }....]`
| `/schedule?admin_id=12&week=2021-01-01` | GET to get slots for a given week
| `/schedule?admin_id=12&day=2021-01-01` | GET to get slots for a given day
| `/schedule?admin_id=12&start=2021-02-02T10:00&end=2021-02-02T14:00` | POST to add a new interval<br> Note: we don't need to pass `operation=add_interval` because POST method means "add". <br> TODO: discuss. <br> Returns an interval id.
| `/schedule?admin_id=12&interval_id=34` | DELETE to remove an existing interval by id<br>
| `/schedule?admin_id=12&interval_id=34` | PUT to update the interval by id<br> TODO: discuss
| `/admin/{admin_id}/avatar`     |   <b>not-discussed</b><br> GET+POST an endpoint for admin's avatar  |
| `/admin/{admin_id}/password`     |    <b>not-discussed</b><br> POST sets new password  |
| `/calendars/?admin_id=123`     |    <b>not-discussed</b><br> GET returns a list of links for a given admin |
| `/calendars/?admin_id=123`     |    <b>not-discussed</b><br>  POST creates a new link  |


## For Guest


<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">endpoint</th>
    <th class="tg-0pky">method, comments  </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">
        `/bookings/`  
    </td>
    <td class="tg-0pky">
        POST <code>{"name": "bob", slots: [list of slots], link_id: "link_id"}`</code>
    </td>
  </tr>

  <tr>
    <td class="tg-0pky">
        `/bookings/{booking_id}`   
    </td>
    <td class="tg-0pky">
        <b>not-discussed</b><br>
        GET/PUT/DELETE to check and modify the existing booking. Booking ID can be stored as cookie in the guests browser. A link to the booking management can be sent together with the invitation via email. <br>
        It can be better to use link_id to manage the corresponding bookings. 
    </td>
  </tr>



  <tr>
    <td class="tg-0pky">
    `/calendars/{link_id}` 
    </td>
    <td class="tg-0pky">
    GET  

returns 
<pre>
    { 
        "intervals": [
            {start: 2021}, {start: 2022}
        ]
    }
</pre>
  </td>
  </tr>


</tbody>
</table>



