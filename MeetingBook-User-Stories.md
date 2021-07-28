# Actors:
- Admin (calendar creator)
- Guest (someone who makes an appointment)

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

**TODO**: rewrite to user stories
---

## Use case 1 - admin calendar management

Пред-условия: админ залогинился.

Админ может видеть текущий свой календарь и статус всех слотов (свободно/знято)

Админ может выбрать свободный ивент и отредактировать/удалить его.

Админ может добавить новый слот.

Админ может сгенерировать ссылку на бронирование для гостя. Админ может задать временной интервал в течение которого ссылка действительна.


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