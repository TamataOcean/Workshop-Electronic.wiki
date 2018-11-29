# Writing service script
## Configuration to : [config.json](https://github.com/TamataOcean/Workshop-Electronic/blob/master/RasPi/config.json) 
    {
    "AppName": "TamataWorm",
    "Version": "1.1.0",
    "Copyright": "Copyright Open Source - W3Licence",
    "alert_tel": "+33 6 12 45 78 96",
    "alert_email": "contact@tamataocean.Com",
    "system": {
        "mqttServer": "172.24.1.1",
        "mqttTopic": "$aws/things/2C3AE84FBE28/shadow",
        "influxDB":{
            "database": "dataworm",
            "host": "localhost",
            "port": 8086,
            "username": "test",
            "password": "test"
        }
    }
}
## Into : [save_data.js](https://github.com/TamataOcean/Workshop-Electronic/blob/master/RasPi/save_data.js)



     [Unit]
      Description=TamataSpiru
      After=multi-user.target

      [Service]
      Type=idle
      ExecStart=/usr/bin/node /home/pirate/code/systools/save_data.js

      [Install]
      WantedBy=multi-user.target

## Declare service  
      sudo systemctl enable yourservice.service  

## Start service  
      sudo systemctl start yourservice.service  