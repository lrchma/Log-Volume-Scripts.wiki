[http://www.ciscopress.com/articles/article.asp?p=424447&seqNum=4](http://www.ciscopress.com/articles/article.asp?p=424447&seqNum=4)

You can get an idea of how many events per second a firewall generates without having a Syslog collector already in place. You can use the firewall's internal logging buffer as a gauge. Follow these steps:

1.	Enable logging to the buffer at a severity level:

`Firewall(config)# logging buffered level`

Here, the severity level is set to level (0 to 7): emergencies (0), alerts (1), critical(2), errors (3), warnings (4), notifications (5), informational (6), or debugging (7). The higher the level, the more messages (and types of messages) that are generated.

Set this to the level you think will generate the logging messages you are most interested in recording. When this command is executed, logging to the buffer begins immediately.

2.	Read the logging buffer counter as a baseline:

`Firewall# show logging`

Note when you issue this command. This begins the time period during which buffered logging is monitored.
The "n messages logged" counters can't be reset while the firewall is operational. Therefore, you can take a reading of the buffer logging message counter now as a starting point. The logging counters are shown in the first few lines of output. For PIX 7.x, you can use the show logging setting command to omit any output except settings and counters.
In the following example, the firewall begins with 460,864 messages that have already been sent to the buffer, because buffered logging has been active in the past.

`Firewall# show logging`

`Syslog logging: enabled`

  `Facility: 20`

  `Timestamp logging: disabled`

  `Standby logging: disabled`

  `Console logging: disabled`

  `Monitor logging: disabled`

  `Buffer logging: level informational, 460864 messages logged`

  `Trap logging: level warnings, 1882119 messages logged`

    `Logging to outside 192.168.254.100`

  `History logging: disabled`

  `Device ID: disabled`


3.	Wait 1 minute and then see how many messages were sent to the buffer:

`Firewall# show logging`

Note the number of buffer messages logged now, and calculate the difference between this and the baseline number from Step 

2. This is the number of messages generated at the desired severity level over the span of 60 seconds. Divide that by 60, and you have an estimate of events or messages per second (EPS).

In the following example, the firewall begins with 438,113 buffered messages. After 1 minute of buffered logging at severity level 6 (informational), the counter has risen to 460,864. 460,864 minus 438,113 equals 22,751 messages in one minute, or 379 messages per second.

`Firewall# config term`

`Firewall(config)# logging buffered informational`

`Firewall(config)# exit`

`Firewall# show logging`

`Syslog logging: enabled`

  `Facility: 20`

  `Timestamp logging: disabled`

  `Standby logging: disabled`

  `Console logging: disabled`

  `Monitor logging: disabled`

  `Buffer logging: level warnings, 438113 messages logged`

  `Trap logging: level warnings, 1882092 messages logged`

    `Logging to outside 192.168.254.100`

  `History logging: disabled`

  `Device ID: disabled`

`[after one minute]`

`Firewall# show logging`

`Syslog logging: enabled`

  `Facility: 20`

  `Timestamp logging: disabled`

  `Standby logging: disabled`

  `Console logging: disabled`

  `Monitor logging: disabled`

  `Buffer logging: level informational, 460864 messages logged`

  `Trap logging: level warnings, 1882119 messages logged`

    `Logging to outside 192.168.254.100`

  `History logging: disabled`

  `Device ID: disabled`



As you might expect, higher severity levels generate more logging messages. This is because the firewall reports on more types of normal activity. Higher severity levels actually mean that the events reported are less severe (more normal). Figure 9-3 shows a sample breakdown of the Syslog severity levels in messages that were collected over an hour from a firewall supporting an enterprise of several thousand users. Notice how the number of Local4.Critical (level 2) messages are few, progressing to the very large number of Local4.Info (level 6) messages.

