To start moodle-dl **periodically**, you can create a cron-job on Linux, which starts moodle-dl every 15 min:
- run `crontab -e`
- and type: `*/15 * * * cd /home/path/to/download/moodle && moodle-dl`
- And press [ESC], then "`:x`" and then [Enter].
- Make sure the `cronie` service is running.



To start moodle-dl via **telegram** you can run the following script 24/7 on your server:
https://gist.github.com/C0D3D3V/26e02b8312f1fcac5aedf4efb086724b

To start the `moodle-dl` send `/start` to your bot.  You just have to be careful that your bot is not public :D otherwise everyone can start your `moodle-dl`.

Command to run this script: `python moodle_dl_telegram_bot.py`

You can put this script (after changing the variables) into the autostart of your server. 