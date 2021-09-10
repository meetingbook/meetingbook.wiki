# Actors:
- Admin (calendar creator)
- Guest (someone who makes an appointment)

# Story 0 – Admin Sign up to the MeetingBook

### Narrative:

**As an** admin <br>
**I want to be able to** sign up to MeetingBook service <br>
**So that** I can create my account and start using MeetingBook <br>

### Acceptance Criteria:

#### Scenario 1: Successful Sign up

**Given** Admin enters a email address in valid format <br>
  **And** Admin enters a new password <br>
  **And** Admin enters a new password again <br>
**When**  Admin clicks Sign up button <br>
**Then**  Admin should be redirected to login screen<br>

#### Scenario 2: Failed sign up

**Given** Admin enters an existing email address
**When**  Admin clicks Sign up button <br>
**Then**  Admin should **not** be registered <br>
  **And** Admin see a error message "The user is already exist with the email <email>"

#### Scenario 3: Failed sign up with passwords don't match

**Given** Admin enters a valid email address
  **And** Admin enters a valid password <br>
  **And** Admin enters second password that doesn't match <br>
**When**  Admin clicks Sign up button <br>
**Then**  Admin should **not** be registered <br>
  **And** Admin see a error message


# Story 1 – Admin Logins to the MeetingBook

### Narrative:

**As an** admin <br>
**I want to be able to** login to my MeetingBook account <br>
**So that** I can manage my availabilities in calendar <br>

### Acceptance Criteria:

#### Scenario 1: Successful login

**Given** Admin enters a valid email address <br>
  **And** Admin enters a valid password <br>
  **And** email and password match <br>
**When**  Admin clicks Login button <br>
**Then**  Admin should be logged in to the admin panel <br>
  **And** Admin see a message about successful login

#### Scenario 2: Failed login

**Given** Admin enters a invalid email address
  **Or** Admin enters a invalid password <br>
  **And** Email and password don't match <br>
**When**  Admin clicks Login button <br>
**Then**  Admin should **not** be logged in <br>
  **And** Admin see a error message


# Story 2 – Admin Logout from the MeetingBook

### Narrative:

**As an** admin <br>
**I want to be able to** logout from my MeetingBook account <br>
**So that** I can finish my work with the system <br>

### Acceptance Criteria:

#### Scenario 1: Successful logout

**Given** Admin is logged in <br>
**When**  Admin clicks Logout button <br>
**Or** Admin uses logout CLI function <br>
**Then**  Admin should be logged out from the admin panel <br>
**And** Admin  cannot manage her calendar


# Story 3 - admin calendar visualization

**As an** admin

**I want to be able to** see my time slots, and information about them (including status) in admin page 

**So that** I can observe the current state of the calendar 

Precondition: admin is logged in


# Story 4 - admin adds a new time slot

**As an** admin 

**I want to be able to** create a new time slot in my calendar 

**So that** I can update my schedule with new events


Precondition: admin is logged in


# Story 5 - admin generates a link for a guest

**As an** admin 

**I want to be able to** generate a shareable link to my calendar 

**So that** I can send the link to a guest


Precondition: admin is logged in


# Story 6 - admin can set expiration date for a link

**As an** admin 

**I want to be able to** set an expiration date for a link, 

**So that** the link doesn't work after that date and the guest cannot see my calendar afterwards.



(reason: privacy)


Precondition: admin is logged in


# Story 7 - admin can edit time slots/events

**As an** admin 

**I want to be able to** edit the existing event (delete, move), 

**So that** I can change my schedule


Precondition: admin is logged in


# Story 8 - guest can see the admin's calendar 

**As a** guest 

**I want to be able to** open the shared link and see available slots in admin's calendar 

**So that** see what is possible available time for the admin

Link must be valid. Guest can only see the events from one admin (the one that has created the respective link).


# Story 9 - guest can book an event

**As a** guest 

**I want to be able to** chose an available time interval and book it 

**So that** me and admin get notified by email (format compatible with google calendar)



