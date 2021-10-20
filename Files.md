  Returns json list of log files that are available for reading.

* **URL**

  /log-reader/api/v1/files.json

* **Method:**
  
  `GET`

* **Response:**
```
{
    "files": [
        {
            "name": "cli-debug.log",
            "date": "2021-10-17 23:04:56",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1633694699",
            "date": "2021-10-08 15:04:59",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1633737917",
            "date": "2021-10-09 03:05:17",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1633774056",
            "date": "2021-10-09 13:07:35",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1633822327",
            "date": "2021-10-10 02:32:07",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1633863781",
            "date": "2021-10-10 14:03:01",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1633916472",
            "date": "2021-10-11 04:41:12",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1633968490",
            "date": "2021-10-11 19:08:09",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1634054433",
            "date": "2021-10-12 19:00:33",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1634176100",
            "date": "2021-10-14 04:48:20",
            "type": "cli"
        },
        {
            "name": "cli-debug.log.1634521293",
            "date": "2021-10-18 04:41:33",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633658615",
            "date": "2021-10-08 05:02:19",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633673035",
            "date": "2021-10-08 09:02:32",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633687305",
            "date": "2021-10-08 13:00:26",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633701839",
            "date": "2021-10-08 17:02:32",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633716223",
            "date": "2021-10-08 21:02:23",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633732272",
            "date": "2021-10-09 01:30:14",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633752218",
            "date": "2021-10-09 07:02:27",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633771873",
            "date": "2021-10-09 12:30:15",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633791700",
            "date": "2021-10-09 18:00:25",
            "type": "cli"
        },
        {
            "name": "cli-error.log.1633811473",
            "date": "2021-10-09 23:30:14",
            "type": "cli"
        },
        {
            "name": "debug.log",
            "date": "2021-10-19 13:17:24",
            "type": "app"
        },
        {
            "name": "debug.log.1615169394",
            "date": "2021-03-08 04:09:54",
            "type": "app"
        },
        {
            "name": "debug.log.1617304965",
            "date": "2021-04-01 22:22:45",
            "type": "app"
        },
        {
            "name": "debug.log.1619967729",
            "date": "2021-05-02 18:02:09",
            "type": "app"
        },
        {
            "name": "debug.log.1622553300",
            "date": "2021-06-01 16:15:00",
            "type": "app"
        },
        {
            "name": "debug.log.1624527985",
            "date": "2021-06-24 12:46:23",
            "type": "app"
        },
        {
            "name": "debug.log.1627257880",
            "date": "2021-07-26 03:04:18",
            "type": "app"
        },
        {
            "name": "debug.log.1629823734",
            "date": "2021-08-24 19:48:54",
            "type": "app"
        },
        {
            "name": "debug.log.1632061591",
            "date": "2021-09-19 17:26:30",
            "type": "app"
        },
        {
            "name": "debug.log.1634183847",
            "date": "2021-10-14 06:57:27",
            "type": "app"
        },
        {
            "name": "error.log",
            "date": "2021-10-19 22:30:44",
            "type": "app"
        },
        {
            "name": "error.log.1623152544",
            "date": "2021-06-08 14:42:24",
            "type": "app"
        },
        {
            "name": "error.log.1623152546",
            "date": "2021-06-08 14:42:26",
            "type": "app"
        },
        {
            "name": "error.log.1623152548",
            "date": "2021-06-08 14:42:28",
            "type": "app"
        },
        {
            "name": "error.log.1623152550",
            "date": "2021-06-08 14:42:30",
            "type": "app"
        },
        {
            "name": "error.log.1623152552",
            "date": "2021-06-08 14:42:32",
            "type": "app"
        },
        {
            "name": "error.log.1623152554",
            "date": "2021-06-08 14:42:33",
            "type": "app"
        },
        {
            "name": "error.log.1623466654",
            "date": "2021-06-12 05:57:33",
            "type": "app"
        },
        {
            "name": "error.log.1626923012",
            "date": "2021-07-22 05:34:26",
            "type": "app"
        },
        {
            "name": "error.log.1630055461",
            "date": "2021-08-27 11:55:15",
            "type": "app"
        },
        {
            "name": "error.log.1632877169",
            "date": "2021-09-29 02:25:46",
            "type": "app"
        },
        {
            "name": "cli-error.log",
            "date": "2021-10-08 14:23:54",
            "type": "cli"
        },
        {
            "name": "debug.log",
            "date": "2021-10-17 21:30:18",
            "type": "app"
        },
        {
            "name": "error.log",
            "date": "2021-10-17 21:38:03",
            "type": "app"
        },
        {
            "name": "error.log.1633517366",
            "date": "2021-10-06 13:49:26",
            "type": "app"
        }
    ]
}
```