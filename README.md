# Seminar Papers Review | IoT-Based Smart Home Automation

This seminar reviews three papers on smart home automation. Together they address the cost of deploying home IoT, the security of the home network, and the practical design of an automated appliance controller. My future-work proposal combines the three approaches into one prototype for homes with intermittent internet and power.

## Paper 1 · SECHA

**Abstract summary.** SECHA proposes an affordable, energy-conscious home automation system for households in developing countries. It combines local sensing, automatic appliance control, and remote monitoring through an Android app.

**Methodology.** An ESP32 reads signals from environmental and motion sensors and switches appliances according to predefined rules. Wi-Fi and Firebase connect the controller to the Android app for monitoring and manual control. The prototype also includes fingerprint access, camera surveillance, and GSM-based emergency SMS alerts.

**Source.** A. A. Mustofa, Y. A. Dagnew, P. Gantela, and M. J. Idrisi, *Journal of Computer Networks and Communications*, 2023. [Read the paper](https://doi.org/10.1155/2023/8571506)

## Paper 2 · A Secure Internet of Things Smart Home Network

**Abstract summary.** The paper proposes a home-network layout that allows authorized clients to reach an IoT server while restricting access to other devices in the home.

**Methodology.** The authors used Cisco Packet Tracer to divide the network into two subnets and place the IoT server on a separate subnet. The home gateway uses network and port address translation (NAT/PAT) for connectivity and access control lists (ACLs) for traffic filtering. The authors checked which connections were allowed and compared end-to-end delays with access controls enabled and disabled.

**Source.** J. Baek, M. W. Kanampiu, and C. Kim, *Applied Sciences*, 2021. [Read the paper](https://doi.org/10.3390/app11146280)

## Paper 3 · Enhancing Smart Home Automation with MQTT

**Abstract summary.** The paper presents a prototype that monitors indoor temperature and humidity and securely controls an air conditioner through MQTT. It supports both automatic operation and manual control through a web interface.

**Methodology.** A Raspberry Pi reads a DHT11 sensor and publishes MQTT messages. A NodeMCU ESP8266 receives commands and drives a servo that presses the AC power button. Temperature thresholds trigger automatic control, and a Flask web interface provides manual control. TLS, MQTT broker authentication, and Firebase Authentication protect communication and user access.

**Source.** D. Alhalabi, S. Alnakhlani, B. Fteiha, and H. Zia, *IEEE ICEET*, 2024. [Read the paper](https://doi.org/10.1109/ICEET65156.2024.10913958)

## Comparison

| Criterion | SECHA | Secure IoT network | MQTT-based AC control |
| --- | --- | --- | --- |
| Main contribution | Affordable automation for multiple appliances | IoT server isolation and gateway access control | Secure monitoring and control of an air conditioner |
| Implementation | ESP32, sensors, Wi-Fi/GSM, Android app | Two subnets, home gateway, NAT/PAT, ACLs | Raspberry Pi, ESP8266, DHT11, MQTT, Flask |
| Evaluation | Physical prototype | Network simulation and delay measurements | Physical prototype |
| Open question | What are the total cost and energy savings in everyday use? | How do the access rules perform with real IoT devices? | How reliable is the servo over time, and how much energy does the system save? |

## My opinion and future work

I would combine SECHA's low-cost ESP32 platform, the segmented network and access rules from Paper 2, and authenticated MQTT over TLS from Paper 3. My goal is to keep everyday controls usable when the internet goes down while protecting IoT traffic and keeping hardware costs low.

- **Keep local control available.** Let household members operate appliances over local Wi-Fi or Bluetooth. Add battery backup for the controller and evaluate solar charging where practical.
- **Test network protections on real devices.** Verify that the gateway blocks unauthorized connections and that approved devices can still communicate. Evaluate anomaly detection alongside the gateway rules.
- **Improve and extend appliance control.** Try infrared control on compatible air conditioners, use more accurate sensors, evaluate adaptive temperature settings, and extend automation to other appliances.
- **Measure practical results.** Compare energy use against a manual-control baseline. Record response time, hardware cost, recovery after outages, and reliability over an extended trial.
