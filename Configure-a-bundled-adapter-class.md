Whowas aims to make API adapter classes for widely-used third party services available with the gem.

## Splunk

### Configuration
To configure Whowas to connect to your Splunk instance, set the following environment variables (via [dotenv](https://github.com/bkeepers/dotenv) or your preferred method):

- SPLUNK_HOST
- SPLUNK_PORT
- SPLUNK_USERNAME
- SPLUNK_PASSWORD

If you prefer, or if you connect using a scheme other than :https, you can also directly edit the `splunk_config` variable in the initializer (`config/initalizers/whowas.rb`):

```ruby
config.splunk_config = {
   scheme: :https,
   host: ENV['SPLUNK_HOST'],
   port: ENV['SPLUNK_PORT'],
   username: ENV['SPLUNK_USERNAME'],
   password: ENV['SPLUNK_PASSWORD']
}
```

### Search Method

`@@adapter` should be set to `Whowas::SplunkAdapter``.

`input` must contain three pairs:

1. `:timestamp` contains a DateTime-parsable timestamp in any format,
2. `:offset` contains a negative integer which is the number of seconds Splunk should subtract from `:timestamp` to create a start time for the search, and
3. `:query` contains the search query as you'd input it to the Splunk web console.

An example:
```ruby
module Whowas
  class Dhcp
    include Whowas::Searchable
    include Whowas::Middleware
    
    @@adapter = Whowas::SplunkAdapter
    
    private
    
    def format_input(input)
      input[:query] = "#{input[:ip]} dhcpack index=dhcpd  | head 1"
      input[:offset] = -3600 * 6
      # input[:timestamp] is already defined
      input
    end
  end
end
```
    