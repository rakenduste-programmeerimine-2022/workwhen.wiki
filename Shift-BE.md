## Add shift
Request on "/shift/add" needs to contain following payload: `{ date, type, username }`

Key - meaning:
* date - date of shift
* type - which kind of shift (dayShift, nightShift, booked, leave)
* username - username to be added

Currently Shift schema contains the date of the shift and 4 different shift types (see above). Username will be pushed to corresponding shift type from the payload.

## Get shift
Request on "/shift/get" needs to contain a payload with the desired date. If there isn't a record in the database, then "No shifts planned for this date" will be returned.