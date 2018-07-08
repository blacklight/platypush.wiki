* [Quick start](#quick-start)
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
* [Procedures](#procedures)
* [Event Hooks](#event-hooks)
* [Mobile notification mirroring](#mobile-notification-mirroring)
* [Include directive](#include-directive)

## Quick start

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

If you wanted to pass extra arguments to the action:

```yaml
event.hook.LightsOnAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "turn on the lights"
    then:
        action: light.hue.on
        args:
            groups:
                - Bedroom
                - Bathroom
```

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

Also, please note that the actions executed in an event hook will be executed in parallel. If you want to execute action synchronously, consider wrapping them into a synchronous **procedure** (we'll tackle them soon).

Congratulation, you've set up your first rule! Check out the [plugins documentation](https://platypush.readthedocs.io/en/latest/plugins.html) and the [backends documentation](https://platypush.readthedocs.io/en/latest/backends.html) for the list of supported plugins and backends (_documentation for events coming soon_).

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

# Procedures

Procedures are lists of actions that will be executed by Platypush.

A procedure can be run:

## Synchronous

Configuration name starting with `procedure.sync.`.

The actions will be executed sequentially. The return values from the previous actions can be used in the following actions as well. `output` and `errors` are special variables that will contain the output and the errors of the previous action, and the attributes of the previous responses (also JSON strings) can be accessible directly by name. Just include the context expression in `${...}`. You can also inspect the context in case of nested JSON values or transform the values through Python string functions - the expression will be eval'd by the interpreter.

```yaml
procedure.sync.say_temperature:
    -
        action: http.request.get
        args:
            # Example JSON response: {"temperature":12.0, "location":{"city":"Amsterdam", "country":"nl"}}
            url: https://your-weather-channel.com/api/temperature
            headers:
                X-Auth-Token: TOKEN
    -
        action: tts.say
        args:
            phrase: The temperature in ${location['city']} is ${temperature}
```

`for var in list` syntax loops are also supported if you want to iterate over some returned list and perform actions on each item individually. Two syntaxes are supported: `for` (synchronous execution of the commands, context from the previous responses can be used), and `fork` (asynchronous execution, the actions will be executed in parallel and are assumed to be independent):

```yaml
procedure.sync.turn_all_lights_on:
    -
        action: http.request.get
        args:
            # Example JSON response: {"lights": [{"name":"Kitchen"}, {"name":"Living Room"}]}
            url: https://your-bridge/api/lights
            headers:
                X-Auth-Token: TOKEN
    -
        fork light in ${lights}:
            -
                action: your.lights.plugin.on
                args:
                    light: ${light['name']}
```

## Asynchronous

Configuration name starting with `procedure.async.`.

The actions will be executed in parallel, and the context from the response of the previous action cannot be used. Useful if you need to run a set of independent task and you want to optimize the execution time.

```yaml
procedure.async.at_home:
    -
        action: tts.say
        args:
            phrase: Welcome home, YOUR_NAME
    -
        action: light.hue.on
    -
        action: switch.wemo.on
        args:
            device: Heater
    -
        action: music.mpd.play
        args:
            resource: spotify:user:you:playlist:your_favourite_playlist
    -
        action: shell.exec
        args:
            cmd: './bin/sensors_report.sh'
```

# Event Hooks

Event hooks are one of the most powerful features of Platypush. They are the equivalent of a profile in Tasker, or a recipe in IFTTT. They link events received on the main bus to actions that can be triggered on the local or on a remote node. Events will usually be ignored unless you configured a hook for handling them. Their configuration names start with `event.hook.`, the condition expressed in the `if` section and the actions to execute in the `then` section. `then` can include either a single action or a list of actions. Note that the actions will be executed in parallel and therefore the context of the previously run action is not available - run a synchronous procedure in the `then` section if you want to execute multiple actions in sequence.

Some examples:

```yaml
event.hook.AssistantConversationStarted:
    if:
        type: platypush.message.event.assistant.ConversationStartEvent
    then:
        -
            action: shell.exec
            args:
                cmd: 'aplay /usr/share/sounds/start.wav'


event.hook.LightsSceneAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        # Note: regex support (still quite experimental though) and support for
        # parsing context variables out of the trigger event, that can be used
        # in the executed actions. Context variables names are used as ${...}
        # (escape it with \ if you want to use the literal symbol instead).
        # The context variables already include the variables of the source event,
        # meaning that you can use ${phrase} as well in your action for this example.
        phrase: "set (the)? scene on ${name}"
    then:
        -
            action: light.hue.scene
            args:
                # If you said "set the scene on sunset", name="sunset"
                name: ${name}


event.hook.NextSongFlicButton:
    if:
        type: platypush.message.event.button.flic.FlicButtonEvent
        btn_addr: 00:11:22:33:44:55
        sequence:
            # Lists are supported too
            - ShortPressEvent
            - LongPressEvent
    then:
        -
            action: music.mpd.next
        # You can also specify multiple actions
        -
            action: media.ctrl.forward
        # Or procedures
        -
            action: procedure.your_proc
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
