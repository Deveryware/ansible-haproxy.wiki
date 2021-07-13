# frontends

The frontends section can be configured with the YAML tree `haproxy_frontends`.

Example:

    haproxy_frontends:
    - name: fe-static
      bind:
      - 0.0.0.0:80
      mode: http
      maxconn: 30000
      acl:
      - { name: acl-is-static, condition: path_beg /static }
      use_backend:
      - { name: be-static, condition: if acl-is-static }

## name

String.

## ip

String, optional.

## port

String, optional.

## bind

List, optional.

Examples:

    bind:
    - 0.0.0.0:80
    - 0.0.0.0:1937

## ssl

Optional and only useful in conjunction to _bind_ as it will be applied to each of its elements.

Accepts a list of mappings in the following format:

- _cert_: optional ;
- _ciphers_: optional.

## mode

String, optional.

Example:

    mode: http

## maxconn

Numerical, optional.

## timeout

Optional.

Accepts a mapping in the following format:

- _param_ ;
- _value_.

Example:

    timout:
    - param: connect
      value: 5000

## acl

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

## monitor

Optional.

Accepts a mapping in the following format:

- _uri_: string, optional ;
- _fail_: list, optional.

Example:

    monitor:
      uri: /site
      fail:
      - if acl-site-dead
      - unless acl-localhost

## capture

List, optional.

Example:

    capture:
    - request header User-Agent len 64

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

## rate_limit_sessions

Numerical, optional.

## block

List, optional.

## options

List, optional.

## redirects

List, optional.

## tcp_request

Optional.

Accepts a list of mappings in the following format:

- _param_ ;
- _value_ ;
- _condition_: optional.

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

## default_backend

String, optional.

## use_backend

Optional.

Accepts a list of mappings in the following format:

- _name_ ;
- _condition_.

Example:

    use_backend:
    - { name: be-static, condition: if acl-static }

## force_persist

String, optional.