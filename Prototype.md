# Design

![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcbiAgYmF0dGVyeVs5ViBCYXR0ZXJ5XSAtLT4gY3VyclxuICBjdXJyW0lOQTIxOSA8YnI-IEN1cnJlbnQgU2Vuc29yXSAtLT4gZXNwW0VTUDgyNjZdXG4gIGJhcm9bQk1QMjgwIDxicj4gQmFyb21ldGVyXSAtLT4gfEkyQ3wgZXNwXG4gIGltdVtNUFU2MDUwIDxicj4gSU1VXSAtLT4gfEkyQ3wgZXNwXG5cbiAgZXNwIC0tPiB8STJDfCBwd21bUENBOTY4NSA8YnI-IFBXTSBEcml2ZXJdXG4gIHB3bSAtLT4gbGVkMVtMRURdXG4gIHB3bSAtLT4gbGVkMltMRURdXG4gIHB3bSAtLT4gbGVkM1tMRURdXG4gIHB3bSAtLT4gbGVkNFtMRURdXG5cbiAgYnV0dG9uMVtCdXR0b25dIC0tPiBlc3BcbiAgYnV0dG9uMltCdXR0b25dIC0tPiBlc3BcbiAgYnV0dG9uM1tCdXR0b25dIC0tPiBlc3BcbiAgXG4gIGVzcCAtLT4gfEkyQ3wgb2xlZFswLjk2IEluY2ggT0xFRF1cblxuXHRcdCIsIm1lcm1haWQiOnsidGhlbWUiOiJmb3Jlc3QiLCJ0aGVtZVZhcmlhYmxlcyI6eyJiYWNrZ3JvdW5kIjoid2hpdGUiLCJwcmltYXJ5Q29sb3IiOiIjY2RlNDk4Iiwic2Vjb25kYXJ5Q29sb3IiOiIjY2RmZmIyIiwibWFpbkJrZyI6IiNjZGU0OTgiLCJzZWNvbmRCa2ciOiIjY2RmZmIyIiwibGluZUNvbG9yIjoiIzAwMDAwMCIsImJvcmRlcjEiOiIjMTM1NDBjIiwiYm9yZGVyMiI6IiM2ZWFhNDkiLCJhcnJvd2hlYWRDb2xvciI6ImdyZWVuIiwiZm9udEZhbWlseSI6IlwidHJlYnVjaGV0IG1zXCIsIHZlcmRhbmEsIGFyaWFsIiwiZm9udFNpemUiOiIxNnB4IiwidGVydGlhcnlDb2xvciI6ImhzbCg3OC4xNTc4OTQ3MzY4LCA1OC40NjE1Mzg0NjE1JSwgODQuNTA5ODAzOTIxNiUpIiwicHJpbWFyeUJvcmRlckNvbG9yIjoiaHNsKDc4LjE1Nzg5NDczNjgsIDE4LjQ2MTUzODQ2MTUlLCA2NC41MDk4MDM5MjE2JSkiLCJzZWNvbmRhcnlCb3JkZXJDb2xvciI6ImhzbCg5OC45NjEwMzg5NjEsIDYwJSwgNzQuOTAxOTYwNzg0MyUpIiwidGVydGlhcnlCb3JkZXJDb2xvciI6ImhzbCg3OC4xNTc4OTQ3MzY4LCAxOC40NjE1Mzg0NjE1JSwgNzQuNTA5ODAzOTIxNiUpIiwicHJpbWFyeVRleHRDb2xvciI6IiMzMjFiNjciLCJzZWNvbmRhcnlUZXh0Q29sb3IiOiIjMzIwMDRkIiwidGVydGlhcnlUZXh0Q29sb3IiOiIjMzIxYjY3IiwidGV4dENvbG9yIjoiIzAwMDAwMCIsIm5vZGVCa2ciOiIjY2RlNDk4Iiwibm9kZUJvcmRlciI6IiMxMzU0MGMiLCJjbHVzdGVyQmtnIjoiI2NkZmZiMiIsImNsdXN0ZXJCb3JkZXIiOiIjNmVhYTQ5IiwiZGVmYXVsdExpbmtDb2xvciI6IiMwMDAwMDAiLCJ0aXRsZUNvbG9yIjoiIzMzMyIsImVkZ2VMYWJlbEJhY2tncm91bmQiOiIjZThlOGU4IiwiYWN0b3JCb3JkZXIiOiJoc2woNzguMTU3ODk0NzM2OCwgNTguNDYxNTM4NDYxNSUsIDU0LjUwOTgwMzkyMTYlKSIsImFjdG9yQmtnIjoiI2NkZTQ5OCIsImFjdG9yVGV4dENvbG9yIjoiYmxhY2siLCJhY3RvckxpbmVDb2xvciI6ImdyZXkiLCJzaWduYWxDb2xvciI6IiMzMzMiLCJzaWduYWxUZXh0Q29sb3IiOiIjMzMzIiwibGFiZWxCb3hCa2dDb2xvciI6IiNjZGU0OTgiLCJsYWJlbEJveEJvcmRlckNvbG9yIjoiIzMyNjkzMiIsImxhYmVsVGV4dENvbG9yIjoiYmxhY2siLCJsb29wVGV4dENvbG9yIjoiYmxhY2siLCJub3RlQm9yZGVyQ29sb3IiOiIjNmVhYTQ5Iiwibm90ZUJrZ0NvbG9yIjoiI2ZmZjVhZCIsIm5vdGVUZXh0Q29sb3IiOiJibGFjayIsImFjdGl2YXRpb25Cb3JkZXJDb2xvciI6IiM2NjYiLCJhY3RpdmF0aW9uQmtnQ29sb3IiOiIjZjRmNGY0Iiwic2VxdWVuY2VOdW1iZXJDb2xvciI6IndoaXRlIiwic2VjdGlvbkJrZ0NvbG9yIjoiIzZlYWE0OSIsImFsdFNlY3Rpb25Ca2dDb2xvciI6IndoaXRlIiwic2VjdGlvbkJrZ0NvbG9yMiI6IiM2ZWFhNDkiLCJ0YXNrQm9yZGVyQ29sb3IiOiIjMTM1NDBjIiwidGFza0JrZ0NvbG9yIjoiIzQ4N2UzYSIsInRhc2tUZXh0TGlnaHRDb2xvciI6IndoaXRlIiwidGFza1RleHRDb2xvciI6IndoaXRlIiwidGFza1RleHREYXJrQ29sb3IiOiJibGFjayIsInRhc2tUZXh0T3V0c2lkZUNvbG9yIjoiYmxhY2siLCJ0YXNrVGV4dENsaWNrYWJsZUNvbG9yIjoiIzAwMzE2MyIsImFjdGl2ZVRhc2tCb3JkZXJDb2xvciI6IiMxMzU0MGMiLCJhY3RpdmVUYXNrQmtnQ29sb3IiOiIjY2RlNDk4IiwiZ3JpZENvbG9yIjoibGlnaHRncmV5IiwiZG9uZVRhc2tCa2dDb2xvciI6ImxpZ2h0Z3JleSIsImRvbmVUYXNrQm9yZGVyQ29sb3IiOiJncmV5IiwiY3JpdEJvcmRlckNvbG9yIjoiI2ZmODg4OCIsImNyaXRCa2dDb2xvciI6InJlZCIsInRvZGF5TGluZUNvbG9yIjoicmVkIiwibGFiZWxDb2xvciI6ImJsYWNrIiwiZXJyb3JCa2dDb2xvciI6IiM1NTIyMjIiLCJlcnJvclRleHRDb2xvciI6IiM1NTIyMjIiLCJjbGFzc1RleHQiOiIjMzIxYjY3IiwiZmlsbFR5cGUwIjoiI2NkZTQ5OCIsImZpbGxUeXBlMSI6IiNjZGZmYjIiLCJmaWxsVHlwZTIiOiJoc2woMTQyLjE1Nzg5NDczNjgsIDU4LjQ2MTUzODQ2MTUlLCA3NC41MDk4MDM5MjE2JSkiLCJmaWxsVHlwZTMiOiJoc2woMTYyLjk2MTAzODk2MSwgMTAwJSwgODQuOTAxOTYwNzg0MyUpIiwiZmlsbFR5cGU0IjoiaHNsKDE0LjE1Nzg5NDczNjgsIDU4LjQ2MTUzODQ2MTUlLCA3NC41MDk4MDM5MjE2JSkiLCJmaWxsVHlwZTUiOiJoc2woMzQuOTYxMDM4OTYxLCAxMDAlLCA4NC45MDE5NjA3ODQzJSkiLCJmaWxsVHlwZTYiOiJoc2woMjA2LjE1Nzg5NDczNjgsIDU4LjQ2MTUzODQ2MTUlLCA3NC41MDk4MDM5MjE2JSkiLCJmaWxsVHlwZTciOiJoc2woMjI2Ljk2MTAzODk2MSwgMTAwJSwgODQuOTAxOTYwNzg0MyUpIn19LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)



