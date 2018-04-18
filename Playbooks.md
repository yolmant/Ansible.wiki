<p align="center"><img src="https://community-cdn-digitalocean-com.global.ssl.fastly.net/assets/tutorials/images/large/ansible_playbooks_tw.jpg?1432153119"></p>

Ansible is extraordinarily simple. the playbooks are human and machine readable. everyone can easily create and read a playbook. to create a playbook you start creating a YAML file (.yml). this file willl allow ansible to install packages and run the instance from the server point. the file might look like this:
        # vi name_package.yml
       
        ---
        - hosts: 
          remote_user: 
          become: 
          become_method:
          tasks:
          - name: 
            yum: 
          - name: 
            template:             
          - name: 
            service: 
            notify:
            - start 
          handlers:
          - name:
            service: