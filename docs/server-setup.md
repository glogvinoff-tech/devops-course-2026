
## 10. Ansible

Управляющий узел: Ubuntu 24.04 в WSL. Управляемый сервер: devops-vm, Ubuntu 26.04.1 LTS, адрес Host-only 192.168.56.101. Плейбуки запускаются из каталога ansible в файловой системе WSL.

- inventory/bootstrap.ini: student, начальный вход и sudo по паролю.
- inventory/prod.ini: devops, SSH-ключ ~/.ssh/devops_vm, sudo без запроса пароля.
- Роли base, ssh, nginx и app настраивают Docker, SSH и UFW, reverse proxy и контейнер.
- Образ: ghcr.io/glogvinoff-tech/devops-ci-app:5b3c827fa12efce75dd469ec50a6e7115194455e.
- Порт контейнера опубликован только на 127.0.0.1:5000. Nginx принимает запросы на порту 80, проверка доступна по http://192.168.56.101/health.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass -e ansible_become_exe=/usr/bin/sudo.ws
ansible-playbook site.yml -e ansible_become_exe=/usr/bin/sudo.ws
ansible-playbook verify.yml -e ansible_become_exe=/usr/bin/sudo.ws
```

Для этой VM используется sudo.ws. Перед запуском через prod защищённый парольной фразой ключ загружается в ssh-agent. Пароли и закрытые ключи хранятся вне репозитория.