mermaid.js code:

```
graph TD
  battery[9V Battery] --> curr
  curr[INA219 <br> Current Sensor] --> esp[ESP8266]
  baro[BMP280 <br> Barometer] --> |I2C| esp
  imu[MPU6050 <br> IMU] --> |I2C| esp

  esp --> |I2C| pwm[PCA9685 <br> PWM Driver]
  pwm --> led1[LED]
  pwm --> led2[LED]
  pwm --> led3[LED]
  pwm --> led4[LED]

  button1[Button] --> esp
  button2[Button] --> esp
  button3[Button] --> esp
  
  esp --> |I2C| oled[0.96 Inch OLED]
```

# Parts
| Part          | Pins    | I2C Address   | Vin      | Library | Data Sheet | ESP8266 Tutorial | 
| ------------- |-------- | ------------- | -------- | ------- | ---------- | ---------------- |
| PCA9635       | I2C (19 and 20)     | 0x54   | 2.3~5.5v | https://github.com/RobTillaart/PCA9635 | https://www.nxp.com/docs/en/data-sheet/PCA9635.pdf | https://cdn-learn.adafruit.com/downloads/pdf/16-channel-pwm-servo-driver.pdf|
| ACS712        | ADC (2) | N/A           | 4.5~5.5v | https://github.com/RobTillaart/ACS712 | https://www.sparkfun.com/datasheets/BreakoutBoards/0712.pdf | https://www.romn.io/2020/05/a-simple-approach-to-measure-acdc.html |
| MPU-6050      | I2C (19 and 20)     | (AD0 = 0 > 0x68) or (AD0 = 1 > 0x69) | 2.37~3.46v | https://github.com/ElectronicCats/mpu6050 | https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf | https://randomnerdtutorials.com/esp8266-nodemcu-mpu-6050-accelerometer-gyroscope-arduino/ |
| LPS25HB       | I2C (19 and 20)     | (SA0 = 0 > 0x5C) or (SA0 = 1 > 0x5D)     | -0.3~4.8v | https://github.com/pololu/lps-arduino | https://www.st.com/resource/en/datasheet/lps25hb.pdf | N/A |
| OLED 0.91"    | I2C (19 and 20)     | 0x3C | 3.3~5v | https://github.com/adafruit/Adafruit_SSD1306 | https://www.buydisplay.com/download/manual/ER-OLED0.91-1_Series_Datasheet.pdf | https://www.instructables.com/OLED-I2C-Display-ArduinoNodeMCU-Tutorial/ |
| 1291 (Battery Holder) | N/A | N/A | N/A | N/A | https://www.alliedelec.com/m/d/bf82d2027fd113b1f5ed6a8032a62ade.pdf | N/A |
| FDC6330L      | 17, 7, 11, 12, 5 (int), 6 (int)| N/A | 3~20v (Control voltage = 1.5-9v) | N/A | N/A | N/A |
| AMS1117       | N/A | N/A | N/A | N/A | http://www.ams-semitech.com/attachments/File/AMS1117_20120314.pdf | N/A |
