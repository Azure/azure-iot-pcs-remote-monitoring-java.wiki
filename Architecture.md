[![Click to open](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/architecture.png)](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/architecture.png)

[Open in draw.io][drawio-url] or use https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/architecture.xml with draw.io.

[Public facing services](Public-facing-services)
====================================================
* [Web UI](https://github.com/Azure/azure-iot-pcs-remote-monitoring-webui/wiki)
* [PCS Authentication](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BServices%5D-PCS-Authentication)
* [IoT Hub Manager](https://github.com/Azure/iothub-manager-dotnet/wiki)
* [Device Simulation](https://github.com/Azure/device-simulation-dotnet/wiki)
* [Telemetry data, Rules & Alerts](https://github.com/Azure/device-telemetry-dotnet/wiki)
* [PCS UI Configuration](https://github.com/Azure/pcs-uiconfig-dotnet/wiki)
* [UX Analytics](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BServices%5D-UX-Analytics)

[Internal services](Internal-services)
==========================================
* [Authentication Adapter & Sessions](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-Authentication-Adapter,-Sessions)
* [Logging system](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-Logging)
* [D2C Streaming & Simple Triggers](%5BInternal-Services%5D-D2C-real-time-streaming)
* [Machine-Learning-based-Triggers](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-D2C-real-time-streaming)
* [Storage Adapter](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-Storage-Adapter)

Azure Resources
================================
* AAD
* Diagnostics repository (ELK, OMS, AppInsight, Elastic Search etc.)
* IoT Hub
* Spark and Azure Stream Analytics (ASA)
* Azure Functions, LogicApps
* PCS data repository (DocumentDB, Cassandra, etc.)

[drawio-url]: https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=PCS%20Arch%20With%20Telecom.xml#R7V1bc6M4Fv41rtp9SIo7%2BNF2kulMdVen1pmamacpGWSbbUAukHPpX78SiJskbGJzsXvjVCVGCBDnO3cdKRN9Eb79FoPd9hvyYDDRFO9tot9NNE11VI38oS3vrGVqmlnLJva9rE0pG5b%2BT8g65q1734MJa8uaMEIB9nf1RhdFEXRxrQ3EMXqtd1ujwKs17MAG1oZBG5YuCKDQ7U%2Ffw9us1TErvb9Af7PNn6wq7MwKuD82MdpH7HkRimB2JgT5bVjXZAs89Fpp0u8n%2BiJGCGffwrcFDChd6xR7aDhbDDmGEW5zga1nV7yAYM9emw0Mv%2Bd0eN36GC53wKXHrwTsiT7f4jAgRyr5ukYRfgChH1Ccn8EWhYC1MkhVhx77QbBAAYrTe%2Brzu3vlwSTtCY7RD1g5Y6UfcsYDyRZ67CHie7FXfYExhm%2BVJvaev0EUQhy%2Fky75WcvJLmH8eOMY7B6vJbrk%2BVnbtoKsoRmMqxhHbYqbl6QlXxh15ZTWpscpDT3CgOwQxXiLNigCwX3ZOnf38UtBlJTF0iOlDgl88%2FFfle9%2F0y63lNyEfPH7X%2ByK9KA891%2BI8TvDDOwxIk3lIL4itKsAnkNr8gzwBQYvEPsuOARagvaxy96ZUQGDeANZL8aTlBoHgY1hALD%2FUhfXczDKwf%2FE6ChGxmgY2Z8YtcTIGg0j5xOjlhipoyk7U710kBJCKDyjnhxpSp0o1vbg07dil3h5DzcASeK7WSProl4S1sZ0LKw1Aeo%2F4Yo0%2FPEoQF5iSGnSwvdrJFnhC3bgvN3YjlX33kzHEbw3NXerq96bpZxPP1WxB5YN%2B8KEQ%2FDTF%2Bmnlf9v8t48Fwys12vNddsKli5Rooo5mqkTJGu2x1syfqIqsI%2BiCWVJC4RUcLLfpGUJCRYoSsiZgLzCfBWTbxtcUODyxdGYmnVx1BQxmFJ1mTiaHRBd6cJ0nWCt2krLIcFtbWZq6qOVaBgS0bC7lgx26RPyyUgKjiD%2BBKefp5zezUbFLuOwLsbRUhsPALd26QpYST%2BtFXA33JRL%2BfCKVjWUE0D%2FNMHpbc2cT2T8051plnLMaKbZEIzEI3omDV%2F2K9HwfgMR2MD4euyvXle3tqK3tL8duMO6GE%2F0J5sNAqj1EsY3m%2F5WAmCJAuAMY39vdMEA2xzS2UC7McDOpenimhK7HsWcceM5OlfCciPqXDGBfgdffDJWQeEu%2FXAfsBDpWnQuL2GyFERfOldMqT7DAJa3uXwCFpeUGmpAmyWbfmNxebRKWGD%2BnQbvmiwsF7ryTf%2Baze7%2BPU5ADwJ%2FE5GGAK5xV1Bpdai0tu4Fb3ROylaKntvA5uaQtbHHmz9QJbkvfTRdr6qjRGS%2FoqU%2F5NmczBk9uAENvidvGK0ecz9iwpVOYigg8sjvPxIawvE6eIGitb%2B5EispSa06ynBmUpVNr2cETXYgykmae3VKETdnfcjtq92uhOaCZ2KZA5JcF1l6gZIQJaTtbiW6HhmlPf%2Bl4G%2Bi1Aj%2Fx4BccE80HDEpSwhid0uOZz%2F3MXwGKwKAthBF49kPKYpEbHyYVECs3F3yQIjd26bO1wm4PjXaAV40npWZGt3BOZrdbm8RKwa4NK9VG6zWbTCz0qUBVo4h%2F2E%2FSZckIjvPw7QG2xwb7IPJE%2B3qKy1kaOujldWouYfSI7y5%2FDKEj804%2Fooe88mc0ZdXTAgG3isddtTZTQ44zWruJOc2yGDlpw%2Btr7AVjjOzQZzsW9v9V7koB%2BLs8vBv1nNsZi3myLIz%2BTKAD5S91%2BfcjDv6cw77jldDpsucFsE1zKbYlrKYAccQhNQlJUR%2FJwo%2BaQwartizvFH1KSfWU1t0LXsrVMtX3Qw4E%2FermRiT%2Fhy2tu3E1xzO%2BkiMhcLzYe6YHJkP%2FLghszizpDnqEUPGX9GxIdNFl3uJUUzXewkR8MwDO3w9E%2F%2BCetG1AdVLnha5zMz89YcyuXW%2FlAS%2F8WlMusrwN0fmJ3PGcMZE17m1k3o%2B099DcYltDc51Y2iO4YKNAynA07VS5wmWxromzlfQHbUv1stfVF5koXgAgzSLrnxDkU8cCj%2Fa0DfcB2XuvJ445%2Br%2BZwGIw8Y0%2B3U4IML0lJ7L6xBzJaZ23AEJfCa6VSlK7YofQzetONLvCNPQ9ioNdzD2yYAgFR%2B6hH9FVMBT2TZnjjB5hjmfmFSwyD3owxbFBgSKxAI4LnRdmbyvHNNIC3MRgdXHlJ620hFKmmXXUXLyNHQVJQlITq7pz0JJ9L8fI0JEogAn6WQTnTxMBODIy%2BE6JDFM%2FJ%2Fp5FVGWxECqmETxviTshTGhVEGGqUZccCCGTuBqf6laQmXCO9zqoxvjLoA6V2BoE45X92ZilU0miFBwehCVMRavHQyMNXJmc785SFQLWtMBFosVZcqK2s4ZVWhuaT83wPQWUuVl%2BU6cLXuRXlNecwMSYQrU12dYCbWWT7tVwHx8zRlnXLs%2F5MGswzO%2BZLJjy4DowssijTGRWQXLipEaBeMNrJArXRMkeUp1dHmGYrxVETwK9psmOi9JxiG5B4uCgKix9D1Zu4GnRfIF%2B5ViPo7WiUsnIGE%2BTx2sEBhCCJ2JAQ1%2FyFmBFbPHS0WenyiqtMPiDZLIWx%2FJZEY6q3sdwEC3lVHTUK9ke1I3HFpvZHWCfoDJPKKg6tVl81z1C0Vqaw8e7SNkorhVET%2BO3Eb0zU3tLYwrCYx4AtMZ3mudEMCQcCks669Fc2qYuKImCxZUiipz0Md1YHfvy0ztTzb7R6jJB13evwU03Fu4Z6p7T5rMs%2FwNM6AUFVbQlhsvHgWhrl5HtTZvB4NeXAJ%2BWGfmc9mt9KmEl3auUvakHI2jFur8jFVLuM5tcx6h%2FoTGvLRwnNU3eYZ3pnWb9WwbqJ5iv6ceRejxe6HeTD6Faxg8ETiVpahWCGMUVjn%2BobAtcaCjOW5tIOizO8fNNp5C3b0yeHbhm4yewtoAiv7%2FQ9wKcb%2FZHkSRN9yHtBRzYvdV%2FmHHGNxyhGNLN7DIru85rzAXxJcG%2FatKWo8swuF12YDuIvAe5%2BkiZDrQpe4%2BNwWDZY5KLz2gPv7DbgPw8Flme0siyTfMdh0psYxhWa3m0gXN1wy%2BWViJnenDhfdOWIoUdlL5TKToJrRlV%2FKqWlHl2x1Jkvc5Pb9LDF2xLLb30GyoxVrD%2Fex%2FyOhGyg83N4S51%2B5j7yKK9Bz1Nb1%2Ftw3tsYn%2FjVJkqS3DJkjuj908t9FYTgEObugoOFM21BQYnG6oeDh5QPMUDcakYuJhfqqv2EG7KN1xAVn9h%2F48HsI2RYXkLS1TuRWnDDb%2BaZ9PZinaZuyVBnnfGyBiiTD%2BTEAazMsTtvMYEV2TYnyy9vOBd80ecTsdgXjklspgibnbtUl%2BEOst3MsgxPdsbXVkJv%2FHUrvUJpUCg%2FuDk49H5eKwUpaDUPQdSfmcW7E5LPRits%2FvNJCm2ryMTcPjb%2BC1YWduNKCHJb%2FmybrXv7zH%2F3%2Bfw%3D%3D