## Scenario 1
Guest selects a valid interval according to the allowed parameters. Corresponding free time slot is split into 3 parts:
1) remaining free time before the booking time (becomes a new free slot, can be empty)
2) booking time. Becomes a new booked time slot.
3) remaining free time after the booking time (becomes a new free slot, can be empty)


## Scenario 2
Guest selects an invalid interval (not within the free time slot, or another booking happenned in the background for the same time)
Then error is shown. Calendar is updated if needed.


## Scenario 3
Guest selects a valid interval but it doesn't comply with allowed settings (start time or duration is invalid)
Then error is shown. 





Link must be valid. Guest can only see the events from one admin (the one that has created the respective link).



# Story 10 – Admin can add avatar

### Narrative:

**As an** admin <br>
**I want to be able to** add avatar in my MeetingBook account <br>
**So that** I can change my avatar <br>


### Acceptance Criteria:

#### Scenario 1: Successful change avatar

**Given** Admin selected img.png <br>
**When**  Admin clicks Change_img button <br>
**Then**  Admin see new avatar in admin account <br>
  **And** Admin see a message about successful change

#### Scenario 2: Faild change avatar

**Given** Admin selected img.png <br>
**When**  Admin clicks Change_img button <br>
**Then**  Admin see an error message about fail <br>



# Story 11 - admin can set booking settings

**As a** admin 

**I want to be able to** Set allowed  start time granularity and allowed duration for bookings  

**So that** the guest can book time slots only according to the settings





---

**TODO**: rewrite to user stories

## Use case 2 - guest - booking

Пред условие. Гость получил ссылку от админа (вне системы по почте, смс, другим способом)

Гость заходит по ссылке. Отображается календарь с доступными (свободными) слотами. Гость может выбрать доступный слот, ввести свое имя и адрес почты и сделать запрос на бронирование. Гостю на email и админу на его email отправляется приглашение календаря. Слот помечается как занятый. Гость видит сообщение о успешном брнировании.

Уведомление должно быть совместимо с google calendar.

Защитить через капчу от спама!

TODO: ппродумать, что происходит, если отправка почты не удается. Что, если не удалась отправка только одного письма?

## Use case 2b - guest - cancellation

пред условие - гость забронировал слот по ссылке

Гость может зайти по своей ссылке и отменить бронирование. Уведомление рассылается по почте.

Уведомление должно быть совместимо с google calendar.

Защитить через капчу от спама!

## Use case 3 - admin - cancel booking

Админ может отменить бронирование. Гостю и админу на почту отправляется уведомление об отмене. 

Уведомление должно быть совместимо с google calendar.


## Use case 4 - admin - change password

админ может изменить пароль


## Use case 5 - admin - deactivate/reactivate guest link

админ может деактивировать или активировать заново ссылку для гостя.


## Use case 6 - admin - import slots from google/outlook calendar

админ может ввести public ссылку на свой gmail/outlook calendar, ввести название ивента. система анализирует ивенты в каендаре, находит все, которые совпадают с заданным именем и добавляет свободные слоты на соответствующее время.

## Use case 6b - admin - sync slots from google/outlook calendar

same as (6) but sync is automatic (scheduled?)



# Сценарии для multi-guest calendar

Эта модификация календаря позволяет нескольким людям согласовать время для встречи.

## Use case 101 - admin login

Админ может залогиниться, создать опрос, и создать ссылку.

## Use case 102 - guest proposal and selection

Гость переходит по ссылке.
просматривает, какие слоты добавили и/или выбрали другие гости.
Добавляет свои слоты, выбирает слоты которые ему подходят.
Отправляет свой выбор.


(админ тоже может действовать как гость)

## Use case 102 - results review

Гость  переходит по ссылке и смотрит, какие слоты были выбраны чаще всего.

(или админ. Зависит от настроек)

## Use case 103 - event broadcasting

Админ заходит в систему и может отправить приглашение в один из предложенных слотов всем проголосовавшим. 


# Links
* https://dannorth.net/whats-in-a-story/ 
* req analysis - http://www.cs.virginia.edu/~horton/cs3205/cs3205-5-user-req-analysis2-s17.pdf
* https://homes.cs.washington.edu/~rjust/courses/2021Spring/CSE403/2021_04_07.pdf