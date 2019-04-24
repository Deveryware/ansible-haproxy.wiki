## resolvers

The resolvers section can be configured with the YAML tree `haproxy_resolvers`. This is a feature introduced in Haproxy 1.6.

## name

String.

## nameservers

List of mappings, optional.

* _name_ ;
* _ip_ ;
* _port_.

## hold

List of mappings, optional.

* _status_ ;
* _period_.

## resolv_retries

Numerical, optional.

## timeout_retry

Time, optional.