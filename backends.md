# backends

The backend section can be configured with the YAML tree `haproxy_backends`.

Example:

    haproxy_backends:
    - name: be-static
      servers:
      - name: concorde
        ip: 127.0.0.1
        port: 8080
        params:
        - check

## name

String.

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

Numerical, optional.

Optional.

Accepts a mapping in the following format:

- _name_ ;
- _condition_.

Example:

    acl:
    - name: acl-is-root
      condition: path -i /

    acl:
    - { name: acl-is-root, condition: path -i / }
    - { name: acl-is-static, condition: path_beg /static }

## redirects

List, optional.

## http_check

List, optional.

## http_request

Optional.

Accepts a list of mappings in the following format:

- _action_ ;
- _param_: optional ;
- _condition_: optional.

Example:

    http_request:
    - { action: auth, condition: unless acl-auth }

## http_response

Optional.

Accepts a list of mappings in the following format:

- _action_ ;
- _param_: optional ;
- _condition_: optional.

## options

List, optional.

## compression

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

## errorfile

Optional.

Accepts a mapping in the following format:

- _code_ ;
- _file_.

Example:

    errorfile:
    - {code: 400, file: /etc/haproxy/errors/400.http }

## force_persist

String, optional.