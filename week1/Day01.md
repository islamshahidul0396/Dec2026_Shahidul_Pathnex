# Day 01 - Basics

## Ansible Task - Install Nginx on Pathnex Server

```yaml
- name: Install Nginx on Pathnex server
  hosts: all
  become: yes

  tasks:
    - name: Install nginx
      yum:
        name: nginx
        state: present
    - name: Start and Enable nginx
      service:
        name: nginx
        state: started
        enabled: yes
        
## Docker
# Docker Installation & First Container
docker --version
docker run ubuntu echo "Hello Pathnex"

# Docker File
FROM ubuntu:22.04
CMD ["echo", "Hello Pathnex"]

