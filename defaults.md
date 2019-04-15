The `defaults` section can be configured with the YAML tree `haproxy_defaults`.

## mode

String.

Example:

    mode: http

## log

Accepts a list of mappings of the following format:

 * _address_ ;
 * _facility_: optional ;
 * _level_: optional ;
 * _minlevel_: optional ;
 * _format_: optional.

Example:

    log:
    - address: /dev/log
      facility: local0
    - address: localhost:514
      level: warning
      facility: local7

## retries

Numerical.

## timeout

Accepts a list of mappings in the following format:

* _param_ ;
* _value_.

Example:

    timeout:
    - param: connect
      value: 5000
    - param: client
      value: 5000
    - param: tunnel
      value: 50000

## maxconn

Numerical.

## stats

Accepts a mapping containing the following items:

- _enabled_: boolean, optional ;
- _hide_version_: boolean, optional ;
- _uri_: optional ;
- _realm_: optional ;
- _auth_: optional ;
- _refresh_: optional.

Example:

    stats:
      enabled: true
      hide_version: true

## options

Accept a list of values.

Example:

    options:
    - dontlognull
    - forceclose

## errorfile

Accepts a list of mappings in the following format:

* _code_ ;
* _file_.

Example:

    errorfile:
    - { code: 400, file: /etc/haproxy/errors/400.http }
    - { code: 404, file: /etc/haproxy/errors/404.http }

## balance

String.

Example:

    balance: roundrobin

## cookie

String.

## compression

Accepts a mapping containing the following items:

- _algo_: optional ;
- _type_: optional ;
- _offload_: boolean, optional.

Example:

    compression:
      algo: gzip
      type: 'test/html text/plain'

## http_check

Accepts a mapping containing the following items:

- _disable_on_404_: boolean, optional ;
- _expect_: optional ;
- _send_state_: boolean, optional.

Example:

    http_check:
      disable_on_404: true
      expect: 'status 200'
      send_state: true