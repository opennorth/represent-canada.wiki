Edit `settings.py` on the production server in one of three ways:

* To disable the throttle, comment out the `BOUNDARIES_THROTTLE` line
* To generate an API key, add a new key to `BOUNDARIES_THROTTLE_APIKEY_LIST = ['KEY']`. To use an API key, set an `X-Represent-Key` header or a `key` query string parameter.
* To whitelist an IP, add an IP to  `BOUNDARIES_THROTTLE_IP_WHITELIST = ['192.168.1.1']`

After editing `settings.py`, run `fab prod reload_code`.
