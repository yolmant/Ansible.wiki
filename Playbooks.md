<p align="center"><img src="https://community-cdn-digitalocean-com.global.ssl.fastly.net/assets/tutorials/images/large/ansible_playbooks_tw.jpg?1432153119"></p>

Ansible is extraordinarily simple. the playbooks are human and machine readable. everyone can easily create and read a playbook. to create a playbook you start creating a YAML file (.yml). this file willl allow ansible to install packages and run the instance from the server point. the file might look like this:
       
        # vi httpd.yml
        ---
        - hosts: web-servers
        remote_user: raj
        become: yes
        become_method: su
        tasks:
        - name: Installing Latest version of Apache
          yum: pkg=httpd state=latest
        - name: Copying the demo file
          template: src=/etc/ansible/index.html dest=/var/www/html
                    owner=apache group=apache mode=0644
        - name: (Enable it on System Boot)
          service: name=httpd enabled=yes
          notify:
          - start apache
        handlers:
        - name: start apache
          service: name=httpd state=started

In the example above, the file .yml will install and run the apache server. for this plabook, we must create a html file that will work as a template for the web server to observer in the browsers. this temple must be created in the next directory: /etc/ansible/index.html as it is placed in the source of the .yml file

The whole .yml file is diveded in three differents section and it is really sensitive to spaces. each file most start with the three dashes. it's organization willl depends on levels of indentation. for the first section, you add the group or host pattern, the remote usr account, the user of root to install packages and the escaltion method for it.

      ---
      - hosts: web-servers
      remote_user: raj
      become: yes
      become_method: su

Secondly, there is the task section. in this section, you will introduce the list of task that will be executed by ansible in order against all machines that match the host patter before mentioned. In this case, it install the httpd packages and place the template (.html file) created in the intance.

      tasks:
      - name: Installing Latest version of Apache
        yum: pkg=httpd state=latest
      - name: Copying the demo file
        template: src=/etc/ansible/index.html dest=/var/www/html
              owner=apache group=apache mode=0644
      - name: (Enable it on System Boot)
        service: name=httpd enabled=yes

And finally, we have the notification and handler. notify will contain the reference to the handler to be triggered. the handler is similar to the task. however, it will run when there have been changes in the client system

        notify:
        - start apache
      handlers:
      - name: start apache
        service: name=httpd state=started 

After we have create our playbook, we finally can run it from our servers. the playbook can easily run using this command:

      ansible-playbook -l IP_address httpd.yml --ask-become-pass