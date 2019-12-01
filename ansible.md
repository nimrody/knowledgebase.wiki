* [Ansible summary](https://gist.github.com/andreicristianpetcu/b892338de279af9dac067891579cad7d)

* Example of [ansible.cfg](https://raw.githubusercontent.com/ansible/ansible/devel/examples/ansible.cfg) 

  Added `remote_user=vagrant` (under `[defaults]` section) to force ansible to ssh using vagrant user


* Added this to my ansible config to shorten the path:

    [ssh_connection]
    control_path = %(directory)s/%%h-%%p-%%r

* [Ansible interactive tutorial](https://github.com/turkenh/ansible-interactive-tutorial)
