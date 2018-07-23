* [HTTP server](#http-server)
* [RSS feeds backend](#rss-feeds-backend)
* [Assistant backend](#assistant-backend)
* [Redis backend](#redis-backend)
* [MQTT backend](#mqtt-backend)
* [Pushbullet backend](#pushbullet-backend)
* [Kafka backend](#kafka-backend)
* [MPD/Mopidy backend](#mpd-mopidy-backend)
* [MIDI backend](#midi-backend)
* [Flic buttons backend](#flic-buttons-backend)
* [Camera backend](#camera-backend)
    * [Raspberry Pi camera backend](#raspberry-picamera-backend)
* [Sensor backends](#sensor-backends)
    * [Infrared sensor](#infrared-sensor)
        * [ZeroBorg backend](#zeroborg-backend)
    * [Leap Motion](#leap-motion)
    * [MCP3008](#mcp3008)
    * [Arduino and serial backend](#arduino-and-serial-backend)
* [inotify backend](#inotify-backend)
* [Smart cards backend](#smart-cards-backend)
* [Weather forecast backend](#weather-forecast-backend)


Platypush backends are components that can listen for event on any source that generates events or messages. Platypush can support through backends things like message queues, HTTP requests, voice assistant interactions, music player events, MIDI events, button events, measurements from sensors, events from smart cards and more. You can see a backend as a component that runs in its own thread or process and posts messages, action requests or events to the main bus when something happens.

# HTTP server

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/http.html)

The HTTP server is a powerful feature of Platypush and one of the main ways to interact with the application and its components. If configured, the HTTP backend will run a Flask server (default port: 8008) that you can use to interact with Platypush in several ways:

1. To send action requests as JSON messages through the web API
2. To control the configured plugins (lights, switches, music, sensors etc.) through the web panel
3. As a dashboard to show on a monitor or a tv with your favourite widgets (calendar, music player, weather, sensors state, news etc.)

## Configuration

Configuring the HTTP backend is quite easy. Add these lines to your `~/.config/platypush/config.yaml` to get the web server running:

```yaml
backend.http:
    port: 8008            # Default HTTP port
    websocket_port: 8009  # Default port for the websockets
```

Websockets are used both in the web panel and dashboard interfaces to deliver real-time messages to the plugins and widgets.

**NOTE**: If you configured a security `token` on your Platypush instance (warmly recommended), then all the HTTP calls need to bear that token either:

- On the `X-Token` header
- On the query string (`?token=...`)
- At the top level of the JSON request (`{"type":"request", ..., "token":"..."}`)
- Through interactive basic HTTP authentication in case of browser-based interaction

## cURL commands

Once you've got your web server running, you can easily send action requests to the Platypush plugins through cURL, Postman etc.

Example 1: play music through the [MPD plugin](plugins#mpd-mopidy-support):

```shell
curl -XPOST -H 'Content-Type: application/json' \
    -d '{"type":"request", "target":"hostname", "action":"music.mpd.play"}' \
    http://hostname:8008/execute
```

Example 2: turn on your lights through the [Philips Hue plugin](plugins#philips-hue-lights-support):

```shell
curl -XPOST -H 'Content-Type: application/json' \
    -d '{"type":"request", "target":"hostname", "action":"lights.hue.on", "args": {"groups": ["Living Room"]}}' \
    http://hostname:8008/execute
```

Example 3: run a configured procedure:

```shell
curl -XPOST -H 'Content-Type: application/json' \
    -d '{"type":"request", "target":"hostname", "action":"procedure.at_home"}' \
    http://hostname:8008/execute
```

## Web panel

The HTTP backend provides you with a web panel that you can use to control your configured plugins. Just point your browser to http://hostname:8008 after enabling the HTTP backend to test it out.

You should see an interface that looks [like this](https://i.imgur.com/HbpDL5K.png). The tabs will are linked to the plugins you have configured in your main config file, for those that provide a web panel tab. If a plugin doesn't require any configuration, you can still entry an explicit configuration line to enable it to notify the web panel to include it in the interface:

```yaml
tts:
    # I'm fine with the default configuration but I want to make sure
    # that the tab is enabled in the web panel
    disabled: False
```

You can use the web panel to control your lights, music, video, sensors, motors, switches, and whatever is provided by the plugins.

## Dashboard

You can use Platypush to power a fullscreen dashboard with your calendar, music state, photos, weather forecast, news, sensors state etc. to show on a computer, tv or laptop screen.

Change your `backend.http` configuration to also include the widgets that you want to include on the dashboard.

```yaml
backend.http:
    port: 8008
    websocket_port: 8009
    dashboard:                  # Your dashboard configuration
        background_image: https://some/background.png  # Background image
        widgets:                # Widgets configuration
            calendar:           # Calendar widget. It requires the calendar plugin to be configured
                columns: 6      # 6 columns on the first row
            music:              # Music playback state. It requires the music.mpd plugin to be configured
                columns: 3      # 3 columns on the first row
            date-time-weather:  # Date, weather and sensors plugin
                columns: 3      # 3 columns on the first row
            image-carousel:     # Photo carousel
                columns: 6      # 6 columns on the second row
                images_path: /static/resources/Dropbox/Photos/carousel  # Path to scan for pictures, relative to
                                                                        # the backend/http path
                refresh_seconds: 15                                     # Time between two pictures
            rss-news:           # News from your RSS feeds
                # Requires backend.http.poll to be enabled with some
                # RSS sources, and configured to write items to sqlite db
                columns: 6      # 6 columns on the second row
                limit: 25       # Maximum number of items to show in a carousel news iteration
                db: "sqlite:////home/blacklight/.local/share/platypush/feeds/rss.db"    # Database where the HTTP poll backend
                                                                                        # stores the RSS items
```

Note that you can design the layout of the dashboard by specifying how many columns a widget should take. Each row contains 12 columns. In the example above, for example, we placed the calendar widget to occupy half of the first row while the music and weather widgets take one quarter each, and the second row is split between the image carousel and the news carousel.

# RSS feeds backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/http.poll.html)

Platypush comes with an `http.poll` backend that allows you to poll web resources (JSON endpoints, RSS feeds etc.) for new items.

Support for new items poll on JSON endpoints is still experimental, as I haven't yet figured out a general-purpose elegant way to do it. But you can use the backend for polling RSS feeds as well. The backend will poll the selected RSS sources for new items and store them on a local database. You can then build few things on top of that:

- Show the news on your dashboard news carousel widget
- Ask the assistant to read you the latest news
- Get a notification whenever some magazine publishes a new article
- Build a weekly PDF digest of a certain source
- ...and so on

Sample configuration:

```yaml
backend.http.poll:
    requests:
        -
            type: platypush.backend.http.request.rss.RssUpdates
            url: http://www.theguardian.com/rss/world
            title: The Guardian - World News
            poll_seconds: 120   # Seconds between two requests
            max_entries: 10     # Maximum number of entries to parse on each scan
        -
            type: platypush.backend.http.request.rss.RssUpdates
            url: http://www.physorg.com/rss-feed
            title: Phys.org
            poll_seconds: 120
            max_entries: 10
        -
            type: platypush.backend.http.request.rss.RssUpdates
            url: http://feeds.feedburner.com/Techcrunch
            title: Tech Crunch
            poll_seconds: 120
            max_entries: 10
        -
            type: platypush.backend.http.request.rss.RssUpdates
            url: http://www.nytimes.com/services/xml/rss/nyt/HomePage.xml
            title: The New York Times
            poll_seconds: 120
            max_entries: 10
```

You can also configure the backend to generate a digest of the new items it scans from each source - they will be saved under `~/.local/share/platypush/feeds/cache` - and to extract the text out of the articles using the [Mercury Reader API](https://mercury.postlight.com/web-parser/). After getting a Mercury API token, you can configure an RSS source to generate a feed containing the content of the new seen items like this:


```yaml
        -
            type: platypush.backend.http.request.rss.RssUpdates
            url: http://feeds.feedburner.com/Techcrunch
            title: Tech Crunch
            mercury_api_key: YOUR_KEY
            digest_format: pdf  # or html
            poll_seconds: 120
            max_entries: 10
```

# Assistant backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/assistant.google.html)

The assistant backend allows you to interact with a built-in voice assistant. Only the Google Assistant is currently supported (sorry Amazon).

All you need to get a full-blown assistant with support for custom commands is any kind of computer with a microphone.

Follow the instructions on the [Google Assistant SDK](https://developers.google.com/assistant/sdk/guides/library/python/embed/install-sample#generate_credentials) website to get started by enabling the Assistant API, get a credentials file and install the required dependencies.

Then enable the Assistant backend through a configuration like this:

```yaml
backend.assistant.google:
    device_model_id: Platypush                                         # A unique device ID - default: Platypush
    credentials_file: ~/.config/google-oauthlib-tool/credentials.json  # Path to the JSON credentials file
```

Restart Platypush and test it out by saying _Ok Google_ or _Hey Google_. Have fun.

You can also enable the [Assistant plugin](Plugins#google-assistant-plugin) to programmatically start or stop the conversation without saying the hotword.

## Assistant events

You can build event hooks on assistant events - on conversation start, end, timeout, on speech recognized, on response processed etc.

For example, to play some custom sound when the conversation starts or ends:

```yaml
event.hook.AssistantConversationStarted:
    if:
        type: platypush.message.event.assistant.ConversationStartEvent
    then:
        action: shell.exec
        args:
            cmd: 'aplay /usr/share/sounds/conversation_start.wav'

event.hook.AssistantConversationEnded:
    if:
        type: platypush.message.event.assistant.ConversationEndEvent
    then:
        action: shell.exec
        args:
            cmd: 'aplay /usr/share/sounds/conversation_end.wav'
```

Or play the radio by just saying it using the Mopidy plugin + the TuneIn backend for Mopidy:

```yaml
event.hook.PlayRadioAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "play (the)? radio"
    then:
        action: music.mpd.play
        args:
            resource: tunein:station:radio_id
```

Note the use of `(the)?` in the phrase filter. The phrase filter supports basic regular expressions, so the filter above would trigger the hook whether the assistant recognizes "play the radio" or "play radio" - and even if the phrase is recognized within the context of a larger sentence.

You can also extract named tokens out of the recognized phrase. Take a look at this example that enables you to search for a song or an album by saying the artist and the title and play the first matched result:

```yaml
event.hook.SearchSongVoiceCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        # Use the ${} notation to denote a portion of the recognized phrase to be extracted
        # until the next recognized token or the end of the string.
        phrase: "play ${title} by ${artist}"
    then:
        -
            action: procedure.search_and_play_song

procedure.sync.search_and_play_song:
    -
        # Clear the content of the current playlist
        action: music.mpd.clear
    -
        # Disable shuffle mode
        action: music.mpd.random
        args:
            value: 0
    -
        # Perform an mpd search. Note how we re-used the "title" and "artist"
        # context variables parsed from the voice assistant event
        action: music.mpd.search
        args:
            filter:
                - artist
                - ${artist}
                - any
                - ${title}
    -
        # Play the first of the search results above. Note how we re-used the
        # "output" context variable, that contains the output of the previous
        # action (an array in the case of `music.mpd.search`), to get the file id
        # of the first result and pass it to `music.mpd.play`
        action: music.mpd.play
        args:
            resource: ${output[0]['file']}
```

Or search and play YouTube videos:

```yaml
event.hook.PlayYoutubeVideo:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "play ${query} on youtube"
    then:
        action: video.omxplayer.search
        args:
            query: ${query}
            autoplay: True
            queue_results: True
            types:
                - youtube
```

Or a torrent (will first have to download it and then stream it):

```yaml
event.hook.PlayTorrent:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "play (the)? torrent ${query}"
    then:
        action: video.omxplayer.search
        args:
            query: ${query}
            autoplay: True
            queue_results: True
            types:
                - torrent
```

Or (of course) turn on the lights:

```yaml
event.hook.LightsOnAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "turn on (the)? lights?"
    then:
        action: light.hue.on
```

Or start a light animation:

```yaml
event.hook.LightsAnimationOnAssistantCommand:
    if:
        type: platypush.message.event.assistant.SpeechRecognizedEvent
        phrase: "start (the)? animation"
    then:
        action: procedure.LightsAnimationOnAssistantCommand

procedure.sync.LightsAnimationOnAssistantCommand:
    -
        action: light.hue.stop_animation
    -
        action: light.hue.animate
        args:
            animation: color_transition
            sat_range: [230,255]
            bri_range: [127,255]
            hue_range: [0,65535]
```

If you use the web panel or the dashboard you'll also notice that the assistant events (conversation start and end, speech recognized and processed response) will also be shown as pop-up notifications.

# Redis backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/redis.html)

[Redis](https://redis.io/) is an in-memory data structure store. It can be used as an in-memory store, as a cache or as a message broker. Obviously, latter case is quite interesting when it comes to Platypush :)

Redis is also used heavily by some of our plugins and backends to communicate and synchronize properly, especially if the components live in different processes (for example, the web server) and need to exchange messages with the main process. Redis is a perfect candidate for the purpose. It has a low latency, and the server is lightweight enough to run even on a Raspberry Pi Zero without issues. It's therefore **strongly recommended** to enable both the Redis [plugin](Plugins#redis-plugin) and backend (and install a local Redis server) to take full advantage of Platypush features.

For instance, the web server backend leverages Redis to dispatch and receive inter-process messages over the websocket interface - used to deliver push notifications to the web clients.

After installing and starting a local Redis server, configure your backend:

```yaml
backend.redis:
    queue: platypush_bus_mq  # Default queue where messages will be delivered
    redis_args:
        host: localhost      # Default
        port: 6379           # Default
```

Messages received over the configured queue (requests, responses or events) will be routed to the application bus. A typical use case is when you want to set up another script or application that runs its own logic and you want it to interact with some Platypush plugin - all you have to do is to push an action request in JSON format on the configured Redis queue.

# MQTT backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/mqtt.html)

[MQTT](http://mqtt.org/) is a message-queue based protocol to exchange messages across devices. MQTT implementations like Paho MQTT, Mosquitto and Adafruit IO are quite popular for communication across IoT devices. You can interact with an MQTT service through this plugin to build any arbitrary complex message-based logic across your Platypush devices. The asynchronous nature of MQTT makes it a better candidate over the HTTP plugin to deliver messages to other devices if you don't mind much about the response.

The MQTT backend will listen on a specific message queue (or _topic_ in MQTT terminology) and, just like the Redis plugin, it will post any recognized Platypush JSON message (request, response or event) to the main application.

Example configuration:

```yaml
backend.mqtt:
    host: mqtt_server        # IP or hostname that hosts the MQTT server
    port: 1883               # MQTT port
    topic: platypush_bus_mq  # Queue to listen on. Note that the hostname will be appended,
                             # so that each each device can listen on its own queue. Therefore
                             # the actual topic name will be "platypush_bus_mq/hostname"
```

You can now start sending messages to your backend through the [MQTT plugin](plugins#mqtt-plugin) or another app, also running on another machine.

# Pushbullet backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/pushbullet.html)

# Kafka backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/kafka.html)

# MPD/Mopidy backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/music.mpd.html)

# MIDI backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/midi.html)

# Flic buttons backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/button.flic.html)

# Camera backend

## Raspberry Pi camera backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/camera.pi.html)

# Sensor backends

## Infrared sensor

### ZeroBorg backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/sensor.ir.zeroborg.html)

## Leap Motion

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/sensor.leap.html)

## MCP3008

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/sensor.mcp3008.html)

## Arduino and serial backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/sensor.serial.html)

# inotify backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/inotify.html)

# Smart cards backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/scard.html)

# Weather forecast backend

[Backend reference](https://platypush.readthedocs.io/en/latest/platypush/backend/weather.forecast.html)

