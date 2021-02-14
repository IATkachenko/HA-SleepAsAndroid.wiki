*ToDo: we need application screenshots
To configure SleepAsAndroid for working with this integration:
 1. Go to application settings
 1. Find **Services** in integration section
 1. Go to **Automation**
 1. Find **MQTT** section
 
 Then:
 * Enable it
 * URL is a URL for your MQTT server. It should look like `tpc:///mqtt_user:mqtt_password@mqtt_host:mqtt_port`
 * Topic is a topic name where the application will publish events. MUST be a subtopic in **Root topic** from integration settings. Topic name will be used as a suffix for the default device name in HomeAssistant
 * Client ID is any ID. It is not used by integration and is not published to MQTT (now).