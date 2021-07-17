```
#alarm script settings

#[Alarm]
#alarm feedback:
alarm_vibration_enabled=true #vibration
alarm_flashlight_enabled=true #flashlight
alarm_music_enabled=true #music

#alarm puzzle
alarm_puzzle_complex=true #change the alarm puzzle from finding the highest number to sorting the numbers in an ascending order
alarm_puzzle_invert=false #invert the puzzle; require finding the lowest number/ sorting in descending order

#execute a custom command when the alarm fires
#alarm_custom_cmd_enabled=true
alarm_custom_cmd=""

#execute a custom command during the alarm loop (blocking)
alarm_loop_custom_cmd=""

#wait before restarting the alarm loop (in seconds)
#alarm_loop_delay=1

#It's recommended to keep the phone awake while the alarm is set as the alarm might not fire when the phone is asleep
alarm_wakelock=true #keep phone in wakelock when the alarm is set


#[Vibration]
#see `man termux-vibrate` for available aguments!
alarm_vibration_custom_args=""


#[Music]
alarm_music_vol=10
alarm_music="Alarm.mp3"


#[Greeting]
alarm_wakeup_greeting_enabled=true #display text after solving the alarm
alarm_wakeup_greeting="Have a nice day! " #text to display

#execute a custom command after solving the alram puzzle
alarm_wakeup_custom_cmd="fortune | lolcat"
```