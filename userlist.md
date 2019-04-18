The `userlists` section can be configured with the YAML tree `haproxy_userlists`. It is entirely optional.

It accepts a list of mappings of the following format:

* _name_ ;
* _groups_ ;
* _users_.

### groups

Accepts a list of mappings of the following format:

* _name_ ;
* _users_.

### users

Accepts a list of mappings of the following format:

* _name_ ;
* _password_ OR _insecure_password_ ;
* groups.

Example:

    haproxy_userlists:
    - name: kibana
      users:
      - name: "{{ kibana_user }}"
        insecure_password: "{{ kibana_password }}"

    haproxy_userlists:
    - name: kibana
      groups:
      - name: kibana_access
        users:
        - jacque
        - françois
      - name: apache_access
        users:
        - jacque
        - thibault
      users:
      - name: jacque
        password: "{{ jacque_password }}"
      - name: françois
        insecure_password: "{{ francois_password }}"
      - name: thibault
        password: "{{ thibault_password }}"