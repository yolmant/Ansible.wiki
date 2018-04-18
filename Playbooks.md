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

the whole .yml file is diveded in three differents section and it is really sensitive to spaces. it's organization willl depends on levels of indentation. for the first section, you add the group or host pattern, the remote usr account, the user of root to install packages and the escaltion method for it.

      ---
      - hosts: web-servers
      remote_user: raj
      become: yes
      become_method: su