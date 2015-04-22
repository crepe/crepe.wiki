Crepe supports the creation of HTTP streaming endpoints that render a response chunk by chunk in realtime:

```ruby
require 'crepe'

class Stream < Crepe::API
  extend Crepe::Streaming

  stream do
    loop do
      render timestamp: Time.now.to_i

      sleep 1
    end
  end
end

run Stream
```

This API just renders a UNIX timestamp in JSON every second. We can see this in action using `curl`:

```bash
$ curl http://0.0.0.0:9292/
{"timestamp":1363212643}
{"timestamp":1363212644}
{"timestamp":1363212645}
{"timestamp":1363212646}
{"timestamp":1363212647}
^C
```

A more practical example of Crepe::Streaming could be implementation of a stream of posts from certain nameless social media networks.

Note: we recommend using [Puma][puma] as your web server if you choose to use Crepe::Streaming.

[puma]: http://puma.io/