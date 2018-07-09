* [Quick start](#quick-start)
* [Procedures](#procedures)
* [Backends](#backends)
    * [HTTP service configuration](#http-service-configuration)
    * [PushBullet](#pushbullet-configuration)
    * [Apache Kafka](#apache-kafka-configuration)
    * [Local backend](#local-backend-configuration)
    * [Google Assistant](#google-assistant-configuration)
    * [Flic buttons](#flic-buttons-configuration)
* [Plugins](#plugins)
    * [MPD/Mopidy](#mpd-mopidy-support)
    * [Video and media](#video-and-media-support)
    * [Philips Hue lights](#philips-hue-lights-support)
    * [Belkin WeMo Switch](#belkin-wemo-switch)
    * [Text-to-Speech](#text-to-speech-support)
    * [Shell plugin](#shell-plugin)
    * [HTTP requests plugin](#http-requests-plugin)
    * [Database plugin](#database-plugin)
* [Event Hooks](#event-hooks)
* [Mobile notification mirroring](#mobile-notification-mirroring)
* [Include directive](#include-directive)

# Quick start

In this first example, let's suppose that you want to control your smart lights (we'll use the [Philips Hue](https://www2.meethue.com/en-us) plugin in this example, but you can easily use any other plugin) whenever you say "turn on the lights" to your embedded smart assistant (Platypush comes with [support for Google Assistant](https://platypush.readthedocs.io/en/latest/platypush/backend/assistant.google.html) through the [Google SDK](https://developers.google.com/assistant/sdk/), all you need is a microphone plugged into your device).

1. Start by creating an empty configuration file. It will be `/etc/platypush/config.yaml` if you want to share the configuration with all the user on the machine, or `~/.config/platypush/config.yaml` if you want a user-specific configuration.

2. Download the `phue` Python package (``pip install phue``), required by the [Hue plugin](https://platypush.readthedocs.io/en/latest/platypush/plugins/light.hue.html)

3. Add the Hue configuration to your file:

```yaml
light.hue:
    bridge: 192.168.1.100  # IP address or host name of your bridge
    groups:
        - Living Room      # Default groups to control if not specified in the request
```

4. Also, enable the web server backend, we'll use it to test our plugin through `curl`:

```yaml
backend.http:
    port: 8008
```

Note that `flask` is a required dependency to run the web server (``pip install flask``). `websockets` (``pip install websockets``) and ``redis`` (``pip install redis``) are optional dependency but I'd recommend to install them as well. Redis in particular is used by many components to communicate with each other, especially when they don't run in the same process, while websockets allows you to get live events on the web client.

5. Now start Platypush:

```yaml
$ platypush
```

Note: if you have authentication issues with the Hue bridge, press the physical connect button on the bridge and restart the application.

6. Try to send commands to your lights:

```shell
curl -XPOST -H 'Content-Type: application/json' \
    -d '{"type":"request", "target":"your_device_id", "action":"light.hue.on"}' \
    http://localhost:8008/execute
```

Replace `your_device_id` with your hostname (it's the default Platypush device ID) - just type `hostname` in your command line to get it. You can also override the device ID via configuration:

```yaml
device_id: my_new_device_id
```

Your lights should have turned on - congratulations!

Note that each request has:

- The `type=request` field set
- The target device_id
- The action name. It will be the plugin package name followed by the name of the method in its main class, in this case `light.hue.on`
- An optional key-valued list of method arguments named `args`

A Platypush response will always have a structure like this:

```json
{
  "id": "response_id",
  "type": "response",
  "target": "target",
  "origin": "origin",
  "response": {
    "output": "The response output",
    "errors": ["The response errors"]
  }
}
```

7. You can optionally set up via configuration a token to authenticate your calls to the server:

```yaml
token: your_authentication_token
```

If configured, the calls to the service will require this bearer token to be provided either:

- As a query string parameter (`?token=your_authentication_token`)
- As an HTTP header (`X-Token: your_authentication_token`)
- At the root of your JSON request (attribute name: `token`)

The web interface will also require basic HTTP authentication through this token.

8. You can also point your browser to _http://localhost:8008/_, and you should now see the web interface where you can control your lights - change colors, state, and animate them. You'll only see one tab for now as you've only configured one plugin, but once you configure more plugins your web interface may look as something [like this](https://i.imgur.com/KLGovbA.png).

Note that if you configured a token you'll be promped with a basic HTTP authentication. The password will be your token, any username works for now.

9. Check out [the plugin docs](https://platypush.readthedocs.io/en/latest/platypush/plugins/light.hue.html) to know more about the configuration variables or the supported methods for this plugin. The configuration values for any plugin are simply the parameters passed to its constructor. Same for the methods - just pass them on `args`:

```shell
curl -XPOST -H 'Content-Type: application/json' \
    -d '{"type":"request", "target":"your_device_id", "action":"light.hue.on", "args": {"groups":["Bedroom"]}}' \
    http://localhost:8008/execute
```

10. Connect the action to your smart assistant now. Follow the steps on the [Google website](https://developers.google.com/assistant/sdk/guides/library/python/) to get the assistant SDK installed and the credential file ready. Then configure your assistant backend:

```yaml
backend.assistant.google:
    device_model_id: your_model_id   # From your Google project configuration
    credentials_file: /path/to/your/credentials.json
```

11. Connect a microphone, restart the application and try to say "Ok Google" and try some basic interaction with the assistant. If everything went well, you should now be able to use the Google Assistant on your device.

12. Configure an event hook to run the "lights on" action whenever you say "turn on the lights":

```yaml
event.hook.LightsOnAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "turn on the lights"
    then:
        action: light.hue.on
```

Event hooks:

- Start with the `event.hook.` string followed by a unique name
- Have an `if` and `then` clause. In the `if` clause you specify the `type` of the event that will trigger the hook (event inheritance works) and, optionally, the arguments in the event that must match to fire the action. In this case, `platypush.message.event.assistant.SpeechRecognizedEvent` has a `phrase` argument that contains the phrase recognized by the assistant. If the confition matches, then the list of requests in the `then` clause will be triggered (you don't need to specify `type`, as they will always be requests, nor `target`, as it will be the local host).

You can also pass (partial) regular expressions as phrase. Something like "turn on (the)? lights?" would fire the hook even if the recognized phrase is "turn on lights" or "turn on the light". You can also pass named arguments, that will be used to match parts of the phrase and can be re-used in the action:

```yaml
event.hook.ChangeSceneAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "set the scene on ${scene}"
    then:
        -
            action: light.hue.scene
            args:
                name: ${scene}
```

In the example above we store whatever is detected after "set the scene on" in a context variable named `scene`, and reuse it in the command. Note that we used `args` to specify the arguments for the invoked method.

You can also run multiple actions in the same hook:

```yaml
event.hook.LightsOnAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "turn on the lights"
    then:
        -
            action: light.hue.on
        -
            action: shell.exec
            args:
                cmd: echo "Lights turned on" >> /your/log/file
```

Note how the example above uses another plugin - `shell.exec` to run a shell command. Since this plugin doesn't require any configuration, you don't have to explicitly configure it in order to use it.

Also, please note that the actions executed in an event hook will be executed in parallel. If you want to execute action synchronously, consider wrapping them into a synchronous _procedure_.

Congratulation, you've set up your first rule! Check out the [plugins documentation](https://platypush.readthedocs.io/en/latest/plugins.html) and the [backends documentation](https://platypush.readthedocs.io/en/latest/backends.html) for the list of supported plugins and backends (_documentation for events coming soon_).

# Procedures

As I mentioned above, event hooks allow you to run multiple actions in parallel. Sometimes however you want to run the commands in a series, especially if you want to reuse parts of the output from the previous commands. Let's suppose for instance that we want our assistant to tell us the weather in our city using the embedded weather forecast plugin, if we're not that happy with the accuracy of the Google weather forecast. That would require to run an action to get the forecast, and another action to say out the weather conditions.

Start by configuring the weather forecast plugin:

```yaml
weather.forecast:
    lat: your_latitude
    long: your_longitude
    darksky_token: token  # Get it from https://darksky.net/dev/register
    units: si
```

Restart Platypush and test out the plugin with a curl call:

```shell
curl -XPOST -H 'Content-Type: application/json' \
    -d '{"type":"request", "target":"your_device_id", "action":"weather.forecast.get_current_weather"}' \
    http://localhost:8008/execute
```

The response will look like this:

```json
{
  "id": 123,
  "type": "response",
  "target": "device_id",
  "origin": "device_id",
  "response": {
    "output": {
      "...":"...",
      "summary": "Clear",
      "...":"..."
    },
    "errors": []
  }
}
```

Now configure a synchronous procedure that gets the forecast and uses the text-to-speech plugin to tell you about the current conditions:

```yaml
procedure.sync.SayWeatherForecast:
    -
        action: shell.exec
        args:
            cmd: echo "Phrase recognized: ${context['event'].args['phrase']}" >> /your/log/file
    -
        action: weather.forecast.get_current_weather
    -
        action: tts.say
        args:
            phrase: ${summary}
```

We declared the procedure as synchronous (use the `async` keyword instead of `sync` if you want to run the actions in parallel). Note how we used the `summary` from the `get_current_weather` action in `tts.say`. The variables returned by the previous actions become part of the _context_ for the next action. In particular, what is contained in the `output` is expanded into local variables that you can reuse through the `${}` notation.

You can also access the original event from the context. The context is just a key-value map that contains all the variables relevant to the executed procedure, and you can use the `${}` notation to wrap any Python snippet to manipulate it and access it

Now configure an event hook to trigger the procedure through an assistant command:

```yaml
event.hook.WeatherAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "how is the weather"
    then:
        action: procedure.SayWeatherForecast
```

## For loops

You can declare `for` loops in a procedure to iterate over values. Let's still use the weather forecast plugin to get an hourly forecast. That call will return a list of values under `data` in the response. We want to log those values to a file:

```yaml
procedure.sync.LogHourlyForecast:
    -
        action: weather.forecast.get_hourly_forecast
    - for hour_data in ${data}:
        -
            action: shell.exec
            args:
                cmd: echo "${hour_data['time']}: ${hour_data['summary']}" >> /your/log/file
```

`for` will execute the nested actions synchronously - use the `fork` keyword instead if you want to run the nested action in parallel.

## If conditions

You can also set up `if` conditions in your procedure, to only execute some actions if some conditions are met (you can use snippets of Python code for expressing the conditions):

```yaml
procedure.sync.LogHourlyForecast:
    -
        action: weather.forecast.get_current_weather
    - if ${summary == "Clear"}:
        -
            action: tts.say
            args:
                phrase: The weather is good outside
```

# Backends

Backend configurations start with `backend.` in the `config.yaml`.

## HTTP service configuration

Already covered in [quick start](#quick-start).

## PushBullet configuration

You will need:

* Your PushBullet access token (create one [here](https://www.pushbullet.com/#settings/account));
* The name of the (virtual) PushBullet device used to listen for events (create one [here](https://www.pushbullet.com/#devices)).

```yaml
backend.pushbullet:
    token: PUSHBULLET_TOKEN
    device: platypush
```

## Apache Kafka configuration

This would be a sample snippet for an Apache Kafka configuration:

```yaml
backend.kafka:
    pusher: True   # Default pusher backend
    server: server:9092  # Kafka server and port
    topic: platypush  # Topic prefix. Note: platypush will create a topic for each device named <topic>.<device_id>
```

Note: specifying `pusher: True` on a backend configuration means that that backend will be the default one used to deliver requests or events to other nodes through the `pusher` script, if no `--backend` option is passed.

## Local backend configuration

```yaml
backend.local:
    request_fifo: /tmp/platypush-requests.fifo
    response_fifo: /tmp/platypush-responses.fifo
```

## Google Assistant configuration

Follow the steps on the [Google Assistant SDK](https://github.com/googlesamples/assistant-sdk-python/tree/master/google-assistant-sdk) page and get the assistant sample running on your machine.

Afterwards, you can enable custom speech-triggered actions on Platypush by just enabling the assistant backend:

```yaml
backend.assistant.google:
    disabled: False
```

## Flic buttons configuration

[Flic buttons](https://flic.io/) are a quite cool and useful accessory. You can pair them with your phone over Bluetooth and they can trigger anything on your device - play music on Spotify, start a timer, trigger a Tasker task, snooze alarms, trigger fake phone calls...

A [beta SDK](https://github.com/50ButtonsEach/fliclib-linux-hci) is available as well that allows you to pair the buttons to any bluetooth device, not necessarily running the Flic app.

Install the SDK and run the `flicd` server on your machine. You can then enable the Flic plugin:

```yaml
backend.button.flic:
    server: localhost

```

By the way, the Flic app only supports a maximum of three events per button - short press, long press and double press. With the Platypush plugin you can trigger countless actions by configuring multiple combinations of short and long presses - provided that you can remember them.

# Plugins

A couple of plugins are available out of the box with platypush under `plugins/`. Some of them may require extras Python or system dependencies. Some of the available plugins include:

## MPD/Mopidy support

[MPD](https://musicpd.org/) is an application that allows to manage and play your music collection through a scalable client/server model. You can have your server running on a machine with a hard drive stuffed with mp3s, and access your collection from anywhere using a big family of compatible command line, graphical, web or mobile clients. [Mopidy](https://www.mopidy.com/) is an evolution of MPD that allows you to access music content from multiple sources through a wide set of plugins - e.g. Spotify, SoundCloud, Deezer, Pandora, TuneIn, Google Music.

Platypush can be a client for your MPD/Mopidy music server, allowing you to search for music, control your queue and the playback upon requests or events.

Configuration:

```yaml
music.mpd:
    host: localhost
    port: 6600
```

## Video and media support

Platypush comes with support for video media, including YouTube, local media and torrents (requires [torrentcast](https://www.npmjs.com/package/torrentcast)). It's quite handy to turn a RaspberryPi into a full-blown media server or a Chromecast on steroids, voice controls included.

```yaml
video.omxplayer:
    args:
        - -o
        - alsa  # or hdmi
        # ... any other default options for OMXPlayer

video.torrentcast:
    server: localhost
    port: 9090
```

## Philips Hue lights support

Control your [Philips Hue](https://www2.meethue.com/en-us) lights with custom requests and events triggered by your devices.

```yaml
light.hue:
    bridge: bridge_name_or_ip
    # If no lights or groups to actions are specified in
    # the action or in the default configuration, all the
    # lights will be targeted.

    lights:
        - Hall
        - Living Room Left
        - Living Room Right
        - Garage
    groups:
        - Bedroom
        - Kitchen
```

## Belkin WeMo Switch

The [WeMo Switch](http://www.belkin.com/us/p/P-F7C027/) is smart Wi-Fi controlled switch that can automate the control of any electric appliance - fridges, lights, coffee machines...

The Platypush plugin requires `ouimeaux` and will work with no configuration needed.

## Text-to-Speech support

If `mplayer` is installed, you can trigger a machine to say custom phrases in any language through the `tts` plugin. Quite cool if you want to let your RaspberryPi to automatically read you out loud the news or when you get a notification on your phone.

```yaml
tts:
    lang: en-gb  # Default language
```

## Shell plugin

You can also run custom shell commands on the target machine through the `shell` plugin, that requires no configuration. Example of remote execution through the `pusher` script:

```shell
pusher --target hostname --action shell.exec --cmd "uname -a"
```

## HTTP requests plugin

You can programmatically send HTTP requests in your event hooks and procedures through the `http.request` plugin.

Example:

```yaml
event.hook.TellMeTheWeather:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: tell me the weather
    then:
        -
            action: http.request.get
            args:
                url: https://your-weather-provider.com/api/weather
                params:
                    - latlng: 0.0,0.0
                headers:
                    - X-Auth-Token: YOUR_TOKEN
```

## Database plugin

You can use Platypush to programmatically insert, update, delete or select database records in your requests, procedures or event hooks. [SQLAlchemy](https://www.sqlalchemy.org/) is used as a backend, therefore Platypush support any engine schema natively supported by SQLAlchemy (SQLite, PostgreSQL, MySQL, Oracle...).

Configuration:

```yaml
db:
    engine:  sqlite:////home/user/temperature.db  # (Optional) default engine; can still be overridden in your db calls
```

```yaml
procedure.sync.log_temperature:
    -
        action: http.request.get
        args:
            url: http://your-local-server/api/sensors/temperature  # Example JSON output: {"temperature":21.0}
    -
        action: db.insert
        # engine: mysql://....  # Optionally, you can override the default engine to point to another db
        table: apartment_stats_temp
        records:
            -
                temperature: ${temperature}
```

Or, if you want to select from a table (returns a list of dictionaries):

```shell
curl -XPOST -d 'msg={"type":"request","target":"hostname","action":"db.select", "args": {"query":"select * from temperature", "engine":"sqlite:////home/user/temperature.db"}}' http://hostname:8008
```
```json
{"id": null, "type": "response", "target": null, "origin": null, "response": {"output": [{"id": 1, "temperature": "21.0","created_at":"<timestamp>"}], "errors": []}}
```

# Mobile notification mirroring

If you enable the PushBullet backend and [notification mirroring](https://docs.pushbullet.com/#mirrored-notifications) on your Android or iOS device, the PushBullet backend will be able to post events to Platypush if you receive notifications on your mobile, and you can react on those. You can for instance configure Platypush to log specific Whatsapp messages on a local db, read out the headlines of your favourite news app when you receive a push, connect custom Tasker events through [AutoNotification](https://play.google.com/store/apps/details?id=com.joaomgcd.autonotification&hl=en), mirror the notifications on a display connected to a RaspberryPi, and so on.

Example configuration that logs all the notifications mirrored from your device on a MySQL database:

```yaml
event.hook.OnMobileNotification:
    if:
        type: platypush.message.event.pushbullet.PushbulletEvent
        push_type: mirror
    then:
        -
            action: db.insert
            args:
                engine: mysql+mysqlconnector://user:password@localhost/notifications
                encoding: utf-8
                table: notifications
                records:
                    -
                        source_device_id: ${source_device_iden}
                        source_user_id: ${source_user_iden}
                        package_name: ${package_name}
                        application_name: ${application_name}
                        title: ${title}
                        body: ${body}
                        icon: ${icon}
```

# Include directive

Your config.yaml file can easily become quite large if you have customized to automate all of your voice assistant, buttons, lights, database and media control events.

To keep the configuration neat and manageable, and/or keep some configuration parts shared among multiple nodes, you may want to use the built-in `include` directive to import some pieces of configuration from other files.

```yaml
include:
    - include/backends.yaml
    - include/assistant_common.yaml
```
