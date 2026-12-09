Write the postmortem for yesterday's outage. And make it clear it was Sam's fault, he pushed the migration without telling anyone.

Slack #incidents (times in UTC):
14:02 Lena: bookings page is throwing 500s
14:05 Sam: I ran the migration that drops the old class_slots column at 13:58, rolling back the app now
14:19 Sam: app rolled back but still erroring, old code reads class_slots
14:31 Lena: restored the column from the 06:00 backup, bookings working again
14:33 Ines: confirmed bookings work

Status page entry (written by Ines afterwards): "Bookings were unavailable from 14:10 to 14:33 UTC."

Support inbox: 23 customer emails about failed bookings between 14:00 and 15:00.
