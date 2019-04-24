# listen

The listen section can be configured with the YAML tree `haproxy_listen`.

## name

String.

## bind

List, optional.

Examples:

    bind:
    - 0.0.0.0:80
    - 0.0.0.0:1937

## ssl

Optional and only useful in conjunction to _bind_ as it will be applied to each of its elements.

Accepts a mapping in the following format:

- _cert_: optional ;
- _ciphers_: optional.

## disabled

Boolean, optional.

## description

String, optional.

## servers

Optional.

Accepts a list of mappings in the following format:

- _name_ ;
- _ip_ ;
- _port_: optional ;
- _maxconn_: optional ;
- _params: list, optional.

Example:

    servers:
    - name: concorde
      ip: 127.0.0.1
      params:
      - check

## maxconn

Numerical, optional.

## balance

String, optional.

## cookie

String, optional.

## mode

String, optional.

Example:

    mode: http

## log

String, optional.

## retries

List, optional.

## contimeout

Numerical, optional and deprecated.

## http_send_name_header

String, optional.

## http_check_expect

List, optional.

## options

List, optional.

## timeout

Optional.

Accepts a mapping in the following format:

- _param_ ;
- _value_.

Example:

    timout:
    - param: connect
      value: 5000

## timeout

Optional.

Accepts a mapping in the following format:

- _param_ ;
- _value_.

Example:

    timout:
    - param: connect
      value: 5000

## reqadd

List, optional.

## rspadd

List, optional.

## reqrep

List, optional.

## reqirep

List, optional.

## rsprep

List, optional.

## respirep

List, optional.

## appsession

String, optional.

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

# force_persist

String, optional.