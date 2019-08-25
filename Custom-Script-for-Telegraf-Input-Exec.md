This script will collect the CPU Temperature and direct the output to stdout:

```
$ cat ./telegraf-scripts/temp.sh
#!/bin/bash
cpu_temp=$(</sys/class/thermal/thermal_zone0/temp)
cpu_val="$((cpu_temp/1000))"

echo "cputemp,host=raspberrypi cputemp=${cpu_val}"
```

Make it executable:

```
$ chmod +x ./telegraf-scripts/temp.sh
```

Run it to test:

```
$ ./telegraf-scripts/temp.sh
cputemp,host=raspberrypi cputemp=54
```

Configure telegraf to consume the data:

```
[[inputs.exec]]
  commands = ["/home/user/telegraf-scripts/temp.sh"]
  timeout = "5s"
  data_format = "influx"
```

Through the explorer on grafana, you can find your data from a configured influxdb datasource:

![image](https://user-images.githubusercontent.com/50801771/63646812-f0868100-c718-11e9-8530-2679a7e56ee0.png)
