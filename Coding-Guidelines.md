### Ansible directories layout and content

* role-name
  * files
    * static  - applications source code, icons, themes, menu files (*.desktop, *.directory)
    * scripts - scripts executed by Ansible tasks (script module)
  * handlers  - handlers in one _main.yml_ file
  * tasks     - tasks in one _main.yml_ file
  * templates - configuration files and other files which does not fit in _files_
  * vars      - variables in one _main.yml_ file